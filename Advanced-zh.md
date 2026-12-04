# Interactive Ground Mist 进阶指南

[English](Advanced-en.md) · [新手教程](Beginner-zh.md) · [文档目录](README.md) · [功能与修改](Implementation-zh.md) · [参数参考](Parameters-zh.md)

适用于 `1.2.9-volume` 和随附的 Volume 材质。本次验证环境：**UE 5.6.1、Win64、DX12/SM6、桌面延迟渲染**。其他引擎版本、移动端、其他 RHI、VR 与 Shipping/烘焙包未在此次更新验证。插件从贴地 XY 交互场渲染真正的三维体积雾，不运行完整三维流体，不另做体积阴影渲染。交互和调度在本地客户端进行，插件不内置网络复制。

## 1. 参数何时生效

- **实时**：默认预览/材质实例读取新值，不需要重置游戏流体。编辑器采样有短暂防抖。**Realtime** 用来观察动画，不会替代有效的雾宿主或地面。
- **重采地形**：编辑器里改采样参数或移动雾区后会刷新预览；只改了地形、碰撞或载入单元时，点 **Refresh Preview Terrain**。Play 中调用 **Rebuild Terrain** 更新地面、顶棚、地形流和相关分区缓存，不需要清空常规尾迹。
- **刷新分区**：编辑器里的普通分区编辑会刷新预览。Play 中移动、启用、缩放或修改分区模式、覆盖、风时，在受影响雾区调用 **Rebuild Exclusions**。蓝图设置 **Mist Amount** 会排队刷新雾量，但不替代改边界后的重建。
- **重建雾区**：Play 中变更雾区位置/范围、网格分辨率、求解器、GPU 插值、渲染分块或材质时，使用 **Rebuild Volume**；会重建资源并清空尾迹。优先在进 Play 前配置好，运行实例会初始化自己的数据。
- **Play**：交互、插值、调度等只在游戏世界生效，普通编辑器预览不会运行它们。注意展开 **Advanced**；一些选项仅在父开关开启时出现。Volume 面板不显示只属于 Surface 模式的参数或内部预算。

## 2. 雾区参数速查

### 基础、外观与风

| Details 参数 | 作用和增减方向 | 何时生效 |
| --- | --- | --- |
| **Area Size** | 正方形 XY 全宽（厘米），不是半径。越大覆盖越广；同一网格分辨率下，每格也越大。用此项调面积，不用 Actor 缩放。 | 预览刷新 / Play 中重建雾区 |
| **Mist Density** · **Layer Thickness** | 浓度越高遮挡背景越强；`0` 隐藏局部雾，不增减高度。厚度越高，基准雾高和起伏越大，不直接改变消光系数。 | 实时 |
| **Maximum Layer Height** | 离缓存地面高度上限（厘米）；`0` 用雾形推导值，大于 0 只会压低物理上限。很远的俯视会把相同光学厚度分散到更多采样，不属于额外的模拟高度。 | 实时，内置材质 |
| **Cloud Coverage** · **Bank Size** · **Use Fine Patches** | 覆盖越高越容易铺满 XY，但不是不透明度或精确比例。雾团尺寸越大分组越宽。Fine Patches 切换为碎雾形态，不改变求解器。 | 实时 |
| **Edge Fade Distance** | 越大，雾区外缘向内淡出的宽度越大、边越软；小雾区会限制实际宽度。道路或房间边界用分区细调。 | 实时 |
| **Detail Size** · **Detail Contrast** · **Erosion** | 细节尺寸越小，三维雾丝越碎（两种模式均 `80–1200 cm`）。对比越高纹理越明显；侵蚀越高空隙越多。远景会主动压低最细的纹理。 | 实时 |
| **Contact Mist** · **Patch Evolution** | 前者越大，越容易以贴地薄纱连起雾团；`0` 无此薄纱。后者越大，雾团演变越快；`0` 仍可随风移动。 | 实时；观察运动需让预览或模拟运行 |
| **Reference Height** · **Height Variation** | 基准越大雾越高，起伏越大雾顶差异越明显。都乘 **Layer Thickness**，也都受上限约束。 | 实时 |
| **Density Variation** | 运输质量的对比度，越高越不均匀，也可能改变平均可见雾量。不能代替材质雾团轮廓或 **Cloud Coverage**。 | 刷新预览基础场；Play 中随求解器更新，立即重置可重建雾区 |
| **Wind** | 世界 XY 速度（厘米/秒）；正负决定方向，`0,0` 无全局漂移。**Set Wind from View** 按视口水平朝向设风向，保留风速，原本无风则用 `20 cm/s`。局部风与它混合。 | 实时；观察编辑器风动需要 Realtime |
| **Legacy Density Multiplier** · **Reference Extinction** | 旧 Actor 的兼容乘数。旧值偏离默认时才出现折叠的 **Mist \| Legacy Calibration**；正常调节 **Mist Density** 即可。 | 实时，面板中有显示时 |

