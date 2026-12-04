# Interactive Ground Mist · UE 5.6 User Guide

[简体中文](Guide-zh.md) · [Guide index](README.md) · [Features and customization](Implementation-en.md) · [Parameter reference](Parameters-en.md)

This guide covers the UE 5.6 edition of **Interactive Ground Mist `1.2.9-volume`**. The package includes the placeable `BP_InteractiveMistVolumeArea`, the built-in volume material, legacy Surface materials, and their textures. You can lay out low mist across your own terrain and let characters, weapons, and gameplay events clear local gaps. The Third Person template is enough to run the test below.

## Before installation

| Item | UE 5.6 edition |
| --- | --- |
| Plugin descriptor | `VersionName = 1.2.9-volume`, `EngineVersion = 5.6.0` |
| Verified editor setup | UE 5.6.1, Windows Win64, DirectX 12 / SM6, desktop deferred renderer |
| Unreal Engine dependencies | `Procedural Mesh Component`, included with the engine. Volume mode uses Unreal Engine's native **Volumetric Fog** |
| UE 5.6 Fab source package | `Source`, `Shaders`, `Content`, `Resources`, and the `.uplugin` descriptor. Follow the example in your own test level |
| Build tools | The source package requires a C++ toolchain for UE 5.6. Install **Game development with C++** in Visual Studio 2022 with the MSVC tools and Windows SDK required by UE 5.6 |

Confirm the project uses the desktop deferred renderer. Use **DirectX 12** and **SM6** in the Windows settings and restart the editor after changing the RHI. Set **Engine Scalability Settings → Shadows** to **High** or above for Volume rendering. Verify other RHIs, mobile, VR, and Shipping behavior in the target project.

<a name="install"></a>
## Install from source or precompiled binaries

1. Close Unreal Editor. Extract the UE 5.6 package and copy the inner `InteractiveGroundMist` folder into the project's `Plugins` directory. The descriptor should be at `<Project>/Plugins/InteractiveGroundMist/InteractiveGroundMist.uplugin`. For a project-level install, use this copy for the current Unreal instance. Keep `Shaders` and `Content` with the source package.
2. **Fab source package.** If the project has a C++ target, generate Visual Studio project files from the `.uproject`. Open the generated solution, select **Development Editor / Win64**, and build the project's Editor target. For a Blueprint-only project, use **Tools → New C++ Class** to add an empty class before copying the plugin to create a local target, or build the plugin first with `RunUAT BuildPlugin` from the matching engine.
3. **Precompiled package.** If you have a precompiled plugin for your exact Unreal build, keep `Binaries` and open the `.uproject`. For **Missing Modules**, check the engine assigned to the project, the binary build match, and duplicate project and Engine installations. For a source build, start with the first error in the Visual Studio build output.
4. In **Edit → Plugins**, enable **Interactive Ground Mist**, keep **Procedural Mesh Component** enabled, and restart when prompted. Use **Settings → Show Plugin Content** in the Content Browser and find `BP_InteractiveMistVolumeArea` under **Interactive Ground Mist Content → Blueprints**.

To build the UE 5.6 source package separately, replace all three paths in PowerShell. Use a dedicated `-Package` directory outside the plugin source folder. You can install the output for testing after the build succeeds.

```powershell
$engine = 'C:\Path\To\UE_5.6'
$plugin = 'C:\Path\To\InteractiveGroundMist\InteractiveGroundMist.uplugin'
$output = 'C:\Path\To\BuildOutput\InteractiveGroundMist'
& "$engine\Engine\Build\BatchFiles\RunUAT.bat" BuildPlugin "-Plugin=$plugin" "-Package=$output" -TargetPlatforms=Win64 -Rocket
```

This command was verified on UE 5.6.1 (CL 44394996) with MSVC 14.38 and Windows SDK 10.0.22621.0. The UE 5.6 source package compiled for Win64 Editor Development, Game Development, and Game Shipping. Once the build and plugin load succeed, run the level test below to check the material shaders and runtime module. Use the standalone checks to verify your cooked project and rendered result.

## From a test level to a visible walking trail

