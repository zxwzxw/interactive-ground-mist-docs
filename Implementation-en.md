# Implementation and customization

[简体中文](Implementation-zh.md) · [User guide](Guide-en.md) · [Parameter reference](Parameters-en.md) · [Advanced guide](Advanced-en.md)

This page covers Interactive Ground Mist `1.2.9-volume` for Unreal Engine 5.6 on Win64. It uses the English labels shown in the editor and the names declared in the plugin's public headers.

## Feature definitions

| Feature | What it controls |
| --- | --- |
| **Interactive Mist Volume Area** | A local layer rendered through Unreal's native **Volumetric Fog** pipeline. The area has a square world-XY footprint sized by **Area Size**. Its origin is the height reference for picking the intended floor. Use **Area Size** to resize it. |
| **Interactive Ground Mist Area** | The separately placeable surface fallback, with a continuous displaced mesh or legacy layered sheets. This actor uses the surface materials and **Apply Quality Preset**. To use the old sheets, disable **Runtime Viewport Mesh**, set **Render Mode** to **Legacy layered sheets**, and rebuild the mist. Surface rendering is independent of the CPU/GPU solver choice. |
| **Terrain support and ceiling** | Collision samples provide floor height, support, terrain density weight and ceiling height. An area stores one supported floor per XY position. Place separate areas at their floor heights for stacked rooms. |
| **Coverage, mist amount and thickness** | Coverage determines where mist can occupy the ground. Mist amount and **Mist Density** scale optical extinction. **Layer Thickness** adjusts the shape above the sampled ground. **Cloud Coverage** shapes the distribution of visible banks. |
| **Interaction impulse** | A point or swept segment in world centimeters. It can clear fog and add radial, along-sweep or rotational speed. A maintained presence sets a local clearance floor without accumulating momentum. |
| **Wind, terrain flow and wakes** | Global wind and local wind zones move the field in world XY. Terrain flow adds downhill motion from neighboring ground heights. A wake is the clearance and swirling motion left by a moving disturbance. Its clearance and velocity decay on separate half-lives. |
| **Authoring zones** | **Include** marks allowed placement when authored-only mode is on, **Exclude** reduces coverage, **Wind** blends local wind along the actor's arrow, and **Density** multiplies the mist amount. Exclusion takes priority over inclusion. |
| **Scheduling** | **Camera Visibility** can reduce the rate of nearby offscreen areas or put distant ones to sleep. **Player Room** evaluates local pawn feet against area bounds and floor height, and hides unoccupied rooms after the grace period. Areas can overlap, so two active volumes in the same space can increase visible density. |

## How the mist is built and updated

1. **Sample the scene.** The area builds a ground cache from collision when terrain conformity is enabled, or uses the area origin's plane when it is disabled. The native volume also samples for ceilings and builds a render support texture. The simulation grid and the volume ground cache have separate resolutions. Use trace channels that block the intended floor and ceiling, and keep moving objects out of the ground trace. Floor origin, trace range and coincident geometry all affect which layer gets sampled.
2. **Apply local masks.** The area evaluates enabled authoring and exclusion volumes over its ground field. **Use Authored Mist Zones Only** requires active Include coverage. Gaps in supported ground and excluded cells suppress mist. Finite-height zones are evaluated against the relevant ground height, so use **Affected Area** to target a specific floor when footprints overlap.
3. **Route disturbances.** An **Interactive Mist Emitter** uses the Character's capsule base in feet mode, or its own component transform for a socket or weapon. Continuous movement sweeps between sampled positions. A burst submits a point disturbance. The **Interactive Mist Subsystem** routes inputs to eligible areas in the current world. Area and height checks, support, scheduling, queue capacity and per-step raster budgets all affect whether an impulse changes the visible field. The accepted-area count confirms queue admission.
4. **Advance a 2D field.** Each active area updates clearance, XY disturbance velocity and base density in fixed simulation steps. Wind and downhill velocity transport the field. Diffusion smooths it, and recovery and damping restore the appearance after an impulse. CPU mode advances this field on the CPU and uploads a texture. GPU mode uses compute shaders, including pressure projection, on supported SM5-class rendering configurations. The plugin can fall back to CPU when GPU resources are unavailable. The solver represents near-ground motion in XY and the material reconstructs a visible 3D shape from it.
5. **Render the volume.** The bundled Volume material samples ground, local masks and the active field, then applies height, bank shape, 3D wisps, color and extinction. Unreal supplies native fog lighting and shadows. **Auto Setup Fog** can supply or enable a temporary local-only volumetric host when needed. Custom scene fog can set its own **View Distance**, which limits the visible depth range. Rendering the volume still needs native volumetric fog when the CPU solver is active.

