# Interactive Ground Mist | Parameter Reference

[Complete User Guide](Guide-en.md) · [Advanced Guide](Advanced-en.md) · [中文](Parameters-zh.md)

For the UE 5.6 / Win64 plugin package with descriptor version `1.2.9-volume`. Tables show native class defaults. The included `BP_InteractiveMistVolumeArea` inherits from the native volume area. When editing an existing level, check the actual values in the Blueprint’s **Class Defaults** and the placed actor’s **Details**. Ranges follow the editor properties, with extra runtime limits called out where applicable. Distances use Unreal centimeters, where `100 cm = 1 m`. Speed limits marked with an asterisk are applied by the area when it accepts an impulse.

## When edits take effect

| Change | Action |
|---|---|
| **Mist Density**, **Layer Thickness**, appearance, scattering tint, wind, and interaction scales | Edit in **Details**. Properties writable from Blueprint can also be set in Play. |
| Area location or size, simulation grid, CPU/GPU selection, volume material, render tiles, GPU interpolation, or base density distribution | Use **Rebuild Volume** on the placed area. In Play it recreates resources and clears trails. For the surface actor, use **Rebuild Mist**. |
| Terrain collision, ceilings, sampling subdivisions, static shelter, or distribution over raised and low ground | Use **Refresh Preview Terrain** in the level editor. In Play, **Rebuild Terrain** refreshes cached samples and retains the interaction field. **Ceiling Fade Distance** uses the existing samples. |
| Zone mode, position, extent, target area, or enabled state | In Play, call **Rebuild Exclusions** on the affected area. When changing only **Mist Amount**, use the zone’s **Set Mist Amount** to refresh the cache. |

The volume area retains legacy tuning through **Legacy Density Multiplier** (`Density`, default `0.45`, range `0–1`) and **Reference Extinction** (`Extinction`, default `4.5`, range `0–15`). **Details** hides these controls at their defaults and shows **Mist | Legacy Calibration** when they are overridden. Use **Mist Density** for regular density tuning.

## Mist | Setup, Appearance, Lighting and Wind

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Area Size** | `AreaSize` | float · cm | 2400 | 100–100000 | World XY width of the square area. Set the width here and use **Rebuild Volume** after resizing. |
| **Mist Density** | `OpticalDensityScale` | float | 0.65 | 0–2 | Scales optical density. `0` hides the mist. Shape controls still determine the layer height. |
| **Layer Thickness** | `LayerThicknessScale` | float | 0.35 | 0.05–1 | Scales the base height and the height variation together. `1` uses the material's reference shape. |
| **Maximum Layer Height** | `MaximumLayerHeight` | float · cm | 0 | 0–450 | Additional height cap above the ground for the built-in material. `0` uses the height from the shape. |
| **Reference Height** | `MistHeight` | float · cm | 140 | 1–300 | Shape reference. The volume material receives half this value multiplied by **Layer Thickness** as its base height. |
| **Height Variation** | `HeightWaveAmplitude` | float · cm | 60 | 0–100 | Amplitude of the shifting mist top, also scaled by **Layer Thickness**. |
| **Cloud Coverage** | `CloudCoverage` | float | 0.58 | 0.1–1 | Coverage of the broad banks. Lower values open more gaps. |
| **Bank Size** | `BillowSize` | float · cm | 900 | 200–3000 | Size of the broad banks. Higher values make them wider. |
| **Use Fine Patches** | `bUseFinePatches` | bool | false | — | Uses smaller, irregular patches while keeping the same fluid settings. |
| **Detail Size** | `CloudScale` | float · cm | 520 | 80–1200 | Scale of the 3D detail. Lower values make wisps finer. |
| **Erosion** | `Erosion` | float | 0.42 | 0–1 | Erodes bank edges. Higher values break up banks and open gaps. |
| **Contact Mist** | `ContactMist` | float | 0.055 | 0–0.2 | Ground veil that connects patches. `0` disables it. |
| **Detail Contrast** | `DetailContrast` | float | 0.72 | 0–1 | Contrast of fine detail. Lower values give a softer, more continuous layer. |
| **Edge Fade Distance** | `EdgeFadeDistance` | float · cm | 450 | 50–2000 | Softens both height and density at the area boundary. The material input is also capped at 45% of the area width. |
| **Patch Evolution** | `PatchEvolutionSpeed` | float | 0.012 | 0–0.1 | Rate of shape change. `0` still allows motion from wind. |
| **Density Variation** | `DensityVariation` | float | 0.65 | 0–1 | Variation in the base density field. Use **Rebuild Volume** to rebuild the base field after editing. |
| **Mist Tint** | `MistColor` | FLinearColor | (1, 1, 1, 1) | — | Scattering tint. White preserves the scene light color, and darker channels scatter less. |
| **Scattering Strength** | `ScatteringAlbedoScale` | float | 1 | 0–1 | Scales scattering from scene lights. Lower values darken lit mist. **Mist Density** controls optical density. |
| **Shelter Darkening** | `EnvironmentOcclusionStrength` | float | 0 | 0–1 | Darkens mist in static shelters. `0` disables it. Use **Rebuild Terrain** after first enabling it from `0` in Play to build the shelter samples. |
| **Shape Shading** | `ShapeShading` | float | 0.65 | 0–1 | Adds shading that emphasizes the bank shape. `0` leaves scene lighting alone. |
| **Emissive Fill** | `MistFill` | float | 0 | 0–4 | Emissive light in the mist. `0` disables it. Its light is independent of scene lights and shadows. |
| **Volume Material** | `VolumeMaterial` | UMaterialInterface | `M_IGM_InteractiveVolumeNatural01` | Volume | Override for the volume material. After replacing it, use **Rebuild Volume** to bind the dynamic material and textures. |
| **Wind** | `Wind` | FVector2D · cm/s | (18, 7) | ≤600 cm/s | World XY wind velocity, capped in simulation. `(0, 0)` disables global wind. **Set Wind from View** uses the horizontal viewport heading and keeps the speed, using `20 cm/s` when calm. |

