# Unity 6.3 LTS — Breaking Changes

**Last verified:** 2026-02-13

This document tracks breaking API changes and behavioral differences between Unity 2022 LTS
(likely in model training) and Unity 6.3 LTS (current version). Organized by risk level.

## HIGH RISK — Will Break Existing Code

### Entities/DOTS API Complete Overhaul
**Versions:** Entities 1.0+ (Unity 6.0+)

```csharp
// ❌ OLD (pre-Unity 6, GameObjectEntity pattern)
public class HealthComponent : ComponentData {
    public float Value;
}

// ✅ NEW (Unity 6+, IComponentData)
public struct HealthComponent : IComponentData {
    public float Value;
}

// ❌ OLD: ComponentSystem
public class DamageSystem : ComponentSystem { }

// ✅ NEW: ISystem (unmanaged, Burst-compatible)
public partial struct DamageSystem : ISystem {
    public void OnCreate(ref SystemState state) { }
    public void OnUpdate(ref SystemState state) { }
}
```

**Migration:** Follow Unity's ECS migration guide. Major architectural changes required.

---

### Input System — Legacy Input Deprecated
**Versions:** Unity 6.0+

```csharp
// ❌ OLD: Input class (deprecated)
if (Input.GetKeyDown(KeyCode.Space)) { }

// ✅ NEW: Input System package
using UnityEngine.InputSystem;
if (Keyboard.current.spaceKey.wasPressedThisFrame) { }
```

**Migration:** Install Input System package, replace all `Input.*` calls with new API.

---

### URP/HDRP Renderer Feature API Changes
**Versions:** Unity 6.0+

```csharp
// ❌ OLD: ScriptableRenderPass.Execute signature
public override void Execute(ScriptableRenderContext context, ref RenderingData data)

// ✅ NEW: Uses RenderGraph API
public override void RecordRenderGraph(RenderGraph renderGraph, ContextContainer frameData)
```

**Migration:** Update custom render passes to use RenderGraph API.

---

## MEDIUM RISK — Behavioral Changes

### Addressables — Asset Loading Returns
**Versions:** Unity 6.2+

Asset loading failures now throw exceptions by default instead of returning null.
Add proper exception handling or use `TryLoad` variants.

```csharp
// ❌ OLD: Silent null on failure
var handle = Addressables.LoadAssetAsync<Sprite>("key");
var sprite = handle.Result; // null if failed

// ✅ NEW: Throws on failure, use try/catch or TryLoad
try {
    var handle = Addressables.LoadAssetAsync<Sprite>("key");
    var sprite = await handle.Task;
} catch (Exception e) {
    Debug.LogError($"Failed to load: {e}");
}
```

---

### Physics — Default Solver Iterations Changed
**Versions:** Unity 6.0+

Default solver iterations increased for better stability.
Check `Physics.defaultSolverIterations` if you rely on old behavior.

---

## LOW RISK — Deprecations (Still Functional)

### UGUI (Legacy UI)
**Status:** Deprecated but supported
**Replacement:** UI Toolkit

UGUI still works but UI Toolkit is recommended for new projects.

---

### Legacy Particle System
**Status:** Deprecated
**Replacement:** Visual Effect Graph (VFX Graph)

---

### Old Animation System
**Status:** Deprecated
**Replacement:** Animator Controller (Mecanim)

---

## Platform-Specific Breaking Changes

### WebGL
- **Unity 6.0+**: WebGPU is now the default (WebGL 2.0 fallback available)
- Update shaders for WebGPU compatibility

### Android
- **Unity 6.0+**: Minimum API level raised to 24 (Android 7.0)

### iOS
- **Unity 6.0+**: Minimum deployment target raised to iOS 13

---

## Migration Checklist

When upgrading from 2022 LTS to Unity 6.3 LTS:

- [ ] Audit all DOTS/ECS code (complete rewrite likely needed)
- [ ] Replace `Input` class with Input System package
- [ ] Update custom render passes to RenderGraph API
- [ ] Add exception handling to Addressables calls
- [ ] Test physics behavior (solver iterations changed)
- [ ] Consider migrating UGUI to UI Toolkit for new UI
- [ ] Update WebGL shaders for WebGPU
- [ ] Verify minimum platform versions (Android/iOS)

---

**Sources:**
- https://docs.unity3d.com/6000.0/Documentation/Manual/upgrade-guides.html
- https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/upgrade-guide.html

