---
title: Area Label Mapping
type: docs
weight: 100
author_reviewed: false
editor_reviewed: false
---

The label-wiring half of the [Area Based Features](/tech/home-assistant/label-based-features/area-based-features/) stack: how the scope prefix on a `Provides:` label behaves, the full label catalog, and how select option pools are populated.

## Scope semantics
The scope prefix on a `Provides:` label decides three things together: where the generated entity lives, what entity pool it draws from, and which Option labels participate.

| Label on area | Scope | Dynamic-option pool for select features | `scope_id` used in object_id |
|---|---|---|---|
| `Area Provides: <F>` | `area` | `area_entities(this_area)` + entities of `area_devices(this_area)` | `<this_area_id>` |
| `Floor Provides: <F>` | `floor` | union over `floor_areas(this_area's floor)` | `<floor_id_of_this_area>` |
| `Provides: <F>` (bare) | `none` | **entire entity pool** (no scope filter applied) | `<this_area_id>` — entity lives in the area carrying the label, but consumes from the global pool |

Floor-scoped declarations on multiple areas in the same floor are deduplicated by `scope_id` (one floor-wide entity, not one per area).

Matching Option labels on entities follow the same scope-prefix convention:

| Label on entity | Contributes to |
|---|---|
| `Area Provides Option: <F>` | Area-scoped `<F>` features in the entity's area |
| `Floor Provides Option: <F>` | Floor-scoped `<F>` features in the entity's floor |
| `Provides Option: <F>` (bare) | **None-scoped `<F>` features anywhere** (any area carrying bare `Provides: <F>` accepts this entity into its pool) |

`(scope-prefix)Provides <F> Exclude: True` on an entity opts it out at the matching scope.

## Label catalog (Area Based)

**On areas:**

```
(Area |Floor |)Provides: <FeatureName>                                  # create the feature
(Area |Floor |)Provides Options: <FeatureName>: <v1>|<v2=label2>|<v3>   # static options for a select
(Area |Floor |)Provides <FeatureName> Initial: <value>                  # initial state
(Area |Floor |)Provides <FeatureName> Icon: mdi:foo                     # icon override
(Area |Floor |)Provides <FeatureName> Component: <component>            # override default component (select)
(Area |Floor |)Provides <FeatureName> Min: <number>                     # number component
(Area |Floor |)Provides <FeatureName> Max: <number>                     # number component
(Area |Floor |)Provides <FeatureName> Step: <number>                    # number component
(Area |Floor |)Provides <FeatureName> Unit: <string>                    # unit_of_measurement
(Area |Floor |)Provides <FeatureName> Device Class: <string>            # device_class
```

**On entities (for select-feature option pools):**

```
(Area |Floor |)Provides Option: <FeatureName>                           # contribute to the pool
(Area |Floor |)Provides Option <FeatureName>: <custom_dropdown_label>   # override displayed label
(Area |Floor |)Provides <FeatureName> Exclude: True                     # opt out of the pool
```

## Static + dynamic option pools
Three ways to populate a select's options, combinable:

1. **Pure dynamic** — only `Provides: <F>` on the area. Options = entities labeled `(scope-prefix)Provides Option: <F>` in scope. Custom display labels via `(scope-prefix)Provides Option <F>: <label>` on the entity. Falls back to `friendly_name` if no override.
2. **Pure static** — only `Provides Options: <F>: a|b|c` on the area. (Implies `Provides: <F>` if not also declared.) Pipe-delimited; `value=label` form supported (`Provides Options: Mode: all=All|none=None|presence=Area Presence`).
3. **Combined** — both labels present. Static options first, dynamic entities appended.

The pipe delimiter (`|`) was chosen because label values can contain commas (friendly names). Whitespace is trimmed around each segment.

{{< examples title="Example labels" >}}
