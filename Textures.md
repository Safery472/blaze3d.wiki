# 纹理

## 创建纹理

`TextureDesc` 提供三个构造入口:

```rust
// 2D 纹理.
let desc = TextureDesc::new_2d(256, 256, wgpu::TextureFormat::Rgba8Unorm);

// 3D 纹理, 深度是第二维.
let desc = TextureDesc::new_3d(64, 64, 64, wgpu::TextureFormat::Rgba8Unorm);

// 立方体贴图, 六个面都是 size x size.
let desc = TextureDesc::new_cube(512, wgpu::TextureFormat::Rgba8Unorm);
```

默认用途为 `TEXTURE_BINDING | COPY_DST`, 即可采样, 也可上传. 用作渲染目标或生成 mipmap 时, 需自行补充用途:

```rust
let desc = TextureDesc::new_2d(256, 256, format)
	.with_usage(
		wgpu::TextureUsages::TEXTURE_BINDING
			| wgpu::TextureUsages::COPY_DST
			| wgpu::TextureUsages::STORAGE_BINDING,
	)
	.with_mip_levels(9)
	.with_label("terrain");
```

`with_usage` 整体覆盖而非追加; 多个用途**必须**一次写全.

纹理创建的约束:

- 宽, 高和深度不能为 0.
- 各维尺寸不能超过设备对应维度的上限.
- `Cube` 的宽高必须相等.
- MSAA 只支持 `D2`, `D3` 与 `Cube` 的 `sample_count` 必须为 1.

## 从 CPU 上传数据

```rust
let texture = Texture::from_bytes(&device, &queue, &desc, &pixels)?;
```

限制:

- `mip_level_count` 必须是 1.
- `sample_count` 必须是 1.
- 格式必须可作为拷贝目标: 压缩格式不可; 深度模板格式是否可上传取决于后端与格式.
- 数据长度**必须**正好等于宽乘高乘层数乘每像素字节数, 否则返回 `DataSizeMismatch`.

层数按维度计算: `D2` 是 1, `D3` 是 `depth`, `Cube` 是 6.

Cube 数据按 wgpu / WebGPU 约定的面顺序摆放: `+X`, `-X`, `+Y`, `-Y`, `+Z`, `-Z`, 各层首尾相接.

需要多级 mip 时, 用 `Texture::new` 创建空纹理, 经 `queue.write_texture` 逐层写入.

## 生成 mipmap

```rust
let desc = TextureDesc::new_2d(256, 256, format)
	.with_usage(
		wgpu::TextureUsages::TEXTURE_BINDING
			| wgpu::TextureUsages::COPY_DST
			| wgpu::TextureUsages::STORAGE_BINDING,
	)
	.with_mip_levels(9);

let texture = Texture::from_bytes(&device, &queue, &desc, &pixels)?;
texture.generate_mipmaps(&device, &queue)?;
```

mipmap 生成有两条路径:

- compute 路径: 格式支持 storage texture, 且纹理带 `STORAGE_BINDING` 用途. `D2` / `D3` / `Cube` 均支持.
- render 路径: 仅对 `D2` 有效, 且纹理带 `RENDER_ATTACHMENT` 用途.

`D3` 与 `Cube` 只能走 compute 路径. 格式不支持 storage 时, 即使带 `RENDER_ATTACHMENT` 也返回 `IncompatibleKind`; 两条路径均不满足时返回 `MissingMipmapUsage`.

`generate_mipmaps` 每次调用新建一个 `MipmapGenerator`, 首次还涉及管线编译. 生成多张纹理时, 缓存并复用同一实例:

```rust
let mut generator = MipmapGenerator::new(&device, &queue);

let mut encoder = device.create_command_encoder(&Default::default());
generator.generate(
	&mut encoder,
	texture.raw(),
	texture.kind(),
	texture.format(),
	texture.depth(), // base_depth, 只有 3D 纹理用得到.
	texture.mip_level_count(),
)?;
queue.submit(Some(encoder.finish()));
```

`generate` 的前置条件:

- 纹理的 `mip_level_count` 大于等于传入的 `mip_count`.
- 纹理带 `TEXTURE_BINDING` 用途, 且不是 MSAA.
- mip 0 已经有内容.
- 至少有一条可用路径.

## 采样器

预设的四种:

| 构造 | 放大 / 缩小过滤 | 寻址 | mip 过滤 | 比较 |
|---|---|---|---|---|
| `Sampler::nearest` | 最近邻 | ClampToEdge | 最近邻 | 无 |
| `Sampler::linear` | 线性 | ClampToEdge | 最近邻 | 无 |
| `Sampler::linear_mipmap` | 线性 | ClampToEdge | 线性 | 无 |
| `Sampler::comparison` | 线性 | ClampToEdge | 最近邻 | 有 |

阴影贴图使用 `comparison` —— 对应布局中的 `SamplerBindingType::Comparison`; 着色器里声明为 `sampler_comparison`, 并使用 `textureSampleCompare`.

Repeat 寻址或各向异性过滤需自行组装 `wgpu::SamplerDescriptor`, 传给 `Sampler::new`.

## bind group

布局与绑定分两步.

创建布局:

```rust
let layout = BindGroupLayoutBuilder::new()
	.texture(0, wgpu::ShaderStages::FRAGMENT)
	.sampler(1, wgpu::ShaderStages::FRAGMENT)
	.build(&device, Some("texture_layout"));
```

创建绑定:

```rust
let bind_group = BindGroupBuilder::new()
	.texture(0, texture.view())
	.sampler(1, &sampler)
	.build(&device, &layout, Some("texture_bind_group"));
```

`BindGroupLayoutBuilder` 另提供 `texture_with` (自定义采样类型与视图维度), `uniform`, `uniform_dynamic`, `storage_read`, `storage_read_write`, 以及三种采样器类型: `sampler`, `sampler_non_filtering`, `sampler_comparison`.

`BindGroupBuilder` 对应提供 `texture`, `sampler`, `buffer`, `buffer_slice`, `buffer_dynamic`.

`texture()` 默认声明 `D2` 视图. 绑定 Cube 或深度纹理时, **必须**用 `texture_with` 显式给出视图维度与采样类型:

```rust
let layout = BindGroupLayoutBuilder::new()
	.texture_with(
		0,
		wgpu::ShaderStages::FRAGMENT,
		wgpu::TextureSampleType::Float { filterable: true },
		wgpu::TextureViewDimension::Cube,
	)
	.sampler(1, wgpu::ShaderStages::FRAGMENT)
	.build(&device, Some("skybox_layout"));
```

布局中的可见性 (vertex 或 fragment) **必须**与着色器实际使用阶段一致, 否则管线创建失败.
