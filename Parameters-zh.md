# Interactive Ground Mist｜参数参考

[完整使用指南](Guide-zh.md) · [进阶指南](Advanced-zh.md) · [English](Parameters-en.md)

适用于 UE 5.6 / Win64 插件包（描述文件版本为 `1.2.9-volume`）。下表是原生类的默认值。随附的 `BP_InteractiveMistVolumeArea` 继承原生体积区域。调现有关卡时，以蓝图 **Class Defaults** 及关卡实例 **Details** 中的实际值为准。范围以编辑器属性为准，存在额外运行时限制的条目会单独标明。距离为 Unreal 厘米，`100 cm = 1 m`。带星号的速度范围由雾区接收冲量时截断。

## 修改后如何生效

| 修改内容 | 操作 |
|---|---|
| **Mist Density**、**Layer Thickness**、外观、散射色、风及交互倍率 | 使用 **Details** 编辑。支持蓝图写入的属性也可在运行中设置。 |
| 区域位置或尺寸、模拟网格、CPU/GPU 切换、体积材质、渲染分块、GPU 插值、基础密度分布 | 在已放置的雾区上使用 **Rebuild Volume**。运行中会重建资源并清空尾迹。表面模式使用 **Rebuild Mist**。 |
| 地形碰撞、顶棚、采样细分、静态遮蔽，以及凸起或低地的分布控制 | 关卡编辑器中可用 **Refresh Preview Terrain** 重采样。运行中用 **Rebuild Terrain** 重建地形缓存，保留交互场。**Ceiling Fade Distance** 直接使用现有采样。 |
| 分区模式、位置、范围、目标或启用状态 | 运行中在受影响雾区调用 **Rebuild Exclusions**。只改 **Mist Amount** 时，调用分区的 **Set Mist Amount** 让缓存更新。 |

体积区域的 **Legacy Density Multiplier**（`Density`，默认 `0.45`，范围 `0–1`）和 **Reference Extinction**（`Extinction`，默认 `4.5`，范围 `0–15`）保留旧实例的浓度设置。默认实例的 **Details** 会隐藏两项。已有覆盖时可在 **Mist | Legacy Calibration** 查看。日常浓度用 **Mist Density**。

