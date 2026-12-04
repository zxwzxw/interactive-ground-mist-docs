# Interactive Ground Mist 新手教程

[English](Beginner-en.md) · [进阶指南](Advanced-zh.md) · [文档目录](README.md)

适用于 `1.2.9-volume`。本教程带你在编辑器里先看到雾，再让自己的角色走过时清开雾。文中保留英文界面名，便于搜索。UE 默认长度单位为厘米：`100 cm = 1 m`。

## 1. 安装并启用

使用 UE 5.6 Fab 源码包时，按 [源码构建与安装步骤](Guide-zh.md#install) 操作。

1. 使用与引擎匹配的 Win64 插件包。本次验证环境为 **UE 5.6.1、Windows、DX12 / SM6、桌面延迟渲染**；不要据此假定其他版本和渲染路径兼容。
2. 安装到工程时，先关闭编辑器，把完整的 `InteractiveGroundMist` 文件夹放入 `YourProject/Plugins/`。`.uplugin` 应直接位于插件文件夹中。若已安装到引擎，不要再在工程里放第二份。纯蓝图工程使用预编译包时，要保留 `Binaries`；只有源码的包需要匹配的 Unreal C++ 工具链并构建。
3. 打开 **Edit → Plugins**，启用 **Interactive Ground Mist**，按提示重启。保留它依赖的 **Procedural Mesh Component**。文档仓库不是插件下载地址。
4. 在 Content Browser 设置中开启 **Show Plugin Content**，在 **Interactive Ground Mist Content → Blueprints** 找到 `BP_InteractiveMistVolumeArea`。本教程用它，不用旧的表面雾类 **Interactive Ground Mist Area**。

## 2. 先看到雾，不用点 Play

1. 在 Third Person 模板或有光照的地图里，找一块会阻挡 `Visibility` 射线的地面，把 `BP_InteractiveMistVolumeArea` 拉进去。Actor 原点放在目标楼层附近，不要放在屋顶或远高于地面。空白测试关卡可先放一块 **BlockAll** 地板和一盏 Directional Light。
2. 在 World Outliner 选择整个雾区 Actor。展开 **Mist | Setup**，试填 **Area Size = 2000 cm**、**Mist Density = 0.75**、**Layer Thickness = 0.45**。**Area Size** 是正方形全宽；用这个字段调面积，不要缩放 Actor；旋转 Actor 也不会旋转雾区 XY 正方形。
3. 展开 **Mist | Preview and Zones**，开启 **Editor Volume Preview** 和 **Auto Setup Fog**。使用 **Perspective → Lit** 视口，保留 **Fog** 和 **Volumetric Fog** 显示。如果提示画质关闭了体积雾，先把 **Settings → Engine Scalability Settings → Shadows** 调到 **High** 或以上，再检查工程覆盖项。
4. 把视口相机移到离地几米、可斜看地面的位置，等预览更新。把 **Mist Density** 从 `0` 改回 `0.75`，可确认眼前看到的是插件地雾而不是场景背景雾。要看风动，开启 **Animate Editor Preview**，点面板上的 **Enable Realtime**（显示时）或打开视口菜单里的 **Realtime**。
5. 从自然的贴地雾起步：**Mist Tint** 设白色、**Scattering Strength = 1**、**Emissive Fill = 0**，至少有一盏灯的 **Volumetric Scattering Intensity** 大于零。**Mist Density** 调浓淡、**Layer Thickness** 调高低、**Cloud Coverage** 调地面覆盖比例、**Bank Size** 调团块大小。想要碎雾再开 **Use Fine Patches**。每次只动一个参数，更容易看差异。

**编辑器能预览什么？** 雾材质、高度、地面和顶棚、分区、光照与可选风动。不会在普通编辑视口运行游戏流体、脚步、武器尾迹、地形方向流动或房间调度。角色输入用 **Play** 测；运行时参数可以用 **Simulate** 或 **Play** 检查。**Animate Editor Preview** 与 **Simulation Enabled** 不是同一个开关。

### 一定要自己加 Exponential Height Fog 吗？

第一次测试不需要，保留 **Auto Setup Fog** 即可。没有可用原生体积雾时，插件可以临时提供宿主，不会打开全场景的体积雾幕，也不会把改动保存到编辑器里的高度雾 Actor。自动距离由同一世界里参与设置的最大雾区决定，有范围上限。若已存在可用的 **Exponential Height Fog**，保留它的 **View Distance** 和全局体积雾设置。条件允许时，关卡里只留一个启用的高度雾宿主。

若自己配置，选中 **Exponential Height Fog → Volumetric Fog** 并开启，给 **View Distance** 一个适合目标机位的正值；局部雾在到达最大距离前就会淡出。如果只要插件地雾、不想全场景起体积雾幕，让宿主本身保有非零的高度雾密度和不透明度，但把体积雾的 **Extinction Scale** 和 **Emissive** 调为零。这不等同于去掉独立的非体积高度雾。极薄雾要拉远前先看[光照与俯视](Advanced-zh.md#lighting-and-overhead-views)。

## 3. 让角色走过时把雾清开

1. 打开**玩家实际控制的角色蓝图**。不确定时查 **World Settings → GameMode Override**、GameMode 的 **Default Pawn Class**，或已摆放 Pawn 上的 **Auto Possess Player**。
2. 在角色蓝图的 **Components** 面板点 **Add**，搜索并添加 **Interactive Mist Emitter**。普通行走 Character 先开启 **Emission Enabled**、**Use Owner Feet**、**Require Ground Contact**，保持 **Radius = 65 cm**、**Strength = 1** 和其余默认运动参数。脚点模式取 Character 胶囊底部；这套接法不需要骨骼名、挂点或 Event Graph 连线。
3. **Compile**、**Save**，按 **Play**，走过有雾的地面。斜看地面，观察清雾空隙及恢复。默认静止时脚下也能保持一个空隙；只有希望走过的空隙保留更久时，才把雾区的 **Trail Recovery** 调大。
4. 尾迹不明显时，暂试 **Radius = 110 cm**、**Strength = 1**。检查 **Simulation Enabled**，确认角色走的地方真的有雾；确认发射器地面射线打在同一层地上，且雾区的 **Interaction Height** 包含发射点。要和左、右脚落地帧精确同步，看进阶指南的脚点 Burst 做法。

## 4. 常见情况

| 现象 | 优先检查 |
| --- | --- |
| 找不到蓝图 | 启用匹配版本插件、重启并开启 **Show Plugin Content**。若提示 “Missing Modules”，需要对应引擎的包或重新编译；只复制 Content 不会安装原生模块。 |
| 预览提示就绪但画面没雾 | 切回 Lit 透视视口，打开雾显示、靠近地面，检查灯光、**Mist Density** 和默认材质 `M_IGM_InteractiveVolumeNatural01`。没有启用的 **Include Zone** 时，关闭 **Use Authored Mist Zones Only**。就绪不保证有光照或覆盖。 |
| 改了地面、载入新地形 | World Partition 要加载雾区以及地形/网格单元，地面碰撞要阻挡所选通道；点 **Refresh Preview Terrain**，Play 中调用 **Rebuild Terrain**。 |
| 雾在屋顶或串层 | 原点移到目标楼层，收窄 **Terrain Trace Up / Down**，改用合适的碰撞通道。封闭凸包可能需要 **Detailed Ground Collision**。多层楼用每层独立雾区。 |
| 看得见雾但没风动 | 同时开启 **Animate Editor Preview** 和视口 **Realtime**。**Wind** 很小或 **Patch Evolution = 0** 时变化不明显。地形流、脚步和武器尾迹要进 Play/Simulate 看。 |
| 拉高后消失或出现条带 | 先看宿主 **View Distance**，不要先堆 **Mist Density**。用刚好覆盖目标镜头的距离；极薄雾仍可能欠采样，试略加厚并单独调俯视镜头。 |
| 角色不能清雾 | 确认真实受控角色有启用的发射器、有地面与雾、模拟开着，发射点在范围内且接近地面。排查时先关闭 **Visibility Scheduling**。发射器不会清除关卡本身的全局高度雾。 |

排除区、局部风、武器和蓝图接入以及性能检查见 [进阶指南](Advanced-zh.md)。原生默认值和单位见 [参数参考](Parameters-zh.md)。
