# GPU 读回

读回把 GPU 上的纹理或缓冲复制回 CPU, 用于截图, 测试断言与 compute 结果校验.

## 读纹理

```rust
let pixels = blaze3d::pipeline::read_texture(
	&device, &queue,
	texture,
	width, height,
	wgpu::TextureFormat::Rgba8Unorm,
)?;
```

参数**必须**与纹理本身一致, 尤其是格式. 格式与创建时不一致时, 读出的字节会按错误的格式解释.

前置条件:

- 纹理带 `COPY_SRC` 用途.
- `width` 与 `height` 是 mip 0 的实际尺寸.
- 格式是未压缩的 2D 格式.

结果按行紧密排列: 每个像素占 `block_copy_size` 字节, 行间没有 padding. 行内拷贝的 256 字节对齐由内部处理.

## 读渲染目标

```rust
let pixels = blaze3d::pipeline::read_target(&device, &queue, &target)?;
```

读取的是 `RenderTarget::color_texture`, 即解析后的颜色纹理. 启用 MSAA 时读到的是抗锯齿之后的结果.

`read_target` 使用 `target.width` 与 `target.height`, 与 `view_width` / `view_height` 无关.

## 读缓冲

```rust
let bytes = blaze3d::pipeline::read_buffer(&device, &queue, buffer, size)?;
```

从偏移 0 开始读取 `size` 字节. 源缓冲**必须**有 `COPY_SRC` 用途. `size` 需满足 wgpu 对缓冲拷贝的对齐要求, 通常取 4 的倍数. 传入 0 时直接返回空 `Vec`.

## 同步语义

三个函数都是同步的 —— 内部提交一次拷贝命令, 随后 `map_async` 加 `poll` 等待完成, 复制数据再解除映射. 函数返回时数据已在 CPU 内存中.

因此它不适合每帧调用: 每帧读回会让 CPU 等待 GPU, 帧时间明显增加. 典型用法:

- 测试中读取一帧结果做断言.
- 截图功能, 按需触发.
- compute 结果校验, 离线执行.

需要多帧流水线的异步读回时, 应直接使用 wgpu 原生的 `map_async`, **不要**经过这三个函数.

## 读回与渲染测试

最稳妥的做法是把场景渲染到离屏目标, 再读回:

```rust
let target = RenderTarget::new(
	&device, 64, 64,
	ColorFormat::Rgba8Unorm,
	Some(DepthFormat::Depth32Float),
	Some("test_target"),
)?;

system.render_frame(&target, |pass| {
	// ... 画 ...
});

let pixels = read_target(&device, &queue, &target)?;

// 检查某个像素的颜色.
let (x, y) = (32u32, 32u32);
let offset = ((y * 64 + x) * 4) as usize;
assert_eq!(pixels[offset], expected_r);
```

窗口渲染无法读回: surface 纹理由交换链管理, 无法取得其副本. 要测试最终画面, 应渲染到离屏目标再读回, 或把离屏结果贴到窗口.

读回得到的是原始字节, 通道顺序与格式有关: `Rgba8Unorm` 按 R, G, B, A 排列; `Bgra8Unorm` 按 B, G, R, A 排列.

## 格式限制

读回只支持未压缩的 2D 格式 —— 压缩格式 (BC, ETC, ASTC) 的块尺寸不是 1x1, 每像素字节数无法按整数计算, 因此返回 `ReadbackUnsupportedFormat`.

三通道格式 (例如 `Rgb8Unorm`) 在部分后端不能作为拷贝源, 应优先使用四通道格式.

## 错误

| 错误 | 原因 |
|---|---|
| `ZeroSize` | 宽或高为 0 |
| `ReadbackUnsupportedFormat` | 格式是压缩格式, 或无法拷贝到缓冲 |
| `ReadbackMapFailed` | 缓冲映射失败, 通常是设备丢失 |
| `ReadbackPollFailed` | 等待 GPU 完成时 `poll` 返回错误 |

设备丢失时这些错误会接连出现. 捕获 `ReadbackMapFailed` 时, 先检查设备状态, 再排查逻辑错误.