## Mist | Setup、Appearance、Lighting 和 Wind

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Area Size** | `AreaSize` | float · cm | 2400 | 100–100000 | 正方形雾区的世界 XY 边长。尺寸以此参数为准，改后用 **Rebuild Volume**。 |
| **Mist Density** | `OpticalDensityScale` | float | 0.65 | 0–2 | 调节光学浓度，`0` 隐藏雾，雾层几何高度仍由形状参数控制。 |
| **Layer Thickness** | `LayerThicknessScale` | float | 0.35 | 0.05–1 | 同时缩放基准高度和高度起伏。`1` 保留材质的参考形态。 |
| **Maximum Layer Height** | `MaximumLayerHeight` | float · cm | 0 | 0–450 | 内置材质的额外离地高度上限。`0` 使用形状给出的高度。 |
| **Reference Height** | `MistHeight` | float · cm | 140 | 1–300 | 形状的参考值。体积材质的基准高度由该值的一半乘以 **Layer Thickness** 得到。 |
| **Height Variation** | `HeightWaveAmplitude` | float · cm | 60 | 0–100 | 雾顶起伏幅度，也受 **Layer Thickness** 缩放。 |
| **Cloud Coverage** | `CloudCoverage` | float | 0.58 | 0.1–1 | 大雾团覆盖率，调低会增加留白。 |
| **Bank Size** | `BillowSize` | float · cm | 900 | 200–3000 | 大雾团的尺度，调高会让雾团更宽。 |
| **Use Fine Patches** | `bUseFinePatches` | bool | false | — | 采用较小、不规则的雾团，流场继续使用原有设置。 |
| **Detail Size** | `CloudScale` | float · cm | 520 | 80–1200 | 三维细节尺度，调低会使细节更细碎。 |
| **Erosion** | `Erosion` | float | 0.42 | 0–1 | 雾缘侵蚀，调高会打散雾团并扩大空隙。 |
| **Contact Mist** | `ContactMist` | float | 0.055 | 0–0.2 | 连接雾团的贴地薄纱，`0` 关闭。 |
| **Detail Contrast** | `DetailContrast` | float | 0.72 | 0–1 | 细节对比度，调低会让雾纹更柔和、连续。 |
| **Edge Fade Distance** | `EdgeFadeDistance` | float · cm | 450 | 50–2000 | 软化雾区边缘的高度与浓度。传给材质时还以雾区边长的 45% 为上限。 |
| **Patch Evolution** | `PatchEvolutionSpeed` | float | 0.012 | 0–0.1 | 雾团形态变化速度，`0` 时仍可有风动。 |
| **Density Variation** | `DensityVariation` | float | 0.65 | 0–1 | 流场基础雾纹的浓淡差异。改后用 **Rebuild Volume** 重建基础场。 |
| **Mist Tint** | `MistColor` | FLinearColor | (1, 1, 1, 1) | — | 雾的散射色。白色保留灯光原色，深色会减弱对应通道的散射。 |
| **Scattering Strength** | `ScatteringAlbedoScale` | float | 1 | 0–1 | 场景光的散射倍率。调低会使受光雾变暗，消光浓度由 **Mist Density** 控制。 |
| **Shelter Darkening** | `EnvironmentOcclusionStrength` | float | 0 | 0–1 | 静态遮蔽减光，`0` 关闭。运行中从 `0` 首次启用后用 **Rebuild Terrain** 生成遮蔽采样。 |
| **Shape Shading** | `ShapeShading` | float | 0.65 | 0–1 | 额外的形态明暗，`0` 只保留场景光。 |
| **Emissive Fill** | `MistFill` | float | 0 | 0–4 | 自发光填充，`0` 关闭。自身亮度独立于场景灯光与阴影。 |
| **Volume Material** | `VolumeMaterial` | UMaterialInterface | `M_IGM_InteractiveVolumeNatural01` | Volume | 体积材质覆盖。替换后用 **Rebuild Volume** 绑定动态材质和贴图。 |
| **Wind** | `Wind` | FVector2D · cm/s | (18, 7) | ≤600 cm/s | 世界 XY 风速，在模拟时限速。`(0, 0)` 关闭全局风。**Set Wind from View** 取视口水平朝向，保留速度大小，原来无风时用 `20 cm/s`。 |