<a name="lighting-and-overhead-views"></a>
### 光照与俯视

| Details 参数 | 作用和增减方向 | 何时生效 |
| --- | --- | --- |
| **Mist Tint** · **Scattering Strength** | 白色保留灯光原色；深色或较低散射会使受光变暗，不会减少消光。雾的颜色也会染色 **Emissive Fill**。 | 实时 |
| **Shape Shading** | 材质形状近似，不是真实雾自遮挡。越高立体对比越强；大雾团可依参与体积散射的主方向光取样，碎雾用不同的非几何塑形。`0` 关闭近似。 | 实时，内置材质 |
| **Shelter Darkening** | 越高静态遮挡下的散射越弱，`0` 关闭。使用 Visibility 碰撞缓存，影响遮挡位置上的各灯雾散射，不只天空光；不改消光、地面或交互。 | 有缓存时实时；移遮挡物或在 Play 首次启用后重采地形 |
| **Emissive Fill** · **Volume Material** | Fill 仅给有雾的地方补光，独立于散射。为了保留阴影层次，从 `0` 起调。内置 Volume 主材质支持所有外观控制。 | Fill 实时。材质在 Details 或 Class Defaults 指定。Play 中通过 C++ 更换后调用 **Rebuild Volume**。 |
| **Auto Setup Fog** | 没有可用的原生体积雾时临时提供一个共享宿主；已有可用宿主则保留其设置。自动距离约为最大参与雾区 **Area Size** 的 `1.25 倍`，限制在 `50–500 m`；停用宿主已设置的更长距离可保留。需要精确自控可关闭此项并配置原生雾。 | 编辑器预览、Play 初始化 |

**树荫怎么调：** 先定太阳或关键灯的 **Volumetric Scattering Intensity**；需要几何遮挡雾光时，为该灯开启 **Cast Volumetric Shadow**。薄雾、远镜头下很难采到移动碎叶的细阴影。若单独切换某灯的体积阴影可定位闪烁，尝试降低该灯的体积散射贡献、改用更平滑的遮挡，或只给关键灯保留体积阴影。可先用 `0.25–0.35` 的 **Shelter Darkening** 做较稳定的静态林荫，不要当动态树影用。点光、聚光的体积阴影要实测开销。背光方向性调原生雾宿主的 **Scattering Distribution**，它不是雾区参数。

**俯视怎么调：** 先定真实机位，把 **View Distance** 留到刚能覆盖镜头（局部雾在远端上限前会淡出），增大 **Bank Size** 让雾团更舒展；若铺成一整片可降低 **Cloud Coverage**，用大号 **Density** 或 **Exclude** 分区留出自然空白。上下移动相机几米，主要雾团应该仍然可读。同样距离下，略厚的雾比极薄雾更易解析。新版默认材质打散周期性分布，并对远处薄层在更粗的深度采样范围做重构；原生雾体素、光照阴影和时间重投影仍有限制。确有需要时对比工程 `r.VolumetricFog.GridSizeZ`（深度）和 `r.VolumetricFog.GridPixelSize`（XY，越小越细）的开销；插件不改全局 CVar，工程级修改会影响其他雾和关卡。

### 贴地、顶棚和坡向流

