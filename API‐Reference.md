# API 速查表

按类型分组列出常用方法. 参数与返回类型取自源码; 完整签名与说明以 rustdoc 为准.

## 依赖版本

| crate | 版本 | 说明 |
|---|---|---|
| `blaze3d` | 0.1.0 | |
| `wgpu` | 30.x | 需要自己声明, 与 blaze3d 的 `^30.0.1` 对齐 |
| `glam` | 0.34.x | 需要自己声明, 与 blaze3d 的 `^0.34.1` 对齐 |

## RenderSystem

```rust
RenderSystem::new(desc: RenderSystemDescriptor) -> RenderSystem
```

```rust
pub struct RenderSystemDescriptor {
	pub device: Arc<wgpu::Device>,
	pub queue: Arc<wgpu::Queue>,
	pub max_vertices: u32, // 单个网格的顶点数上限.
	pub max_objects: u32,  // 每帧可提交的对象数上限.
}
```

| 方法 | 返回 | 说明 |
|---|---|---|
| `device()` / `queue()` | `&wgpu::Device` / `&wgpu::Queue` | |
| `globals()` / `globals_mut()` | `&Globals` / `&mut Globals` | 全局 uniform |
| `globals_bind_group()` | `&wgpu::BindGroup` | group 0 |
| `globals_bind_group_layout()` | `&wgpu::BindGroupLayout` | 创建管线布局时使用 |
| `object_buffer()` / `object_buffer_mut()` | `&ObjectBuffer` / `&mut ObjectBuffer` | |
| `object_bind_group()` | `&wgpu::BindGroup` | group 1 |
| `object_bind_group_layout()` | `&wgpu::BindGroupLayout` | 创建管线布局时使用 |
| `shared_indices()` | `&SharedIndexBuffers` | |
| `pipeline_cache()` / `pipeline_cache_mut()` | `&PipelineCache` / `&mut PipelineCache` | |
| `push_object(model: Mat4)` | `Result<u32>` | 写入对象矩阵, 返回 dynamic offset |
| `begin_frame()` | `Frame<'_>` | 手动录制 |
| `render_frame(target, f) -> R` | 回调返回值 | 单 pass 便捷封装 |
| `enable_timeline(max_queries: u32)` | `Result<()>` | 需要 `TIMESTAMP_QUERY` |
| `read_timeline()` | `Result<Vec<f32>>` | 每个 pass 的毫秒耗时 |
| `disable_timeline()` / `has_timeline()` | `()` / `bool` | |
| `timeline()` | `Option<&Timeline>` | |

`Globals` 的公开字段: `view_projection`, `view`, `inverse_view_projection`, `camera_pos`, `fog_color`, `fog_range`, `game_time`, `_pad`.

## Frame

| 方法 | 返回 | 说明 |
|---|---|---|
| `pass(target, f) -> R` | 回调返回值 | 录制一个 render pass |
| `compute_pass(f)` | `()` | 录制一个 compute pass |
| `push_object(model: Mat4)` | `Result<u32>` | 与 `RenderSystem::push_object` 等价 |
| `submit()` | `()` | 结束并提交, 消耗 `Frame` |

`begin_frame` 把当前 `Globals` 上传到 GPU, 因此相机状态需在它之前写好.

## PassHelper

| 方法 | 签名 | 说明 |
|---|---|---|
| `set_render_type` | `(&RenderType, &Shader, &LayoutHandle)` | 设置管线并绑定 group 0, 相同描述会去重 |
| `set_object` | `(offset: u32)` | 用 dynamic offset 绑定 group 1 |
| `set_bind_group` | `(index: u32, group: &wgpu::BindGroup, offsets: &[DynamicOffset])` | group 2 及以后 |
| `draw_mesh` | `(&GpuMesh)` | 有索引走 indexed, 否则走共享索引 |
| `draw_mesh_instanced` | `(&GpuMesh, &InstanceBuffer)` | 实例化绘制, 绑定 group 1 |
| `draw_mesh_instanced_skinned` | `(&GpuMesh, &InstanceBuffer, &BoneBuffer)` | 实例化蒙皮, 绑定 group 1 与 group 2 |
| `draw_uploaded` | `(&UploadedBuffer)` | 绘制一次性数据 |
| `draw` | `(vertices: Range<u32>, instances: Range<u32>)` | 原始绘制 |
| `draw_indexed` | `(indices: Range<u32>, base_vertex: i32, instances: Range<u32>)` | 原始索引绘制 |
| `set_viewport` | `(x, y, w, h: f32)` | 深度范围固定为 0 到 1 |
| `set_viewport_with_depth` | `(x, y, w, h, min_depth, max_depth: f32)` | |
| `push_debug_group` / `pop_debug_group` | `(&str)` / `()` | 必须在同一 pass 内配对 |
| `raw()` | `&mut wgpu::RenderPass<'b>` | 需要未包装的接口时使用 |