## Mist | Terrain

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Conform to Terrain** | `bConformToTerrain` | bool | true | — | 用碰撞采样贴合地面。关闭后改用区域原点处的平面。 |
| **Detailed Ground Collision** | `bUseComplexGroundCollision` | bool | false | — | 按复杂碰撞探测地面和顶棚。简单碰撞凸壳封住室内时可启用。 |
| **Terrain Trace Up / Down** | `TerrainTraceUp / TerrainTraceDown` | float · cm | 1000 / 1000 | 1–100000 | 相对参考面的向上、向下地面搜索范围。 |
| **Terrain Trace Channel** | `TerrainTraceChannel` | ECollisionChannel | Visibility | — | 地面应阻挡该通道，参与交互的角色等动态物体宜忽略该通道。 |
| **Terrain Subdivisions** | `TerrainSubdivisions` | int32 | 64 | 4–64 | 基础地形网格的每轴细分。体积材质地面采样另有 **Volume Ground Subdivisions**。 |
| **Volume Ground Subdivisions** | `VolumeGroundSubdivisions` | int32 | 64 | 64–128 | 控制体积地面及顶棚采样细分。贴地且材质支持 `IGM_GroundSubdivisions` 时可增加到 128，否则使用 64。 |
| **Terrain Max Edge Height** | `TerrainMaxEdgeHeight` | float · cm | 200 | 1–100000 | 相邻采样允许的高差。降低数值会让雾在更小的地形落差处断开。 |
| **Ground Search Height** | `GroundSearchHeight` | float · cm | 100 | 20–400 | 向上寻找目标楼层时的步长。数值越大，步长越粗；把雾区原点放在目标层附近。 |
| **Minimum Ground Clearance** | `MinimumGroundClearance` | float · cm | 20 | 0–100 | 用最小净空排除狭窄缝隙；`0` 关闭此检查。 |
| **Raised Surface Softness** | `RaisedSurfaceSoftness` | float | 0.65 | 0–1 | 数值越大，凸起表面上的雾越薄。 |
| **Terrain Distribution Strength** | `TerrainDistributionStrength` | float | 0 | 0–1 | 调高让雾更多分布在低地和遮蔽处，`0` 关闭这项分布偏向。 |
| **Ceiling Search Range** | `CeilingProbeHeight` | float · cm | 600 | 0–2000 | 从地面向上测量顶棚的范围，`0` 关闭顶棚探测。 |
| **Ceiling Trace Channel** | `CeilingTraceChannel` | ECollisionChannel | Visibility | — | 探测顶棚的通道，顶棚底面须能阻挡它。 |
| **Ceiling Fade Distance** | `CeilingFadeDistance` | float · cm | 45 | 5–150 | 雾接近顶棚时开始衰减的距离，顶棚缓存可复用。 |
| **Enable Terrain Flow** | `bEnableTerrainFlow` | bool | true | — | 允许贴地雾沿坡向下流。 |
| **Terrain Flow Speed** | `TerrainFlowSpeed` | float · cm/s | 180 | 0–1200 | 按坡度计算下坡流速的倍率，`0` 停止坡流。 |
| **Max Terrain Flow Speed** | `MaxTerrainFlowSpeed` | float · cm/s | 180 | 0–600 | 坡流速度上限，可限制陡坡上的流速。 |

## Mist | Interaction

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Trail Recovery** | `RecoveryHalfLife` | float · s | 2.2 | 0.05–30 | 清雾值衰减到一半的时间。增大可延长尾迹。 |
| **Vortex Persistence** | `VelocityHalfLife` | float · s | 2.6 | 0.05–10 | 扰动速度衰减到一半的时间。增大可让流动维持更久。 |
| **Density Recovery Half Life** | `DensityRecoveryHalfLife` | float · s | 15 | 0.05–120 | 基础密度恢复到目标雾纹的半衰期。 |
| **Interaction Height** | `InteractionHeight` | float · cm | 150 | 1–1000 | 交互允许的离地距离。武器攻击高于脚点时，可以从这里对照其高度。 |
| **Interaction Radius Scale** | `InteractionRadiusScale` | float | 1 | 0.5–3 | 该雾区内冲量半径的倍率。 |
| **Interaction Strength Scale** | `InteractionStrengthScale` | float | 1 | 0.25–2 | 该雾区内清雾和扰动强度的倍率。 |
| **Interaction Velocity Scale** | `InteractionVelocityScale` | float | 1 | 0–2 | 该雾区内冲量速度的倍率。`0` 仍可清雾。 |
| **Character Wake Shape** | `CharacterWakeShape` | float | 0 | 0–1 | 角色尾迹的方向性。调高可突出前推和两侧尾涡。 |
| **Vortex Preservation** | `VorticityConfinement` | float | 5 | 0–15 | CPU/GPU 求解中的额外涡量强度，`0` 关闭。 |
| **Swirl Visibility** | `SwirlVisibility` | float | 2.2 | 0–3 | 控制材质中可见的卷流变形。 |
| **Wake Definition** | `WakeDefinition` | float | 0 | 0–2 | 强化交互抬起的雾缘，`0` 关闭这项强调效果。 |