| Details 参数 | 作用和增减方向 | 何时生效 |
| --- | --- | --- |
| **Conform to Terrain** · **Detailed Ground Collision** | 开启贴地就采碰撞，关闭时以 Actor 原点为平面。详细碰撞按网格三角面找真实地面/顶棚，适合简单碰撞凸包封住的室内。模型要挡住选中的通道。 | 重采地形 |
| **Terrain Trace Up / Down** · **Terrain Trace Channel** | 设置从雾区原点向上/下探测距离与地面通道。越大找到的面越远，也越易串层。可用地面专用通道避开道具、水面、树冠。 | 重采地形 |
| **Ground Search Height** · **Minimum Ground Clearance** | 向上找地面的步长，越大越粗。净空越大越容易排除紧窄夹层，`0` 关闭此检查。先保证原点在目标地面附近。 | 重采地形 |
| **Ceiling Search Range** · **Ceiling Trace Channel** · **Ceiling Fade Distance** | 范围越大能找到越高的顶棚；`0` 不探顶。顶棚底面要阻挡指定通道。淡出距离越大，雾在顶棚下消退越软。露天没有顶棚时看不到差异。 | 范围/通道：重采地形；淡出：有顶棚缓存时实时 |
| **Raised Surface Softness** · **Terrain Distribution Strength** | Softness 越高，局部凸起或台阶顶雾越淡。Distribution 越高越偏向低洼处；`0` 关闭额外分布权重。地形要有可用起伏。 | 重采地形 |
| **Volume Ground Subdivisions** · **Terrain Subdivisions** · **Terrain Max Edge Height** | 第一个是渲染地高/支撑网格（启用贴地且材质支持时 `64–128`）。第二个是游戏地面网格。Max Edge Height 用于判断后者的高度不连续，不是雾高上限。 | 重采地形；普通编辑器预览不用游戏地面网格 |
| **Enable Terrain Flow** · **Terrain Flow Speed** · **Max Terrain Flow Speed** | 只在 Play 让流场沿坡向下；速度越大下坡越快，上限限制陡坡。需要开启贴地且有可用斜坡，不改变地面的高度。 | Play；坡度改变后重采地形 |

**多层室内：** 每层用独立雾区，XY 尽量贴合房间。先摆对原点、限制射线范围，再调浓度和网格。上下层需要单独挖空时，用绑定目标雾区且限制 Z 的 Exclude 区。通过 Inspector 看 **Ground height** 和 **Ceiling gap**。地面缓存和房间调度不是墙体/Portal 遮挡系统；重叠的雾会叠加。

### 交互、性能与诊断

| Details 参数 | 作用和增减方向 | 何时生效 |
| --- | --- | --- |
| **Trail Recovery** · **Vortex Persistence** · **Density Recovery Half Life** | 越大，清雾尾迹、扰动速度、被搬移的基础雾量分别恢复得越慢；三项是不同曲线。 | Play |
| **Interaction Radius / Strength / Velocity Scale** · **Interaction Height** | 对新冲量的范围、清除与速度做缩放（`1` 不变，速度 `0` 不取消清除，但不再附带推流/涡流）。高度是发射点离支撑地面的容差，不是渲染雾高。 | Play，仅对新冲量 |
| **Swirl Visibility** · **Wake Definition** · **Character Wake Shape** | Swirl 越高风场越容易扭曲纹理。Wake 只在运动时增强卷边；成对解析尾涡需要 Fine Patches。Character Wake Shape 强化角色扫掠的前推和两侧涡，不等同于任意蓝图 Burst。 | Play |
| **Vortex Preservation** · **Diffusion** | 涡流保持越大旋涡越强，`0` 关闭额外约束。扩散越高流场越平滑，也可能抹掉细尾迹。 | Play |
| **Simulation Enabled** · **GPU Fluid Solver** · **Interpolate GPU Fluid Rendering** | 关闭模拟会暂停数据，不会隐藏雾。GPU 不支持时可回退 CPU，用 **Is GPU Fluid Solver Active** 核验。GPU 插值让步进更柔，有最多一个模拟步的延迟。 | Play；切换求解器/插值后重建 |
| **Simulation Resolution** · **Simulation Rate** · **GPU Pressure Iterations** | 每轴格数、每秒步数、GPU 压力迭代。越高开销越大，不等于增加原生体积雾 Z 切片。格数改后重建；频率/压力可由运行求解器读取，预设改动网格时仍会重建。 | Play |
| **Render Tiles Per Axis** | `1` 用单代理；调大可能减少离屏体积代理工作，也会增加代理与设置成本。需要材质的 `IGM_TileBounds`。不分割流体、不提采样质量，不控制普通编辑预览的分块。 | 重建雾区，Play |
| **Visibility Scheduling** · **Scheduling Mode** | 初次调外观或非玩家电影相机最好关闭。**Camera Visibility** 按本地玩家相机/距离选择 Full、Reduced 或 Dormant。**Player Room** 按本地角色所在楼层启用；空房可停渲染。 | Play |
| **Offscreen Simulation Hz** · **Warm Simulation Distance** · **Visibility Padding** | 仅 Camera Visibility。频率越高近处离屏更新越快；低频距离越大保持更新的区域越多；扩边越大越不易因转镜头切换。 | Play |
| **Room Activation Padding / Height** · **Visibility Grace Time** | 水平宽限越大越早唤醒，垂直高度越大越容易串层，尤其没有顶棚缓存时。宽限时间越大，离开后保持全速更久。 | Play；房间专用边距/高度需 Player Room |
| **Editor Volume Preview** · **Animate Editor Preview** · **Use Authored Mist Zones Only** | 前两项只控制编辑器显示和运动。第三项开启后需至少一块有效 Include 分区才有覆盖。 | 前两项仅编辑器；第三项 Play 时用分区缓存 |
| **Show Editor Visualization** · **Editor Debug View** · **Show Debug Labels** | 调试框、图形和文字，不改变雾的实际渲染。实时清除/流量诊断需要运行模拟。 | 编辑器/PIE 诊断，不是 Shipping 效果 |