Editor preview builds a rest field from the same scene and authoring controls, with optional animated wind. Use **Play** or **Simulate** to check the moving field and scheduling. The simulation and impulse routing run locally in the rendering world. If the game synchronizes an impact across clients, submit the corresponding visual impulse in each client's world through your own gameplay event path.

If gameplay resizes an area, set the fog host's **View Distance** for the intended camera range at level setup. The automatic distance is calculated when areas register or unregister. **Rebuild Volume** updates the area's resources.

## Modify an existing area

Select the area instance in the World Outliner to change one placement. For reusable defaults, create a Blueprint child of **Interactive Mist Volume Area**, set its Class Defaults, and compile and save it. Review any overrides already set on placed instances.

| Change | Apply it | Expected check |
| --- | --- | --- |
| Opacity, layer shape, bank size, tint or global wind | Edit **Mist \| Setup**, **Appearance**, **Lighting** or **Wind**. The bundled material reads these appearance values during updates. Enable viewport **Realtime** for animated editor preview. | Hold the camera fixed. Reducing **Mist Density** fades the local fog without changing the height setting. Increasing **Layer Thickness** raises the shape within its cap. |
| Ground, ceiling, source collision or streamed geometry | Load the relevant geometry and verify its collision responses. Use **Refresh Preview Terrain** in the editor. In Play, call **Rebuild Terrain** on the area to resample while retaining the interaction field. First enabling **Shelter Darkening** in Play also needs a terrain rebuild. | Inspect **Ground height** and **Ceiling gap** in the Multi-Area Inspector. A rebuilt cache should follow the new floor and stop under the intended ceiling. |
| Zone geometry, **Enabled**, mode, coverage, local wind or authored-only switch | After changing the zone in Play, call **Rebuild Exclusions** on each affected area. For an amount change at fixed bounds, use the Blueprint **Set Mist Amount** setter, which schedules an amount refresh. | The authored amount, wind or coverage query changes in the zone. With a full-strength Exclude zone, the route through it opens even without a character. |
| Area size, runtime position, grid resolution, solver, GPU interpolation, render tile count or material | Configure the placed actor before Play, or use **Rebuild Volume** after the runtime change. This recreates resources and clears existing interaction trails. | Check **Is Volume Ready**, test a fresh burst, and use **Is GPU Fluid Solver Active** to confirm the actual solver. |
| Existing interaction trails only | Call **Clear Mist** on the area. Use **Simulation Enabled** when you want to pause the field and retain its current state. | After **Clear Mist**, the interaction and velocity reset and the base mist remains visible. |

### Blueprint example — adjust only the fog inside a doorway

1. With the area selected, use **Mist | Preview and Zones → Density Zone**. Cover the doorway, set **Affected Area** to the parent area and start with **Mist Amount = 1**. Give the Blueprint that handles the door a reference to this zone.
2. Connect the door-open event to **Set Mist Amount**, with the zone as the target and an amount of `0`. On door-close, use the same target with an amount of `1`. An **Edge Fade** greater than `0` blends inside the zone boundary.
3. In Play, use **Get Authored Mist Amount At Location** on the area. At a point well inside the zone, the reading drops toward `0` when the door opens and returns to `1` when it closes, assuming this is the only amount zone there. The surrounding area keeps its original settings. If the zone actor itself is moved by the door, rebuild the zone cache with **Rebuild Exclusions** after the move.

