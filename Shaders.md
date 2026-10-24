# 着色器

## 内置着色器

`BuiltinShader` 提供五个变体, 覆盖常见组合:

| 变体 | 顶点格式 | group 0 | group 1 | group 2 |
|---|---|---|---|---|
| `PositionColor` | `position_color` | `Globals` | `Object` | 无 |
| `PositionColorInstanced` | `position_color` | `Globals` | 实例存储 | 无 |
| `PositionColorSkinned` | `position_color_skinned` | `Globals` | 实例存储 | 骨骼存储 |
| `PositionTex` | `position_tex` | `Globals` | `Object` | 纹理与采样器 |
| `PostCopy` | `position_tex` | 占位, 不使用 | 输入纹理与采样器 | 无 |

创建:

```rust
let shader = BuiltinShader::PositionColor.create(&device);
```

每个变体对应固定 `id`: 重复创建同一变体不会重复编译, 管线缓存亦可命中. `BuiltinShader::ALL` 列出全部变体; `id()`, `label()`, `source()`, `bind_group_count()`, `vertex_attribute_count()` 提供相应元信息.

`PositionTex` 带线性雾, 雾参数从全局 uniform 读取. `fog_color` 与 `fog_range` 需调用方填写; `camera.apply` 不修改这些字段. `fog_range.x` 与 `fog_range.y` **不能**相等, 否则着色器内出现除以 0.

`PostCopy` 只声明 group 1: group 0 在布局中保留为空位, 以便与其他后处理着色器共用布局; 着色器本身不读取全局 uniform.

## 内置着色器的管线布局

group 顺序即数组顺序:

```rust
let layout = LayoutHandle::new(
	&device,
	&[
		system.globals_bind_group_layout(),
		system.object_bind_group_layout(),
	],
);
```

实例化着色器的 group 1 为实例缓冲布局, 由 `InstanceBuffer::bind_group_layout()` 获取; 蒙皮着色器还需把 `BoneBuffer::bind_group_layout()` 作为 group 2:

```rust
let layout = LayoutHandle::new(
	&device,
	&[
		system.globals_bind_group_layout(),
		instances.bind_group_layout(),
		bones.bind_group_layout(),
	],
);
```

## 自定义着色器

自定义着色器用 `Shader::from_wgsl`, 并自行分配 `id`:

```rust
use std::sync::atomic::{AtomicU64, Ordering};

static NEXT_SHADER_ID: AtomicU64 = AtomicU64::new(1);

let id = NEXT_SHADER_ID.fetch_add(1, Ordering::Relaxed);
let shader = Shader::from_wgsl(&device, id, source, Some("custom_shader"));
```

`id` 参与管线缓存; 同一份源码每次创建都分配新 `id`, 会在缓存中留下用不到的条目. 常规做法是保留源码, 只创建一个 `Shader` 实例.

`BuiltinShader` 的固定 `id` 从 `ID_BASE` (`1 << 32`) 起, 共占五个值; 自定义 `id` 应避开这一段, 以免与内置着色器冲突.

## 编译错误的暴露时机

`Shader::from_wgsl` 内部只调用 `create_shader_module`: 该步骤不校验 WGSL 语法, 也不 panic. 错误要到首次使用该模块创建管线时才暴露 —— 此时为 wgpu 验证错误, 在 `PipelineCache::get_or_create` 中转为 panic.

若需在创建阶段捕获错误, 可使用错误作用域:

```rust
device.push_error_scope(wgpu::ErrorFilter::Validation);
let shader = Shader::from_wgsl(&device, id, source, Some("my_shader"));
if let Some(err) = pollster::block_on(device.pop_error_scope()) {
	eprintln!("shader compile error: {err}");
}
```

## bind group 约定

自定义着色器**必须**遵守同样的 group 约定, 否则与 blaze3d 的 `LayoutHandle` 不匹配:

- group 0: 全局 uniform, 布局来自 `globals_bind_group_layout()`.
- group 1: 对象 uniform, 实例存储或第一个输入纹理.
- group 2 及以后: 由调用方自选.

全局 uniform 结构体的字段顺序与大小**必须**与 WGSL 声明一致, 否则 GPU 会读到错位数据. `Globals` 布局:

```
view_projection: mat4x4<f32>,        // 64 字节
view: mat4x4<f32>,                   // 64 字节
inverse_view_projection: mat4x4<f32>,// 64 字节
camera_pos: vec4<f32>,               // 16 字节
fog_color: vec4<f32>,                // 16 字节
fog_range: vec2<f32>,                // 8 字节
game_time: f32,                      // 4 字节
_pad: f32,                           // 4 字节, 对齐到 16 字节
```

总大小为 240 字节, 是 16 的整数倍.

## 着色器文件

内置着色器源码位于 crate 的 `shaders/` 目录, 经 `include_str!` 在编译期内嵌. 仓库中还有 `shadow_depth.wgsl`, `skybox.wgsl`, `post_vignette.wgsl` 以及 mipmap 系列着色器; 它们不属于 `BuiltinShader` 变体, 需自行加载或复制源码使用.

编写自定义着色器时, 可参照内置源码的结构, 尤其注意 bind group 声明, `VertexInput` 的 `@location` 顺序, 以及 `VertexOutput` 中 `@builtin(position)` 的位置.
