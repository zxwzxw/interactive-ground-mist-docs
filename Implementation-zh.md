# 功能实现与修改方式

[English](Implementation-en.md) · [使用指南](Guide-zh.md) · [参数参考](Parameters-zh.md) · [进阶指南](Advanced-zh.md)

本页适用于 Unreal Engine 5.6、Win64 的 Interactive Ground Mist `1.2.9-volume`，使用英文编辑器标签及插件公开头文件中的名称。

## 功能定义

| 功能 | 控制的内容 |
| --- | --- |
| **Interactive Mist Volume Area** | 通过 Unreal 的原生 **Volumetric Fog** 管线绘制的局部雾层。雾区在世界 XY 上为正方形，以 **Area Size** 指定边长，以 Actor 原点为高度参照来选择对应楼层。用 **Area Size** 调整范围。 |
| **Interactive Ground Mist Area** | 可单独放置的表面雾，可绘制连续位移曲面或旧版叠层平面。该 Actor 使用表面雾材质及 **Apply Quality Preset**。要使用旧版叠层，关闭 **Runtime Viewport Mesh**，将 **Render Mode** 设为 **Legacy layered sheets** 后重建。表面渲染方式与 CPU/GPU 求解器是独立选项。 |
| **地面支撑和顶棚** | 通过碰撞采样取得地面高度、支撑度、地形浓度权重和顶棚高度。每个雾区在同一 XY 位置只有一个支撑层。叠层房间应在各自的楼层高度放置独立雾区。 |
| **覆盖率、雾量与厚度** | 覆盖率决定哪些地面可以有雾。局部雾量与 **Mist Density** 调节光学消光。**Layer Thickness** 调节地面之上的雾层形态，**Cloud Coverage** 则影响可见雾团的分布。 |
| **交互冲量** | 以世界坐标厘米定义的点或扫掠线段，可清开雾层并施加径向、沿扫掠方向或旋转速度。维持清雾模式给局部清雾值设定下限，保持速度场不受该冲量影响。 |
| **风、坡流和尾迹** | 全局风和局部风区驱动世界 XY 流动。坡流根据相邻地面高差提供下坡速度。移动冲量留下清雾与卷动尾迹，清雾值与扰动速度分别按各自的半衰期衰减。 |
| **编辑分区** | 开启仅在指定分区布雾时，**Include** 标记允许布雾的范围。**Exclude** 降低覆盖，**Wind** 沿 Actor 箭头方向混合局部风，**Density** 对局部雾量应用倍率。排除优先于包含。 |
| **调度** | **Camera Visibility** 可让近处离屏雾区降频，让远处离屏雾区休眠。**Player Room** 结合雾区边界与楼层高度检查本地玩家脚点，宽限期后隐藏无人房间。雾区可重叠，同一空间的两个活动体积可能叠加出更浓的雾。 |

## 地雾怎样生成和更新

1. **采样场景。** 开启贴地时，雾区通过碰撞构建地面缓存。关闭贴地时，地面用 Actor 原点高度的平面表示。体积雾还采样顶棚，并生成供材质采样的地面支撑纹理。模拟网格和体积渲染的地面缓存各有分辨率。让预期地面和顶棚阻挡相应查询通道，并让动态物体忽略地面查询。采样层受 Actor 原点、查询范围与并置几何影响。
2. **应用局部遮罩。** 雾区在地面场上采样启用的编辑分区与排除体积。**Use Authored Mist Zones Only** 要求存在有效的 Include 覆盖。失去地面支撑或被排除的网格会抑制雾。有限高度的分区会按照所采样的地面高度判断，因此在重叠区域用 **Affected Area** 指定要影响的楼层。
3. **路由扰动。** 脚点模式下 **Interactive Mist Emitter** 从 Character 的胶囊底部发射。武器或挂点可使用组件自身位置。连续移动在相邻采样位置之间扫掠，单次发射则提交一个点冲量。**Interactive Mist Subsystem** 将输入送到当前世界中符合条件的雾区。区域和高度检查、地面支撑、调度状态、队列容量及每步栅格预算共同影响可见效果。返回的接收区域数表示冲量已获准入队。
4. **推进二维模拟。** 活动雾区按固定时间步更新清雾值、XY 扰动速度和基础浓度。风与坡流搬运场数据，扩散使场更平滑，恢复与阻尼使扰动逐渐消退。CPU 模式在 CPU 推进后上传纹理。GPU 模式在支持 SM5 级别的渲染配置上，使用包含压力投影的计算着色器。GPU 资源不可用时插件可回退到 CPU。模拟表示近地面的 XY 运动，材质将其绘制成可见的三维形态。
5. **绘制体积。** 内置 Volume 材质采样地面、局部遮罩和当前场数据，然后应用高度、雾团形态、三维雾纹、色调与消光。Unreal 提供原生体积雾光照与阴影。**Auto Setup Fog** 可按需提供或临时启用仅服务局部雾的体积宿主。手动配置的场景雾宿主可用 **View Distance** 控制可见深度范围。CPU 求解时，体积表现同样依赖原生体积雾。