## Mist | Terrain

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Conform to Terrain** | `bConformToTerrain` | bool | true | — | Follows ground collision. Off uses a plane at the area origin. |
| **Detailed Ground Collision** | `bUseComplexGroundCollision` | bool | false | — | Traces complex collision for floors and ceilings. Enable when a simple collision hull seals an interior. |
| **Terrain Trace Up / Down** | `TerrainTraceUp / TerrainTraceDown` | float · cm | 1000 / 1000 | 1–100000 | Ground search distance up and down from the reference plane. |
| **Terrain Trace Channel** | `TerrainTraceChannel` | ECollisionChannel | Visibility | — | The ground needs to block this channel. Moving objects such as interacting characters should ignore it. |
| **Terrain Subdivisions** | `TerrainSubdivisions` | int32 | 64 | 4–64 | Subdivisions per axis in the basic terrain grid. **Volume Ground Subdivisions** controls the volume material's ground sampling. |
| **Volume Ground Subdivisions** | `VolumeGroundSubdivisions` | int32 | 64 | 64–128 | Subdivision count for volume floor and ceiling samples. Increase up to 128 when terrain conformity is enabled and the material supports `IGM_GroundSubdivisions`. Otherwise the count is 64. |
| **Terrain Max Edge Height** | `TerrainMaxEdgeHeight` | float · cm | 200 | 1–100000 | Allowed height difference between neighboring samples. Lower values break the mist at smaller drops. |
| **Ground Search Height** | `GroundSearchHeight` | float · cm | 100 | 20–400 | Step size when searching upward for a floor. Larger steps are coarser. Place the area origin near the intended floor. |
| **Minimum Ground Clearance** | `MinimumGroundClearance` | float · cm | 20 | 0–100 | Rejects tight gaps using a minimum overhead clearance. `0` disables this check. |
| **Raised Surface Softness** | `RaisedSurfaceSoftness` | float | 0.65 | 0–1 | Higher values thin the mist over raised surfaces. |
| **Terrain Distribution Strength** | `TerrainDistributionStrength` | float | 0 | 0–1 | Higher values favor low and sheltered ground. `0` disables this bias. |
| **Ceiling Search Range** | `CeilingProbeHeight` | float · cm | 600 | 0–2000 | Upward search distance for ceilings, measured from the ground. `0` disables ceiling sampling. |
| **Ceiling Trace Channel** | `CeilingTraceChannel` | ECollisionChannel | Visibility | — | Trace channel for ceilings. The underside must block it. |
| **Ceiling Fade Distance** | `CeilingFadeDistance` | float · cm | 45 | 5–150 | Distance below the ceiling at which the mist starts to fade. Uses the existing ceiling samples. |
| **Enable Terrain Flow** | `bEnableTerrainFlow` | bool | true | — | Lets terrain-following mist flow downhill. |
| **Terrain Flow Speed** | `TerrainFlowSpeed` | float · cm/s | 180 | 0–1200 | Speed per unit slope. `0` stops downhill flow. |
| **Max Terrain Flow Speed** | `MaxTerrainFlowSpeed` | float · cm/s | 180 | 0–600 | Downhill flow speed cap, useful on steep slopes. |

