# 快速开始

本页从空项目开始: 配置依赖, 初始化 wgpu, 创建渲染目标与渲染系统, 准备相机与顶点数据, 最后绘制一个三角形.

## 依赖

```toml
[dependencies]
blaze3d = "0.1"
wgpu = "30"
glam = "0.34"
bytemuck = { version = "1", features = ["derive"] }

# 下面两个只有自己开窗口时才需要.
winit = "0.30"
pollster = "1"
```

wgpu 与 glam **必须**与 blaze3d 的依赖版本对齐. blaze3d 没有 re-export 它们; 版本错开时, 传入 `Arc<wgpu::Device>` 或 `glam::Mat4` 会出现类型不匹配. blaze3d 0.1.0 使用 wgpu `^30.0.1` 与 glam `^0.34.1`.

## 初始化 wgpu

blaze3d 不创建实例, 适配器与设备 —— 这部分仍是标准 wgpu 流程.

```rust
let instance = wgpu::Instance::new(wgpu::InstanceDescriptor::default());

let surface = instance.create_surface(window.clone())?;

let adapter = pollster::block_on(instance.request_adapter(
	&wgpu::RequestAdapterOptions {
		power_preference: wgpu::PowerPreference::HighPerformance,
		force_fallback_adapter: false,
		compatible_surface: Some(&surface),
		apply_limit_buckets: false,
	},
))?;

let (device, queue) = pollster::block_on(adapter.request_device(
	&wgpu::DeviceDescriptor {
		label: Some("main_device"),
		required_features: wgpu::Features::empty(),
		required_limits: wgpu::Limits::default(),
		experimental_features: wgpu::ExperimentalFeatures::disabled(),
		memory_hints: wgpu::MemoryHints::Performance,
		trace: wgpu::Trace::Off,
	},
))?;
```

`apply_limit_buckets` 是 wgpu 30 新增的字段, 自行组装 `RequestAdapterOptions` 时必须给出. 传 `false` 表示使用默认的 bucketing 行为.

取得 `device` 与 `queue` 之后, 以 `Arc` 包装后交给 blaze3d; 后续的缓冲与纹理都经由这对句柄创建.

## 配置窗口表面

`configure_surface` 协商格式与 present 模式. 返回的 `SurfaceConfiguration` 由调用方保存, 取帧与重建都要用到.

```rust
let config = blaze3d::pipeline::configure_surface(
	&surface, &adapter, &device, width, height,
)?;
```

返回值的 `format` 优先取 sRGB 格式, `present_mode` 优先取 `Fifo`. 不使用该函数时, 直接调用 `surface.configure`.

窗口尺寸变化时**不要**重新调用 `configure_surface`, 改用 `reconfigure_surface`:

```rust
if let Some((width, height)) =
	blaze3d::pipeline::reconfigure_surface(&surface, &device, &mut config, new_width, new_height)
{
	// 尺寸确实变了: 深度缓冲, MSAA 缓冲和离屏目标都要跟着重建.
}
```

尺寸为 0 时直接返回 `None`, 且不配置表面, 因为 wgpu 不接受零尺寸. 尺寸非零但未变化时, 仍会重新配置一次, 以从 `SurfaceOutdated` 状态恢复, 但返回 `None`, 调用方不必重建附件.

## 渲染系统

`RenderSystem` 持有全局 uniform, 对象 uniform, 共享索引缓冲与管线缓存. 创建一次, 全程复用.

```rust
use std::sync::Arc;

let mut system = blaze3d::system::RenderSystem::new(
	blaze3d::system::RenderSystemDescriptor {
		device: device.clone(),
		queue: queue.clone(),
		max_vertices: 1 << 16,
		max_objects: 1024,
	},
);
```

`max_vertices` 为单个网格可用的顶点数上限; 网格顶点数超过该值时, 使用共享索引绘制会读到越界数据. `max_objects` 为每帧可提交的对象数上限, `push_object` 超出时返回错误. 两个值按场景规模估算, **不要**取刚好够用的值.

## 深度缓冲

窗口渲染不带深度. 深度缓冲单独创建, 再传给 `SurfaceFrame::acquire`.

```rust
use blaze3d::pipeline::DepthBuffer;
use blaze3d::state::DepthFormat;

let mut depth = DepthBuffer::new(
	&device, width, height, DepthFormat::Depth32Float, 1,
)?;
```

最后一个参数为采样数. 不开 MSAA 时传 1; 开 MSAA 时须与 MSAA 缓冲一致, 见 [MSAA 与深度缓冲](MSAA%E2%80%90and%E2%80%90Depth).

## 相机与全局 uniform

相机状态写入 `RenderSystem` 的全局 uniform; 顶点着色器经 group 0 读取.

```rust
let mut camera = blaze3d::camera::PerspectiveCamera::new(
	60_f32.to_radians(),
	width as f32 / height as f32,
	0.1,
	1000.0,
)
.with_position(glam::Vec3::new(0.0, 0.0, 2.0));

camera.look_at(glam::Vec3::ZERO, glam::Vec3::Y);
camera.apply(system.globals_mut());
```

`look_at` 参考相机当前的 `position`. `PerspectiveCamera::new` 默认把相机放在原点, 因此在原点调用 `look_at(Vec3::ZERO, ...)` 会得到退化结果. 上面的写法把相机移到 `(0, 0, 2)` 后看向原点.

