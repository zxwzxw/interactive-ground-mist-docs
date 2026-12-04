# Interactive Ground Mist — Advanced guide

[简体中文](Advanced-zh.md) · [Getting started](Beginner-en.md) · [Guide index](README.md) · [Features and customization](Implementation-en.md) · [Parameter reference](Parameters-en.md)

Applies to `1.2.9-volume` and the bundled Volume material. Verify recipes in **UE 5.6.1, Win64, DX12/SM6, desktop deferred** before relying on them in a different configuration. Other engine versions, mobile, other RHIs, VR and Shipping/cooked builds were not validated for this update. The system renders a native 3D volume from a shallow, XY gameplay field; it is not a full 3D fluid or a separate volume-shadow renderer. Gameplay disturbance and scheduling are client-local; there is no built-in replication.

## 1. When a control takes effect

- **Live**: the built-in preview/MID reads it without resetting the runtime fluid. Fields sampled on edit can settle after a short delay. **Realtime** is for seeing motion, not a replacement for valid fog/ground.
- **Terrain**: in the editor, changing the sampling inputs or moving the area refreshes the preview after editing. After geometry/collision/streaming changes, click **Refresh Preview Terrain**. In Play use **Rebuild Terrain** to refresh support, ceiling, flow and associated zone data without clearing normal trails.
- **Zone cache**: ordinary edit-mode changes refresh the preview; in Play call **Rebuild Exclusions** after moving, enabling, resizing or changing the mode, coverage or wind on a zone. Changing **Mist Amount** through its Blueprint setter schedules an amount refresh; it is not a substitute for rebuilding after bounds changes.
- **Rebuild Volume**: use for changes to area position/size in Play, simulation resolution, solver selection, GPU interpolation, proxy tiles, or the material. This recreates resources and clears trails. Placing/altering settings before Play is easier; the Play instance initializes its own buffers.
- **Play**: a runtime simulation, interpolation, or scheduling setting; it cannot be judged from the static editor rest field. **Advanced** sections may be collapsed. Options can be hidden by their parent switch. Surface-only controls and internal budgets are deliberately not shown in Volume Details.

## 2. Area parameter reference

### Setup, shape and wind

| Details control | Effect and direction | When |
| --- | --- | --- |
| **Area Size** | Full XY width in cm, not a radius. Larger covers more ground but makes each simulation and ground cell larger at the same resolution. Use the field instead of actor scale. | Preview refresh / Rebuild Volume |
| **Mist Density** · **Layer Thickness** | Density increases extinction without increasing height; `0` hides local mist. Thickness increases the reference layer height and its variation, not the extinction coefficient. | Live |
| **Maximum Layer Height** | Cm above the cached ground; `0` uses the shape-derived cap. A positive value only lowers the physical cap. Very distant overhead rendering may spread the same optical depth over extra samples; this is not extra simulation height. | Live, bundled material |
| **Cloud Coverage** · **Bank Size** · **Use Fine Patches** | Higher coverage fills more XY space; it is not opacity and is not a percentage guarantee. Larger Bank Size makes wider groupings. Fine Patches selects a smaller-pocket shape without changing the solver. | Live |
| **Edge Fade Distance** | Larger softens and widens the inward fade from the area perimeter; small areas limit the effective width. Organize roads and interior edges with zones. | Live |
| **Detail Size** · **Detail Contrast** · **Erosion** | Smaller Detail Size gives finer 3D wisps (`80–1200 cm` in both modes). More contrast emphasizes the internal shape. More erosion cuts away wisps and edges. Far views intentionally suppress the finest features. | Live |
| **Contact Mist** · **Patch Evolution** | Higher Contact Mist joins the lowest wisps; `0` removes this added veil. Higher Patch Evolution changes the bank shapes faster; `0` still allows wind advection. | Live; wind/evolution must be running |
| **Reference Height** · **Height Variation** | Greater reference height raises the base shape; greater variation increases crest differences. Both are scaled by **Layer Thickness**, and the height cap still applies. | Live |
| **Density Variation** | Contrast of the underlying transported mass; higher gives more uneven mass. Does not replace the bundled material’s bank shape or Cloud Coverage. It can also change the average visible mass. | Preview rest-field refresh; in Play refreshes with the running solver, or rebuild for immediate reinitialization |
| **Wind** | XY speed in world cm/s; signs choose the direction, `0,0` stops global drift. **Set Wind from View** matches the viewport's horizontal heading, keeps the old speed or uses `20 cm/s` from calm. Local wind zones blend with it. | Live; editor motion needs Realtime |
| **Legacy Density Multiplier** · **Reference Extinction** | Compatibility multipliers for previously tuned actors. The collapsed **Mist \| Legacy Calibration** appears for non-default legacy overrides; leave the defaults alone and use **Mist Density** for normal tuning. | Live, if exposed |