## Mist | Interaction

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Trail Recovery** | `RecoveryHalfLife` | float · s | 2.2 | 0.05–30 | Half-life of the clearance. Increase for longer-lived trails. |
| **Vortex Persistence** | `VelocityHalfLife` | float · s | 2.6 | 0.05–10 | Half-life of disturbance velocity. Increase to keep motion longer. |
| **Density Recovery Half Life** | `DensityRecoveryHalfLife` | float · s | 15 | 0.05–120 | Half-life for returning the base density to its target pattern. |
| **Interaction Height** | `InteractionHeight` | float · cm | 150 | 1–1000 | Height tolerance for interaction above the ground. Compare this to the height of weapon sweeps. |
| **Interaction Radius Scale** | `InteractionRadiusScale` | float | 1 | 0.5–3 | Scales impulse radii in this area. |
| **Interaction Strength Scale** | `InteractionStrengthScale` | float | 1 | 0.25–2 | Scales clearance and disturbance strength in this area. |
| **Interaction Velocity Scale** | `InteractionVelocityScale` | float | 1 | 0–2 | Scales impulse velocities in this area. Clearing can still occur at `0`. |
| **Character Wake Shape** | `CharacterWakeShape` | float | 0 | 0–1 | Directional bias of character wakes. Higher values emphasize the bow wave and paired side vortices. |
| **Vortex Preservation** | `VorticityConfinement` | float | 5 | 0–15 | Additional vorticity confinement in the CPU and GPU solvers. `0` disables it. |
| **Swirl Visibility** | `SwirlVisibility` | float | 2.2 | 0–3 | Controls visible swirl distortion in the material. |
| **Wake Definition** | `WakeDefinition` | float | 0 | 0–2 | Emphasizes the raised edges of interaction wakes. `0` disables this enhancement. |

## Mist | Performance and Scheduling

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Simulation Resolution** | `GridResolution` | int32 | 256 | 32–512 | Simulation cells per axis. Use **Rebuild Volume** after editing, which clears trails in Play. |
| **Simulation Rate** | `SimulationHz` | float · Hz | 30 | 5–60 | Target simulation steps per second. Pausing and scheduling affect the effective rate. |
| **GPU Fluid Solver** | `bUseGpuFluidSolver` | bool | false | — | Use **Rebuild Volume** after editing. Check **Is GPU Fluid Solver Active** after enabling it. The solver can fall back to CPU if the hardware or RHI does not meet its requirements. |
| **GPU Pressure Iterations** | `GpuPressureIterations` | int32 | 24 | 1–40 | Pressure passes in the GPU solver. Higher values reduce compression of the velocity field and increase cost. |
| **Interpolate GPU Fluid Rendering** | `bInterpolateGpuFluidRendering` | bool | false | — | Smooths rendering between simulation steps with up to one step of latency. Use **Rebuild Volume** after editing. |
| **Render Tiles Per Axis** | `RenderTileCount` | int32 | 1 | 1–8 | Render tiles per axis. Use **Rebuild Volume** after editing. A custom material without `IGM_TileBounds` falls back to one proxy. |
| **Diffusion** | `Diffusion` | float | 0.45 | 0–5 | Increases diffusion in the field for smoother disturbances and density patterns. |
| **Simulation Enabled** | `bSimulationEnabled` | bool | true | — | Turn off to pause simulation and retain the current mist and trails. |
| **Visibility Scheduling** | `bEnableVisibilityScheduling` | bool | false | — | Schedules by local camera or occupied player rooms. Turn off for Sequencer, Scene Capture, or other non-player views. |
| **Scheduling Mode** | `SchedulingMode` | enum | Camera Visibility | Camera Visibility / Player Room | Schedules by camera view and distance, or simulates and shows rooms occupied by local players. |
| **Offscreen Simulation Hz** | `OffscreenSimulationHz` | float · Hz | 5 | 1–30 | Reduced update rate for nearby offscreen areas in camera mode. |
| **Warm Simulation Distance** | `WarmSimulationDistance` | float · cm | 2500 | 0–20000 | Distance within which an offscreen area keeps updating at a reduced rate in camera mode. |
| **Visibility Padding** | `VisibilityPadding` | float · cm | 200 | 0–1000 | Extra bounds for the frustum test in camera mode. Increase to reduce switching as the camera turns. |
| **Visibility Grace Time** | `VisibilityGraceTime` | float · s | 0.75 | 0.1–5 | Time to keep full simulation after the full-rate condition is lost. |
| **Room Activation Padding** | `RoomActivationPadding` | float · cm | 80 | 0–500 | Horizontal wake margin in room mode. `0` uses the exact area bounds. |
| **Room Activation Height** | `RoomActivationHeight` | float · cm | 280 | 50–2000 | Foot height tolerance relative to cached ground in room mode. Excessive values can also activate adjacent floors. |