## ComputePassHelper

| 方法 | 签名 |
|---|---|
| `set_compute_type` | `(&Shader, &LayoutHandle)` |
| `set_bind_group` | `(index: u32, group: &wgpu::BindGroup, offsets: &[DynamicOffset])` |
| `dispatch` | `(x: u32, y: u32, z: u32)` |
| `dispatch_indirect` | `(buffer: &wgpu::Buffer, offset: u64)` |
| `push_debug_group` / `pop_debug_group` | `(&str)` / `()` |
| `raw()` | `&mut wgpu::ComputePass<'b>` |

## 渲染目标

```rust
RenderTarget::new(device, width, height, color_format, depth_format, label) -> Result<Self>
RenderTarget::new_msaa(device, width, height, color_format, depth_format, sample_count, label) -> Result<Self>
RenderTarget::resize(&mut self, device, width, height) -> Result<()>
```

`RenderTarget` 的公开字段: `width`, `height`, `view_width`, `view_height`, `color_format`, `depth_format`, `sample_count`, `color_texture`, `color_view`, `msaa_color_texture`, `msaa_color_view`, `depth_texture`, `depth_view`, `clear_color`, `clear_depth`.

| 方法 | 说明 |
|---|---|
| `set_view_size(width, height)` | 修改视口尺寸, 纹理尺寸不变 |
| `use_depth()` / `use_msaa()` | `bool` |

```rust
SurfaceFrame::acquire(surface, config, depth: Option<&DepthBuffer>, msaa: Option<&MsaaBuffer>) -> Result<Self>
SurfaceFrame::present(self, queue: &wgpu::Queue)
```

| `SurfaceFrame` 方法 | 返回 |
|---|---|
| `format()` | `ColorFormat` |
| `size()` | `(u32, u32)` |
| `depth_format()` | `Option<DepthFormat>` |
| `use_msaa()` | `bool` |
| `raw_texture()` | `&wgpu::Texture` |

```rust
DepthBuffer::new(device, width, height, format: DepthFormat, sample_count: u32) -> Result<Self>
MsaaBuffer::new(device, width, height, format: ColorFormat, sample_count: u32) -> Result<Self>
```

两者都有 `resize`, `raw`, `view`, `format`, `sample_count`, `size`, `width`, `height`.

## 表面配置

```rust
configure_surface(surface, adapter, device, width, height) -> Result<wgpu::SurfaceConfiguration>
reconfigure_surface(surface, device, config: &mut SurfaceConfiguration, width, height) -> Option<(u32, u32)>
```

`configure_surface` 优先选择 sRGB 格式与 `Fifo` present 模式. `reconfigure_surface` 返回 `None` 表示尺寸为 0 或未变化; 尺寸非零但未变化时仍配置一次表面.

## 管线状态

```rust
RenderType::builder(name: &'static str) -> RenderTypeBuilder
```

构建器默认值: 三角形列表, 不透明, 深度测试加写入 (`LessEqual`), 背面剔除, 颜色与深度均写, 填充模式, `Bgra8UnormSrgb`, `Depth32Float`, 采样数 1, 不排序.

| 构建方法 | 参数 |
|---|---|
| `vertex_format` | `VertexFormat`, 必须给出 |
| `mode` | `DrawMode` |
| `blend` | `BlendMode` |
| `depth` | `DepthMode` |
| `cull` | `CullMode` |
| `write_mask` | `WriteMask` |
| `polygon_mode` | `PolygonMode` |
| `color_format` | `ColorFormat` |
| `depth_format` | `Option<DepthFormat>` |
| `sample_count` | `u32` |
| `sort_on_upload` | `bool` |
| `build` | `-> RenderType`, 缺少顶点格式时 panic |

`DepthMode` 预设: `read_write()`, `read_only()`, `disabled()`. `DepthMode` 的字段为 `test`, `write`, `compare`. `CompareOp` 覆盖 wgpu 的全部比较函数.

`BlendMode`: `Off`, `Alpha`, `Additive`, `Multiply`, `Translucent`. `Alpha` 与 `Translucent` 的公式相同, 但参与管线缓存 key.

`CullMode`: `None`, `Back`, `Front`. `WriteMask`: `ALL`, `COLOR_ONLY`, `DEPTH_ONLY`. `PolygonMode`: `Fill`, `Line` (`Line` 需要 `POLYGON_MODE_LINE` 特性).

