# 常见错误与排查

本页按报错现象组织: 先定位问题出现在哪一步, 再查对应条目.

## 编译错误: 类型对不上

### expected wgpu::Device, found wgpu::Device

几乎都是依赖版本不一致: 调用方的 `wgpu::Device` 来自调用方依赖树, blaze3d 内部的 `Device` 来自 blaze3d 的依赖树. 只要两条路径解析到的 wgpu 版本不同, Rust 就把它们当成两个类型.

检查依赖树:

```bash
cargo tree -d | grep -A2 wgpu
```

出现两份 wgpu 时, 应把 `Cargo.toml` 中的版本调到与 blaze3d 一致. blaze3d 0.1.0 使用 `^30.0.1`. `glam::Mat4` 与 `glam::Vec3` 同理, 版本应调到 `^0.34.1`.

### 找不到 wgpu crate

blaze3d 不 re-export wgpu, 但公共 API 直接使用 `wgpu::Device`, `wgpu::Queue`, `wgpu::TextureFormat` 等类型, 因此项目的 `Cargo.toml` 里**必须**有 `wgpu = "30"`.

## 运行时 panic: 校验错误

wgpu 的校验错误多数以 panic 形式出现, 信息中带 `validation error` 字样.

### 管线创建时报错

`PipelineCache::get_or_create` 内部调用 `create_render_pipeline`, 以下情形在此处 panic:

| 现象 | 原因 |
|---|---|
| `@location` 对不上 | `RenderType` 的顶点格式与着色器声明的输入布局不匹配 |
| 着色器编译失败 | WGSL 语法错误, 或入口函数签名不对 |
| `PolygonMode::Line` 失败 | 设备没有启用 `Features::POLYGON_MODE_LINE` |
| multisample 不一致 | `RenderType::sample_count` 与附件采样数不同 |
| 颜色格式不一致 | `RenderType::color_format` 与附件格式不同 |
| 深度格式不一致 | `RenderType::depth_format` 与深度附件的格式不同 |
| bind group 布局不匹配 | `LayoutHandle` 中的 group 顺序或 binding 与着色器声明不一致 |

着色器编译错误在 `create_shader_module` 阶段不会报出, 要到创建管线时才暴露. 需在创建阶段捕获错误时, 可使用错误作用域:

```rust
device.push_error_scope(wgpu::ErrorFilter::Validation);
let shader = Shader::from_wgsl(&device, id, source, Some("my_shader"));
if let Some(err) = pollster::block_on(device.pop_error_scope()) {
	panic!("shader error: {err}");
}
```

### draw 时报 group 1 未绑定

缺少 `set_object`. 管线布局中有 group 1, 着色器也使用了对象 uniform, 但录制时未绑定就 draw.

```rust
pass.set_render_type(&render_type, &shader, &layout); // 内部只绑定 group 0.
pass.set_object(offset); // group 1, 必须自己绑.
pass.draw_mesh(&mesh);
```

实例化绘制与蒙皮绘制会在 `draw_mesh_instanced` / `draw_mesh_instanced_skinned` 内部绑定 group 1 (蒙皮还会绑定 group 2), 无需再调用 `set_object`.

### render pass 创建时报附件尺寸不一致

颜色附件, 深度附件与 MSAA 附件的尺寸**必须**相同. 窗口 resize 后只重建其中一部分即会出现此问题. 所有与 surface 尺寸绑定的资源都需要按新尺寸重建, 见[渲染一帧的完整流程](Frame%E2%80%90Lifecycle).

### 附件采样数不一致

颜色附件, 深度附件与管线的采样数**必须**一致. 见 [MSAA 与深度缓冲](MSAA%E2%80%90and%E2%80%90Depth).

## 返回 Err 的常见错误

### mesh has no vertices

`GpuMesh::new` 收到空网格: 可能 `BufferBuilder` 一个顶点未写就调用了 `end`, 也可能循环条件未进入. 检查 `end` 之前是否至少写入了一个完整顶点.

### mesh layout mismatch

`GpuMesh::update` 的新数据与创建时的布局不一致. 以下条件**必须**完全一致:

- `VertexFormat` 相同.
- `DrawMode` 相同.
- 顶点数相同.
- 索引数相同.
- 索引的有无相同, 即排序产生的显式索引与共享索引不能互换.

`GpuMesh` 的布局在创建时固定, 更新只替换数据, 不能更换格式或拓扑. 需要换格式时新建 `GpuMesh`.

### object buffer is full / instance buffer is full / bone buffer is full