编辑器预览用场景和分区设置生成静止场，可开启动画风动。用 **Play** 或 **Simulate** 检查实际流场和调度。模拟与冲量在各自的渲染世界中运行。多人游戏若要各客户端看到同一次冲击，可通过项目自身的游戏事件在各客户端的世界提交对应冲量。

如果玩法在运行中改变雾区尺寸，可在制作关卡时按目标机位设置雾宿主的 **View Distance**。自动视距在雾区注册或注销时计算，**Rebuild Volume** 用于更新当前雾区资源。

## 修改已有雾区

在 World Outliner 中选中雾区实例，可修改单个摆放位置。为多处复用同一套参数，可创建以 **Interactive Mist Volume Area** 为父类的蓝图，设置 Class Defaults 后编译并保存。已有实例上的参数覆写可逐个检查。

| 改动 | 怎样生效 | 如何检查 |
| --- | --- | --- |
| 浓度、形态、雾团尺寸、颜色或全局风 | 在 **Mist \| Setup**、**Appearance**、**Lighting** 或 **Wind** 修改。内置材质会在更新时读取外观值。观看编辑器动画时打开视口 **Realtime**。 | 固定相机。降低 **Mist Density** 后局部雾变淡，雾高设置仍是原值。增加 **Layer Thickness** 则在高度上限内增厚雾层。 |
| 地面、顶棚、碰撞或流送几何 | 加载对应几何并确认碰撞响应。编辑器里点 **Refresh Preview Terrain**。运行中对雾区调用 **Rebuild Terrain**，重新采样并保留交互场。运行中首次启用 **Shelter Darkening** 也要重建地形缓存。 | 在 Multi-Area Inspector 查看 **Ground height** 和 **Ceiling gap**。重建后缓存应跟随新地面，并在预期顶棚下封顶。 |
| 分区几何、**Enabled**、模式、覆盖、局部风或仅在指定分区布雾 | 运行中改完后对每个受影响的雾区调用 **Rebuild Exclusions**。分区范围固定、只改雾量时，用蓝图 **Set Mist Amount**，由 setter 安排雾量刷新。 | 查询分区内的雾量、风速偏移或覆盖率。全强度 Exclude 分区应形成可见空隙，即使无角色经过。 |
| 尺寸、运行中的位置、网格分辨率、求解器、GPU 插值、渲染分块数量或材质 | 优先在 Play 前为关卡实例配置。若在运行时改动，调用 **Rebuild Volume** 重建资源，已有交互尾迹会清除。 | 查询 **Is Volume Ready**，测试一次新冲量，并通过 **Is GPU Fluid Solver Active** 确认实际求解器。 |
| 现有交互尾迹 | 对雾区调用 **Clear Mist**。若希望暂停推进并保留当前场状态，使用 **Simulation Enabled**。 | 调用 **Clear Mist** 后，交互尾迹与速度重置，基础雾层仍可见。 |

### 蓝图示例：让门洞里的雾随门开关

1. 选中雾区，从 **Mist | Preview and Zones → Density Zone** 新建分区。将分区覆盖门洞并把 **Affected Area** 设为主雾区，**Mist Amount** 从 `1` 开始。在管理开门逻辑的蓝图中保存该分区的对象引用。
2. 开门事件的执行线接到 **Set Mist Amount**，目标接分区引用，雾量填 `0`。关门事件用同一目标，雾量填 `1`。将 **Edge Fade** 设为大于 `0`，让分区边界内侧渐变过渡。
3. 在 Play 中，从主雾区调用 **Get Authored Mist Amount At Location**。如果该处只有这一个雾量分区，分区内部的采样值会随开门向 `0` 变化，关门时回到 `1`，周围雾区保持原设置。若门还带动分区 Actor 移动，移动后用 **Rebuild Exclusions** 刷新区缓存。

