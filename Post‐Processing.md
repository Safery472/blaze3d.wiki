# 后处理

后处理在场景渲染完成之后对整帧做图像处理. 典型流程: 先把场景渲染到离屏目标, 再用全屏四边形采样该纹理, 最后输出到窗口.

## 全屏四边形

```rust
use blaze3d::post::FullscreenQuad;

let quad = FullscreenQuad::new(&device, &queue)?;
```

`FullscreenQuad` 覆盖整个 NDC —— 顶点坐标已经是 NDC, 着色器直接输出, 无需乘视图投影矩阵. 顶点格式为 `position_tex`, 共 4 个顶点.

配套管线状态:

```rust
let render_type = fullscreen_render_type(window_format, "post_copy");
```

无深度, 不剔除, 顶点格式为 `position_tex`. 目标格式不同时, 将 `window_format` 换成目标颜色格式.

## 线性链: PostProcessChain

链适用于简单的线性处理.

```rust
use blaze3d::post::{PostProcessChain, PostProcessInput};

let scene_layout = BindGroupLayoutBuilder::new()
	.texture(0, wgpu::ShaderStages::FRAGMENT)
	.sampler(1, wgpu::ShaderStages::FRAGMENT)
	.build(&device, Some("scene_layout"));

let scene_sampler = Sampler::linear(&device, None);

let mut chain = PostProcessChain::new(
	&device, &queue,
	scene_layout.clone(),
	scene_sampler.raw(),
);

chain.add_pass(
	Arc::new(post_render_type),
	post_shader,
	post_layout,
	PostProcessInput::External,
);
```

记录到帧:

```rust
let scene_bind_group = BindGroupBuilder::new()
	.texture(0, scene_target.color_view())
	.sampler(1, &scene_sampler)
	.build(&device, &scene_layout, Some("scene"));

chain.draw_into_frame(&mut frame, &surface_frame, &scene_bind_group, &device)?;
```

多个 pass 时, 第一个通常使用 `External`, 后续 pass 使用 `Previous` 取上一个 pass 的输出. 链内部按 ping-pong 策略复用两个中间目标.

约束与行为:

- 第一个 pass **不能**使用 `Previous`, 否则 `draw_into_frame` 会 panic.
- 链为空时 `draw_into_frame` 为空操作, 场景内容不会复制到最终目标; 需要直通复制时, 增加一个直接输出采样值的 pass.
- 最后一个 pass 写入 `final_target`, 之前的 pass 写入中间目标.
- 中间目标数量由 pass 数决定: 1 个 pass 不需要中间目标, 2 个需要 1 个, 3 个及以上需要 2 个.
- 中间目标的尺寸与颜色格式跟随 `final_target`, 因此所有 pass 的 `RenderType::color_format` 都**必须**与最终目标一致.
- `draw_into_frame` 的 `external_bind_group` 必须与 `input_layout` 匹配.

链不持有 `RenderSystem`, 它把 pass 记录到调用方提供的 `Frame` 上; 因此可与场景 pass 共用一个 command encoder, 只需一次提交.

## 多输入: PostProcessGraph

有分支或合流时使用图 —— 例如泛光需要先把场景降采样成多级, 再合成回去.

```rust
use blaze3d::post::{PostProcessGraph, NodeInput, input_from_chain};

let mut graph = PostProcessGraph::new(
	&device, &queue, scene_layout.clone(), scene_sampler.raw(),
);

let bright = graph.add_node(
	Arc::new(bright_type),
	bright_shader,
	bright_layout,
	input_from_chain(PostProcessInput::External).unwrap(),
);

let blur = graph.add_node(
	Arc::new(blur_type),
	blur_shader,
	blur_layout,
	NodeInput::Node(bright),
);

let compose = graph.add_node(
	Arc::new(compose_type),
	compose_shader,
	compose_layout,
	NodeInput::Node(blur),
);

graph.add_input(compose, NodeInput::Node(bright), 2); // 额外的 group 2 输入.
graph.set_output(compose);
```

额外输入的 `group` 编号**必须**大于等于 2: group 0 是全局 uniform, group 1 是主输入. 同一节点内不能给两个输入分配同一个 group.

`draw_into_frame` 时, 图先做拓扑排序, 再按顺序执行. 图**必须**是有向无环的; 有环时在绘制阶段返回 `CycleDetected`, 添加节点时不会提前报错.

其他行为:

- 未调用 `set_output` 时, 拓扑序中的最后一个节点即输出.
- 输出节点不能被其他节点引用, 否则返回 `InvalidNodeRef`.
- 既不输出也不被其他节点读取的「死节点」会被跳过, 不产生任何 pass.
- 每个被其他节点读取的节点分配一个中间目标; 目标池按需扩展, 不收缩.
- 图的输入布局与采样器在构造时给出, 所有输入共用同一份 `input_layout`.

`input_from_chain` 把 `PostProcessInput::External` 转换成 `NodeInput::External`; `Previous` 返回 `None` —— 图上需要把它替换成具体的节点 id.

## 后处理着色器

后处理的顶点着色器基本相同: 采用 `position_tex` 格式, 直接输出 NDC 坐标:

```wgsl
@vertex
fn vs_main(input: VertexInput) -> VertexOutput {
	var out: VertexOutput;
	out.clip_position = vec4<f32>(input.position, 1.0);
	out.uv = input.uv;
	return out;
}
```

片元阶段按 group 1 的 binding 0 与 1 采样输入纹理. 后处理不需要相机信息, 但管线布局通常仍保留 group 0 的 `Globals`, 以便与 `set_render_type` 的自动绑定一致. 着色器可像 `post_copy.wgsl` 一样不声明 group 0.

所有输入纹理**必须**是单采样纹理. MSAA 的结果需要先解析; 离屏目标的 `color_view` 本身即解析后的结果, 可直接作为输入.

## 中间目标的尺寸

链和图内部的中间目标默认与最终目标同尺寸. 后处理需要半分辨率效果 (例如泛光) 时, 目前仍需自行创建小尺寸的 `RenderTarget` 手动串联, 或直接使用图的输出写到自定义目标.
