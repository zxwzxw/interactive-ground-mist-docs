# Interactive Ground Mist · User Guide

**Plugin version / 插件版本** · `1.2.9-volume` for Unreal Engine 5.6

**Verified editor setup** · Unreal Engine 5.6.1, Windows (Win64), DirectX 12 / SM6, desktop deferred renderer.

Use the UE 5.6 plugin package with the guides below. The source package includes a placeable mist Blueprint. The first walkthrough uses your own test level.

以下指南适用于 UE 5.6 版插件。源码包内提供可放置的雾区蓝图，首次测试可用自己的关卡。

| English | 简体中文 |
| --- | --- |
| [User guide — installation, first setup, packaging, and troubleshooting](Guide-en.md) | [使用指南 · 安装、首次接入、打包与排查](Guide-zh.md) |
| [Features, implementation, and customization](Implementation-en.md) | [功能定义、实现原理与修改方式](Implementation-zh.md) |
| [Parameter reference — defaults, units, ranges, and when changes take effect](Parameters-en.md) | [参数参考 · 默认值、单位、范围与生效方式](Parameters-zh.md) |
| [Getting started — your first mist area and interactive character](Beginner-en.md) | [新手教程 · 从安装到第一个可互动雾区](Beginner-zh.md) |
| [Advanced guide — lighting, zones, Blueprint recipes, and performance](Advanced-en.md) | [进阶指南 · 光照、分区、蓝图和性能](Advanced-zh.md) |

**What's new:** editor volume preview can supply a temporary fog host without editing the level. The bundled Volume material breaks up repeating banks and keeps thin mist more readable from overhead. **Detail Size** now uses the same range in both appearance modes. Editor UI labels are English; hover for Chinese and English tooltips.

**此次更新：** 编辑器可临时提供体积雾宿主，无需修改关卡；内置 Volume 材质打散重复雾团，减少高处俯视时的薄雾条带。两种雾形的 **Detail Size** 采用同一范围。界面为英文，提示为中英双语。

Copyright © 2026 odysseyzjh. All Rights Reserved.