`ColorFormat`: `Bgra8Unorm`, `Bgra8UnormSrgb`, `Rgba8Unorm`, `Rgba8UnormSrgb`, `Rgba16Float`.

`DepthFormat`: `Depth16Unorm`, `Depth24Plus`, `Depth24PlusStencil8`, `Depth32Float`.

```rust
Shader::from_wgsl(device, id: u64, source: &str, label: Option<&str>) -> Shader
BuiltinShader::{变体}.create(device) -> Shader
LayoutHandle::new(device, groups: &[&wgpu::BindGroupLayout]) -> LayoutHandle
```

`BuiltinShader` 变体: `PositionColor`, `PositionColorInstanced`, `PositionColorSkinned`, `PositionTex`, `PostCopy`. 另外提供 `ALL`, `id()`, `label()`, `source()`, `bind_group_count()`, `vertex_attribute_count()`.

`PipelineCache::get_or_create(desc, shader_module, layout) -> Arc<wgpu::RenderPipeline>` 通常不需直接调用 —— `set_render_type` 会处理. 另有 `get_or_create_compute`, `clear`, `render_len`, `compute_len`.

## 顶点

```rust
BufferBuilder::new() -> BufferBuilder
BufferBuilder::with_capacity(bytes: usize) -> BufferBuilder
builder.begin(mode: DrawMode, format: VertexFormat) -> Building<'_>
building.end() -> RenderedBuffer
building.discard()
```

`Building` 还提供 `mode()`, `vertex_count()`, `is_empty()` 与 `set_quad_sorting(Box<dyn VertexSorting>)`.

`VertexConsumer` 的写入方法:

| 方法 | 参数 |
|---|---|
| `vertex` | `(x, y, z: f32)` |
| `color` | `(r, g, b, a: u8)` |
| `color_f32` | `(r, g, b, a: f32)` |
| `color_argb` | `(argb: u32)` |
| `uv` | `(u, v: f32)` |
| `normal` | `(x, y, z: f32)` |
| `overlay_coords` / `uv2` | `(u, v: i32)` |
| `bone_index` / `bone_weight` | `([u8; 4])` |
| `end_vertex` | `()` |
| `default_color` / `unset_default_color` | 设置或取消默认色 |
| `vertex_full` | 一次性写入位置, 颜色, UV, 光照, 法线与覆盖层 |
| `vertex_full_skinned` | 在 `vertex_full` 基础上追加骨骼数据 |

内置格式从 `formats` 模块获取:

| 函数 | 内容 |
|---|---|
| `position_only()` | Position f32x3 |
| `position_color()` | Position f32x3 + Color u8x4 |
| `position_tex()` | Position f32x3 + UV0 f32x2 |
| `position_color_tex()` | Position + Color + UV0 |
| `position_color_lightmap()` | Position + Color + UV2 |
| `block()` | Position + Color + UV0 + UV2 + Normal + Padding |
| `new_entity()` | 在 `block` 基础上增加 UV1 |
| `position_color_skinned()` | Position + Color + BoneIndex + BoneWeight |

自定义格式:

```rust
VertexFormat::new([
	("Position", VertexFormatElement::position_f32x3()),
	("Color", VertexFormatElement::color_u8x4()),
])?
```

常见元素构造: `position_f32x2`, `position_f32x3`, `position_f32x4`, `color_u8x4`, `color_f32x4`, `uv0_f32x2`, `uv1_i16x2`, `uv2_u16x2`, `normal_i8x3`, `bone_index_u8x4`, `bone_weight_u8x4`, `padding_u8x1`.

`RenderedBuffer` 提供 `draw_state()`, `vertex_data()`, `index_data()`, `is_empty()` 与 `upload(device, queue) -> UploadedBuffer`.

## 网格

```rust
GpuMesh::new(device, queue, &RenderedBuffer) -> Result<GpuMesh>
GpuMesh::update(&mut self, queue, &RenderedBuffer) -> Result<()>
```

`GpuMesh` 方法: `vertex_buffer`, `index_buffer`, `mode`, `vertex_count`, `index_count`, `format`.

只绘制一次的数据用 `RenderedBuffer::upload`, 配合 `draw_uploaded`.

## 纹理

```rust
TextureDesc::new_2d(width, height, format) -> TextureDesc
TextureDesc::new_3d(width, height, depth, format) -> TextureDesc
TextureDesc::new_cube(size, format) -> TextureDesc
```