## Mist | Performance 和 Scheduling

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Simulation Resolution** | `GridResolution` | int32 | 256 | 32–512 | 每轴模拟格数。改后用 **Rebuild Volume**，运行中会清空尾迹。 |
| **Simulation Rate** | `SimulationHz` | float · Hz | 30 | 5–60 | 目标模拟步频，实际频率还受暂停和调度影响。 |
| **GPU Fluid Solver** | `bUseGpuFluidSolver` | bool | false | — | 改后用 **Rebuild Volume**。选上后用 **Is GPU Fluid Solver Active** 确认实际求解器，硬件或 RHI 不满足条件时可回退 CPU。 |
| **GPU Pressure Iterations** | `GpuPressureIterations` | int32 | 24 | 1–40 | GPU 压力求解的迭代次数。越高越能抑制速度场压缩，开销也越高。 |
| **Interpolate GPU Fluid Rendering** | `bInterpolateGpuFluidRendering` | bool | false | — | 平滑两次模拟更新间的画面，最多增加一个模拟步的延迟。改后用 **Rebuild Volume**。 |
| **Render Tiles Per Axis** | `RenderTileCount` | int32 | 1 | 1–8 | 渲染代理每轴分块数。改后用 **Rebuild Volume**，自定义材质缺少 `IGM_TileBounds` 会退回一个代理。 |
| **Diffusion** | `Diffusion` | float | 0.45 | 0–5 | 提高扰动和雾纹的扩散，可使流场更柔和。 |
| **Simulation Enabled** | `bSimulationEnabled` | bool | true | — | 关闭可暂停模拟，并保留当前雾和尾迹。 |
| **Visibility Scheduling** | `bEnableVisibilityScheduling` | bool | false | — | 启用后用本地相机或本地玩家所在房间调度。给 Sequencer、Scene Capture 或其他非玩家视角使用时可关掉。 |
| **Scheduling Mode** | `SchedulingMode` | enum | Camera Visibility | Camera Visibility / Player Room | 按相机视野与距离调度，或只模拟和显示本地玩家所在的房间。 |
| **Offscreen Simulation Hz** | `OffscreenSimulationHz` | float · Hz | 5 | 1–30 | 相机模式下附近离屏雾区的低频更新目标。 |
| **Warm Simulation Distance** | `WarmSimulationDistance` | float · cm | 2500 | 0–20000 | 相机模式下离屏雾区保持低频更新的距离。 |
| **Visibility Padding** | `VisibilityPadding` | float · cm | 200 | 0–1000 | 相机模式的视锥测试扩边，调高可减少转镜头时的切换。 |
| **Visibility Grace Time** | `VisibilityGraceTime` | float · s | 0.75 | 0.1–5 | 失去全速条件后继续保持全速的时间。 |
| **Room Activation Padding** | `RoomActivationPadding` | float · cm | 80 | 0–500 | 房间模式的水平唤醒扩边。`0` 使用雾区的原边界。 |
| **Room Activation Height** | `RoomActivationHeight` | float · cm | 280 | 50–2000 | 房间模式的本地玩家脚点距离缓存地面的高度容差。过高可能同时激活相邻楼层。 |

### 体积雾性能预设

在 **Mist | Performance** 选择 **Apply Performance Preset…**，或对体积区域调用蓝图 **Apply Performance Preset**。预设调整下面三项。运行中只有实际网格尺寸需要变更时才重建并清空尾迹，单改模拟频率或压力迭代不会重建。压力迭代由 GPU 求解器使用。

| 预设 | 模拟网格 | 频率 | GPU 压力迭代 |
|---|---:|---:|---:|
| Efficient | 96 × 96 | 20 Hz | 8 |
| Balanced | 128 × 128 | 30 Hz | 12 |
| High Motion | 192 × 192 | 45 Hz | 16 |

原生区域还提供三项高级预算。体积区域定制的 **Details** 面板会隐藏这些继承属性。

| 继承属性 | 类型 · 单位 | 原生默认值 | 范围 | 作用 |
|---|---|---:|---|---|
| `MaxQueuedImpulses` | int32 · 冲量数 | 64 | 1–256 | 待处理队列满时拒绝新冲量。 |
| `MaxImpulseRasterCellsPerStep` | int32 · 单元格数 | 65536 | 1024–1048576 | 限制每个模拟步内扫掠冲量处理的格数。 |
| `MaxPendingTextureUploads` | int32 · 上传次数 | 2 | 1–3 | 限制 CPU 求解路径中待完成的流场纹理上传数。 |