## 3. 用分区控制哪里有雾

1. Lit 透视视口瞄准目标地面，选中雾区，在 **Mist | Preview and Zones** 点 **Include Zone**、**Exclude Zone**、**Wind Zone** 或 **Density Zone**。新分区会绑定当前雾区并被选中。手动摆放时，设 **Affected Area** 指定雾区；留空影响同世界里重叠的雾区。
2. 用 **Extent** 设置局部半尺寸（厘米）或缩放分区；分区支持缩放，与主雾区不同。用 **Elliptical Footprint** 获得圆润平面形状。**Edge Fade** 越大区内边缘过渡越宽，`0` 为硬边。多层时关闭 **Infinite Height** 并限制 Z。**Enabled** 开关该分区。
3. 在主体开启 **Use Authored Mist Zones Only**，雾只在 Include 范围出现；无有效 Include 就没有雾。要留道路、池面等空地，用 **Exclude Zone**，调大 **Coverage Strength** 并给过渡。重叠时排除优先。
4. **Density Zone → Mist Amount** 调局部消光，不改变雾厚，不新增覆盖。`0` 清掉这块的雾量、`1` 不变、`1.5` 加浓，范围 `0–3`；**Include Zone** 也能设此项。让 **Wind Zone** 绕 Z 旋转，箭头就是风向；用 **Wind Speed** 调快慢，`0` 止风，边缘与全局风混合。
5. 先在编辑器看落点和柔边。在运行时改变分区几何或启用状态后，对各个受影响的雾区 **Rebuild Exclusions**。想固定范围渐变雾量时，用分区的蓝图 **Mist Amount** Setter，它会排队更新。不要每帧重建几何边界。

<a name="blueprint-recipes"></a>
## 4. 蓝图接法示例

### 武器连续扫掠

在角色蓝图里新建第二个 **Interactive Mist Emitter**，挂到真实移动的武器组件/剑尖 Socket，不要挂在不会随剑动的胶囊上。关闭 **Use Owner Feet**、**Require Ground Contact** 和初始 **Emission Enabled**。可先用 **Radius = 85 cm**、**Strength = 1**、**Push Speed = 100 cm/s**、**Sweep Speed = 0**、**Swirl Speed = 260 cm/s**、**Reference Speed = 500 cm/s**。用 Anim Notify State 或角色里的成对开始/结束事件：

- 开始：取拥有者（AnimBP 可用 **Try Get Pawn Owner** 后 Cast 至角色类）→ 取 `WeaponMistEmitter` → **Set Mist Emission Enabled**。**Target = WeaponMistEmitter**，**Enabled = true**。
- 结束、取消或 Montage 中断时，对同一目标调用 **Set Mist Emission Enabled**，将 **Enabled** 设为 `false`，重置上一次扫掠位置。
- 完全没有反应时查挂点实际运动、**Minimum Speed**、发射范围与发射点高度。**Interaction Height** 只加到能让目标攻击作用到地面，高空的挥砍不一定要清掉地雾。

### 精确脚步、落点或玩法事件

- 脚的挂点各放一个发射器，关闭连续发射，在落地 Notify 执行 **Emit Mist Burst**，**Target = 对应脚的发射器**，**Strength Multiplier = 1**。取挂点位置需关闭 **Use Owner Feet**，并按目标地面设置探测距离和通道。启用 **Require Ground Contact** 时，Character 还必须由 Character Movement 判定为在地面上。空中命中可用已确认的命中点调用 **Disturb Ground Mist**。希望只有一条尾迹时，使用单一发射源。
- 玩法已有射线命中时：**Break Hit Result** 取 **Impact Point**，Make **Interactive Mist Impulse**。爆点 **Start** 与 **End** 都接该世界坐标，线状扫掠则接两个地点；**Radius = 100 cm**、**Strength = 0.8**、**Maintain Presence = false**、**Push Speed = 120 cm/s**、**Sweep Speed = 0**、**Swirl Speed = 60 cm/s**。从玩法世界获取 **Interactive Mist Subsystem**（World Subsystem），执行 **Disturb Ground Mist**，把结构接到 **Impulse**。**Return Value** 是接收冲量的区域数。只改某个雾区则对它调用 **Add Impulse**，返回布尔值。成功入队不保证肉眼可见，仍受地面、输入判定、调度和栅格预算限制。
- Strength 是清雾强度，Push 正值向外，Swirl 正负改变转向。**Maintain Presence** 只保持清除下限，不累积、不注入速度。试让半径跨过数个模拟格，避免单格尺度看不到扰动。