链式方法: `with_label`, `with_usage`, `with_mip_levels`, `with_sample_count`. 默认用途是 `TEXTURE_BINDING | COPY_DST`.

```rust
Texture::new(device, &TextureDesc) -> Result<Texture>
Texture::from_bytes(device, queue, &TextureDesc, data: &[u8]) -> Result<Texture>
Texture::generate_mipmaps(&self, device, queue) -> Result<()>
```

`Texture` 方法: `raw`, `view`, `kind`, `width`, `height`, `depth`, `format`, `mip_level_count`, `sample_count`, `size`, `create_view`.

```rust
Sampler::nearest(device, label) -> Sampler
Sampler::linear(device, label) -> Sampler
Sampler::linear_mipmap(device, label) -> Sampler
Sampler::comparison(device, label, compare: wgpu::CompareFunction) -> Sampler
Sampler::new(device, desc: wgpu::SamplerDescriptor) -> Sampler
Sampler::raw(&self) -> &wgpu::Sampler
```

`BindGroupLayoutBuilder` 链式方法: `texture`, `texture_with`, `sampler`, `sampler_non_filtering`, `sampler_comparison`, `uniform`, `uniform_dynamic`, `storage_read`, `storage_read_write`, 最后 `build(device, label)`.

`BindGroupBuilder` 链式方法: `texture`, `sampler`, `buffer`, `buffer_slice`, `buffer_dynamic`, 最后 `build(device, &layout, label)`.

`MipmapGenerator::new(device, queue)` 之后调用 `generate(encoder, texture, kind, format, base_depth, mip_count)`. 需反复生成时缓存一个实例.

## 相机

| 方法 | 签名 |
|---|---|
| `PerspectiveCamera::new` | `(fov_y: f32, aspect: f32, near: f32, far: f32)` |
| `OrthographicCamera::new` | `(height: f32, aspect: f32, near: f32, far: f32)` |
| `with_position` / `with_rotation` | `(Vec3)` / `(Quat)` |
| `with_look_at` | `(target: Vec3, up: Vec3)` |
| `look_at` | `(target: Vec3, up: Vec3)` |
| `set_viewport` | `(width: u32, height: u32)` |
| `apply` | `(&mut Globals)` |

`Camera` trait 方法: `view`, `projection`, `position`, `forward`, `right`, `up`, `view_projection`, `inverse_view_projection`, `frustum`, `apply`. `set_viewport` 不在 trait 上.

## 裁剪

```rust
Aabb::new(min: Vec3, max: Vec3) -> Aabb
Aabb::from_center_half_extents(center: Vec3, half_extents: Vec3) -> Aabb
Aabb::empty(point: Vec3) -> Aabb
aabb.center() / half_extents()
aabb.intersects_frustum(&Frustum) -> bool
aabb.contains(point: Vec3) -> bool
aabb.expand_to_include(point: Vec3)
aabb.union(&Aabb) -> Aabb
Frustum::from_view_projection(vp: Mat4) -> Frustum
frustum.intersects_aabb(&Aabb) -> bool
frustum.contains_point(Vec3) -> bool
```

## 阴影

```rust
ShadowMap::new(device, size: u32, scene_bounds: Aabb, light_direction: Vec3) -> Result<Self>
shadow.light_view_projection() -> Mat4
shadow.light_direction() -> Vec3
shadow.depth_view() -> &wgpu::TextureView
shadow.sampler() -> &Sampler
shadow.target() -> &RenderTarget
shadow.size() -> u32
shadow.update(scene_bounds: Aabb, light_direction: Vec3)
shadow.resize(device, size: u32) -> Result<()>
```

```rust
CubeShadowMap::new(device, size: u32, light_position: Vec3, range: f32) -> Result<Self>
shadow.light_position() -> Vec3
shadow.range() / near() / far() / size()
shadow.update(light_position: Vec3, range: f32)
shadow.light_view_projection(face: CubeFace) -> Mat4
shadow.all_light_view_projections() -> [Mat4; 6]
shadow.face_view(&mut self, face: CubeFace) -> &wgpu::TextureView
shadow.cube_view() -> &wgpu::TextureView
shadow.sampler() -> &Sampler
shadow.raw() -> &wgpu::Texture
shadow.reference_depth(world_pos: Vec3) -> f32
```

`CubeFace`: `PositiveX`, `NegativeX`, `PositiveY`, `NegativeY`, `PositiveZ`, `NegativeZ`, 以及 `ALL`, `layer()`, `direction()`, `up()`.

## 后处理

```rust
FullscreenQuad::new(device, queue) -> Result<FullscreenQuad, system::Error>
fullscreen_quad.mesh() -> &GpuMesh
fullscreen_render_type(color_format, name) -> RenderType
```

