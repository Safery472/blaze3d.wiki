# 阴影

blaze3d 提供两种阴影贴图: 方向光使用正交投影的 `ShadowMap`, 点光与聚光使用立方体的 `CubeShadowMap`. 两者的流程一致: 先以光源视角渲染深度, 再在主 pass 中采样.

## 方向光: ShadowMap

创建 `ShadowMap` 需要场景包围盒与光的方向:

```rust
use blaze3d::pipeline::ShadowMap;

let mut shadow = ShadowMap::new(
	&device,
	1024,                              // 分辨率, 正方形.
	scene_bounds,                      // 场景的 Aabb.
	glam::Vec3::new(-0.5, -1.0, -0.3), // 光的方向, 由光源指向场景.
)?;
```

光的方向不需要归一化, 内部会处理. 此处的「方向」由光源指向场景, 而非由场景指向光源.

场景变化时更新:

```rust
shadow.update(new_scene_bounds, new_light_direction);
```

包围盒越紧, 阴影贴图的有效精度越高. 相机可见区域与场景物体的联合包围盒效果最好; 整个世界的包围盒会让近处阴影变得模糊.

`ShadowMap` 内部持有一个 `RenderTarget` —— 颜色附件仅作占位, 数据在深度附件中. 颜色格式为 `Rgba8Unorm`, 深度格式为 `Depth32Float`, 采样数为 1.

### 渲染阴影 pass

阴影 pass 的管线状态**必须**与目标匹配:

```rust
let shadow_render_type = RenderType::builder("shadow_depth")
	.vertex_format(formats::position_only())
	.color_format(ColorFormat::Rgba8Unorm)
	.depth_format(Some(DepthFormat::Depth32Float))
	.depth(DepthMode::read_write())
	.write_mask(WriteMask::DEPTH_ONLY)
	.cull(CullMode::Front) // 渲染背面, 减轻自阴影.
	.sample_count(1)
	.build();
```

仓库中的 `shaders/shadow_depth.wgsl` 提供参考实现: group 0 为 `Globals`, group 1 为实例存储. 据此得到布局与绘制方式:

```rust
// 把 shadow_depth.wgsl 的源码复制到项目, 或通过 include_str! 内嵌.
let source = /* shadow_depth.wgsl 的内容 */;
let shadow_shader = Shader::from_wgsl(&device, 9001, source, Some("shadow_depth"));

let shadow_pipeline_layout = LayoutHandle::new(
	&device,
	&[
		system.globals_bind_group_layout(),
		instances.bind_group_layout(),
	],
);
```

渲染阴影之前, 把光源的视图投影矩阵写入全局 uniform. `begin_frame` 会上传 `Globals`, 因此这一步**必须**在 `begin_frame` 之前完成:

```rust
system.globals_mut().view_projection =
	shadow.light_view_projection().to_cols_array_2d();

system.render_frame(shadow.target(), |pass| {
	pass.set_render_type(&shadow_render_type, &shadow_shader, &shadow_pipeline_layout);
	pass.draw_mesh_instanced(&mesh, &instances);
});
```

`shadow_depth.wgsl` 只使用顶点位置, 顶点格式取 `position_only` 即可. 片元阶段返回常量颜色, 但**必须**配合 `WriteMask::DEPTH_ONLY`, 否则会写入颜色附件. wgpu 要求带颜色目标的管线必须有片元阶段, 因此返回常量的 `fs_main` 不能省略.

阴影 pass 结束后, 主相机的视图投影矩阵需要写回:

```rust
camera.apply(system.globals_mut());
```

`render_frame` 内部会重新上传 `Globals`. 主场景与阴影 pass 位于同一个 `Frame` 时, 中途修改 `Globals` 不会上传到 GPU; 此时应把光源矩阵放进自定义 uniform 与 bind group, 或分成两次 `render_frame`.

### 主 pass 采样

`ShadowMap` 只提供深度视图与比较采样器. 布局中纹理类型为 `TextureSampleType::Depth`, 采样器使用 `sampler_comparison`:

```rust
let shadow_bind_layout = BindGroupLayoutBuilder::new()
	.texture_with(
		0,
		wgpu::ShaderStages::FRAGMENT,
		wgpu::TextureSampleType::Depth,
		wgpu::TextureViewDimension::D2,
	)
	.sampler_comparison(1, wgpu::ShaderStages::FRAGMENT)
	.build(&device, Some("shadow_bind_layout"));

let shadow_bind_group = BindGroupBuilder::new()
	.texture(0, shadow.depth_view())
	.sampler(1, shadow.sampler())
	.build(&device, &shadow_bind_layout, Some("shadow"));
```