### 发射器参数速查

| 参数 | 调大、开启会怎样 |
| --- | --- |
| **Emission Enabled** · **Use Owner Feet** · **Require Ground Contact** | 分别开启自动连续发射、用 Character 胶囊脚点替代组件位置、在无有效地面接触时拒绝发射。互动在 Play 生效。 |
| **Ground Trace Distance / Channel** | 距离越大越能找到更低的面，也越易碰到错误楼层；尽量选择目标地面阻挡的通道。用于地面接触检测。 |
| **Radius** · **Strength** · **Push / Sweep / Swirl Speed** | 范围越广、清得越强；速度带方向，分别控制径向、扫掠向、旋转。雾区有对应缩放值。 |
| **Minimum Speed** · **Reference Speed** · **Teleport Distance** | 最低速度越大越不触发慢速发射；参考速度越大越难达到满强度；瞬移阈值越小越容易重置轨迹。 |
| **Idle Presence Strength** · **Foot Stride Width** · **Stride Length** | 脚点模式下分别控制静止清雾、左右踏步宽度、一步态周期距离。宽度 `0` 无额外横向偏移；精确脚步用 Socket Burst。 |

## 5. 调试和性能工作流

1. 先关调度，用默认材质、一个雾区、一盏可散射的灯复现。编辑器看 **Preview and Zones** 的状态，点 **Refresh Preview Terrain** 或 **Show Editor Visualization**。在 Play 用 **Is Volume Ready**、**Is GPU Fluid Solver Active**、**Get Effective Simulation Hz** 和 **Get Scheduling Reason**。**Get Maximum Visual Height** 是形态上限，不是实际渲染最高点。**Get Volume Ground Data At Location** 的 X/Y/Z/W 分别是地面 Z、支撑、地形权重、顶棚 Z；**Get Environment Visibility At Location** 的 `0` 表示遮蔽、`1` 表示开阔或无数据。
2. 从 **Mist | Debug → Open Multi-Area Inspector** 或控制台 `InteractiveMist.Debug.Open` 打开 Inspector。确认选对 Editor 或 PIE/Simulate 世界，再选雾区行。热图包含 **Density (2D proxy)**、**Clearance**、**Total speed**、**Interaction curl**、**Coverage**、**Ground height**、**Ceiling gap**、**Raised surface weight**。二维密度代理不含材质雾纹和光照。运行中的 PIE 可开 **Inject (PIE)** 拖拽扰动，按住 Shift 反转涡向。Inspector 的 **Clear Trails** 或区域的 **Clear Mist** 清的是扰动，不是基础雾。
3. 试 **Apply Performance Preset**（也可在雾区蓝图用同名节点接 **Preset**）。**Efficient** `96 / 20 Hz / 8`、**Balanced** `128 / 30 Hz / 12`、**High Motion** `192 / 45 Hz / 16`，依次为网格/频率/GPU 压力。检查渲染和游戏线程的真实开销。GPU 诊断是异步镜像，**Get Clearance At Location** 等 CPU 查询可能滞后；看镜像年龄。世界子系统 **Set GPU Readback Budget** 只管诊断回读，默认每帧 4 次、`0` 不限，大地图不要盲目取消上限。
4. 验过镜头切换、本地玩家和空房后再开调度。**Potentially Visible** 不含遮挡判定。代理分块、求解器工作量、原生体素画质是不同预算。用 `stat unit`、`stat gpu` 或 Unreal Insights 对比同一镜头路径；预热后测量，计入场景灯光与雾的共同成本。
5. 自定义材质时先复制默认 master，保留 Volume 域、`IGM_` 参数、地面/雾量/流场绑定、代理分块归属。插件更新不会改项目自定义材质。俯视重构以默认内置材质为准，旧材质可能仍重复、缺少某些灯光参数或不支持分块。表面雾回退另有参数，不能当作原生体积光照的替代品。

### 打包前的简短回归清单

- 普通编辑模式检查预览开关、风动、亮处和阴影、目标机位的地面与顶棚。
- Play 检查静止脚下、行走恢复、单次 Burst、模拟暂停；若开调度，分别试相邻房间及离屏切换。
- 在自己的目标烘焙包里验玩法与性能；编辑器通过不等于打包通过。
