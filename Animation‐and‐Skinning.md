# 动画与蒙皮

## 骨骼与骨架

骨架是一组带父子关系的骨骼. 子骨骼的索引**必须**大于父骨骼的索引:

```rust
use blaze3d::system::{Bone, Skeleton};

let bones = vec![
	Bone { parent: None, bind: root_bind_matrix },
	Bone { parent: Some(0), bind: limb_bind_matrix },
];
let skeleton = Skeleton::new(bones)?;
```

`Bone::bind` 存的是绑定姿态下该骨骼的世界矩阵, 不是逆矩阵; `Skeleton::new` 会自行求逆. 父索引必须在子索引之前, 否则返回 `InvalidBoneParent`; 绑定矩阵不可逆时返回 `SingularBoneBind`. 该顺序约束使后续矩阵计算一趟前向遍历即可完成.

## 姿态

`SkeletonPose` 保存每根骨骼的局部变换:

```rust
let mut pose = skeleton.rest_pose();
pose.set(1, BoneTransform {
	translation: glam::Vec3::new(0.0, 0.5, 0.0),
	rotation: glam::Quat::from_rotation_z(0.3),
	scale: glam::Vec3::ONE,
});
```

`BoneTransform` 由平移, 旋转与缩放组成 —— 可用 `lerp` 插值, 用 `to_matrix` 转为矩阵. 旋转使用四元数球面插值, 平移与缩放使用线性插值.

计算所有骨骼的最终矩阵:

```rust
let matrices = skeleton.compute_matrices(&pose)?;
```

返回顺序与骨骼索引一致, 可直接交给 `BoneBuffer::push_skeleton`. 结果是模型空间内的变形矩阵, 世界变换仍由实例的模型矩阵负责.

`Skeleton::bone_matrix` 可单独取某根骨骼的全局变换 —— 适合把武器之类的附属物挂到手上.

## 关键帧

`BoneTrack` 是一条轨道, 保存某根骨骼在若干时间点上的变换:

```rust
let track = BoneTrack::new(
	1,                // 骨骼索引.
	vec![0.0, 1.0],   // 时间点, 必须严格递增.
	vec![start, end], // 对应的变换.
)?;
```

时间点不严格递增时返回 `TrackNotMonotonic`, 时间与变换数量不一致时返回 `TrackLengthMismatch`.

多个轨道组成 `AnimationClip`:

```rust
let clip = AnimationClip::new("walk", 0.0, vec![track]);

// 每帧.
clip.sample(time, true, &mut pose);
```

`AnimationClip::new` 的 `duration` 为 0 或负数时, 由各轨道中最晚的关键帧推导时长. `sample` 的 `looping` 为 `true` 时对时长取模, 为 `false` 时把时间钳制到 `[0, duration]`. 返回值为实际写入的轨道数; 未被任何轨道覆盖的骨骼保持姿态中的当前值.

`BoneTrack::sample` 在时间早于第一帧时返回第一帧, 晚于最后一帧时返回最后一帧, 位于两帧之间时插值. 空轨道返回 `None`.

## 上传骨骼矩阵

```rust
let mut bone_buffer = BoneBuffer::new(&device, 256);

bone_buffer.clear();
let bone_offset = bone_buffer.push_skeleton(&queue, &matrices)?;
```

`push_skeleton` 一次写入一整套骨骼, 返回该套骨骼在缓冲中的起始索引. 后续实例数据引用的 `bone_offset` 即此索引, 不是字节偏移.

`BoneBuffer` 的容量按「跨所有实例的骨骼总数」估算. 每帧开始时调用 `clear`, 使 `push_skeleton` 从索引 0 重新分配.

## 实例化蒙皮绘制

蒙皮走实例化路径, 每个实例携带各自的模型矩阵与骨骼偏移:

```rust
instances.clear();
let instance_index = instances.push_skinned(
	&queue,
	model,
	bone_offset,
	matrices.len() as u32,
)?;
```

`bone_count` 为 0 时着色器跳过蒙皮, 直接用模型矩阵变换顶点. 因此同一个着色器既可用于蒙皮物体, 也可用于静态物体.

绘制调用:

```rust
pass.draw_mesh_instanced_skinned(&mesh, &instances, &bone_buffer);
```

内部绑定 group 1 的实例数据与 group 2 的骨骼数据. 顶点格式使用 `formats::position_color_skinned()`, 对应 `BuiltinShader::PositionColorSkinned`. 该格式每个顶点 24 字节, 包含位置, 颜色, 四个骨骼索引与四个骨骼权重.

## 权重的含义

`bone_index` 存的是相对索引 —— 四个分量分别对应四根骨骼在实例骨骼数组中的位置. 着色器计算时使用 `bone_offset + bone_index[i]`.

权重是 `Unorm8x4`, 即归一化到 `[0, 1]` 的无符号字节. 四个分量之和应为 255. 库不会强制校验这一点, 但未归一化的输入会使结果偏亮或偏暗.

顶点的最终位置:

```
skinned = sum(weight[i] * bone_matrix[bone_offset + index[i]] * position)
world = model * skinned
```

## 骨骼矩阵在模型空间

`BoneBuffer` 中存储的矩阵是模型空间内的变形, 不是世界空间. 世界变换由实例的模型矩阵负责 —— 同一个模型的多份实例因此可共享同一套骨骼矩阵.