WGSL 中声明为 `texture_depth_2d` 与 `sampler_comparison`, 采样使用 `textureSampleCompare`:

```wgsl
@group(2) @binding(0) var shadow_tex: texture_depth_2d;
@group(2) @binding(1) var shadow_sampler: sampler_comparison;

fn compute_shadow(light_vp: mat4x4<f32>, world_pos: vec3<f32>) -> f32 {
    let clip = light_vp * vec4<f32>(world_pos, 1.0);
    let ndc = clip.xyz / clip.w;
    let uv = vec2<f32>(ndc.x * 0.5 + 0.5, 0.5 - ndc.y * 0.5);
    return textureSampleCompare(shadow_tex, shadow_sampler, uv, ndc.z);
}
```

`Globals` 中没有光源矩阵字段, `light_vp` 需要通过自定义 uniform 或 bind group 传入. **不要**往 `Globals` 里加字段 —— 它的布局与内置着色器绑定在一起.

## 点光与聚光: CubeShadowMap

```rust
use blaze3d::pipeline::CubeShadowMap;

let mut shadow = CubeShadowMap::new(
	&device,
	512,                             // 每个面的分辨率.
	glam::Vec3::new(0.0, 10.0, 0.0), // 光源位置.
	50.0,                            // 影响范围.
)?;
```

`range` 同时作为透视投影的远平面, **必须**是有限正数, 否则返回 `InvalidShadowRange`. 近平面由 `range * 0.01` 推导.

每个面单独渲染一次, 用 `light_view_projection(face)` 取对应面的矩阵:

```rust
for face in CubeFace::ALL {
	let vp = shadow.light_view_projection(face);
	// 用 vp 渲染这个面.
}
```

六个矩阵可一次全部取得:

```rust
let all = shadow.all_light_view_projections();
```

`CubeShadowMap` 只提供矩阵与视图, 不实现 `Target`:

- `face_view(face)` 返回该面的深度视图 —— 可作为自定义 wgpu render pass 的深度附件.
- `cube_view()` 返回供主 pass 采样的立方体视图.
- `sampler()` 返回比较采样器.

`Frame::pass` 要求一个 `Target`, 而 `CubeShadowMap` 没有颜色附件; 使用它时需要自行录制 wgpu render pass, 或为它实现一个带占位颜色附件的 `Target` 包装. 渲染每个面之前, 同样要把对应的 `light_view_projection(face)` 写入光源 uniform.

主 pass 中声明 `texture_depth_cube` 与 `sampler_comparison`, 以方向向量采样:

```wgsl
@group(2) @binding(0) var shadow_cube: texture_depth_cube;
@group(2) @binding(1) var shadow_sampler: sampler_comparison;

fn compute_shadow(light_pos: vec3<f32>, world_pos: vec3<f32>, far: f32) -> f32 {
    let dir = world_pos - light_pos;
    let dist = length(dir);
    let reference = dist / far;
    return textureSampleCompareLevel(shadow_cube, shadow_sampler, dir, reference);
}
```

`reference = dist / far` 是线性近似. 写入端保存的是透视投影之后的非线性深度; 需要精确匹配时, 应使用 `light_view_projection(face)` 算出与写入端一致的深度. `CubeShadowMap::reference_depth` 提供的同样是这种常用近似.

聚光灯只覆盖一个锥形区域, 只需渲染锥内的 1 到 2 个面; 其余面不渲染, 也不会被采样.

## 两种阴影共同的注意点

**阴影偏移.** 不加偏移时会出现自阴影条纹. 当前 `RenderType` 未暴露深度偏移字段, 可行做法包括:

- 阴影 pass 渲染背面 (`CullMode::Front`) —— 深度取自物体背面.
- 在自定义阴影着色器中沿法线偏移采样位置.
- 调整场景包围盒, 缩小深度范围, 减轻精度压力.

**颜色附件.** 阴影 pass 只需要深度. `ShadowMap` 使用占位颜色附件, 写入掩码设为 `DEPTH_ONLY`; `CubeShadowMap` 没有颜色附件, 需要自行组织 pass.

**分辨率与性能.** 阴影贴图分辨率翻倍时, 内存与填充率同样翻倍. 方向光阴影常用 1024 到 2048, 立方体阴影常用 512 到 1024.

**场景范围.** 方向光阴影的包围盒决定投影范围; 超出范围的物体既不投影, 也不接收阴影. 需要时调用 `resize`, 或每帧调用 `update`.

**采样比较.** 阴影采样器**必须**是比较采样器, 采样函数**必须**使用 `textureSampleCompare` 或 `textureSampleCompareLevel`; 普通 `textureSample` 返回原始深度, 而非比较结果.