<a name="lighting-and-overhead-views"></a>
### Lighting and overhead views

| Details control | Effect and direction | When |
| --- | --- | --- |
| **Mist Tint** · **Scattering Strength** | White lets light keep its color; darker tint/scattering dims the lit mist but leaves extinction. Changing the mist tint also tints any Emissive Fill. | Live |
| **Shape Shading** | A material approximation, not real self-shadowing. Higher adds form contrast. Broad mode probes toward the selected volumetric directional light when applicable; Fine Patches uses a different, geometry-free shaping term. `0` disables the approximation. | Live, bundled material |
| **Shelter Darkening** | Higher reduces scattering under static shelter; `0` disables it. The Visibility collision cache dims scattering from all lights in the sheltered portion, not just the sky; it does not change extinction, ground collision, or the trail. | Live with a built cache; refresh terrain after moving occluders, and after first enabling in Play |
| **Emissive Fill** · **Volume Material** | Fill adds light to present mist independent of scattering. Start at `0` for readable shadows. The bundled Volume-domain master supports the full set of appearance controls. | Fill updates live. Assign the material in Details or class defaults. After changing it from C++ in Play, call **Rebuild Volume**. |
| **Auto Setup Fog** | Shared, temporary fog setup if no usable native volumetric host exists. A suitable existing host keeps its authored settings. For automatic hosts, the target distance is `1.25 × largest participating Area Size`, clamped to `50–500 m`; a dormant native host's larger authored distance is honored. Turn it off and configure the host yourself to control the distance precisely. | Editor preview and Play initialization |

**Woodland lighting:** Set **Volumetric Scattering Intensity** on the sun/key light first; use **Cast Volumetric Shadow** where geometry should block that light from the fog. Fine moving leaf silhouettes are difficult to sample in a very thin, distant layer. If toggling shadows on a single light isolates flicker, reduce that light's volumetric contribution, use smoother occluders when practical, or reserve volumetric shadows for key lights. Use a small **Shelter Darkening** value such as `0.25–0.35` for stable static shelter, not as dynamic foliage shadow replacement. Point/spot lights with volumetric shadows need profiling. The native host's **Scattering Distribution** controls view-direction bias for the fog; it is not an area setting.

**Wide aerial composition:** Start from a target camera, keep **View Distance** just long enough to cover it (local volume fades before the far boundary), enlarge **Bank Size** for more spacious composition, reduce **Cloud Coverage** if it becomes a continuous blanket, and shape intentional gaps with large **Density** or **Exclude** zones. Move the camera a few meters up/down; the main banks should still read as banks. At the same distance, thicker mist is easier to resolve. The updated bundled material breaks up periodic texture placement and reconstructs thin distant layers over a coarser depth footprint; native fog voxel resolution, native shadows and temporal reprojection still constrain the result. If needed, profile the project's `r.VolumetricFog.GridSizeZ` (depth) and `r.VolumetricFog.GridPixelSize` (XY, smaller is finer). The plugin does not set these global cvars; overlay fog and other maps may be affected by project changes.

### Terrain, ceilings and sloped flow

| Details control | Effect and direction | When |
| --- | --- | --- |
| **Conform to Terrain** · **Detailed Ground Collision** | Conform uses ground collision; off uses an origin-height plane. Detailed collision traces mesh triangles when a simple hull hides real floors/undersides. Geometry must block the selected channels. | Terrain |
| **Terrain Trace Up / Down** · **Terrain Trace Channel** | Search above/below the area origin in cm and choose which collision counts as ground. Larger ranges reach more surfaces and may pick the wrong floor. Use ground-only channels to avoid props, water or canopies. | Terrain |
| **Ground Search Height** · **Minimum Ground Clearance** | Search step for upper floors; larger is coarser. Larger minimum clearance rejects tighter gaps and surface cavities, `0` disables that check. Set the origin near the intended floor first. | Terrain |
| **Ceiling Search Range** · **Ceiling Trace Channel** · **Ceiling Fade Distance** | Longer search sees higher overhead blockers; `0` turns ceiling search off. An underside must block the ceiling channel. Greater fade softens extinction below a detected ceiling; there is no fade target in open sky. | Range/channel: Terrain. Fade: Live with a cached ceiling |
| **Raised Surface Softness** · **Terrain Distribution Strength** | Higher softness thins mist over locally raised surfaces/steps. Higher distribution favors sheltered low areas more strongly; `0` disables that additional weighting. The map must have usable terrain variation. | Terrain |
| **Volume Ground Subdivisions** · **Terrain Subdivisions** · **Terrain Max Edge Height** | Volume subdivisions sharpen the *render* height/support cache (`64–128`, with terrain and a compatible master). The other subdivisions are the gameplay ground grid. Max Edge Height helps reject discontinuities in that terrain grid; it is not a world height limit. | Terrain; the gameplay grid is not the normal editor preview |
| **Enable Terrain Flow** · **Terrain Flow Speed** · **Max Terrain Flow Speed** | Play-only downhill flow of the simulated field. Higher speed makes slopes flow faster; cap limits steep regions. Requires terrain conformity and usable slopes. Neither setting changes the geographic height of the fog. | Play; refresh terrain if the slopes change |