### Volume performance presets

Choose **Apply Performance Preset…** in **Mist | Performance** or call **Apply Performance Preset** on the volume area in Blueprint. The preset sets the three values below. In Play, a change in active grid size rebuilds the area and clears trails. A change to rate or pressure passes alone keeps the field. Pressure iterations apply to the GPU solver.

| Preset | Simulation grid | Rate | GPU pressure passes |
|---|---:|---:|---:|
| Efficient | 96 × 96 | 20 Hz | 8 |
| Balanced | 128 × 128 | 30 Hz | 12 |
| High Motion | 192 × 192 | 45 Hz | 16 |

The native area also provides three advanced budgets. The volume actor’s customized **Details** panel hides these inherited properties.

| Inherited property | Type · Unit | Native default | Range | Effect |
|---|---|---:|---|---|
| `MaxQueuedImpulses` | int32 · impulses | 64 | 1–256 | Rejects additional impulses when the pending queue is full. |
| `MaxImpulseRasterCellsPerStep` | int32 · cells | 65536 | 1024–1048576 | Limits the cells that pending impulse sweeps can process per simulation step. |
| `MaxPendingTextureUploads` | int32 · uploads | 2 | 1–3 | Limits pending field texture uploads in the CPU path. |

## Mist | Preview and Zones and Debug

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Auto Setup Fog** | `bAutoSetupFog` | bool | true | — | Temporarily supplies or enables a volumetric fog host when needed. Turn off to use the level's authored fog setup. |
| **Editor Volume Preview** | `bEnableEditorVolumePreview` | bool | true | — | Shows the mist in the level editor. |
| **Animate Editor Preview** | `bAnimateEditorVolumePreview` | bool | true | — | Allows preview animation. Enable viewport **Realtime** to see continuous movement. |
| **Use Authored Mist Zones Only** | `bUseAuthoredMistZonesOnly` | bool | false | — | Restricts mist to Include zones. With no effective Include zone, coverage is zero. Use **Rebuild Exclusions** after editing in Play. |
| **Show Editor Visualization** | `bShowEditorVisualization` | bool | true | — | Shows the editor debug overlay. |
| **Editor Debug View** | `EditorDebugView` | enum | Bounds and wind | Bounds and wind / Ground and ceilings / Flow and coverage (PIE) | Switches between bounds and wind, floor and ceiling samples, or PIE flow and coverage. |
| **Show Debug Labels** | `bShowDebugLabels` | bool | true | — | Shows labels in the debug overlay. |

