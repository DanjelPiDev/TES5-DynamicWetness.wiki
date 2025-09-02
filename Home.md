# Dynamic Wetness (SkyrimWetEffect) — Modding API Guide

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

  // Depending on version: both clear exports may exist, prefer the Mask variant when present
  __declspec(dllexport) void   SWE_ClearExternalWetnessMask(RE::Actor*, const char* key);
}
```

> The mask variants pack low category bits and high-bit flags into one `unsigned`. The "Ex" version allows you to override gloss/spec bounds and multipliers.

Examples are coming... xD