`apply` 只写 `view_projection`, `view`, `inverse_view_projection` 与 `camera_pos` 四个字段; 雾颜色, 雾范围与游戏时间由调用方填写:

```rust
let globals = system.globals_mut();
globals.fog_color = [0.6, 0.7, 0.9, 1.0];
globals.fog_range = [32.0, 256.0];
globals.game_time = elapsed_seconds;
```

窗口 resize 之后更新宽高比:

```rust
camera.set_viewport(width, height);
camera.apply(system.globals_mut());
```

## 顶点数据

三角形用 `BufferBuilder` 组装. 顶点格式取内置的 `position_color` —— xyz 位置加 RGBA 颜色, 每个顶点 16 字节.

```rust
use blaze3d::vertex::{formats, BufferBuilder, DrawMode, VertexConsumer};

let mut builder = BufferBuilder::with_capacity(3 * 16);
let mut building = builder.begin(DrawMode::Triangles, formats::position_color());

building.vertex(0.0, 0.5, 0.0)?;
building.color(255, 0, 0, 255)?;
building.end_vertex()?;

building.vertex(-0.5, -0.5, 0.0)?;
building.color(0, 255, 0, 255)?;
building.end_vertex()?;

building.vertex(0.5, -0.5, 0.0)?;
building.color(0, 0, 255, 255)?;
building.end_vertex()?;

let rendered = building.end();
```

顶点坐标为模型空间坐标, 由相机的视图投影矩阵变换. 上面的三角形位于 `z = 0`, 相机在 `(0, 0, 2)` 看向 `-Z`, 因此三角形可见.

`vertex` 与 `end_vertex` 之间**必须**按格式声明的顺序写完所有元素. `position_color` 的顺序为位置, 颜色; 漏写或调换都会返回错误.

数据组装完成后上传:

```rust
let uploaded = rendered.upload(&device, &queue);
```

`upload` 创建的是单次使用的缓冲. 这份几何要反复绘制时, 改用 `GpuMesh::new` 建长期网格; 区别见 [顶点与网格](Vertices%E2%80%90and%E2%80%90Meshes).

## 管线与布局

管线状态由 `RenderType` 描述, 着色器取内置的 `BuiltinShader::PositionColor`, 布局按着色器的 bind group 约定创建.

```rust
use blaze3d::prelude::*;

let render_type = RenderType::builder("triangle")
	.vertex_format(formats::position_color())
	.color_format(config.format) // 必须与目标格式一致.
	.depth_format(Some(DepthFormat::Depth32Float))
	.depth(DepthMode::read_write())
	.cull(CullMode::None)
	.build();

let shader = BuiltinShader::PositionColor.create(&device);

let layout = LayoutHandle::new(
	&device,
	&[
		system.globals_bind_group_layout(),
		system.object_bind_group_layout(),
	],
);
```

`color_format` **必须**与渲染目标一致: 渲染到窗口时为 `config.format`, 渲染到离屏目标时为 `RenderTarget::color_format`. 不一致时管线创建失败.

此处 `cull` 设为 `None`, 因为三角形的顶点顺序未特意排成逆时针. 实际项目通常按面朝向设为 `Back`.

## 绘制一帧

取帧, 提交对象, 录制 pass, 最后调用 `present`:

```rust
let surface_frame = SurfaceFrame::acquire(&surface, &config, Some(&depth), None)?;

let offset = system.push_object(glam::Mat4::IDENTITY)?;

system.render_frame(&surface_frame, |pass| {
	pass.set_render_type(&render_type, &shader, &layout);
	pass.set_object(offset); // 绑定 group 1, 漏掉会触发 wgpu 校验错误.
	pass.draw_uploaded(&uploaded);
});

surface_frame.present(&queue);
```

顺序约束:

- `push_object` 在 `render_frame` 之前调用: 把模型矩阵写进对象缓冲并返回偏移, 该偏移在 pass 中传给 `set_object`.
- `acquire` 之前**必须**已配置表面, 否则拿到的纹理尺寸为 0.
- `present` 在命令提交之后调用; `render_frame` 内部已完成提交.

`render_frame` 是单 pass 的便捷封装, 内部依次调用 `begin_frame`, `frame.pass` 与 `frame.submit`. 录制多个 pass 时改用手动路径, 见 [渲染一帧的完整流程](Frame%E2%80%90Lifecycle).

## 输出验证

确认像素结果最直接的方式是渲染到离屏目标再读回.

```rust
use blaze3d::pipeline::{read_target, RenderTarget};

let target = RenderTarget::new(
	&device, width, height,
	ColorFormat::Rgba8Unorm,
	Some(DepthFormat::Depth32Float),
	Some("probe"),
)?;

// 用 render_frame 把三角形画到 target.
// render_type 的 color_format 要改成 target.color_format.

let pixels = read_target(&device, &queue, &target)?;
```

读回是同步操作, 内部提交一次拷贝并等待 GPU 完成, 不适合每帧调用. 窗口表面的纹理由交换链管理, **不能**直接读取, 因此像素级测试要使用 `RenderTarget`.

## 下一步

完成这一步后应能看到一个三角形. 接下来读[核心概念](Core%E2%80%90Concepts), 理清 `RenderSystem`, `SurfaceFrame`, `RenderType` 与 `BuiltinShader` 之间的关系, 据此决定使用 `render_frame` 还是手动录制.