## Interactive Mist Emitter

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Emission Enabled** | `bEmissionEnabled` | bool | true | — | Continuous emission. Use **Set Mist Emission Enabled** in Play to toggle it and reset the previous position. |
| **Use Owner Feet** | `bUseOwnerFeet` | bool | true | — | Uses a point near the character capsule base, or the bounds base for another owner. Disable on weapon or foot sockets to use the component’s world position. |
| **Require Ground Contact** | `bRequireGroundContact` | bool | true | — | Requires ground support for emission. Usually off for weapon sockets. |
| **Ground Trace Distance** | `GroundTraceDistance` | float · cm | 80 | ≥1 | Distance to search for ground below the feet. Clamped to `1–10000 cm` at runtime. |
| **Ground Trace Channel** | `GroundTraceChannel` | ECollisionChannel | Visibility | — | Foot trace channel. The ground needs to block it. |
| **Radius** | `Radius` | float · cm | 65 | ≥1 | Clearance radius. Each receiving area applies its own radius scale. |
| **Strength** | `Strength` | float | 1 | 0–1 | Clearance and disturbance strength. Continuous movement also multiplies it by `Clamp(Speed / ReferenceSpeed, 0, 1)`. |
| **Push Speed** | `PushSpeed` | float · cm/s | 35 | −600–600\* | Positive pushes outward. Negative pulls inward. |
| **Sweep Speed** | `SweepSpeed` | float · cm/s | 90 | −600–600\* | Velocity along the sweep. Use a negative value to reverse it. |
| **Swirl Speed** | `SwirlSpeed` | float · cm/s | 240 | −600–600\* | Rotational velocity. The sign controls direction. |
| **Minimum Speed** | `MinimumSpeed` | float · cm/s | 3 | ≥0 | Minimum speed to produce a moving trail. |
| **Reference Speed** | `ReferenceSpeed` | float · cm/s | 240 | ≥1 | Movement speed at which the emitter reaches full strength. |
| **Idle Presence Strength** | `IdlePresenceStrength` | float | 0.55 | 0–1 | Feet mode only. Maintains clearance while standing still. `0` disables it. |
| **Foot Stride Width** | `FootStrideWidth` | float · cm | 0 | 0–30 | Synthetic side-to-side gait offset in feet mode. `0` disables it. |
| **Stride Length** | `StrideLength` | float · cm | 110 | 40–300 | Distance across one full synthetic left-right gait cycle. |
| **Teleport Distance** | `TeleportDistance` | float · cm | 500 | ≥1 | Drops a sweep when the movement between samples exceeds this threshold, avoiding lines across jumps in position. |

**Emit Mist Burst** has a **Strength Multiplier** input defaulting to `1`. The emitter multiplies its **Strength** by that input and clamps the result to `0–1`. The node returns the number of areas that accepted the impulse. It can run with continuous emission off and still applies the ground-contact check.

## Interactive Mist Impulse

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Start / End** | `Start / End` | FVector · cm | (0, 0, 0) / (0, 0, 0) | — | Both endpoints of the world-space sweep. Set them to the same location for a point impulse. |
| **Radius** | `Radius` | float · cm | 100 | ≥1 | Clearance radius, capped to the area width when queued. |
| **Strength** | `Strength` | float | 0.8 | 0–1 | Clearance strength. Zero is rejected and `1` can clear the center of the affected region completely. |
| **Maintain Presence** | `bMaintainPresence` | bool | false | — | Treats strength as a minimum clearance. Reapplying keeps a stationary footprint without stacking the disturbance or adding velocity. |
| **Push Speed** | `PushSpeed` | float · cm/s | 120 | −600–600\* | Radial velocity. Positive pushes out. |
| **Sweep Speed** | `SweepSpeed` | float · cm/s | 0 | −600–600\* | Velocity along the sweep. |
| **Swirl Speed** | `SwirlSpeed` | float · cm/s | 60 | −600–600\* | Rotational velocity. The sign controls direction. |

## Interactive Mist Authoring Volume

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Mode** | `Mode` | enum | Include | Include / Exclude / Wind / Density | Allows coverage, removes coverage, sets local wind, or adjusts local mist amount. |
| **Extent** | `Extent` | FVector · cm | (500, 500, 300) | ≥1 | Local XYZ half-extents. Actor scale also affects the footprint. |
| **Edge Fade** | `EdgeFade` | float · cm | 180 | ≥0 | Inner edge fade width. `0` gives a hard edge. |
| **Coverage Strength** | `CoverageStrength` | float | 1 | 0–1 | Coverage strength for Include or Exclude. Exclusion takes precedence where they overlap. |
| **Mist Amount** | `MistAmount` | float | 1 | 0–3 | Local multiplier in Include or Density mode. `0` clears, `1` is neutral and `>1` thickens. Use **Set Mist Amount** in Play to refresh it. |
| **Wind Speed** | `WindSpeed` | float · cm/s | 60 | 0–600 | Local wind along the arrow in Wind mode. Rotate the Actor around Z to change direction. |
| **Affected Area** | `AffectedArea` | Area reference | None | — | Limit to one area. Leaving it unset targets overlapping areas in the current world. |
| **Infinite Height** | `bInfiniteHeight` | bool | true | — | Uses the XY footprint and ignores Z bounds. Disable and set Z half-extent to isolate a floor. |
| **Elliptical Footprint** | `bEllipticalFootprint` | bool | false | — | Switches the XY footprint to an ellipse. |
| **Enabled** | `bEnabled` | bool | true | — | Enables this zone. Use **Rebuild Exclusions** on the area after editing in Play. |

