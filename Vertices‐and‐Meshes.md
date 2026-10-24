# 顶点与网格

本页说明顶点数据的写入与上传, 以及长期网格的适用场合.

## 顶点格式

顶点格式描述单个顶点在缓冲中的字节布局. blaze3d 以「命名元素列表」表达格式: 每个元素包含用途, 类型与分量数.

```rust
use blaze3d::vertex::{VertexFormat, VertexFormatElement};

let format = VertexFormat::new([
	("Position", VertexFormatElement::position_f32x3()),
	("Color", VertexFormatElement::color_u8x4()),
])?;
```

构造时校验以下条件:

- 至少有一个元素, 且第一个不能是 padding.
- 同一用途不能出现两次, UV 除外; UV 按 `uv_index` 判重.
- 元素名不能重复.
- 每个元素的 `count` 不能为 0.
- 每个元素必须能映射到 wgpu 的顶点格式.
- 总 stride 不能超出 `u32` 范围.

内置格式位于 `formats` 模块:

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

内置格式与内置着色器直接配合: `position_color` 对应 `BuiltinShader::PositionColor`, `position_tex` 对应 `PositionTex`.

## 写入顶点

写入经 `VertexConsumer` 接口完成, 实际写入顺序**必须**与格式声明顺序一致.

```rust
use blaze3d::vertex::{formats, BufferBuilder, DrawMode, VertexConsumer};

let mut builder = BufferBuilder::with_capacity(4 * 16);
let mut building = builder.begin(DrawMode::Quads, formats::position_color());

building.vertex(0.0, 0.0, 0.0)?;
building.color(255, 255, 255, 255)?;
building.end_vertex()?;

building.vertex(1.0, 0.0, 0.0)?;
building.color(255, 255, 255, 255)?;
building.end_vertex()?;

building.vertex(1.0, 1.0, 0.0)?;
building.color(255, 255, 255, 255)?;
building.end_vertex()?;

building.vertex(0.0, 1.0, 0.0)?;
building.color(255, 255, 255, 255)?;
building.end_vertex()?;

let rendered = building.end();
```

`vertex` 只写位置, 颜色需单独写入, `end_vertex` 结束当前顶点. 任一步骤缺失, `end_vertex` 返回 `IncompleteVertex`, 并给出还差的字节数.

顺序错误时返回 `WrongElement`, 错误中携带当前元素与期望元素 —— 可直接定位到格式定义.

一批顶点颜色相同时, 可用默认色省去逐顶点调用 `color`:

```rust
building.default_color(200, 200, 200, 255);
building.vertex(0.0, 0.0, 0.0)?;
building.end_vertex()?;
building.unset_default_color();
```

默认色生效期间手动调用 `color` 会返回 `DefaultColorActive`; 需要显式颜色时, 先调用 `unset_default_color`.

## 图元模式

| 模式 | 说明 |
|---|---|
| `Triangles` | 每 3 个顶点一个三角形 |
| `TriangleStrip` | 三角带 |
| `Quads` | 每 4 个顶点一个四边形, 内部拆成两个三角形 |
| `Lines` | 每 2 个顶点一条线 |
| `LineStrip` | 折线 |

不存在 `TriangleFan` —— wgpu 本身不支持. `Quads` 与 `Lines` 的尾部多余顶点不足以凑成完整图元, 会被丢弃.

## 四边形排序

半透明物体**必须**从远到近绘制, 否则混合结果出错. `Quads` 模式支持在构建时排序:

```rust
use blaze3d::vertex::DistanceSorting;

let mut building = builder.begin(DrawMode::Quads, formats::position_color());
building.set_quad_sorting(Box::new(DistanceSorting::new([0.0, 0.0, 0.0])));
// ... 写四边形 ...
let rendered = building.end();
```

设置排序后, `end` 计算每个四边形的中心点, 按从远到近生成显式索引 —— 绘制时因此不走共享索引.

排序假设格式前 12 字节为位置. 自定义格式若把位置放在别处, 排序结果会出错.

`DistanceSorting` 按到定点的距离排序, 定点一般取相机位置; 正交相机改用 `OrthographicZSorting`. `set_quad_sorting` 仅在 `Quads` 模式下生效, 其他模式下的调用会被静默忽略.

## 长期网格与一次性数据

上传有两条路径:

```rust
// 长期使用, 反复绘制.
let mesh = GpuMesh::new(&device, &queue, &rendered)?;

// 只画一次, 或每帧重建.
let uploaded = rendered.upload(&device, &queue);
```

判断依据是几何是否被重复绘制:

- 地形块, 建筑, 模型: 用 `GpuMesh`, 上传一次并反复使用.
- 每帧都在变化的 HUD 或调试线: 用 `upload`, 绘制后即可释放.
- 布局不变, 内容更新: `GpuMesh` 配合 `update`.

```rust
mesh.update(&queue, &new_rendered)?;
```

`update` 只替换数据, 不能更换布局. 新数据**必须**与原始数据在以下方面完全一致:

- `VertexFormat`
- `DrawMode`
- 顶点数
- 索引数
- 索引的有无 (共享索引与显式索引不能互换)

任一条件不满足时返回 `MeshLayoutMismatch`; 更换格式或拓扑需要新建 `GpuMesh`.

`GpuMesh` 的顶点数**不能**超过 `RenderSystemDescriptor` 中的 `max_vertices`, 否则共享索引绘制会读越界. `TriangleStrip` 与 `LineStrip` 不使用共享索引, 不受此限制, 但仍受设备缓冲大小约束.

## 实例化

大量相同网格**不要**逐个 push 对象, 改用实例缓冲:

```rust
let mut instances = InstanceBuffer::new(&device, 4096);

instances.clear();
let index = instances.push(&queue, model_matrix)?;
```

绘制时传入实例缓冲:

```rust
pass.draw_mesh_instanced(&mesh, &instances);
```

该调用内部绑定 group 1 的实例数据, 因此需要配套的实例化着色器, 例如 `BuiltinShader::PositionColorInstanced`. 它与 `PositionColor` 的差异仅在 group 1 —— 对象 uniform 换成实例存储缓冲.

实例数据经 `@builtin(instance_index)` 索引, 单次绘制即覆盖整个实例数组. 实例缓冲的容量在创建时固定, 超出时返回 `InstanceBufferFull`.

## 层级变换

场景物体常有父子关系, 由 `PoseStack` 管理:

```rust
use blaze3d::vertex::PoseStack;

let mut stack = PoseStack::new();
stack.push();
stack.translate(1.0, 0.0, 0.0);
stack.rotate_y(0.5);
let model = stack.top();
stack.pop();
```

`push` 与 `pop` **必须**配对. `PoseGuard` 在 drop 时自动 pop, 但作用域内借走了整个栈, 无法在其中做变换, 实际用途有限; 多数场合仍用手动配对.

栈维护两套矩阵: 一套变换位置, 一套变换法线. 非均匀缩放时两者不同; 法线使用近似的「逆矩阵的转置」, 避免光照随缩放变化.

## 方向与贴花

`Direction` 是坐标轴六个朝向的枚举. `Direction::nearest` 把任意法线归入最接近的轴, 用于将面朝向映射为固定方向.

`SheetedDecalTextureGenerator` 是顶点消费者装饰器: 把世界坐标与法线转换为贴花 UV, 再转发给下游 `VertexConsumer`. 需要贴花覆盖任意表面时使用.