每帧 push 的数量超过创建时给定的容量. 调大 `RenderSystemDescriptor::max_objects`, 或减少每帧的绘制对象数.

`InstanceBuffer` 与 `BoneBuffer` 是独立资源, 容量在 `new` 时固定. `push_object` 的计数每帧清零; 超容量说明单帧对象过多, 不是跨帧累积.

### device does not support TIMESTAMP_QUERY feature

调用了 `enable_timeline`, 但请求设备时没有启用这个 feature:

```rust
let (device, queue) = adapter.request_device(&wgpu::DeviceDescriptor {
	required_features: wgpu::Features::TIMESTAMP_QUERY,
	// ... 其余字段.
})?;
```

### timeline is not enabled

没有调用 `enable_timeline` 就调用了 `read_timeline`.

### readback 相关

| 错误 | 原因 |
|---|---|
| `ReadbackUnsupportedFormat` | 格式是压缩格式, 块尺寸不是 1x1, 无法按每像素字节数计算 |
| `ReadbackMapFailed` | 缓冲映射失败, 通常是设备丢失或后端错误 |
| `ReadbackPollFailed` | 等待 GPU 完成时 `poll` 返回错误 |
| `ZeroSize` | 宽或高为 0 |

读回只支持未压缩的 2D 格式. BC / ETC / ASTC 这类压缩格式无法读回, 需先解码再上传.

### 表面相关

| 错误 | 原因 | 处理 |
|---|---|---|
| `SurfaceTimeout` | 暂时拿不到纹理 | 跳过本帧 |
| `SurfaceOccluded` | 窗口被遮挡或最小化 | 跳过本帧 |
| `SurfaceOutdated` | 表面配置过期, 通常由 resize 引起 | `reconfigure_surface` 后重试 |
| `SurfaceLost` | 表面丢失, 通常是设备被移除 | 重建表面与附件 |
| `SurfaceValidation` | 校验错误 | 查看 wgpu 日志 |
| `NoSurfaceFormat` | 没有可用格式 | 更换适配器 |
| `UnsupportedSurfaceFormat` | 表面格式映射不到 `ColorFormat` | 更换格式或设备 |

这些错误均不应 `unwrap`. 直接 panic 会导致窗口一最小化程序就崩溃.

### 渲染目标与纹理尺寸错误

| 错误 | 原因 |
|---|---|
| `ZeroSize` | 宽, 高或深度为 0 |
| `SizeExceedsLimit` | 请求尺寸超过设备对应维度的上限 |
| `InvalidSampleCount` | `MsaaBuffer` 采样数小于 2, 或 `DepthBuffer` / `RenderTarget` 采样数为 0 |
| `InvalidShadowRange` | `CubeShadowMap` 的 `range` 不是有限正数 |

### 后处理图的错误

| 错误 | 原因 |
|---|---|
| `CycleDetected` | 节点输入构成环, 某个节点间接依赖自己的输出 |
| `InvalidNodeRef` | `NodeInput::Node` 引用了不存在的节点, 或输出节点被其他节点读取 |

环检测在 `draw_into_frame` 时执行, 不在 `add_node` 时执行. 报错时沿 `NodeInput::Node` 边回溯, 寻找回到起点的路径.

## 顶点写入错误

这些错误来自 `VertexConsumer` 的实现 —— 格式本身没有问题, 错在写入流程.

### WrongElement

当前元素与调用方法期望的不符. 常见成因:

- 写入顺序与格式声明顺序不一致. 例如 `position_color` 先位置后颜色, 反过来写即报错.
- 格式与调用方式不匹配. 例如向 `position_tex` 写入颜色.
- 漏写一个元素, 后面的写入整体错位.

错误信息中的 `expected` 与 `got` 直接指出错位位置.

### IncompleteVertex

顶点未写满就调用了 `end_vertex`: 通常漏调某个写入方法, 或中途用 `?` / `continue` 提前返回.

`remaining` 等于总字节数时, 表示一个元素都未写.

### 顶点格式构造错误

格式与元素的构造阶段会拒绝这些输入. 除 `InvalidIndex` 由 `VertexFormatElement::new` 返回外, 其余由 `VertexFormat::new` 返回:

| 错误 | 原因 |
|---|---|
| `Empty` | 格式一个元素都没有 |
| `LeadingPadding` | 第一个元素是 `Padding`; 中间和末尾的填充是允许的 |
| `ZeroSizedElement` | 某个元素的分量数为 0, 不占字节却占槽位 |
| `DuplicateUsage` | 除了 UV 之外, 同一种用途出现两次; UV 按 `uv_index` 判重 |
| `DuplicateName` | 两个元素使用了同一个名字 |
| `UnsupportedElement` | 元素无法映射到 wgpu 顶点格式 |
| `StrideOverflow` | 顶点 stride 超出 `u32` |
| `InvalidIndex` | 非 UV 用途携带了非零的 `index` |

