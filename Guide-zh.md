# Interactive Ground Mist · UE 5.6 使用指南

[English](Guide-en.md) · [文档目录](README.md) · [功能与修改](Implementation-zh.md) · [参数参考](Parameters-zh.md)

本指南适用于 **Interactive Ground Mist `1.2.9-volume`** 的 UE 5.6 版。随包提供可放入关卡的 `BP_InteractiveMistVolumeArea`、内置体积材质、旧版 Surface 材质及其纹理。你可以在自己的地图里让低空雾贴地分布，并让角色、武器或玩法事件在雾中留下局部空隙。用第三人称模板即可完成下方测试。

## 安装前确认

| 项目 | UE 5.6 版本 |
| --- | --- |
| 插件描述文件 | `VersionName = 1.2.9-volume`，`EngineVersion = 5.6.0` |
| 已验证的编辑器环境 | UE 5.6.1，Windows Win64，DirectX 12 / SM6，桌面延迟渲染 |
| UE 依赖 | `Procedural Mesh Component`，随引擎提供。Volume 模式使用 UE 原生 **Volumetric Fog** |
| UE 5.6 Fab 源码包内容 | `Source`、`Shaders`、`Content`、`Resources` 和 `.uplugin`。示例从自建关卡开始 |
| 构建环境 | 源码包需要匹配 UE 5.6 的 C++ 工具链。Visual Studio 2022 安装 **Game development with C++**，并按 UE 5.6 要求启用 MSVC 和 Windows SDK |

在项目 **Rendering** 设置中确认走桌面延迟渲染。Windows 平台使用 **DirectX 12** 并启用 **SM6**，修改 RHI 后重启编辑器。准备检查 Volume 渲染时，将 **Engine Scalability Settings → Shadows** 设为 **High** 或更高。其他 RHI、移动端、VR 与 Shipping 运行需要在目标工程中验证。

<a name="install"></a>
## 安装源码包或预编译包

1. 关闭项目的 Unreal Editor。解压 UE 5.6 包，复制最内层的 `InteractiveGroundMist` 文件夹到项目的 `Plugins` 目录，检查最终路径为 `<Project>/Plugins/InteractiveGroundMist/InteractiveGroundMist.uplugin`。项目级安装时，用这一份作为当前 UE 实例加载的插件副本。保留源码包的 `Shaders` 和 `Content`。
2. **Fab 源码包。** 如果项目已经有 C++ Target，从 `.uproject` 生成 Visual Studio 项目文件，打开生成的解决方案，选择 **Development Editor / Win64**，构建项目的 Editor Target。如果项目是纯蓝图工程，可在复制插件前使用 **Tools → New C++ Class** 添加一个空的 C++ 类以生成本地 Target，或先在匹配的引擎上用 `RunUAT BuildPlugin` 构建插件。
3. **已编译的包。** 如果拿到与当前 UE 构建匹配的预编译插件，安装时保留 `Binaries`，然后直接打开 `.uproject`。出现 **Missing Modules** 时，检查 `.uproject` 使用的引擎、二进制构建是否匹配，以及项目和 Engine 内是否安装了重复副本。使用源码时，优先查看 Visual Studio 构建输出中的第一处错误。
4. 在 **Edit → Plugins** 启用 **Interactive Ground Mist**，保留 **Procedural Mesh Component**，按提示重启。打开 Content Browser 的 **Settings → Show Plugin Content**，在 **Interactive Ground Mist Content → Blueprints** 中找到 `BP_InteractiveMistVolumeArea`。

如需单独构建手上的 UE 5.6 源码包，在 PowerShell 里替换以下三个路径。`-Package` 使用源码目录之外的专用输出目录，成功后可用该输出做安装测试。

```powershell
$engine = 'C:\Path\To\UE_5.6'
$plugin = 'C:\Path\To\InteractiveGroundMist\InteractiveGroundMist.uplugin'
$output = 'C:\Path\To\BuildOutput\InteractiveGroundMist'
& "$engine\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin "-Plugin=$plugin" "-Package=$output" -TargetPlatforms=Win64 -Rocket
```

这条命令已用 UE 5.6.1（CL 44394996）、MSVC 14.38 和 Windows SDK 10.0.22621.0 验证。UE 5.6 源码包通过了 Win64 Editor Development、Game Development 和 Game Shipping 编译。构建和插件加载之后，用下方的关卡流程检查材质着色器和运行时模块，再用独立运行步骤验证你的工程和渲染结果。

## 从空白测试场景到第一个脚步尾迹