1. Open a **Third Person** template map and use a floor that blocks `Visibility`. For an empty level, add a **BlockAll** floor and a **Directional Light** with volumetric scattering.
2. Place `BP_InteractiveMistVolumeArea` with its origin near the target floor. Select it and try **Area Size = 2000 cm**, **Mist Density = 0.75**, and **Layer Thickness = 0.45** under **Mist | Setup**. `Area Size` is the full width of the square. Edit this value for XY size and the Actor location for the origin.
3. In **Mist | Preview and Zones**, enable **Editor Volume Preview** and **Auto Setup Fog**. Use **Perspective → Lit** and enable the **Fog** and **Volumetric Fog** show flags. Put the camera a few meters up at an angle to the floor. Set **Mist Density** to `0` temporarily, then restore it and confirm that the local mist follows the change. For visible drift in the editor, enable **Animate Editor Preview** and viewport **Realtime**.
4. Open the Character Blueprint that the project actually possesses. Choose **Components → Add → Interactive Mist Emitter**. For the template test, enable **Emission Enabled**, **Use Owner Feet**, and **Require Ground Contact**. Start at **Radius = 65 cm** and **Strength = 1**. On the level's mist area, enable **Simulation Enabled** and leave **Visibility Scheduling** off while troubleshooting.
5. **Compile**, **Save**, and **Play**. Walk through the fog and look for an opening around the character that fills in after the character moves away. If the trail is too narrow, try **Radius = 110 cm**. If you get little response, make sure the emitter and the fog use the same floor, that the ground trace hits it, and that **Interaction Height** reaches the emission point.

For a level with its own fog, you can use the native **Exponential Height Fog** as the host. Editor preview, native Volumetric Fog, gameplay simulation, and emitter activity each have their own switches. See the [getting-started tutorial](Beginner-en.md) for a more detailed first setup.

## Find the workflow for your goal

| Goal | Start here |
| --- | --- |
| Change fog amount, height, bank shape, or wind | Use **Mist Density**, **Layer Thickness**, **Cloud Coverage**, **Bank Size**, and **Wind**. See the [parameter reference](Parameters-en.md) |
| Follow terrain, clear a doorway, or control rooms independently | Set floor sampling and vertical bounds, then use **Include / Exclude / Density / Wind Zone** for local controls. See the [advanced guide](Advanced-en.md) |
| Time an impact or footstep to an exact animation frame | Use **Emit Mist Burst** or make an **Interactive Mist Impulse** from a hit point. See the [Blueprint recipes](Advanced-en.md#blueprint-recipes) |
| Maintain a custom look, scripted control, or C++ integration | Choose the authoring, Blueprint API, material, or C++ entry point. See [features and customization](Implementation-en.md) |

## Package and test standalone

1. Save the level, character, and any derived Blueprints or materials. Add the test level to the packaging map list or set it as the **Game Default Map**. Reference the mist Blueprint and materials you intend to use through level Actors or project Blueprints. Confirm that any additional assets your project loads dynamically are in the cook scope.
2. Build a Windows **Development** package from **Platforms → Windows**. Check the Output Log for UnrealBuildTool, ShaderCompileWorker, and cook errors, including failures to load plugin modules or assets. Address the first build error before retrying.
3. Start the packaged game at the same camera position. Check that the lit floor has fog, then walk through it and check clearance and recovery. Use `-log` for Development logs and look for `IGM_VOLUME_READY`, `IGM_VOLUME_NOT_READY`, or `IGM_VOLUME_FAILED`. `IGM_VOLUME_READY` records resource initialization. Confirm the rendered result with the actual camera.
4. If the production project uses stacked floors, custom materials, camera cuts, or visibility scheduling, repeat the test in the real level. Use **Is GPU Fluid Solver Active** to confirm the solver path, and check Volumetric Fog at the intended quality level. Test Shipping separately with your target settings.

| Symptom | First checks |
| --- | --- |
| Plugin missing or Missing Modules | Plugin-folder nesting, duplicate installs, UE version, and the Win64 build log. |
| Plugin loads but only global fog shows | **Perspective / Lit**, fog show flags, High Shadows, fog host **View Distance**, the light's **Volumetric Scattering Intensity**, and the built-in material. |
| Fog renders in the editor but disappears in the package | Startup map, packaged RHI and quality, references to the mist area and material, and runtime logs for module, material, or shader failures. |
| Walking through mist has no effect | Test in **Play** with an enabled emitter on the possessed Pawn. Check ground channel, interaction height, coverage, and scheduling. |