**Stacked rooms:** Use a separate area per floor, bounded narrowly in XY. Put each origin near its own floor and tune trace ranges before increasing density or grid size. For cuts between levels, use a finite-height Exclude zone on the relevant area, not a global one. Check **Ground Height** and **Ceiling Gap** in the inspector. Neither terrain caching nor room scheduling is a wall/portal solver; don't overlap dense areas unless additive density is intentional.

### Interaction, performance and diagnostics

| Details control | Effect and direction | When |
| --- | --- | --- |
| **Trail Recovery** · **Vortex Persistence** · **Density Recovery Half Life** | Longer half-life keeps the cleared path, disturbance velocity, or displaced underlying mass away from equilibrium longer, respectively. These are three different recovery curves. | Play |
| **Interaction Radius / Strength / Velocity Scale** · **Interaction Height** | Scale incoming impulses' footprint, clearance, and velocity (`1` is neutral); velocity `0` leaves clearance but removes the added push/swirl. Height is the vertical tolerance from supported ground, not the rendered height. | Play, on new impulses |
| **Swirl Visibility** · **Wake Definition** · **Character Wake Shape** | Higher Swirl Visibility makes moving detail bend more. Wake Definition shows displaced rims/rolls only with suitable movement; the analytic paired ribbons need Fine Patches. Character Wake Shape steers supported character sweeps toward forward push/side vortices, not arbitrary Blueprint bursts. | Play |
| **Vortex Preservation** · **Diffusion** | Higher preservation strengthens curls; `0` removes added confinement. Higher diffusion smooths the field and can erase fine wakes. | Play |
| **Simulation Enabled** · **GPU Fluid Solver** · **Interpolate GPU Fluid Rendering** | Disable simulation to pause the field, not remove mist. GPU may fall back to CPU if unsupported; check **Is GPU Fluid Solver Active**. Interpolation is GPU-only and softens steps with up to a simulation step of latency. | Play; rebuild for solver/interpolation |
| **Simulation Resolution** · **Simulation Rate** · **GPU Pressure Iterations** | Grid cells per axis, steps/sec, and GPU-only pressure passes. Increasing them raises cost; it does not increase the native fog Z grid. Resolution requires rebuild. Rate and pressure feed the running solver; using a preset can still rebuild if the grid changed. | Play |
| **Render Tiles Per Axis** | `1` uses one proxy. Larger values may help trim off-camera volume work but add proxy/setup overhead. Requires the `IGM_TileBounds` material contract. Does not split the solver or increase sampling quality and is not the editor preview's tiling control. | Rebuild Volume, Play |
| **Visibility Scheduling** · **Scheduling Mode** | Off is best for initial tests and cinematic/non-player cameras. **Camera Visibility** can run Full, Reduced or Dormant based on the local player camera and distance. **Player Room** activates the area for the local pawn's supported floor; unoccupied rooms can stop rendering. | Play |
| **Offscreen Simulation Hz** · **Warm Simulation Distance** · **Visibility Padding** | Camera Visibility only. Higher rate updates near offscreen areas faster; larger warm range retains more areas at reduced rate; larger padding reduces rapid frustum switching. | Play |
| **Room Activation Padding / Height** · **Visibility Grace Time** | Larger room padding wakes sooner horizontally; larger height tolerates feet above the floor but can catch the wrong level, especially without a detected ceiling. Longer grace keeps full activity after leaving. | Play; room padding/height only in Player Room |
| **Editor Volume Preview** · **Animate Editor Preview** · **Use Authored Mist Zones Only** | Preview toggle affects only editor rendering; animate freezes/unfreezes editor motion. Authored-only requires an enabled Include zone to have coverage. | Editor for first two; third uses zone cache in Play |
| **Show Editor Visualization** · **Editor Debug View** · **Show Debug Labels** | Selected-area debug overlays/labels only. They do not change rendered fog; live clearance/flow data require a running simulation. | Editor or PIE diagnostics, not a Shipping effect |

