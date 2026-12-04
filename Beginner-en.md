# Getting started with Interactive Ground Mist

[简体中文](Beginner-zh.md) · [Advanced guide](Advanced-en.md) · [Guide index](README.md)

For `1.2.9-volume`. Use this guide to make your first mist area visible before pressing Play, then walk through it with your own character. UI names below match the English editor labels. Distances are Unreal centimeters: `100 cm = 1 m`.

## 1. Install and enable the plugin

For the UE 5.6 Fab source package, see the [step-by-step source build and install instructions](Guide-en.md#install).

1. Use a matching Win64 plugin package. The verified setup is **UE 5.6.1, Windows, DX12 / SM6, desktop deferred rendering**. Other versions and rendering paths are not implied to be compatible.
2. For a project-local install, close Unreal Editor and place the full `InteractiveGroundMist` folder under `YourProject/Plugins/`. The `.uplugin` file should be directly inside that folder. If you installed the plugin into the engine instead, don't also put a second copy in the project. Keep `Binaries` when using a precompiled package in a Blueprint-only project. A source-only package needs the matching Unreal C++ toolchain and a build.
3. Open **Edit → Plugins**, enable **Interactive Ground Mist**, and restart if asked. Leave its **Procedural Mesh Component** dependency enabled. The documentation repository is not a plugin download.
4. In the Content Browser settings enable **Show Plugin Content**. Find `BP_InteractiveMistVolumeArea` in **Interactive Ground Mist Content → Blueprints**. Use this actor, not the legacy **Interactive Ground Mist Area** surface fallback.

## 2. Make your first visible mist — no Play needed

1. In a Third Person template or another lit map, find a floor that blocks `Visibility` traces. Drag `BP_InteractiveMistVolumeArea` onto it. Put the actor's origin near the intended floor, not on the roof or kilometers above it. For an empty test level, a large **BlockAll** floor plus a Directional Light is enough to start.
2. Select the **actor** in the World Outliner. In **Mist | Setup**, try **Area Size = 2000 cm**, **Mist Density = 0.75**, **Layer Thickness = 0.45**. **Area Size** is the full width of the square. Set it directly rather than using actor scale to resize the area; rotating the actor does not rotate this XY footprint.
3. Under **Mist | Preview and Zones**, turn on **Editor Volume Preview** and **Auto Setup Fog**. Use a **Perspective → Lit** viewport and keep **Fog** and **Volumetric Fog** visible. If the status says quality disabled volumetric fog, try **Settings → Engine Scalability Settings → Shadows → High** or higher and check project overrides.
4. Move the camera to a few meters above the floor and look across the area. Wait for the preview to settle, then change **Mist Density** from `0` to `0.75` to verify that you are seeing the local mist, not just the level's background fog. For wind, enable **Animate Editor Preview** and use the panel's **Enable Realtime** button if available, or enable **Realtime** in the viewport menu.
5. For a basic ground-hugging look, keep white **Mist Tint**, **Scattering Strength = 1**, **Emissive Fill = 0**, and use a light with **Volumetric Scattering Intensity** greater than zero. Change **Mist Density** for opacity, **Layer Thickness** for height, **Cloud Coverage** for how much ground is occupied, and **Bank Size** for the footprint of the banks. Try **Use Fine Patches** for small wisps. Adjust one control at a time.

**What the preview shows:** the volume material, height, ground/ceiling support, zone masks, light response and optional wind animation. It does not run the gameplay fluid, footsteps, weapon wakes, terrain-flow simulation or room scheduling. Use **Play** for character input and **Simulate** or **Play** for runtime inspection. **Animate Editor Preview** is independent of **Simulation Enabled**.

### Do I need an Exponential Height Fog actor?

Not for a first test with **Auto Setup Fog**. If the map has no usable native volumetric fog, the plugin can temporarily supply it, without enabling a scene-wide volume haze or saving a change to the editor's fog actor. The automatic fog distance is shared within the world, scales with the largest participating area, and is bounded. If a usable **Exponential Height Fog** is already present, its authored **View Distance** and global volume settings are respected. Leave only one active height-fog host if practical.

To configure it yourself, select **Exponential Height Fog** → **Volumetric Fog** and enable it. Set a positive **View Distance** matched to your real camera; local-volume fog starts fading before the limit. If you only want plugin mist without the native global volume haze, keep the host active with nonzero height-fog density/opacity, but set its volumetric **Extinction Scale** and **Emissive** contribution to zero. These are different from the separate non-volumetric height-fog appearance. See [lighting and overhead views](Advanced-en.md#lighting-and-overhead-views) before increasing distance for a very thin layer.

## 3. Make your character part the mist

1. Open the Blueprint of the character actually controlled by the player. Check **World Settings → GameMode Override**, the GameMode's **Default Pawn Class**, or **Auto Possess Player** on a placed pawn if unsure.
2. In the character Blueprint's **Components** panel click **Add**, search for **Interactive Mist Emitter**, and add it. For a walking Character, start with **Emission Enabled**, **Use Owner Feet**, and **Require Ground Contact** on, **Radius = 65 cm**, **Strength = 1**, and the default motion settings. **Use Owner Feet** uses the bottom of a Character capsule; no bone name, socket, or Event Graph setup is required for this recipe.
3. **Compile**, **Save**, press **Play**, and walk through visible fog. Look across the ground for the gap and its recovery. With default idle presence the ground immediately under the standing character may remain clear; increase the area's **Trail Recovery** only if you want the passing trail to last longer.
4. If the trail is hard to see, temporarily try **Radius = 110 cm** and keep **Strength = 1**. Make sure **Simulation Enabled** is on and the camera/pawn is where the mist actually exists. Confirm that the emitter's ground trace hits the same floor and that the area **Interaction Height** includes the emitter. For exact footfalls, use foot sockets and one-shot bursts as described in the advanced guide.

## 4. Quick fixes

| What you see | What to check first |
| --- | --- |
| The Blueprint is missing | Enable the matching plugin, restart, then use **Show Plugin Content**. For “Missing Modules”, use a package built for your engine or rebuild; copying only Content will not install a native plugin. |
| Preview status is ready, but there is no visible mist | Use a Lit perspective viewport, turn on fog show flags, move closer, check lights and **Mist Density**, and assign the bundled `M_IGM_InteractiveVolumeNatural01`. Make sure **Use Authored Mist Zones Only** is off unless there is an enabled **Include Zone**. Readiness is not a guarantee of visible lighting or coverage. |
| Terrain moves, is streamed in or has a new floor | For World Partition, load the region containing both the mist actor and landscape/meshes. Ensure collision blocks the chosen ground trace channel. Click **Refresh Preview Terrain**. In Play call **Rebuild Terrain**. |
| Fog appears on the roof or wrong floor | Place the origin at the intended floor. Reduce **Terrain Trace Up / Down** and use a suitable collision channel. Closed collision hulls may need **Detailed Ground Collision**. For stacked rooms use separate areas at their floor heights. |
| Preview is visible but static | Enable both **Animate Editor Preview** and viewport **Realtime**. A small **Wind** or **Patch Evolution = 0** makes changes less obvious. Terrain flow, footsteps, and weapon wakes are Play/Simulate features. |
| Mist vanishes as the camera rises or becomes striped | Check the host's **View Distance** first rather than increasing **Mist Density**. Set the shortest distance that still covers the intended camera shots; an extremely thin layer can still undersample. Try a slightly thicker layer and tune far views separately. |
| Character cannot clear the mist | Verify the possessed pawn has an enabled emitter, the mist and ground exist there, simulation is on, and the input is inside the area and near the supported ground. Disable **Visibility Scheduling** to isolate camera or room gating. The global height fog is not displaced by the emitter. |

See the [advanced guide](Advanced-en.md) for exclusion and wind zones, weapon setups, Blueprint recipes, and profiling. Use the [parameter reference](Parameters-en.md) to look up native defaults and units.