## Mist | Preview and Zones 和 Debug

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Auto Setup Fog** | `bAutoSetupFog` | bool | true | — | 需要时为该世界临时启用体积雾宿主。关闭后使用关卡已配置的体积雾。 |
| **Editor Volume Preview** | `bEnableEditorVolumePreview` | bool | true | — | 是否在关卡编辑器显示雾。 |
| **Animate Editor Preview** | `bAnimateEditorVolumePreview` | bool | true | — | 允许编辑预览动画，视口需打开 **Realtime** 才能看到持续风动。 |
| **Use Authored Mist Zones Only** | `bUseAuthoredMistZonesOnly` | bool | false | — | 勾选后雾只能出现在 Include 范围内，无有效 Include 则无覆盖。运行中改后调用 **Rebuild Exclusions**。 |
| **Show Editor Visualization** | `bShowEditorVisualization` | bool | true | — | 显示编辑器调试叠加层。 |
| **Editor Debug View** | `EditorDebugView` | enum | Bounds and wind | Bounds and wind / Ground and ceilings / Flow and coverage (PIE) | 切换边界风向、地形顶棚或 PIE 流场和覆盖的视图。 |
| **Show Debug Labels** | `bShowDebugLabels` | bool | true | — | 显示调试叠加层文字。 |

## Interactive Mist Emitter

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Emission Enabled** | `bEmissionEnabled` | bool | true | — | 连续发射。运行中用 **Set Mist Emission Enabled** 切换，它会重置上一位置。 |
| **Use Owner Feet** | `bUseOwnerFeet` | bool | true | — | 用角色胶囊底部附近的位置，或其他拥有者的 Actor 包围盒底部。挂在武器或脚部 Socket 时关闭，用组件世界位置。 |
| **Require Ground Contact** | `bRequireGroundContact` | bool | true | — | 有地面支撑才发射。武器 Socket 通常关闭。 |
| **Ground Trace Distance** | `GroundTraceDistance` | float · cm | 80 | ≥1 | 寻找脚下地面。运行时截断到 `1–10000 cm`。 |
| **Ground Trace Channel** | `GroundTraceChannel` | ECollisionChannel | Visibility | — | 脚点探测的碰撞通道，地面需阻挡。 |
| **Radius** | `Radius` | float · cm | 65 | ≥1 | 清雾半径。每个区域接收后应用自己的半径倍率。 |
| **Strength** | `Strength` | float | 1 | 0–1 | 清雾及扰动强度。连续移动时再乘 `Clamp(Speed / ReferenceSpeed, 0, 1)`。 |
| **Push Speed** | `PushSpeed` | float · cm/s | 35 | −600–600\* | 正值往外推，负值往内拉。 |
| **Sweep Speed** | `SweepSpeed` | float · cm/s | 90 | −600–600\* | 沿扫掠方向的速度，可取负值反向。 |
| **Swirl Speed** | `SwirlSpeed` | float · cm/s | 240 | −600–600\* | 旋转速度，符号控制方向。 |
| **Minimum Speed** | `MinimumSpeed` | float · cm/s | 3 | ≥0 | 产生移动尾迹所需的最低速度。 |
| **Reference Speed** | `ReferenceSpeed` | float · cm/s | 240 | ≥1 | 移动时达到最大强度所需的速度。 |
| **Idle Presence Strength** | `IdlePresenceStrength` | float | 0.55 | 0–1 | 只用于脚点模式，维持静止时脚下清雾，`0` 关闭。 |
| **Foot Stride Width** | `FootStrideWidth` | float · cm | 0 | 0–30 | 脚点模式的合成交替步态横向偏移，`0` 关闭。 |
| **Stride Length** | `StrideLength` | float · cm | 110 | 40–300 | 合成步态一次左右周期对应的移动距离。 |
| **Teleport Distance** | `TeleportDistance` | float · cm | 500 | ≥1 | 相邻采样位移大于阈值时丢弃该段扫掠，避免跨越跳变位置。 |