See the advanced guide for the full [weapon sweep and impact Blueprint wiring](Advanced-en.md#blueprint-recipes).

### Customize a Volume material

1. Enable **Show Plugin Content**. Locate `M_IGM_InteractiveVolumeNatural01` under the plugin's **Materials → Volume** folder and duplicate it into the project Content folder for graph changes. Keep its **Material Domain** set to **Volume**. Assign the duplicate, or an instance based on it, to **Volume Material** in the area's advanced **Mist | Lighting** details.
2. Keep the `IGM_` parameter names, types and graph connections that your change needs. The actor creates and updates its own dynamic material instance. It sets `IGM_Field` for the interaction field, `IGM_Ground` for ground/ceiling support, `IGM_DetailFlow` for moving detail, and `IGM_LocalWind` for the packed authoring data when bound. Preserve other native-master controls you rely on, including lighting bindings and `IGM_TileBounds` for multiple render tiles. Start with one tile when validating a custom material.
3. Compare the original and custom versions using the same camera, lighting and area settings. Verify the shape over a floor edge and ceiling, a cleared path during Play and its recovery, then enable any tiles or scheduling you plan to use. If you change the material from C++ during Play, call **Rebuild Volume**. Blueprints can read **Volume Material** and assign it in Class Defaults.

### Extend with C++

Add `InteractiveGroundMist` to your module's `.Build.cs` dependencies. Use a private dependency for implementation-only includes, or a public dependency when your own public headers expose the types. The installed plugin's `Source/InteractiveGroundMist/Public` headers contain the declarations.

| Header | Entry points |
| --- | --- |
| `InteractiveMistTypes.h` | `FInteractiveMistImpulse` contains world-space **Start**, **End**, **Radius**, **Strength**, presence and signed speed fields. Start equal to End gives a point burst. |
| `InteractiveMistSubsystem.h` | Retrieve `UInteractiveMistSubsystem` from the gameplay `UWorld` with `GetSubsystem<UInteractiveMistSubsystem>()`. Call `DisturbMist` to route a prepared impulse, or `SetGpuReadbackBudget` to limit diagnostic copies per frame for that world. |
| `InteractiveMistEmitterComponent.h` | `UInteractiveMistEmitterComponent`. `SetEmissionEnabled` resets sweep history when opening or closing a movement window. `EmitBurst` submits an explicit burst at the configured emission point and returns the accepting area count. |
| `InteractiveGroundMistArea.h` | `AInteractiveGroundMistArea`. `AddImpulse` targets one area and returns whether it was queued. The shared rebuild, clear and field query functions are inherited by the native volume actor. |
| `InteractiveMistVolumeArea.h` | `AInteractiveMistVolumeArea`. `RebuildVolume`, `ApplyPerformancePreset`, native-volume readiness, ground/flow queries and scheduling diagnostics. Use this class or a Blueprint based on it when extending native volume behavior. |
| `InteractiveMistAuthoringVolume.h` · `InteractiveMistExclusionVolume.h` | The general authoring zone owns the mode, bounds, wind and amount setters or properties. The standalone Exclusion Volume is available for a dedicated coverage mask. |

Submit gameplay calls after the area's Play initialization and from the game thread. A direct impulse is useful for an impact position your game already computed. An emitter is useful when the position comes from a moving component, capsule or socket. Engine-level plugin configuration and shaders are loaded by the runtime module, and the editor module supplies Details and inspection tools. Build project gameplay code against the runtime module.

## Read the diagnostics

| Question | Where to look |
| --- | --- |
| Can this volume render and is it updating? | **Is Volume Ready**, **Get Effective Simulation Hz**, **Get Simulation Activity**, **Get Scheduling Reason**. A ready volume still needs visible density, scene lighting and a camera inside the practical fog range. |
| What part of the local field did this affect? | **Get Clearance At Location** (`0` untouched, `1` cleared), **Get Interaction Velocity At Location** (world XY cm/s), **Get Terrain Flow At Location**, and the authored coverage, amount and wind queries. **Get Mist Density At Location** samples base density times coverage, before material shading and clearance. |
| Which ground and shelter data were sampled? | **Get Volume Ground Data At Location** returns X = world ground Z, Y = support, Z = terrain density weight, W = world ceiling Z when sampled. **Get Environment Visibility At Location** returns `0` for sheltered and `1` for open or unavailable. |
| Are inputs dropping or GPU diagnostics delayed? | Use **Get Dropped Impulse Count**, **Get Dropped Raster Impulse Count** and **Get GPU Diagnostic Readback Age**. GPU queries sample an asynchronous CPU mirror; age `-1` means there is no current sample. **Set GPU Readback Budget** affects diagnostic copies, with `4` per frame by default and `0` for unlimited copies. |
| How much render geometry is represented? | **Get Active Render Tile Count** counts active proxies. **Get Potentially Visible Tile Count** uses view and fog distance and returns `-1` if unchecked. Use Unreal's profiler for draw calls and GPU time. |

In the editor, open **Mist | Debug → Open Multi-Area Inspector** or run `InteractiveMist.Debug.Open`. Select the correct world and area. The coverage and ground heatmaps show cached inputs, while the density view shows a 2D proxy of the field. Test clearance and wakes in PIE to compare the field with the rendered result.