## 3. Author where mist appears

1. Aim a Lit perspective viewport at the target floor. Select the volume area. In **Mist | Preview and Zones**, click **Include Zone**, **Exclude Zone**, **Wind Zone** or **Density Zone**. The newly selected zone is assigned to that area. On manual placement, assign **Affected Area** or leave it unset to affect overlapping areas in that world.
2. Set **Extent** (local half-size, cm) or scale the zone, unlike the main area. Toggle **Elliptical Footprint** for rounded islands. **Edge Fade** increases the blend *inside* the boundary; `0` is hard. **Infinite Height** ignores the Z bounds; turn it off and limit Z for stacked floors. **Enabled** toggles that zone.
3. Control placement with **Include Zone** plus **Use Authored Mist Zones Only** on the area. With no enabled Include zone, it has no coverage. To cut a trail or puddle, overlap an **Exclude Zone** with higher **Coverage Strength**, and add an edge fade. Exclusions take priority over inclusion.
4. Use **Density Zone → Mist Amount** for thickness-neutral local extinction: `0` removes that zone's fog amount, `1` is neutral, `1.5` is denser, range `0–3`. It doesn't grant new coverage. **Include Zone** can also set **Mist Amount**. Use **Wind Zone** rotation around Z to set its arrow, and **Wind Speed** (`0` calms that area); the edge blends into the global wind.
5. Editor preview shows location/feathering. At runtime after changing zone geometry/switches, use **Rebuild Exclusions** on each affected area. For a scripted fog pulse at fixed zone bounds, set **Mist Amount** on a zone (its setter schedules the refresh). Avoid rebuilding zone geometry each frame.

<a name="blueprint-recipes"></a>
## 4. Blueprint recipes

### Continuous weapon sweep

Add a second **Interactive Mist Emitter** to the Character Blueprint at the moving sword-tip socket or an attached component. Attach it to the actual weapon transform, not the capsule. Start with **Use Owner Feet**, **Require Ground Contact** and **Emission Enabled** off. Try **Radius = 85 cm**, **Strength = 1**, **Push Speed = 100 cm/s**, **Sweep Speed = 0**, **Swirl Speed = 260 cm/s**, **Reference Speed = 500 cm/s**. Use an Anim Notify State for the attack window or matching beginning/ending events on the Character:

- At Begin: obtain the owning character (in an AnimBP, **Try Get Pawn Owner** → cast to the character), get `WeaponMistEmitter`, then call **Set Mist Emission Enabled**. **Target = WeaponMistEmitter**, **Enabled = true**.
- At End and on montage cancel/interruption, call **Set Mist Emission Enabled** on the same target with **Enabled = false** to reset the previous sweep position.
- If a sweep has no effect, verify socket movement, **Minimum Speed**, target area and the socket's height relative to ground. Raise **Interaction Height** only enough to catch intended impacts; high sword arcs need not clear the floor.

### Exact footstep, impact, or a gameplay event

- A foot socket emitter can leave continuous emission off and use **Emit Mist Burst**, **Target = that emitter**, **Strength Multiplier = 1** at the footfall notify. For a socket-driven position, turn **Use Owner Feet** off and set the trace distance and channel for the target floor. **Require Ground Contact** also requires a Character to be grounded according to Character Movement. For an airborne hit, send a confirmed impact point through **Disturb Ground Mist**. Use one source when you want a single trail.
- For a hit already calculated by gameplay, **Break Hit Result** and use **Impact Point**. Make an **Interactive Mist Impulse**: **Start** and **End** = impact point for a burst (or different world positions for a sweep), **Radius = 100 cm**, **Strength = 0.8**, **Maintain Presence = false**, **Push Speed = 120 cm/s**, **Sweep Speed = 0**, **Swirl Speed = 60 cm/s**. On the **Interactive Mist Subsystem** (get the World Subsystem from the gameplay world), call **Disturb Ground Mist**, feeding **Impulse** and the event's execution flow. **Return Value** counts accepting areas. For just one area, **Add Impulse** on its reference returns a bool. A queue acceptance is not a guarantee of visible deposition: terrain, input gates, scheduling and raster budget still apply.
- Strength is clearance, positive push is outward, positive or negative swirl changes rotation direction. **Maintain Presence** is a stationary clearance floor; it neither stacks clearance nor injects velocity. Increase radius enough to span several simulation cells.