**Emit Mist Burst** 的 **Strength Multiplier** 默认为 `1`，最终强度为发射器 **Strength** 乘以该值并限制到 `0–1`。返回值是接受冲量的雾区数量。连续发射关闭时仍可调用该节点，仍会检查地面条件。

## Interactive Mist Impulse

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Start / End** | `Start / End` | FVector · cm | (0, 0, 0) / (0, 0, 0) | — | 世界坐标扫掠的两个端点。设为相同位置可做一次点冲量。 |
| **Radius** | `Radius` | float · cm | 100 | ≥1 | 清雾影响半径，入队时限制在区域边长以内。 |
| **Strength** | `Strength` | float | 0.8 | 0–1 | 清雾强度。零强度不会入队，`1` 可完全清空影响中心。 |
| **Maintain Presence** | `bMaintainPresence` | bool | false | — | 把强度作为最低清雾值。重复刷新可维持站立脚印，不叠加扰动或注入速度。 |
| **Push Speed** | `PushSpeed` | float · cm/s | 120 | −600–600\* | 径向速度，正值向外。 |
| **Sweep Speed** | `SweepSpeed` | float · cm/s | 0 | −600–600\* | 沿扫掠方向的速度。 |
| **Swirl Speed** | `SwirlSpeed` | float · cm/s | 60 | −600–600\* | 旋转速度，正负控制方向。 |

## Interactive Mist Authoring Volume

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Mode** | `Mode` | enum | Include | Include / Exclude / Wind / Density | 允许覆盖、移除覆盖、指定局部风或改局部雾量。 |
| **Extent** | `Extent` | FVector · cm | (500, 500, 300) | ≥1 | 分区局部 XYZ 半尺寸。Actor 缩放也会影响实际范围。 |
| **Edge Fade** | `EdgeFade` | float · cm | 180 | ≥0 | 分区内侧淡出宽度，`0` 为硬边。 |
| **Coverage Strength** | `CoverageStrength` | float | 1 | 0–1 | Include 或 Exclude 对覆盖的影响强度。重叠时 Exclude 优先。 |
| **Mist Amount** | `MistAmount` | float | 1 | 0–3 | Include 或 Density 模式的局部倍率，`0` 清空，`1` 保持，`>1` 加浓。运行中用 **Set Mist Amount** 刷新。 |
| **Wind Speed** | `WindSpeed` | float · cm/s | 60 | 0–600 | Wind 模式沿箭头方向的局部风速。绕 Z 旋转 Actor 可改变方向。 |
| **Affected Area** | `AffectedArea` | Area reference | None | — | 指定单个目标区域。留空可影响当前世界内与分区重叠的区域。 |
| **Infinite Height** | `bInfiniteHeight` | bool | true | — | 只按 XY 形状计算权重，忽略 Z 范围。多层室内可关闭并设置 Z 半尺寸。 |
| **Elliptical Footprint** | `bEllipticalFootprint` | bool | false | — | 启用后按椭圆计算 XY 范围。 |
| **Enabled** | `bEnabled` | bool | true | — | 启用该分区。运行中改后调用雾区的 **Rebuild Exclusions**。 |

重叠的雾量分区会取最强减薄与最强加浓后再结合。使用有限高度分区时，检查 Z 范围能否覆盖目标地面。

## Interactive Mist Exclusion Volume

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Extent** | `Extent` | FVector · cm | (250, 250, 300) | ≥1 | 分区 XYZ 半尺寸，结合 Actor 缩放。 |
| **Edge Fade** | `EdgeFade` | float · cm | 50 | ≥0 | 内侧淡出宽度，`0` 为硬边。 |
| **Minimum Coverage** | `MinimumCoverage` | float | 0 | 0–1 | 中心保留的覆盖。`0` 完全排除，`1` 保持原覆盖。 |
| **Affected Area** | `AffectedArea` | Area reference | None | — | 只影响指定雾区。留空作用于当前世界里重叠的雾区。 |
| **Infinite Height** | `bInfiniteHeight` | bool | true | — | 忽略 Z 范围。 |
| **Elliptical Footprint** | `bEllipticalFootprint` | bool | false | — | 启用后按椭圆计算 XY 覆盖。 |
| **Enabled** | `bEnabled` | bool | true | — | 启用排除遮罩。运行时修改后调用 **Rebuild Exclusions**。 |