挥砍和命中等用法见 [进阶指南的蓝图接法示例](Advanced-zh.md#blueprint-recipes)。

### 修改体积材质

1. 打开 **Show Plugin Content**，在插件的 **Materials → Volume** 找到 `M_IGM_InteractiveVolumeNatural01`。如需改图，把它复制到项目 Content 下，保留 **Material Domain = Volume**。在雾区 **Mist | Lighting** 的高级设置中，将复制出的材质或其材质实例填到 **Volume Material**。
2. 保留所需的 `IGM_` 参数名、类型和材质连线。Actor 会创建并更新自己的动态材质实例，给 `IGM_Field` 传交互场，给 `IGM_Ground` 传地面／顶棚数据，给 `IGM_DetailFlow` 传细节流动场，并在存在绑定数据时给 `IGM_LocalWind` 传组合后的编辑分区数据。依赖内置光照功能或多个渲染分块时，分别保留对应光照绑定及 `IGM_TileBounds`。先用一个分块检查自定义材质。
3. 固定相机、光照与雾区设置，对照同一地面边缘和顶棚上的形态，并在 Play 中测试走过后清雾与恢复，再开启计划使用的分块或调度。在 Play 中通过 C++ 更换材质后调用 **Rebuild Volume**。蓝图可读取 **Volume Material**，并在 Class Defaults 中指定它。

### 通过 C++ 扩展

在项目模块 `.Build.cs` 的依赖项中加入 `InteractiveGroundMist`。只有 `.cpp` 等实现文件引用插件时使用私有依赖，项目公开头文件暴露插件类型时使用公开依赖。声明在安装插件的 `Source/InteractiveGroundMist/Public` 目录中。

| 头文件 | 接入入口 |
| --- | --- |
| `InteractiveMistTypes.h` | `FInteractiveMistImpulse` 包含世界坐标 **Start**、**End**、**Radius**、**Strength**、维持清雾模式以及带正负号的速度值。起点与终点相同即为点冲量。 |
| `InteractiveMistSubsystem.h` | 在游戏 `UWorld` 上用 `GetSubsystem<UInteractiveMistSubsystem>()` 获取 `UInteractiveMistSubsystem`。通过 `DisturbMist` 路由冲量，或用 `SetGpuReadbackBudget` 设置当前世界每帧的诊断拷贝预算。 |
| `InteractiveMistEmitterComponent.h` | `UInteractiveMistEmitterComponent`。用 `SetEmissionEnabled` 在交互窗口开关时重置连续扫掠历史，或用 `EmitBurst` 在配置的发射点提交一次冲量并读取接收的雾区数。 |
| `InteractiveGroundMistArea.h` | `AInteractiveGroundMistArea`。用 `AddImpulse` 向单个雾区投递，返回是否已入队。体积雾 Actor 继承基础重建、清除与查询接口。 |
| `InteractiveMistVolumeArea.h` | `AInteractiveMistVolumeArea`。包含 `RebuildVolume`、`ApplyPerformancePreset`、体积资源就绪检查、地面与流场查询和调度诊断。扩展原生体积雾时使用它或以它为父类的蓝图。 |
| `InteractiveMistAuthoringVolume.h` · `InteractiveMistExclusionVolume.h` | 通用编辑分区提供模式、边界、风和雾量的 setter 或属性；也可用独立的 Exclusion Volume 提供专门的覆盖遮罩。 |

在雾区的 Play 初始化之后，从游戏线程调用交互接口。已有命中坐标时可直接提交冲量，运动位置来自组件、胶囊或挂点时可选用发射器。Runtime 模块负责运行时配置和着色器，Editor 模块提供 Details 面板与诊断工具。项目游戏代码依赖 Runtime 模块即可。

## 读懂诊断结果

| 要确认的问题 | 查询入口 |
| --- | --- |
| 体积资源是否就绪，模拟是否在更新？ | **Is Volume Ready**、**Get Effective Simulation Hz**、**Get Simulation Activity**、**Get Scheduling Reason**。资源就绪后，实际画面还取决于局部浓度、场景光照和相机是否在有效雾距内。 |
| 冲量影响了本地场的哪部分？ | **Get Clearance At Location**（`0` 未清除，`1` 全清）、**Get Interaction Velocity At Location**（世界 XY 厘米/秒）、**Get Terrain Flow At Location**，以及编辑分区的覆盖、雾量与风查询。**Get Mist Density At Location** 采样基础浓度与覆盖率的乘积，位于材质细节和交互清雾之前。 |
| 采样了哪些地面与遮蔽信息？ | **Get Volume Ground Data At Location** 的 X 为世界地面 Z，Y 为支撑度，Z 为地形浓度权重，有顶棚采样时 W 为对应的世界顶棚 Z。**Get Environment Visibility At Location** 中 `0` 为遮蔽，`1` 为开阔或暂无数据。 |
| 是否有输入丢弃或 GPU 诊断延迟？ | 看 **Get Dropped Impulse Count**、**Get Dropped Raster Impulse Count** 和 **Get GPU Diagnostic Readback Age**。GPU 查询从异步 CPU 镜像读取，样本年龄为 `-1` 时没有当前样本。**Set GPU Readback Budget** 默认每帧最多 `4` 次诊断拷贝，`0` 为不限。 |
| 有多少体积渲染代理？ | **Get Active Render Tile Count** 统计活动代理。**Get Potentially Visible Tile Count** 根据视野与雾距估算，`-1` 表示未检查。实际绘制调用或 GPU 耗时可通过 Unreal profiler 测量。 |

在编辑器里打开 **Mist | Debug → Open Multi-Area Inspector**，也可执行 `InteractiveMist.Debug.Open`。选中对应世界与雾区。覆盖率和地面热力图展示缓存输入，密度热力图展示二维场的近似。可以在 PIE 中测试清雾与尾迹，对照场数据和实际画面。