### Emitter control reference

| Controls | Bigger / enabled effect |
| --- | --- |
| **Emission Enabled** · **Use Owner Feet** · **Require Ground Contact** | Enable automatic continuous emission; switch from the component location to Character capsule feet; reject emission without valid ground contact. All regular interaction is Play-only. |
| **Ground Trace Distance / Channel** | More distance reaches lower floors (and can hit the wrong one); choose the channel the intended ground blocks. Used with ground contact. |
| **Radius** · **Strength** · **Push / Sweep / Swirl Speed** | Wider/stronger clearing; signed speeds apply radial, along-sweep or rotational motion. Areas may scale all three aspects. |
| **Minimum Speed** · **Reference Speed** · **Teleport Distance** | Higher minimum filters slow movement; higher reference means more speed is needed for full strength. Lower teleport distance resets the path on smaller jumps. |
| **Idle Presence Strength** · **Foot Stride Width** · **Stride Length** | In feet mode, increase standing clearance, lateral gait offset, or distance per left/right cycle. Zero stride width disables synthetic lateral steps. For animation-accurate feet use socket bursts. |

## 5. Debugging and performance workflow

1. Reproduce with scheduling off, native master assigned, one area and one light. In the editor use **Preview and Zones** status, **Refresh Preview Terrain** and **Show Editor Visualization**. In Play verify **Is Volume Ready**, **Is GPU Fluid Solver Active**, **Get Effective Simulation Hz** and **Get Scheduling Reason**. **Get Maximum Visual Height** reports the shape cap, not a measured rendered plume. **Get Volume Ground Data At Location** outputs X=ground Z, Y=support, Z=terrain weight, W=ceiling Z; **Get Environment Visibility At Location** is `0` sheltered, `1` open/unavailable.
2. Choose **Open Multi-Area Inspector** in **Mist | Debug** or run `InteractiveMist.Debug.Open` in the editor. Select the exact world (Editor or PIE/Simulate) and an area row. Heatmaps include **Density (2D proxy)**, **Clearance**, **Total speed**, **Interaction curl**, **Coverage**, **Ground height**, **Ceiling gap** and **Raised surface weight**. The density proxy omits material noise and light. In running PIE, enable **Inject (PIE)** and drag to test, hold Shift to reverse swirl. **Clear Trails** on the inspector or **Clear Mist** on an area clears disturbances, not the base fog.
3. Tune **Apply Performance Preset** (or the area Blueprint node **Apply Performance Preset** with **Preset**). Settings are **Efficient** `96 / 20 Hz / 8`, **Balanced** `128 / 30 Hz / 12`, **High Motion** `192 / 45 Hz / 16` (grid/rate/GPU pressure). Watch actual render and game thread cost. The GPU solver uses an asynchronous diagnostic mirror; CPU queries such as **Get Clearance At Location** may lag. Inspect mirror age. **Set GPU Readback Budget** on the world subsystem throttles diagnostic copies only; the default is 4 per frame, `0` disables the cap. Don't remove the cap blindly for a large multi-area map.
4. Use visibility scheduling only after checking camera cuts, local pawn motion and unoccupied rooms. **Potentially Visible** proxies are not an occlusion result. Tiles, solver activity and voxel grid quality are separate. Profile identical camera paths using `stat unit`, `stat gpu` or Unreal Insights. Compare after warm-up and budget for all scene lights and fog, not just the solver.
5. For custom materials, copy the built-in master as a starting reference and keep the Volume-domain inputs, `IGM_` parameters, ground/amount/flow bindings and tile ownership. Updates do not rewrite custom materials or old project-specific assets. The bundled material is the reference for the aerial filter; swapping in older/custom masters can reintroduce repetition, skip lighting controls, or make tiles unsupported. Legacy Surface fallback uses a different control set and is not a substitute for native volume lighting.

### Quick regression checklist before shipping your project

- In Edit mode check preview on/off, Realtime animation, dark/sunlit areas, ground and ceilings at the actual camera heights.
- In Play check idle feet, walking trail and recovery, one burst, paused simulation, several overlapping rooms and offscreen transitions if enabled.
- Verify gameplay and performance in your own cooked target build; an editor test is not a packaging guarantee.