Overlapping amount zones use the strongest thinning and strongest thickening, then combine the two. For a finite-height zone, check that its Z bounds encompass the target floor.

## Interactive Mist Exclusion Volume

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Extent** | `Extent` | FVector · cm | (250, 250, 300) | ≥1 | Local XYZ half-extents, combined with Actor scale. |
| **Edge Fade** | `EdgeFade` | float · cm | 50 | ≥0 | Inner edge fade width. `0` gives a hard edge. |
| **Minimum Coverage** | `MinimumCoverage` | float | 0 | 0–1 | Coverage retained at the center. `0` excludes completely and `1` leaves coverage unchanged. |
| **Affected Area** | `AffectedArea` | Area reference | None | — | Limits the mask to one area. Leaving it unset targets overlapping areas in the current world. |
| **Infinite Height** | `bInfiniteHeight` | bool | true | — | Ignores Z bounds. |
| **Elliptical Footprint** | `bEllipticalFootprint` | bool | false | — | Uses an elliptical XY footprint when enabled. |
| **Enabled** | `bEnabled` | bool | true | — | Enables the exclusion mask. Use **Rebuild Exclusions** after editing in Play. |

## Surface mist (Interactive Ground Mist Area)

The surface actor shares the impulse and zone interfaces. The table below lists surface-specific settings and defaults that differ from the native volume actor. Use **Rebuild Mist** after editing the grid, render mode, or material.

The surface class defaults to **Area Size** `2000 cm`, **Simulation Resolution** `128`, **Simulation Rate** `20 Hz`, **Conform to Terrain** `false`, **Terrain Subdivisions** `16`, **Trail Recovery** `1.4 s`, **Vortex Persistence** `0.55 s`, **Diffusion** `1.2`, **Wind** `(12, 4) cm/s`, and **Mist Tint** `(0.66, 0.75, 0.82, 1)` (RGBA).

| Editor control | C++ property | Type · Unit | Native default | Range or options | Effect |
|---|---|---|---|---|---|
| **Render Mode** | `RenderMode` | enum | Continuous surface | Continuous surface / Legacy layered sheets | Continuous surface uses a single subdivided mesh. The legacy mode uses stacked sheets. |
| **Sheet Count** | `SheetCount` | int32 | 3 | 1–6 | Number of sheets in legacy layered mode. |
| **Mist Material** | `MistMaterial` | UMaterialInterface | `M_IGM_BillowContactV9B` | — | Default surface material. |
| **Low Mist Material** | `LowMistMaterial` | UMaterialInterface | `M_IGM_BillowLowV9B` | — | Built-in surface material available to the Low preset. |
| **Runtime Viewport Mesh** | `bRuntimeViewportMesh` | bool | true | — | Culls the surface mesh to the player view at runtime. |
| **Viewport Mesh Padding** | `ViewportMeshPadding` | float · cm | 300 | 0–2000 | Extra margin for view culling. |
| **Viewport Mesh Update Interval** | `ViewportMeshUpdateInterval` | float · s | 0.1 | 0.016–0.5 | Interval between view culling checks. |
| **Runtime Surface Refinement** | `RuntimeSurfaceRefinement` | int32 | 2 | 1–2 | Surface refinement multiplier. Controls mesh smoothness. |
| **Contact Fade Distance** | `ContactFadeDistance` | float · cm | 90 | 1–300 | Fade distance at intersections with scene geometry. |
| **Contact Occlusion Radius** | `ContactOcclusionRadius` | float · cm | 20 | 1–100 | Range of surface contact shading. |
| **Contact Occlusion Strength** | `ContactOcclusionStrength` | float | 0.35 | 0–1 | Strength of surface contact shading. `0` disables it. |
| **GPU Vorticity Strength** | `GpuVorticityStrength` | float | 8 | 0–80 | Additional vorticity strength for the surface GPU solver. |

### Surface quality presets

Call **Apply Quality Preset** on the surface actor. Low selects the built-in low-quality material when the area uses a default surface material. A custom material override is retained.

| Preset | Simulation grid | Rate | Legacy sheets | Terrain subdivisions per axis |
|---|---:|---:|---:|---:|
| Low | 64 × 64 | 15 Hz | 2 | 12 |
| Mobile | 128 × 128 | 20 Hz | 3 | 16 |
| High | 256 × 256 | 30 Hz | 4 | 32 |
| Enhanced | 384 × 384 | 30 Hz | 5 | 48 |
| Ultra | 512 × 512 | 30 Hz | 6 | 64 |