1. 打开 **Third Person** 模板地图，找一块阻挡 `Visibility` 的地面。也可以在空白关卡放一块 **BlockAll** 地板和一盏有体积散射的 **Directional Light**。
2. 拖 `BP_InteractiveMistVolumeArea` 进关卡，Actor 原点对准目标楼层。选中此 Actor，在 **Mist | Setup** 试设 **Area Size = 2000 cm**、**Mist Density = 0.75**、**Layer Thickness = 0.45**。`Area Size` 是正方形全宽。用它编辑 XY 尺寸，原点用 Actor 的位置调整。
3. 在 **Mist | Preview and Zones** 打开 **Editor Volume Preview** 和 **Auto Setup Fog**。选择 **Perspective → Lit**，开启 **Fog** 和 **Volumetric Fog** 显示。把相机移到离地几米斜看地面。将 **Mist Density** 临时设为 `0` 再恢复，确认局部雾随它变化。要在编辑器里观察漂移，开启 **Animate Editor Preview** 和视口 **Realtime**。
4. 打开项目实际控制的 Character 蓝图，**Components → Add → Interactive Mist Emitter**。用模板测试时开启 **Emission Enabled**、**Use Owner Feet**、**Require Ground Contact**，先设 **Radius = 65 cm**、**Strength = 1**。在关卡雾区确认 **Simulation Enabled** 打开，且 **Visibility Scheduling** 关闭以便排查。
5. **Compile**、**Save** 并 **Play**。走过有雾的地面，观察角色附近的雾被拨开，角色离开后尾迹回填。尾迹太窄时先试 **Radius = 110 cm**。冲量较弱时，确认脚点和雾区落在同一层、发射器射线击中目标地面，且 **Interaction Height** 覆盖发射高度。

自带关卡雾时，可以用原生 **Exponential Height Fog** 作为宿主。编辑器预览、原生体积雾、游戏模拟与角色发射器分别有自己的开关。更细的首次接入步骤见 [新手教程](Beginner-zh.md)。

## 按使用目标查阅

| 目标 | 从这里开始 |
| --- | --- |
| 调浓淡、高度、雾团形状或风 | 用 **Mist Density**、**Layer Thickness**、**Cloud Coverage**、**Bank Size** 和 **Wind**，查看 [参数参考](Parameters-zh.md) |
| 让雾贴地、避开门口或按房间控制 | 调整地面采样与 Z 范围，再用 **Include / Exclude / Density / Wind Zone** 局部处理，见 [进阶指南](Advanced-zh.md) |
| 将一击或脚步绑定到精确的动画时间 | 用 **Emit Mist Burst** 或由命中点构造 **Interactive Mist Impulse**，见 [蓝图接线示例](Advanced-zh.md#blueprint-recipes) |
| 维护自定义外观、脚本控制或 C++ 集成 | 选择编辑器属性、蓝图 API、材质或 C++ 入口，见 [功能与修改](Implementation-zh.md) |

## 打包与独立运行检查

1. 保存关卡、角色和任何派生蓝图或材质。把测试地图加入打包地图列表，或将其设为 **Game Default Map**。用关卡 Actor 或项目蓝图引用实际使用的雾区蓝图和材质。项目使用额外的动态加载资产时，确认它们属于 Cook 范围。
2. 先从 **Platforms → Windows** 打一个 **Development** 包。检查 Output Log 中的 UnrealBuildTool、ShaderCompileWorker 和 Cook 错误，以及是否有插件模块或插件资源加载失败。解决构建日志中最先出现的问题，再重复打包。
3. 启动打包后的程序，用相同机位检查有光的地面是否能看到雾，再走过雾区检查清雾和恢复。用 `-log` 查看 Development 日志，可搜索 `IGM_VOLUME_READY`、`IGM_VOLUME_NOT_READY` 和 `IGM_VOLUME_FAILED`。`IGM_VOLUME_READY` 表示资源初始化信息，画面仍需用实际机位验证。
4. 如果生产项目使用多个楼层、自定义材质、相机切换或可见性调度，用项目真实关卡重复测试。使用 **Is GPU Fluid Solver Active** 确认实际的求解器路径，并验证目标画质级别的体积雾显示。使用自己的目标配置再检查 Shipping。

| 症状 | 首先检查 |
| --- | --- |
| 编辑器找不到插件或提示 Missing Modules | 插件路径嵌套、重复副本、UE 版本、Win64 构建日志。 |
| 插件能加载，关卡里只有背景雾 | **Perspective / Lit**、雾显示、High Shadows、雾宿主的 **View Distance**、灯光的 **Volumetric Scattering Intensity**、内置材质。 |
| 编辑器有雾，打包后没有 | 包是否启动了同一张地图，打包后的 RHI 和画质，关卡是否引用目标雾区和材质，运行日志是否有模块、材质或着色器错误。 |
| 角色走过时雾不动 | 测试是否在 **Play** 中，当前 Pawn 是否有启用的发射器，再排查地面通道、雾区高度、覆盖和调度。 |
