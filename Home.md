# blaze3d 使用指南

blaze3d —— 构建在 wgpu 30 上的 Rust 3D 渲染库, 位于 wgpu 之上, 应用之下. 提供渲染目标, 深度与 MSAA, 管线状态与缓存, 顶点组装, 纹理与 mipmap, 阴影, 后处理, 骨骼动画与 GPU 读回; 不提供场景图, 也不负责窗口与事件循环.

模块划分参考 Minecraft Java 版的 `com.mojang.blaze3d`, 代码与它无关. blaze3d 是独立开源项目, 与 Mojang 或 Microsoft 没有隶属关系.

文档面向使用 blaze3d 编写渲染代码的读者: 先建立对 API 的整体认识, 再按快速开始动手, 遇到问题时查排查页.

## 适用范围

目标仅为绘制一个三角形时, 使用 wgpu 更直接. 需要现成的场景图或完整引擎时, blaze3d 同样不适合 —— 它只做「渲染基础设施」. 版本上只支持 wgpu 30; 低于 30 的 wgpu 无法使用.

适用场景:

- 方块或体素场景, 需要实例化, 阴影与后处理.
- 已有大量 wgpu 样板代码, 需要收敛成可复用组件, 同时保留对每帧命令录制的控制.
- 需要 GPU 读回, 用于截图测试或 compute 结果校验.

## 基本用法

初始化 wgpu 设备与队列之后, 由 `RenderSystem` 持有长期资源, 渲染目标取 `RenderTarget` 或 `SurfaceFrame`. 每帧调用 `begin_frame` 录制 pass, 再调用 `submit`; 渲染到窗口时最后调用 `present`.

```rust
let offset = system.push_object(glam::Mat4::IDENTITY)?;

system.render_frame(&target, |pass| {
	pass.set_render_type(&render_type, &shader, &layout);
	pass.set_object(offset); // 绑定 group 1; 漏掉会触发 wgpu 校验错误.
	pass.draw_uploaded(&uploaded);
});
```

完整过程见[快速开始](Getting%E2%80%90Started).

## 阅读顺序

| 顺序 | 页面 | 内容 |
|---|---|---|
| 1 | [快速开始](Getting%E2%80%90Started) | 配置依赖, 把三角形绘制到窗口 |
| 2 | [核心概念](Core%E2%80%90Concepts) | `RenderSystem`, `SurfaceFrame`, `RenderType` 与 `BuiltinShader` 的职责 |
| 3 | [渲染一帧的完整流程](Frame%E2%80%90Lifecycle) | 便捷路径与手动路径, 以及每帧的数据更新顺序 |
| 4 | [MSAA 与深度缓冲](MSAA%E2%80%90and%E2%80%90Depth) | 几处采样数为什么必须一致 |
| 5 | [常见错误与排查](Troubleshooting) | panic, 校验错误与返回 `Err` 的定位方法 |
| 6 | [API 速查表](API%E2%80%90Reference) | 常用方法的签名 |

其余页面按功能拆分:[顶点与网格](Vertices%E2%80%90and%E2%80%90Meshes), [纹理](Textures), [着色器](Shaders), [相机与裁剪](Cameras%E2%80%90and%E2%80%90Culling), [阴影](Shadows), [后处理](Post%E2%80%90Processing), [动画与蒙皮](Animation%E2%80%90and%E2%80%90Skinning), [GPU 读回](GPU%E2%80%90Readback). 库内部的模块划分见 [架构](Architecture).

## 版本

| 组件 | 版本 | 说明 |
|---|---|---|
| blaze3d | 0.1.0 | 开发阶段, API 仍可能变化 |
| wgpu | 30.x | 需在 `Cargo.toml` 中自行声明, 与 blaze3d 的 `^30.0.1` 对齐 |
| glam | 0.34.x | 需自行声明, 与 blaze3d 对齐 |
| bytemuck | 1.25.x | 自行构建顶点数据或实现 `Pod` 类型时才需要 |
| winit | 0.30 | 可选, 用于窗口与事件循环 |
| pollster | 1.x | 可选, 用于阻塞等待 wgpu 的异步调用 |

wgpu 与 glam 是**必须**对齐的依赖. blaze3d 没有 re-export 它们; 版本错开时, 传入 `Arc<wgpu::Device>` 或 `glam::Mat4` 的位置会报类型不匹配, 典型信息为 `expected wgpu::Device, found ...` 或 `expected glam::Mat4, found ...`.

## 任务索引

| 要做的事 | 页面 |
|---|---|
| 把画面渲染到窗口 | [渲染一帧的完整流程](Frame%E2%80%90Lifecycle), [核心概念](Core%E2%80%90Concepts) |
| 渲染到离屏纹理再做后处理 | [核心概念](Core%E2%80%90Concepts), [后处理](Post%E2%80%90Processing) |
| 开启抗锯齿 | [MSAA 与深度缓冲](MSAA%E2%80%90and%E2%80%90Depth) |
| 绘制大量相同物体 | [顶点与网格](Vertices%E2%80%90and%E2%80%90Meshes), [动画与蒙皮](Animation%E2%80%90and%E2%80%90Skinning) |
| 加载纹理并生成 mipmap | [纹理](Textures) |
| 添加方向光或点光阴影 | [阴影](Shadows) |
| 编写自定义着色器 | [着色器](Shaders) |
| 做视锥剔除 | [相机与裁剪](Cameras%E2%80%90and%E2%80%90Culling) |
| 截图或编写渲染测试 | [GPU 读回](GPU%E2%80%90Readback) |
| 排查崩溃与校验错误 | [常见错误与排查](Troubleshooting) |

## 代码片段约定

代码片段用 Tab 缩进, 与项目源码保持一致. 标注 `ignore` 的片段省略 wgpu 初始化一类的样板, **不能**单独编译. 其余片段假定 `device`, `queue`, `surface` 等已就绪.

## 贡献

发现错误或有补充时, 提 Issue 或直接修改对应页面.