### cannot manually set color while a default color is active

设置默认颜色后又手动调用 `color`. 此时需先调用 `unset_default_color`, 或改为不手动设色.

## 纹理错误

### IncompatibleKind

纹理维度与参数不匹配. 常见情况:

- MSAA 只支持 `D2`; `D3` 与 `Cube` 传入 `sample_count > 1` 即报错.
- `Cube` 的宽高不相等.
- `D3` 或 `Cube` 的 mipmap 生成带了 `RENDER_ATTACHMENT` 用途, 但格式不支持 storage. 这两种维度只能走 compute 路径, 因此需要 storage 格式与 `STORAGE_BINDING` 用途; 若连 `RENDER_ATTACHMENT` 也没有, 则返回 `MissingMipmapUsage`.

### MissingMipmapUsage

生成 mipmap 要求纹理的 usage 同时包含 `TEXTURE_BINDING` 与 (`STORAGE_BINDING` 或 `RENDER_ATTACHMENT`). `D3` 与 `Cube` 无法走 render 回退路径, 因此实际需要 `STORAGE_BINDING` 且格式支持 storage.

### NoMipLevels

`generate_mipmaps` 的纹理只有一级, 没有可生成的层级. 创建纹理时 `mip_level_count` **必须**大于 1.

### UnsupportedFormat

从 CPU 上传数据时格式不支持 —— 并非所有格式都能从 CPU 端上传, 压缩格式不行.

### DataSizeMismatch

数据长度与纹理尺寸不符. 期望大小为 `width * height * layers * block_size`, 其中 `Cube` 的层数是 6, `D3` 的层数是 `depth`.

### UnsupportedMipLevels / UnsupportedSampleCount

`Texture::from_bytes` 不支持多级 mip 和 MSAA. 从 CPU 上传时**必须**是单级, 单采样.

## 渲染结果异常但无报错

这类问题最难查 —— wgpu 不会给出提示.

### 屏幕全黑

按以下顺序检查:

1. 相机矩阵是否已写入全局 uniform. 未在 `begin_frame` 之前调用 `camera.apply` 时, 视图投影矩阵是单位阵.
2. 相机位置与观察目标是否重合. 重合时 `look_at` 退化.
3. 三角形是否在相机背后. 相机默认看向 `-Z`, 顶点 z **必须**落在近平面与远平面之间.
4. `color_format` 与渲染目标是否一致. 不一致通常在建管线时报错, 但使用默认值时也可能静默出错.
5. 深度测试是否把所有内容都遮挡. 检查 `DepthMode` 与 `clear_depth`.

### 画面被拉伸或压缩

相机宽高比未跟随窗口. resize 之后需调用 `camera.set_viewport(width, height)`, 再调用 `apply`. `set_viewport` 不在 `Camera` trait 上 —— 需要通过具体相机类型调用.

### 三角形或模型不显示, 但坐标看起来正确

检查剔除方向. wgpu 默认把逆时针绕序视为正面, `CullMode::Back` 丢弃顺时针三角形. 先把 `cull` 设为 `CullMode::None`, 确认是否由绕序引起, 再调整顶点顺序或改用 `CullMode::Front`.

### 共享索引绘制出现错乱三角面

网格顶点数超过 `max_vertices`. 使用 `Quads` / `Triangles` / `Lines` 且没有显式索引时, 绘制走共享索引缓冲, 缓冲长度按 `max_vertices` 创建. 顶点数超出不会 panic, 而是读取越界索引, 导致绘制结果错误.

把 `max_vertices` 调到所有网格顶点数的上限之上.

### 后处理之后画面变暗或偏色

sRGB 格式下颜色空间被重复处理. 检查离屏目标格式与最终输出格式是否一致, 以及后处理着色器是否对已是 sRGB 的数据又做了一次 gamma 编码.

### 雾效出现异常颜色

`position_tex` 的线性雾使用 `fog_range.x` 与 `fog_range.y`. 两者相等时着色器会除以 0. 确保 `fog_range.y > fog_range.x`.

## 下一步

若本页未覆盖问题, 先确认 wgpu 与 glam 版本对齐, 再查 [API 速查表](API%E2%80%90Reference) 核对签名. 仍无法解决时, 可在仓库提 Issue, 附上平台, wgpu 后端名称与最小复现代码.
