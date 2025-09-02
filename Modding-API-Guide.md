# Dynamic Wetness (SkyrimWetEffect) - Modding API Guide

This page shows how to drive **SkyrimWetEffect** (Dynamic Wetness) from **C++** and **Papyrus**: apply "wetness" to actors, control *which* parts get wet (skin / hair / armor / weapons), and query the environment (water, rain/snow, roof, heat, exterior). It includes a drop-in C++ helper and ready-to-paste Papyrus snippets.

---

## Quick glossary

- **Intensity**: `0.0 ... 1.0` wetness value you set per actor + key.
- **TTL (durationSec)**: how long your value should live (seconds). Re-send before TTL expires to "keep it alive".
- **Category bits (low 4 bits)**: choose the material groups affected by your value (bitmask).
- **Flags (high bits)**: modifiers for the mixer/drying logic, packed into the same `unsigned` argument as category bits (C++), or emulated from Papyrus (see patterns below).


### Category bits (low 4 bits)

```c
CAT_SKIN   = 1u << 0
CAT_HAIR   = 1u << 1
CAT_ARMOR  = 1u << 2
CAT_WEAPON = 1u << 3
```

### Flags (high bits in the same int)

```c
FLAG_PT      = 1u << 16  // "passthrough" source
FLAG_NO_DRY  = 1u << 17  // ignore the auto-dry step from the controller
FLAG_ZERO    = 1u << 18  // zero-base selected categories before mixing
```

> Pack your categories and flags into a single `unsigned` (e.g. `CAT_SKIN | FLAG_PT | FLAG_NO_DRY`). Internally, the plugin separates low category bits from high-bit flags.

### Environment mask (C++ convenience)

`SWE_GetEnvMask(actor)` returns a bitmask:

```c
ENV_WATER         = 1u << 0
ENV_WET_WEATHER   = 1u << 1
ENV_NEAR_HEAT     = 1u << 2
ENV_UNDER_ROOF    = 1u << 3
ENV_EXTERIOR_OPEN = 1u << 4
```

---

## What the mixer does (mental model)

- **Base world wetness** (water, rain/snow) is computed per actor by the controller.
- Your **external sources** (by `key`) are **mixed per category**.
  - `FLAG_ZERO`: treat selected categories as if base = 0 before mixing (useful to *block* hair/armor while adding "sweat" to skin).
  - `FLAG_PT`: passthrough contributions are applied **after** base/other sources; handy for lightweight, additive effects.
  - `FLAG_NO_DRY`: prevents the controller’s auto-dry step from reducing your source while it is active. Use together with TTL or clear explicitly.
- **TTL > 0** makes the source auto-expire, **TTL ≤ 0** makes it persistent until you clear it.

---

# C++ API

### Exports (resolved at runtime)

```c++
extern "C" {
  __declspec(dllexport) void   SWE_SetExternalWetness(RE::Actor*, const char* key, float value, float durationSec);
  __declspec(dllexport) void   SWE_ClearExternalWetness(RE::Actor*, const char* key);

  __declspec(dllexport) void   SWE_SetExternalWetnessMask(RE::Actor*, const char* key,
                                                          float value, float durationSec, unsigned catMask /*cats|flags*/);

  // Optional extended form (if available in your build)
  __declspec(dllexport) void   SWE_SetExternalWetnessEx(RE::Actor*, const char* key, float value, float durationSec,
                                                        unsigned catMask /*low 4 bits only*/,
                                                        float maxGloss, float maxSpec,
                                                        float minGloss, float minSpec,
                                                        float glossBoost, float specBoost,
                                                        float skinHairMul);

  __declspec(dllexport) float  SWE_GetActorSubmergeLevel(RE::Actor*);
  __declspec(dllexport) bool   SWE_IsActorInWater(RE::Actor*);
  __declspec(dllexport) bool   SWE_IsWetWeatherAround(RE::Actor*);

  __declspec(dllexport) bool   SWE_IsNearHeatSource(RE::Actor*, float radius);
  __declspec(dllexport) bool   SWE_IsUnderRoof(RE::Actor*);
  __declspec(dllexport) bool   SWE_IsActorInExteriorWet(RE::Actor*);

  __declspec(dllexport) unsigned SWE_GetEnvMask(RE::Actor*);

  // ======== VERSION 1.4.0 FEATURES ========
  // Depending on version: both clear exports may exist, prefer the Mask variant when present
  __declspec(dllexport) void   SWE_ClearExternalWetnessMask(RE::Actor*, const char* key);

  // Returns the final 0..1 wetness after mixing
  __declspec(dllexport) float SWE_GetFinalWetness(RE::Actor* a);

  // Returns your per-key input (what was set via SetExternalWetness*)
  __declspec(dllexport) float SWE_GetExternalWetness(RE::Actor* a, const char* key);

  // Returns the world-only baseline before external sources
  __declspec(dllexport) float SWE_GetBaseWetness(RE::Actor* a);
}
```

> The mask variants pack low category bits and high-bit flags into one `unsigned`. The "Ex" version allows you to override gloss/spec bounds and multipliers.

### Drop-in helper

Copy this minimal header into your project (or adapt your existing one). It looks up the DLL and provides ergonomic wrappers:

```cpp
#pragma once

namespace SWE {
    // Categories (low 4 bits)
    constexpr unsigned CAT_SKIN   = 1u << 0;
    constexpr unsigned CAT_HAIR   = 1u << 1;
    constexpr unsigned CAT_ARMOR  = 1u << 2;
    constexpr unsigned CAT_WEAPON = 1u << 3;
    // Flags (high bits)
    constexpr unsigned FLAG_PT     = 1u << 16;
    constexpr unsigned FLAG_NO_DRY = 1u << 17;
    constexpr unsigned FLAG_ZERO   = 1u << 18;
    // Env mask bits
    constexpr unsigned ENV_WATER         = 1u << 0;
    constexpr unsigned ENV_WET_WEATHER   = 1u << 1;
    constexpr unsigned ENV_NEAR_HEAT     = 1u << 2;
    constexpr unsigned ENV_UNDER_ROOF    = 1u << 3;
    constexpr unsigned ENV_EXTERIOR_OPEN = 1u << 4;

    using SetMask_t = void (*)(RE::Actor*, const char*, float, float, unsigned);
    using Clear_t   = void (*)(RE::Actor*, const char*);
    using GetEnv_t  = unsigned (*)(RE::Actor*);
    using InWater_t = bool (*)(RE::Actor*);
    using WetWx_t   = bool (*)(RE::Actor*);

    inline SetMask_t  pSetMask = nullptr;
    inline Clear_t    pClearMask = nullptr;  // SWE_ClearExternalWetnessMask (preferred)
    inline Clear_t    pClearLegacy = nullptr; // SWE_ClearExternalWetness (fallback)
    inline GetEnv_t   pGetEnv  = nullptr;
    inline InWater_t  pInWater = nullptr;
    inline WetWx_t    pWetWx   = nullptr;

    inline void Init() {
        static bool tried = false;
        if (tried) return;
        tried = true;
        HMODULE h = GetModuleHandleA("DynamicWetness.dll");
        if (!h) h = GetModuleHandleA("DynamicWetness");
        if (!h) return;

        pSetMask     = reinterpret_cast<SetMask_t>(GetProcAddress(h, "SWE_SetExternalWetnessMask"));
        pClearMask   = reinterpret_cast<Clear_t>  (GetProcAddress(h, "SWE_ClearExternalWetnessMask"));
        pClearLegacy = reinterpret_cast<Clear_t>  (GetProcAddress(h, "SWE_ClearExternalWetness"));
        pGetEnv      = reinterpret_cast<GetEnv_t> (GetProcAddress(h, "SWE_GetEnvMask"));
        pInWater     = reinterpret_cast<InWater_t>(GetProcAddress(h, "SWE_IsActorInWater"));
        pWetWx       = reinterpret_cast<WetWx_t>  (GetProcAddress(h, "SWE_IsWetWeatherAround"));
    }
    inline bool Available() { Init(); return pSetMask && (pClearMask || pClearLegacy); }

    inline bool WorldWet(RE::Actor* a) {
        Init(); if (!a) return false;
        if (pGetEnv) {
            const unsigned m = pGetEnv(a);
            return (m & ENV_WATER) || (m & ENV_WET_WEATHER);
        }
        return (pInWater && pInWater(a)) || (pWetWx && pWetWx(a));
    }

    // Example: "sweat" on skin only, block non-skin while active
    inline void SetSweat(RE::Actor* a, float value01, float ttlSec) {
        Init(); if (!pSetMask || !a) return;
        value01 = std::clamp(value01, 0.0f, 1.0f);

        if (WorldWet(a)) { // if actually wet (swimming/raining), remove sweat keys
            if (pClearMask) { pClearMask(a, "my_mod_sweat"); pClearMask(a, "my_mod_sweat_block"); }
            else if (pClearLegacy) { pClearLegacy(a, "my_mod_sweat"); pClearLegacy(a, "my_mod_sweat_block"); }
            return;
        }
        // Additive skin "sweat", don't auto-dry, passthrough
        const unsigned skinMask = CAT_SKIN | FLAG_PT | FLAG_NO_DRY;
        pSetMask(a, "my_mod_sweat", value01, ttlSec, skinMask);

        // Force non-skin to zero while TTL holds
        const unsigned nonSkinZero = (CAT_HAIR | CAT_ARMOR | CAT_WEAPON) | FLAG_ZERO | FLAG_NO_DRY;
        pSetMask(a, "my_mod_sweat_block", 0.0f, ttlSec, nonSkinZero);
    }

    inline void ClearSweat(RE::Actor* a) {
        Init(); if (!a) return;
        if (pClearMask) { pClearMask(a, "my_mod_sweat"); pClearMask(a, "my_mod_sweat_block"); }
        else if (pClearLegacy) { pClearLegacy(a, "my_mod_sweat"); pClearLegacy(a, "my_mod_sweat_block"); }
    }
}
```

### 

### A couple more C++ one-liners

```cpp
// Is the actor "actually wet" due to world (water OR rain/snow)?
bool isWorldWet = SWE::WorldWet(actor);

// Under a roof? Near a heat source? (use exports if you prefer direct calls)
auto IsUnderRoof      = (bool(*)(RE::Actor*))GetProcAddress(h, "SWE_IsUnderRoof");
auto IsNearHeatSource = (bool(*)(RE::Actor*, float))GetProcAddress(h, "SWE_IsNearHeatSource");
if (IsUnderRoof && IsNearHeatSource && IsUnderRoof(actor) && IsNearHeatSource(actor, 150.0f)) {
    // optionally reduce your wetness application
}
```

---

# Papyrus API

The plugin registers these natives for the `DynamicWetness` script (available after `kDataLoaded`).

More Papyrus fun is coming soon (Because I love Papyrus)