## 表面雾（Interactive Ground Mist Area）

表面雾使用同一套冲量和分区接口，下面列出其专用设置及与体积原生类不同的默认值。用 **Rebuild Mist** 应用网格、模式或材质更改。

表面类的 **Area Size** 为 `2000 cm`，**Simulation Resolution** 为 `128`，**Simulation Rate** 为 `20 Hz`，**Conform to Terrain** 为 `false`，**Terrain Subdivisions** 为 `16`，**Trail Recovery** 为 `1.4 s`，**Vortex Persistence** 为 `0.55 s`，**Diffusion** 为 `1.2`，**Wind** 为 `(12, 4) cm/s`，**Mist Tint** 为 `(0.66, 0.75, 0.82, 1)`（RGBA）。

| 编辑器字段 | C++ 属性 | 类型 · 单位 | 原生默认值 | 范围或选项 | 作用 |
|---|---|---|---|---|---|
| **Render Mode** | `RenderMode` | enum | Continuous surface | Continuous surface / Legacy layered sheets | 连续曲面使用一个细分网格。旧版可使用多张平面。 |
| **Sheet Count** | `SheetCount` | int32 | 3 | 1–6 | 旧版平面模式的绘制层数。 |
| **Mist Material** | `MistMaterial` | UMaterialInterface | `M_IGM_BillowContactV9B` | — | 默认表面材质。 |
| **Low Mist Material** | `LowMistMaterial` | UMaterialInterface | `M_IGM_BillowLowV9B` | — | 可供 Low 预设选择的内置表面材质。 |
| **Runtime Viewport Mesh** | `bRuntimeViewportMesh` | bool | true | — | 运行时裁剪曲面网格到玩家视野。 |
| **Viewport Mesh Padding** | `ViewportMeshPadding` | float · cm | 300 | 0–2000 | 视野裁剪的额外边界。 |
| **Viewport Mesh Update Interval** | `ViewportMeshUpdateInterval` | float · s | 0.1 | 0.016–0.5 | 检查视野裁剪的间隔。 |
| **Runtime Surface Refinement** | `RuntimeSurfaceRefinement` | int32 | 2 | 1–2 | 曲面细分倍率，控制网格平滑度。 |
| **Contact Fade Distance** | `ContactFadeDistance` | float · cm | 90 | 1–300 | 表面与场景相交时的淡出距离。 |
| **Contact Occlusion Radius** | `ContactOcclusionRadius` | float · cm | 20 | 1–100 | 表面接触遮蔽的范围。 |
| **Contact Occlusion Strength** | `ContactOcclusionStrength` | float | 0.35 | 0–1 | 表面接触遮蔽强度，`0` 关闭。 |
| **GPU Vorticity Strength** | `GpuVorticityStrength` | float | 8 | 0–80 | 表面模式 GPU 求解额外的涡量增强。 |

### 表面雾质量预设

在表面类上调用 **Apply Quality Preset**。默认表面材质会随 Low 档切换，已有的自定义表面材质覆盖会保留。

| 预设 | 模拟网格 | 频率 | 旧版平面层数 | 地形每轴细分 |
|---|---:|---:|---:|---:|
| Low | 64 × 64 | 15 Hz | 2 | 12 |
| Mobile | 128 × 128 | 20 Hz | 3 | 16 |
| High | 256 × 256 | 30 Hz | 4 | 32 |
| Enhanced | 384 × 384 | 30 Hz | 5 | 48 |
| Ultra | 512 × 512 | 30 Hz | 6 | 64 |