```rust
PostProcessChain::new(device, queue, input_layout: wgpu::BindGroupLayout, sampler: &wgpu::Sampler) -> Self
chain.add_pass(Arc<RenderType>, Shader, LayoutHandle, PostProcessInput)
chain.draw_into_frame(&mut Frame, final_target: &impl Target, external_bind_group: &wgpu::BindGroup, device) -> Result<()>
chain.clear_passes()
chain.pass_count() / is_empty() / quad()
```

`PostProcessInput` 取 `External` 或 `Previous`; 第一个 pass **不能**使用 `Previous`.

```rust
PostProcessGraph::new(device, queue, input_layout, sampler) -> Self
graph.add_node(Arc<RenderType>, Shader, LayoutHandle, NodeInput) -> NodeId
graph.add_input(id: NodeId, source: NodeInput, group: u32)
graph.set_output(id: NodeId)
graph.draw_into_frame(&mut Frame, final_target, external_bind_group, device) -> Result<()>
graph.node_count() / is_empty() / clear() / quad()
```

`add_input` 的 `group` **必须**大于等于 2, 且在同一节点内**不能**重复. `input_from_chain(PostProcessInput) -> Option<NodeInput>` 用于把线性链的输入源转换成图节点输入.

## 动画

```rust
Skeleton::new(bones: Vec<Bone>) -> Result<Skeleton>
skeleton.len() / is_empty() / bone(index)
skeleton.rest_pose() -> SkeletonPose
skeleton.compute_matrices(&SkeletonPose) -> Result<Vec<Mat4>>
skeleton.bone_matrix(&SkeletonPose, index) -> Option<Mat4>
SkeletonPose::set(index, BoneTransform) / get(index)
BoneTransform::identity() / to_matrix() / lerp(other, t)
BoneTrack::new(bone: usize, times: Vec<f32>, transforms: Vec<BoneTransform>) -> Result<BoneTrack>
BoneTrack::sample(time: f32) -> Option<BoneTransform>
AnimationClip::new(name, duration: f32, tracks: Vec<BoneTrack>) -> AnimationClip
clip.sample(time, looping: bool, &mut SkeletonPose) -> usize
clip.duration() / normalized_tracks()
```

`Bone` 的字段: `parent: Option<usize>`, `bind: Mat4`. `AnimationClip` 的字段: `name`, `duration`, `tracks`.

`BoneBuffer` 与 `InstanceBuffer`: `new(device, capacity)`, `clear()`, `len()`, `is_empty()`, `capacity()`, `bind_group()`, `bind_group_layout()`. `BoneBuffer::push_skeleton(queue, &[Mat4]) -> Result<u32>` 返回起始索引. `InstanceBuffer::push(queue, model) -> Result<u32>` 与 `push_skinned(queue, model, bone_offset, bone_count) -> Result<u32>` 返回实例索引.

## 渲染列表

```rust
DrawItem::new(mesh: SharedGpuMesh, object_offset: u32, Arc<RenderType>, Shader, LayoutHandle)
DrawItem::with_bind_group(group: u32, group: Arc<wgpu::BindGroup>)
DrawItem::with_layer(u32)   // 值小的先画
DrawItem::with_depth(f32)   // 值大的先画, 供半透明使用
DrawItem::with_bounds(Aabb) // 设置后才参与剔除
```

```rust
RenderList::new()
list.push(DrawItem)
list.retain_in_frustum(&Frustum)
list.sort()
list.draw(&mut PassHelper)
list.clear()
list.len() / is_empty()
```

排序是惰性的, 首次 `draw` 时自动执行. `push` 与 `retain_in_frustum` 均把状态置为未排序.

## 读回

```rust
read_texture(device, queue, texture, width, height, format) -> Result<Vec<u8>>
read_target(device, queue, &RenderTarget) -> Result<Vec<u8>>
read_buffer(device, queue, buffer, size: u64) -> Result<Vec<u8>>
```

三个函数都是同步的 —— 内部提交拷贝并等待 GPU 完成. `read_buffer` 的 `size` **必须**按 wgpu 的对齐要求传入, 通常取 4 的倍数.

## 错误类型

| 模块 | 类型 |
|---|---|
| `blaze3d::pipeline` | `Error`, `Result` |
| `blaze3d::system` | `Error`, `Result` |
| `blaze3d::vertex` | `Error`, `Result` |
| `blaze3d::texture` | `Error`, `Result` |

各模块的错误枚举都是 `#[non_exhaustive]`; 匹配时保留 `_` 分支.
