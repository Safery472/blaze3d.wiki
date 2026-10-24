# 渲染一帧的完整流程

一帧的工作分为三段: 把相机状态与对象数据写进 GPU 缓冲, 录制命令, 提交. 渲染到窗口时另需一步 present. 本页先给出单 pass 的便捷路径, 再说明多 pass, resize 与取帧失败的处理.

## 单 pass 的便捷路径

一帧只有一个 render pass 时, 使用 `RenderSystem::render_frame`:

```rust
let surface_frame = SurfaceFrame::acquire(&surface, &config, Some(&depth), None)?;

let offset = system.push_object(glam::Mat4::IDENTITY)?;

system.render_frame(&surface_frame, |pass| {
	pass.set_render_type(&render_type, &shader, &layout);
	pass.set_object(offset);
	pass.draw_mesh(&mesh);
});

surface_frame.present(&queue);
```

`render_frame` 内部等价于:

```rust
let mut frame = system.begin_frame();
let result = frame.pass(target, |pass| { /* ... */ });
frame.submit();
result
```

回调的返回值原样透传, 回调中计算的结果可直接取出.

## 手动路径: 多个 pass

录制多个 pass 时, 调用方持有 `Frame`, 每个 pass 单独调用 `frame.pass`. 常见结构为: 场景绘制到离屏目标, 再后处理到窗口.

```rust
let mut frame = system.begin_frame();

// 第一遍: 场景到离屏目标.
frame.pass(&scene_target, |pass| {
	pass.set_render_type(&scene_type, &scene_shader, &scene_layout);
	pass.set_object(scene_offset);
	pass.draw_mesh(&ground);
});

// 第二遍: 后处理到窗口.
let surface_frame = SurfaceFrame::acquire(&surface, &config, None, None)?;
frame.pass(&surface_frame, |pass| {
	pass.set_render_type(&post_type, &post_shader, &post_layout);
	pass.set_bind_group(1, &scene_bind_group, &[]);
	pass.draw_mesh(quad.mesh());
});

frame.submit();
surface_frame.present(&queue);
```

录制上的约束:

- 同一个 `Frame` 可录制多个 pass; 每个 pass 单独开启 `wgpu::RenderPass`, 共享一个 command encoder.
- `surface_frame` 可在帧中间获取, 但**必须**存活到 `present` 之后; 不要在 `frame.submit()` 之前 drop.
- 每个 pass 的颜色清屏参数来自目标本身: `RenderTarget` 使用其 `clear_color` 与 `clear_depth`, `SurfaceFrame` 固定清成黑色.

## 计算 pass

同一帧内也可录制计算 pass, 例如自定义后处理或 mipmap 生成:

```rust
frame.compute_pass(|pass| {
	pass.set_compute_type(&compute_shader, &compute_layout);
	pass.set_bind_group(0, &input_bind_group, &[]);
	pass.set_bind_group(1, &output_bind_group, &[]);
	pass.dispatch(groups_x, groups_y, 1);
});
```

`ComputePassHelper` 记录当前计算管线; 连续使用同一着色器与布局时不会重复调用 `set_pipeline`.

## 每帧的数据更新顺序

帧开始到提交之间的操作顺序固定:

1. 更新相机并写入全局 uniform: `camera.apply(system.globals_mut())`.
2. 调用 `begin_frame`: 清空对象缓冲, 重置时间线, 把当前 `Globals` 上传到 GPU.
3. 为每个可见对象调用 `push_object`, 记录返回的偏移.
4. 录制 pass, 把偏移交给 `set_object`.
5. 调用 `submit`.

`begin_frame` 只上传一次全局 uniform. 在此之后修改 `globals_mut()` 不影响当前帧, 要等下一帧才生效. 因此相机, 雾与时间参数**必须**在 `begin_frame` 之前写好. 同一帧内需要切换不同的 view_projection 时 (例如渲染阴影后渲染主场景), 有两种做法:

- 分成两次 `render_frame`, 每次重新上传全局 uniform.
- 把会变化的数据放进自定义 uniform 与 bind group, 不依赖 `Globals`.

`push_object` **只有**在 `begin_frame` 之后, `submit` 之前才能调用. 它写入的是当前帧的对象缓冲; 提前调用取得的偏移会被 `begin_frame` 的清零作废, 后续绘制可能指向上一个槽位.

## 窗口 resize

窗口尺寸变化时, 表面配置, 深度缓冲, MSAA 缓冲与所有离屏目标都要跟着改. 漏掉任何一个, wgpu 在创建 render pass 时校验附件尺寸, 不一致即 panic.

```rust
if let Some((width, height)) =
	reconfigure_surface(&surface, &device, &mut config, new_width, new_height)
{
	depth.resize(&device, width, height)?;
	if let Some(msaa) = msaa.as_mut() {
		msaa.resize(&device, width, height)?;
	}
	scene_target.resize(&device, width, height)?;

	camera.set_viewport(width, height);
	// 下一帧 begin_frame 时生效.
	camera.apply(system.globals_mut());
}
```