---

## 6.3 → 6.6

**Last verified:** 2026-11-28. Every item below comes from an official Unity upgrade
guide or what's-new page (URL per sub-heading). Items are paraphrased.

### 6.3 → 6.4 — https://docs.unity3d.com/6000.4/Documentation/Manual/UpgradeGuideUnity64.html
- **OnDisable** is now called for descendants on `Object.Destroy`. Remove any manual OnDisable propagation (it now double-fires).
- **Asset Database**: artifact dependencies reimport only when the artifact changes; some `ScriptedImporter`/`AssetPostprocessor` code may need `DependsOnSourceAsset` / `DependsOnArtifact`.
- **URP Compatibility Mode removed** (and the `URP_COMPATIBILITY_MODE` define). Custom render passes must use Render Graph.
- `LightShadowCasterMode`: `NonLightmappedOnly` → `ShadowMask`, `Everything` → `DistanceShadowMask` (auto-updated).
- SRP Core: `IVolume` removed; use `VolumeGizmoDrawer`.
- Project Auditor moved into the Editor; some analyzer APIs are now internal.

### 6.4 → 6.5 — https://docs.unity.com/en-us/engine/6000.5/manual/upgrade-guides/upgrade-guide-unity65
- **InstanceID APIs removed** (compile errors) → `EntityId`. `EntityId` is now **8 bytes**: never store it as `int` or downcast it.
- **Obsolete GameObject/Component accessors removed** (`rigidbody`, `rigidbody2D`, `collider`, `collider2D`, `renderer`, `camera`, `light`, `AddComponent(string)` …) → `GetComponent<T>()` / `AddComponent<T>()`.
- **2D physics low-level API renamed**: `LowLevelPhysics2D` → `PhysicsCore2D`, namespace `UnityEngine.LowLevelPhysics2D` → `Unity.U2D.Physics`. Use `UNITY_6000_5_OR_NEWER` for source compatibility.
- `Entities.ForEach`, `Job.WithCode`, `IAspect` removed → `IJobEntity`, `SystemAPI.Query`, `IJob`.
- Render Pipeline Core no longer depends on `com.unity.ugui`: add it explicitly if you use uGUI.
- **Android**: minimum API level 26 (Android 8.0); x86-64 removed; Gradle 9.1.0 / AGP 9.0.0 (custom Gradle templates and plug-ins may need changes). `renderOutsideSafeArea` now controls only cutout rendering; `Screen.fullScreen` has no effect on Android.
- Editor log is now project-local (`<Project>/Logs/Editor.log`); `-useGlobalLog` restores the old location.
- `System.Text.Json`, `System.Collections.Immutable`, `System.Reflection.Metadata`, `System.Runtime.CompilerServices.Unsafe` are provided by Unity; user copies are dropped from builds.

### 6.5 → 6.6 — https://docs.unity.com/en-us/engine/6000.6/manual/upgrade-guides/upgrade-guide-unity66
- **Android minimum OpenGL ES raised to 3.1** (irreversible). ES 3.0-only devices without Vulkan can no longer run the app.
- **Android icons**: only Adaptive icons; Legacy and Round icons are excluded from builds.
- **UI Toolkit**: legacy UXML Factory/Traits removed → `[UxmlElement]` / `[UxmlAttribute]`. `DefaultEventSystem.LegacyInputProcessor` removed; calls to `UIToolkitInputConfiguration.SetRuntimeInputBackend` no longer compile.
- **Cinemachine 3 is a core package**; Cinemachine 2 projects are auto-upgraded (different API and data format).
- **YAML serialization**: word wrapping disabled, "Reduce Version Control Noise" removed. Expect unrelated YAML diffs.
- Render Pipeline Core no longer depends on Terrain; add `com.unity.modules.terrain` if needed.
- A Development Build with the default Release managed-code variant no longer includes SRP debug overlays or Rendering Debugger runtime resources; set Managed Code Variant to Checked.
- Rendering Debugger legacy `DebugState`/`DebugUIDrawer` implementations no longer compile → `ISerializedDebugDisplaySettings`.

### Not sourceable
- NOT SOURCEABLE — Tilemap, Input System (Android) and Burst API changes for 6.4–6.6, not stated at the three upgrade guides above.
- NOT SOURCEABLE — 6.6 new-feature list: https://docs.unity3d.com/6000.6/Documentation/Manual/whats-new/unity66.html returned 404.
