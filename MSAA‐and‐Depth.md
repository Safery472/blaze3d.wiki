# MSAA 与深度缓冲

MSAA 是集成阶段最容易出错的部分: 配置不当时, 轻则没有效果, 重则触发 wgpu 校验错误. 根本原因在于采样数同时出现在多个位置, 这些值**必须**一致; wgpu 的报错不一定指出是哪一处对不上.

## 采样数出现的三个位置

一次渲染涉及三种纹理, 每种都带采样数:

| 纹理 | 由谁创建 | 采样数从哪来 |
|---|---|---|
| 颜色附件 | 离屏用 `RenderTarget`, 窗口用 surface 纹理 | 离屏由 `RenderTarget::sample_count` 决定; 窗口纹理固定为 1 |
| 深度附件 | 离屏由 `RenderTarget` 内部创建, 窗口要单独创建 `DepthBuffer` | 离屏由 `RenderTarget::sample_count` 决定; 窗口由 `DepthBuffer::new` 的参数决定 |
| 管线 | `PipelineCache` 创建 | `RenderType::sample_count` |

wgpu 在创建 render pass 与首次 draw 时校验这三者. 任何一处对不上都会报错 —— 典型信息是颜色附件与深度附件的采样数不一致, 或管线的 multisample count 与附件不一致.

## 离屏路径: RenderTarget 的处理

使用 `RenderTarget` 时不需要手动创建 MSAA 缓冲, 传入采样数即可:

```rust
let target = RenderTarget::new_msaa(
	&device, width, height,
	ColorFormat::Rgba8Unorm,
	Some(DepthFormat::Depth32Float),
	4, // 采样数, 1 表示关闭 MSAA.
	Some("scene"),
)?;
```

内部创建以下纹理:

- MSAA 颜色纹理, 采样数等于传入值.
- 解析后的颜色纹理, 采样数固定为 1, 对外暴露为 `color_texture` 与 `color_view`.
- MSAA 深度纹理, 采样数与颜色一致. 只有 `depth_format` 为 `Some` 时才创建.

渲染时 `color_attachment()` 自动以 MSAA 视图为主附件, `color_view` 为 `resolve_target`.

因此离屏路径只有一处需要调用方处理: 管线的 `RenderType::sample_count` **必须**与 `RenderTarget::sample_count` 一致.

```rust
let render_type = RenderType::builder("scene")
	.vertex_format(formats::position_color())
	.color_format(target.color_format)
	.depth_format(target.depth_format)
	.sample_count(target.sample_count) // 与目标一致.
	.build();
```

从目标读取格式与采样数, 比手写常量可靠.

## 窗口路径: 颜色与深度的独立创建

surface 纹理的采样数固定为 1, 不能直接作为 MSAA 目标. 启用 MSAA 时, 由调用方创建 `MsaaBuffer` 作为渲染目标, surface 纹理作为解析目标; 深度附件同样由调用方创建, 采样数与 MSAA 缓冲一致.

```rust
let msaa = MsaaBuffer::new(
	&device, width, height, ColorFormat::Bgra8UnormSrgb, 4,
)?;
let depth = DepthBuffer::new(
	&device, width, height, DepthFormat::Depth32Float, 4,
)?;
```

两个参数的关系:

- `MsaaBuffer::new` 的采样数必须大于等于 2; 传 1 会返回 `InvalidSampleCount`.
- `DepthBuffer::new` 的采样数可取 1; 启用 MSAA 时必须与 `MsaaBuffer` 相同, 且大于等于 2. 传 0 会返回 `InvalidSampleCount`.
- `MsaaBuffer` 的颜色格式必须与 surface 配置的格式一致.

两者一并交给 `acquire`:

```rust
let surface_frame = SurfaceFrame::acquire(
	&surface, &config, Some(&depth), Some(&msaa),
)?;
```

`msaa` 参数传 `None` 表示不启用 MSAA, 此时深度缓冲的采样数也**必须**为 1. 窗口路径下, MSAA 缓冲, 深度缓冲与管线三处的采样数必须全部一致.

## 采样数的选择

| 采样数 | 效果 | 代价 |
|---|---|---|
| 2 | 改善有限 | 最低 |
| 4 | 明显改善 | 适中 |
| 8 | 更平滑 | 较高 |

4x 几乎在所有桌面 GPU 上可用, 建议以它为起点. 不同后端支持的最大采样数不同. 需要在无法支持 4x 的设备上运行时, 查询适配器能力后降级; 降级时管线, 深度缓冲与 MSAA 缓冲**必须**一起降.

## 尺寸一致性

采样数一致并不够, 尺寸同样**必须**一致. 颜色附件, 深度附件与 MSAA 附件的宽高必须相同; 否则 wgpu 在创建 render pass 时直接 panic.

窗口 resize 时, 这几样都需要重建:

```rust
if let Some((width, height)) =
	reconfigure_surface(&surface, &device, &mut config, new_width, new_height)
{
	depth.resize(&device, width, height)?;
	if let Some(msaa) = msaa.as_mut() {
		msaa.resize(&device, width, height)?;
	}
}
```

`DepthBuffer::resize` 与 `MsaaBuffer::resize` 均保留格式与采样数, 只重建纹理. 尺寸未变化时为空操作.

## 读回与解析纹理

MSAA 纹理本身**不能**直接读回 —— 它每像素有多个样本. 可读回的是解析后的颜色纹理:

- 离屏: `read_target` 读取的就是 `RenderTarget::color_texture`, 它已经是解析结果, 采样数为 1.
- 窗口: surface 纹理由交换链管理, 无法取得副本. 需要像素级测试时, 渲染到 `RenderTarget` 再读.

## 后处理输入的采样数

后处理的输入纹理由采样器读取, 采样数**必须**为 1, 即解析后的结果. 因此顺序固定:

1. 用带 MSAA 的 `RenderTarget` 渲染场景, 渲染过程带抗锯齿.
2. 把 `target.color_view` 作为后处理输入.
3. 后处理 pass 的 `RenderType` 采样数设为 1 —— 它的目标不再是 MSAA 附件.

后处理链与图内部的目标池都创建单采样目标, 因此交给后处理 pass 的 `RenderType` 均**不能**设为 4 或 8.

## 关闭 MSAA

采样数全部取 1:

```rust
let target = RenderTarget::new(
	&device, width, height,
	ColorFormat::Rgba8Unorm,
	Some(DepthFormat::Depth32Float),
	Some("scene"),
)?; // 内部等价于 new_msaa(..., 1, ...).

let depth = DepthBuffer::new(
	&device, width, height, DepthFormat::Depth32Float, 1,
)?;
```

`RenderType::builder` 产生的默认采样数即 1, 不需显式设置. **只有**目标启用 MSAA 时才需要 `.sample_count(n)`.

下一节[常见错误与排查](Troubleshooting)把本页提到的失败情形与其他常见问题汇总成表.
