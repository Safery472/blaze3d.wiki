# 架构

本页说明库内部的模块划分, 状态归属, 以及一次典型渲染的数据流. 修改库或排查跨模块问题时, 可参阅本页.

## crate 内部结构

```
blaze3d
├── camera      相机抽象, 视锥与 AABB 裁剪
├── vertex      顶点格式, 顶点构建, 索引与实例数据, PoseStack
├── texture     纹理, 采样器, bind group 构建, mipmap
├── state       管线状态描述, 颜色与深度格式, 管线缓存
├── shader      着色器包装与内置着色器
├── pipeline    渲染目标, 深度与 MSAA, 窗口表面, 阴影, 读回
├── post        全屏四边形, 后处理链, 后处理图
└── system      长期 GPU 资源与每帧渲染流程
```

## 模块引用关系

模块之间并非严格分层. 实际存在的引用边如下:

```
camera  ──→ system
system  ──→ camera, pipeline, shader, state, vertex
pipeline ─→ camera, state, texture
texture ──→ system, vertex
post    ──→ pipeline, shader, state, system, vertex
state   ──→ vertex
shader      (独立)
vertex      (独立)
```

由此形成若干引用环:

- `camera` 与 `system`: 相机需要写入 `system::Globals`, 而 `system` 的渲染列表与剔除逻辑需要 `camera::Aabb` 与 `camera::Frustum`.
- `system` → `pipeline` → `texture` → `system`: 渲染流程需要 `pipeline::Target`, 渲染目标需要 `texture::Sampler`, mipmap 生成又借用 `system::GpuMesh` 作为全屏四边形.
- `system` → `pipeline` → `camera` → `system`: 阴影模块使用 `camera::Aabb`, 而相机又写入系统的全局 uniform.

Rust 的模块不要求依赖无环, 编译器也不检查这一点. 这些环只影响阅读顺序, 不妨碍使用. 阅读时可按「数据」与「目标」两条线理解: `vertex` / `texture` / `shader` / `state` 描述数据与状态, `pipeline` / `post` / `system` 组织目标与每帧流程.

## 状态的持有者

| 状态 | 持有者 | 生命周期 |
|---|---|---|
| device / queue | 调用方, 以 `Arc` 形式共享 | 整个程序 |
| 管线缓存 | `RenderSystem` | 整个程序 |
| 全局 uniform | `RenderSystem` | 整个程序 |
| 对象缓冲 | `RenderSystem` | 整个程序, 每帧清空计数 |
| 共享索引缓冲 | `RenderSystem` | 整个程序 |
| 渲染目标 | 调用方, 或 `ShadowMap` 内部 | 长期, 随尺寸重建 |
| 网格 | 调用方 | 长期 |
| 纹理 | 调用方 | 长期 |
| 一帧的命令 | `Frame` | 一帧 |
| 后处理中间目标 | `PostProcessChain` / `PostProcessGraph` | 跨帧复用 |

blaze3d 不持有一帧以外的场景状态. 场景数据, 相机与变换层级都在调用方手中.

## 一次渲染的数据流

绘制一个网格时, 数据依次经过以下位置:

1. `BufferBuilder` 把顶点写成连续字节, 产出 `RenderedBuffer`. 这一步在 CPU 端完成.
2. `GpuMesh::new` 或 `RenderedBuffer::upload` 把字节传进 GPU 缓冲.
3. `system.push_object(model)` 把模型矩阵写进对象缓冲, 返回偏移.
4. `camera.apply(system.globals_mut())` 把相机矩阵写进 `Globals`; `begin_frame` 把 `Globals` 刷到 GPU.
5. `pass.set_render_type` 从 `PipelineCache` 取管线并绑定 group 0.
6. `pass.set_object(offset)` 用 dynamic offset 绑定 group 1.
7. `pass.draw_mesh` 绑定顶点缓冲, 有索引时走 indexed, 没有索引时使用共享索引.
8. `frame.submit` 把 command buffer 提交给队列.

## 与 Java 版的两处设计差异

**不用命令队列.** Java 版有 RenderCall 机制, 因为旧的图形上下文要求渲染在单线程执行. wgpu 的 `Device` 与 `Queue` 都实现了 `Send + Sync`, 不需要这一层; 因此 blaze3d 直接借用 `RenderSystem` 录制命令.

**对象数据集中存放.** Java 版每个对象的变换是各自独立的 uniform 变量. blaze3d 使用一段连续缓冲加 dynamic offset, 这是 wgpu 中绑定多个对象的常规做法. 代价是对齐造成的空间浪费, 见 `ObjectBuffer` 的文档.

## 顶点构建的类型状态

`BufferBuilder::begin` 借出 `Building`, 后者持有 `BufferBuilder` 的可变借用. 这带来两个编译期保证:

- `Building` 存活时**不能**再调用 `begin` —— `BufferBuilder` 已被借走.
- 写入方法**只能**通过 `Building` 调用, 不存在「未开始就写入」的 API.

写入顺序由运行期检查. `Building` 按格式顺序推进当前元素; 方法调用顺序错误时返回 `WrongElement`.

## 索引策略

`Quads`, `Triangles`, `Lines` 使用共享顺序索引: 索引值与顶点序号的关系固定, 不必为每个网格单独存储. `RenderSystem` 在构造时按 `max_vertices` 建好三种索引缓冲, 所有网格共用.

**只有**一种情况不共享: 打开 `Quads` 排序时, 按深度重排后索引顺序改变, `RenderedBuffer` 自带显式索引, `DrawState::sequential_index` 置为 `false`.

`TriangleStrip` 与 `LineStrip` 不使用索引, 直接按顶点顺序绘制.

## 错误处理

每个模块有独立的 `Error` 枚举, 都是 `#[non_exhaustive]`. 可恢复的错误返回 `Err`, 编程错误直接 panic. 判断标准为: 调用方无需修改代码即可处理的, 返回错误; 仅因调用方写错而发生的, panic.

例如, 管线创建时着色器编译失败是 panic —— 着色器源码写错了; 表面纹理获取超时是错误 —— 它随时可能因窗口状态发生.
