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
Just Drop this into your project and include it
<a href="https://github.com/DanjelPiDev/TES5-DynamicWetness/blob/main/include/interfaces/DynamicWetness_PublicAPI.h">
  <img alt="Download DynamicWetness_PublicAPI.h" 
       src="https://img.shields.io/badge/DynamicWetness_PublicAPI.h-Download-blue?logo=github">
</a>


Little example:
```cpp
#pragma once
#include "DynamicWetness_PublicAPI.h"

namespace SWE_Link {
    using namespace SWE::API;  // pull in CAT_*, FLAG_*, GetEnvMask(), etc.

    static constexpr const char* kSweatID = "speedctrl_sweat";
    static constexpr const char* kSweatBlockID = "speedctrl_sweat_block";

    inline void Init() {
        static bool tried = false;
        if (tried) return;
        tried = true;

        if (!SWE::API::Init()) {
            spdlog::info("[SWE_Link] DynamicWetness not found");
            spdlog::info("[SWE_Link] Download from https://www.nexusmods.com/skyrimspecialedition/mods/158207");
        } else {
            spdlog::info("[SWE_Link] DynamicWetness API initialized");
        }
    }

    inline bool IsAvailable() {
        Init();
        return SWE::API::IsAvailable();
    }

    inline bool IsWorldWet(RE::Actor* a) {
        Init();
        if (!a || !IsAvailable()) return false;

        // Prefer compact env mask + decode helper for consistent logic
        const unsigned m = SWE::API::GetEnvMask(a);
        const auto env = SWE::API::DecodeEnv(m);
        const bool exposedWetWx = env.wetWeather && env.exteriorOpen && !env.underRoof;
        return env.inWater || exposedWetWx;
    }

    inline void SetSweat(RE::Actor* a, float v, float ttlSec, bool envIsWet) {
        Init();
        if (!a || !IsAvailable()) return;

        v = std::clamp(v, 0.0f, 1.0f);

        // If world is wet, let DynamicWetness handle visuals, remove overlay
        if (envIsWet) {
            SWE::API::ClearExternalWetness(a, kSweatID);
            return;
        }

        // Skin only, additive after SWE’s own wetness, no extra flags
        const unsigned mask = SWE::API::CAT_SKIN_FACE | SWE::API::FLAG_PASSTHROUGH;
        SWE::API::SetExternalWetnessMask(a, kSweatID, v, ttlSec, mask);
    }

    inline void ClearSweat(RE::Actor* a) {
        Init();
        if (!a || !IsAvailable()) return;
        SWE::API::ClearExternalWetness(a, kSweatID);
    }
}
```

### 

---

# Papyrus API

The plugin registers these natives for the `DynamicWetness` script (available after `kDataLoaded`).

Just Drop this into your project and include it

<a href="https://github.com/DanjelPiDev/TES5-DynamicWetness/blob/main/include/interfaces/SWE.psc">
  <img alt="Download SWE.psc" 
       src="https://img.shields.io/badge/SWE.psc-Download-blue?logo=github">
</a>
<a href="https://github.com/DanjelPiDev/TES5-DynamicWetness/blob/main/include/interfaces/SWE.pex">
  <img alt="Download SWE.pex" 
       src="https://img.shields.io/badge/SWE.pex-Download-blue?logo=github">
</a>