# 核心概念

blaze3d 的 API 数量有限, 但若干类型之间的关系需要先理清; 否则容易在不该传引用的地方传引用, 或在每帧重复创建对象. 本页说明 `RenderSystem`, `RenderTarget`, `SurfaceFrame`, `RenderType`, `Shader` 与 `LayoutHandle` 各自的职责, 以及它们之间的依赖方向.

## 管线的三个组成部分

wgpu 创建渲染管线需要三部分: 管线状态, 着色器模块与管线布局. blaze3d 分别包装为:

| 类型 | 对应的 wgpu 概念 | 关键点 |
|---|---|---|
| `RenderType` | 管线状态 | 顶点格式, 混合, 深度, 剔除, 写掩码, 多边形模式, 颜色格式, 深度格式, 采样数 |
| `Shader` | 着色器模块 | 内部是 `Arc<wgpu::ShaderModule>`, 带一个用于缓存的 `id` |
| `LayoutHandle` | 管线布局 | 按顺序列出每个 group 的 bind group layout, 带一个用于缓存的 `id` |

三者合起来构成 `PipelineDesc` —— 管线缓存的 key. 调用方无需自行创建 wgpu 管线: 每帧调用 `PassHelper::set_render_type` 传入三者, 缓存命中则直接绑定, 未命中时才创建.

`RenderType` 内部持有 `VertexFormat`, 克隆代价不低, 放入绘制项时通常用 `Arc<RenderType>` 共享.

## RenderSystem 与长期资源

`RenderSystem` 是每帧所需资源的容器, 建一次, 全程持有:

- `device` 与 `queue` 的 `Arc`
- 管线缓存 `PipelineCache`
- 共享索引缓冲 `SharedIndexBuffers`
- 对象缓冲 `ObjectBuffer`, 以及它的 bind group 和 layout
- 全局 uniform `Globals`, 以及它的 buffer, bind group 和 layout
- 可选的时间线 `Timeline`

```rust
let mut system = RenderSystem::new(RenderSystemDescriptor {
	device: device.clone(),
	queue: queue.clone(),
	max_vertices: 1 << 16,
	max_objects: 1024,
});
```

`RenderSystem` 不持有渲染目标, 也不持有网格与纹理. 渲染目标每次绘制时传入, 网格由调用方用 `GpuMesh` 自行保存.

两个容量参数需要提前估算:

- `max_vertices` 决定共享索引缓冲的长度. 网格顶点数超过该值时, 使用共享索引绘制会读到越界索引. 越界不会 panic, 只会导致错误的绘制结果, 因此该值应留出足够余量.
- `max_objects` 决定每帧 `push_object` 的调用上限, 超出时返回 `ObjectBufferFull`.

## 全局 uniform 与对象 uniform

所有内置着色器的 group 0 都是同一份全局 uniform, group 1 为对象 uniform 或实例数据 —— 这是调用方最需要记住的绑定约定.

全局 uniform 存放于 `Globals`, 相机状态经 `Camera::apply` 写入:

```rust
camera.apply(system.globals_mut());
```

它包含视图投影矩阵, 视图矩阵, 视图投影的逆, 相机位置, 雾颜色, 雾范围与游戏时间. `apply` 只写前四个, 其余字段由调用方管理.

对象 uniform 使用 dynamic offset. `ObjectBuffer` 是一段连续缓冲, 每帧开始清空计数; 每个可见对象 push 一次并取得偏移, 绘制时把偏移交给 `set_object`:

```rust
let offset = system.push_object(glam::Mat4::IDENTITY)?;

system.render_frame(&frame, |pass| {
	pass.set_render_type(&render_type, &shader, &layout);
	pass.set_object(offset);
	pass.draw_mesh(&mesh);
});
```

偏移在 bind group 绑定之后才生效, 因此顺序为 `set_render_type` → `set_object` → 绘制. 漏掉 `set_object` 时 group 1 未绑定, draw 会触发 wgpu 校验错误.

## 渲染目标的传入方式

blaze3d 有两个实现 `Target` 的类型:

| 类型 | 用途 | 生命周期 |
|---|---|---|
| `RenderTarget` | 离屏渲染, 内部创建颜色与深度纹理 | 长期持有, 尺寸变化时调用 `resize` |
| `SurfaceFrame` | 渲染到窗口 | 一帧, 渲染完必须调用 `present` |

`Target` 只规定四件事: 颜色附件, 可选的深度附件, 视口尺寸与颜色格式. 因此 `begin_frame` 的接收者只是一个泛型参数, 不关心目标是离屏还是窗口.

```rust
let surface_frame = SurfaceFrame::acquire(&surface, &config, Some(&depth), None)?;
system.render_frame(&surface_frame, |pass| { /* ... */ });
surface_frame.present(&queue);
```

两个类型在附件上的区别:

- `RenderTarget` 自带深度与 MSAA 纹理, 清屏参数存放于 `clear_color` 与 `clear_depth` 字段.
- `SurfaceFrame` 不带深度与 MSAA, 需单独创建 `DepthBuffer` 与 `MsaaBuffer` 传进 `acquire`. 其清屏颜色固定为黑色不透明, 无字段可改; 需要更换背景色时, 整屏绘制一层, 或改用离屏目标.

`SurfaceFrame::present` 先释放引用表面纹理的视图, 再把纹理还给交换链. 顺序反了会导致交换链无法立即重用图像, 显存持续增长. 因此**不要**提前 drop 它, 也不要手动复制它的视图.

## Shader 的 id 与缓存

`Shader` 除包装 wgpu 模块外, 还带一个 `id`. 该 `id` 参与管线缓存的 key, 因此**必须**保证同一个 `id` 始终对应同一份源码.

内置着色器使用固定 `id`, 经 `BuiltinShader::create` 创建; 反复调用同一变体不会重复编译:

```rust
let shader = BuiltinShader::PositionColor.create(&device);
```

自定义着色器使用 `Shader::from_wgsl` 并自行分配 `id`, 常见做法是用 `AtomicU64` 递增. 同一份源码每次创建都分配新 `id`, 缓存中会多出本可复用的管线.

着色器编译错误并非立即出现: `create_shader_module` 不会当场 panic, 错误要到首次用该模块创建管线时才暴露. 需在创建阶段捕获错误时, 使用 `device.push_error_scope` 与 `pop_error_scope` 包住调用.

## LayoutHandle 的 group 顺序

`LayoutHandle::new` 接收 `&[&wgpu::BindGroupLayout]`, 下标即 group 编号:

```rust
let layout = LayoutHandle::new(
	&device,
	&[
		system.globals_bind_group_layout(), // group 0
		system.object_bind_group_layout(),  // group 1
	],
);
```

内置着色器的 group 约定固定:

| 着色器 | group 0 | group 1 | group 2 |
|---|---|---|---|
| `PositionColor` | `Globals` | `Object` | 无 |
| `PositionColorInstanced` | `Globals` | 实例存储 | 无 |
| `PositionColorSkinned` | `Globals` | 实例存储 | 骨骼存储 |
| `PositionTex` | `Globals` | `Object` | 纹理与采样器 |
| `PostCopy` | 占位, 不使用 | 输入纹理与采样器 | 无 |

`LayoutHandle::new` 把数组中的每个元素包装成 `Some`, 因此无法创建跳号的布局. 确需空出中间的 group 时, 直接调用 `wgpu::Device::create_pipeline_layout`, 再把结果包装成自己的布局. 实际项目很少需要这样做.

每次调用 `LayoutHandle::new` 都会新建 wgpu 管线布局并分配新 `id`. 同一布局复用时, 保存返回的 `LayoutHandle` 并 clone, **不要**每帧重建.

## 依赖方向

`Shader` 与 `LayoutHandle` 是静态的, 描述「怎么画」; `RenderType` 同为静态, 与它们一起构成管线 key; `RenderSystem` 管理长期资源, 提供全局 uniform 与管线缓存; `RenderTarget` 与 `SurfaceFrame` 是渲染的接收端, 每次传入. 绘制时把前三者交给 `PassHelper` —— 由它从缓存中取管线并绑定.

下一节[渲染一帧的完整流程](Frame%E2%80%90Lifecycle)将这几者串联为一次完整调用.