`reconfigure_surface` 返回 `Some` 表示尺寸确实变化, 需要重建附件; 返回 `None` 表示尺寸为 0 (窗口最小化) 或尺寸未变. 尺寸为 0 时不配置表面; 尺寸非零但未变时, 仍配置一次以从 `SurfaceOutdated` 恢复, 调用方无需重建附件.

`RenderTarget::resize` 保留 `clear_color`, `clear_depth`, 深度格式与采样数, 只重建纹理. 尺寸未变时为空操作, 重复调用不会出错.

## 取帧失败的处理

`SurfaceFrame::acquire` 返回若干表面状态错误, 通常不应视为致命错误:

| 错误 | 含义 | 处理方式 |
|---|---|---|
| `SurfaceTimeout` | 暂时拿不到纹理 | 跳过这一帧, 下一帧再试 |
| `SurfaceOccluded` | 窗口被完全遮挡或最小化 | 跳过这一帧 |
| `SurfaceOutdated` | 表面配置与窗口不匹配 | 调用 `reconfigure_surface` 后重试 |
| `SurfaceLost` | 表面丢失, 通常是设备被移除 | 重建表面与附件 |
| `SurfaceValidation` | 校验错误 | 查看 wgpu 日志 |
| `UnsupportedSurfaceFormat` | 表面格式无法映射到 `ColorFormat` | 更换格式或设备 |

最常见的处理是跳过当前帧:

```rust
let surface_frame = match SurfaceFrame::acquire(&surface, &config, Some(&depth), None) {
	Ok(frame) => frame,
	Err(pipeline::Error::SurfaceTimeout | pipeline::Error::SurfaceOccluded) => return Ok(()),
	Err(pipeline::Error::SurfaceOutdated) => {
		reconfigure_surface(&surface, &device, &mut config, config.width, config.height);
		return Ok(());
	}
	Err(e) => return Err(e),
};
```

这些错误都不应直接 `unwrap` —— 直接 panic 的后果是窗口一最小化, 程序就崩溃.

## 调试图层

`Frame::pass` **不会**自动开启调试组. 需要在 `RenderDoc` 或 `PIX` 中看到分层的绘制事件时, 在 pass 内成对调用:

```rust
frame.pass(&target, |pass| {
	pass.push_debug_group("terrain");
	// ... 画地形 ...
	pass.pop_debug_group();

	pass.push_debug_group("entities");
	// ... 画实体 ...
	pass.pop_debug_group();
});
```

`push_debug_group` 与 `pop_debug_group` **必须**配对. 不配对不会报错, 但调试器中的事件层次会错乱.

## GPU 时间线

时间线给出每个 pass 的 GPU 耗时, 开启方式:

```rust
system.enable_timeline(512)?; // 本帧最多记录 512 个 timestamp, 每个 pass 占两个.

// 每帧 submit 之后:
let times = system.read_timeline()?; // 按录制顺序给出每个 pass 的毫秒耗时.
```

时间线依赖设备的 `Features::TIMESTAMP_QUERY`. 请求设备时必须打开该 feature, 否则 `enable_timeline` 返回 `TimestampQueryNotSupported`. `read_timeline` 会阻塞当前线程, 读取上一次 `submit` 记录的数据; **不要**每帧读取, 生产环境可每隔若干帧读一次.

## 一帧的完整流程

综合上述内容, 一帧的「骨架」如下:

```rust
fn render(&mut self) -> Result<(), Box<dyn std::error::Error>> {
	if self.depth.size() != (self.config.width, self.config.height) {
		self.reconfigure()?;
	}

	self.camera.apply(self.system.globals_mut());

	let surface_frame = match SurfaceFrame::acquire(
		&self.surface, &self.config, Some(&self.depth), None,
	) {
		Ok(frame) => frame,
		Err(pipeline::Error::SurfaceTimeout | pipeline::Error::SurfaceOccluded) => return Ok(()),
		Err(pipeline::Error::SurfaceOutdated) => {
			self.reconfigure()?;
			return Ok(());
		}
		Err(e) => return Err(e.into()),
	};

	let mut frame = self.system.begin_frame();

	frame.pass(&self.scene_target, |pass| {
		for item in &self.items {
			pass.set_render_type(&item.render_type, &item.shader, &item.layout);
			pass.set_object(item.offset);
			pass.draw_mesh(&item.mesh);
		}
	});

	frame.pass(&surface_frame, |pass| {
		pass.set_render_type(&self.copy_type, &self.copy_shader, &self.copy_layout);
		pass.set_bind_group(1, &self.scene_bind_group, &[]);
		pass.draw_mesh(self.quad.mesh());
	});

	frame.submit();
	surface_frame.present(&self.queue);

	Ok(())
}
```

把场景绘制到离屏目标再贴到窗口, 便于读回像素做测试, 也便于加入后处理. 只绘制一个 pass 时, 使用 `render_frame` 即可.

下一节 [MSAA 与深度缓冲](MSAA%E2%80%90and%E2%80%90Depth) 说明几处采样数为什么必须一致, 以及窗口路径与离屏路径的差别.
