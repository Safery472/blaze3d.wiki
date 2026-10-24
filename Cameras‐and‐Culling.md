# 相机与裁剪

## 相机接口

`Camera` trait 定义相机需要提供的接口:

| 方法 | 返回 | 说明 |
|---|---|---|
| `view()` | `Mat4` | 世界坐标到相机坐标 |
| `projection()` | `Mat4` | 相机坐标到 NDC |
| `position()` | `Vec3` | 世界坐标 |
| `forward()` / `right()` / `up()` | `Vec3` | 单位向量 |
| `view_projection()` | `Mat4` | 默认实现, `projection * view` |
| `inverse_view_projection()` | `Mat4` | 用于反投影 |
| `frustum()` | `Frustum` | 从视图投影矩阵提取 |
| `apply(&mut Globals)` | `()` | 写全局 uniform |

自定义相机只需实现前六个方法, 其余方法有默认实现.

`set_viewport` 不在 `Camera` trait 上 —— 宽高比的存储方式属于具体相机的实现细节, 因此由 `PerspectiveCamera` 与 `OrthographicCamera` 各自提供. 泛型上下文中更新视口时, 需针对具体类型调用, 或自行定义扩展 trait.

## 透视相机

```rust
let mut camera = PerspectiveCamera::new(
	60_f32.to_radians(), // 垂直视场角.
	16.0 / 9.0,          // 宽高比.
	0.1,                 // 近平面.
	1000.0,              // 远平面.
);

camera.position = glam::Vec3::new(10.0, 20.0, 10.0);
camera.look_at(glam::Vec3::ZERO, glam::Vec3::Y);
```

`look_at` 用相机当前的 `position` 计算朝向; 位置与目标重合时结果会退化. 链式写法如下:

```rust
let camera = PerspectiveCamera::new(60_f32.to_radians(), 16.0 / 9.0, 0.1, 1000.0)
	.with_position(glam::Vec3::new(10.0, 20.0, 10.0))
	.with_look_at(glam::Vec3::ZERO, glam::Vec3::Y);
```

近平面**不要**设得过小: 深度精度随距离非线性下降, `far / near` 越大, 远处越容易出现 z-fighting. `near = 0.001` 配 `far = 1000` 几乎必然引发问题.

## 正交相机

```rust
let camera = OrthographicCamera::new(
	10.0,       // 可见高度, 世界单位.
	16.0 / 9.0, // 宽高比.
	0.1,        // 近平面.
	100.0,      // 远平面.
)
.with_position(glam::Vec3::new(0.0, 0.0, 10.0));
```

`height` 为视野在竖直方向上的世界尺寸, 宽度由 `height * aspect` 推导; 相机始终以 `position` 为视野中心.

方向光阴影从光源视角渲染时使用正交投影 —— 该部分由 `ShadowMap` 内部处理, 无需手动创建正交相机.

## 坐标系约定

- 右手系.
- 相机看向 `-Z`.
- NDC 的 z 在 `[0, 1]`, 这是 wgpu 的约定, 不是 OpenGL 的 `[-1, 1]`.
- 视图投影矩阵的乘法顺序是 `projection * view`, 顶点着色器中写 `view_projection * vec4(position, 1.0)`.

自定义 WGSL **必须**遵守这几条, 尤其是 NDC 的 z 范围; 写反会使深度测试整体出错.

## 视锥裁剪

```rust
let frustum = camera.frustum();

for item in &items {
	if let Some(bounds) = item.bounds {
		if !bounds.intersects_frustum(&frustum) {
			continue;
		}
	}
	// 绘制.
}
```

`frustum()` 每次调用从矩阵提取六个平面并归一化, 含六次开方. 每帧调用一次不会造成明显开销, **不要**放进逐对象循环.

`Aabb::intersects_frustum` 是保守的: 返回 `true` 仅表示可能相交, 不会漏画. 包围盒紧贴视锥边角时存在少量误判 —— 这是取保守值的代价.

渲染列表同样支持自行剔除:

```rust
let mut list = RenderList::new();
// ... push 绘制项 ...
list.retain_in_frustum(&frustum);
list.draw(&mut pass);
```

只有设置 `bounds` 的绘制项参与剔除; 未设置包围盒的项被保守保留. 全屏四边形这类没有包围盒概念的对象无需设置.

## 反投影

鼠标拾取或天空盒方向重建需用逆矩阵:

```rust
let inv = camera.inverse_view_projection();
let near = inv * glam::Vec4::new(ndc_x, ndc_y, 0.0, 1.0);
let far = inv * glam::Vec4::new(ndc_x, ndc_y, 1.0, 1.0);
let near = near.truncate() / near.w;
let far = far.truncate() / far.w;
let direction = (far - near).normalize();
```

注意 z 取 0 与 1, 而非 -1 与 1.
