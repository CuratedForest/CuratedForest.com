---
title: Button Label Mapping
type: docs
weight: 60
author_reviewed: false
editor_reviewed: false
---

Some use cases don't make sense for an environment based trigger but instead are more suited for a button based solution. These can use labels and areas too! They all rely on scripts, so be familiar with the [Custom Scripts, Automations, and Scenes](/tech/home-assistant/label-based-features/custom-scripts/) section — in particular the way a replacement-style `Script` label on a leader (with no tag) suppresses the implicit feature dispatch and lets the script take over completely.

The button-based feature stack is split into two layers, with a small shared error-handling helper:

1. **`script.labeled_feature_generics`** — a *generic feature dispatcher*. It knows nothing about specific button devices. Given a generic feature name (`Lights Off`, `Volume Up`, `Media Pause`, `Fan On`, `Night`, …) it resolves the right entities in the scope and runs the correct service call against them.
2. **Per-device mapping scripts** (e.g. `script.labeled_feature_somrig`) — translate a specific device's raw event names (`1_short_release`, `2_double_press`, …) plus contextual state (is media currently playing?) into one or more calls to `labeled_feature_generics`. One mapping script per button-device family.
3. **`script.labeled_feature_error_mode`** — a shared helper used by everything in this stack to dispatch the `silent` / `log` / `alert` tiers of Error Mode. The `stop` tier is intentionally left to each caller because a `stop:` inside the helper would only halt the helper, not its parent. Full reference on the [Global Features](/tech/home-assistant/label-based-features/global-features/) page.

This split keeps the generic catalog of "things a button could do" in one place, and lets each new device type contribute only the small translation table that's actually device-specific.

Mapping scripts are how a specific button device's raw events get translated into generic feature calls. They are short branching scripts: read the raw `feature` string (which is the event name from the button entity, e.g. `1_short_release`), evaluate any contextual state needed for the device family (typically "is anything in this area currently playing media?"), and call `script.labeled_feature_generics` one or more times with the appropriate generic feature.

Each new physical button device family gets its own mapping script. There are currently three mapping scripts:
- `script.labeled_feature_somrig` — IKEA Somrig / E2123 (dots).
- `script.labeled_feature_styrbar` — IKEA STYRBAR (4-button + dimmer wheel).
- `script.labeled_feature_symfonisk` — IKEA SYMFONISK Gen 2 Sound Remote.

## Wiring a Button

The button event entity should be labeled:

```
Feature Leader
Area Leader: <button_feature_name>
Area <button_feature_name> Script: script.labeled_feature_<device_family>
Area <button_feature_name> Arg feature: leaders.current_value
```

This is the standard "no-tag Script on a Leader" pattern: when the button's state changes (i.e. it emits a new event), the `Labeled Feature Leaders` automation dispatches the device's mapping script through the loop's `script` action item with `feature` set to the event string from the button entity's state, plus all the standard pass-through fields. Because the `Area <button_feature_name> Script:` label is replacement-style, the implicit feature dispatch is suppressed and only the mapping script runs.

Followers within the area (or floor, depending on the leader's scope prefix) participate via their existing `(Area |Floor |)Follower: <GenericFeature>` labels — e.g. `Area Follower: Lights Off`, `Area Follower: Night`. The mapping script doesn't reference those labels directly; it just calls `labeled_feature_generics` for the appropriate generic feature, and that's where label resolution happens.

## `script.labeled_feature_somrig`
Maps the IKEA Somrig (and other 2-button) device events into generic feature calls. The Somrig produces events of the form `1_short_release`, `1_long_press`, `1_double_press`, and similarly for button 2 (other variants like `1_long_release` and `1_initial_press` are ignored). The IKEA E2123 (dots) variant produces `dots_N_*` events — these are mapped to `N_*` first so both device types share the same logic.

**Inputs (passed automatically by the `Labeled Feature Leaders` automation alongside the Script dispatch — see [The Dispatch Loop](/tech/home-assistant/label-based-features/custom-scripts/)):**

- `feature` — raw event string from the button entity (e.g. `1_short_release`, `dots_2_double_press`).
- `leader_feature` — the leader's labeled feature name (e.g. `Night Buttons`). The leaders automation always sets this to the feature name it dispatched the script for. The somrig script uses it to scope Exclude evaluation: entities labeled `(Area |Floor |)<leader_feature> Exclude: True` are excluded from **both** the `media_playing` evaluation **and** every downstream `labeled_feature_generics` call. The downstream calls receive it via the `exclude_feature` field so that Exclude is keyed on the leader, not on whichever generic action happened to fire.
- `scope`, `scope_id`, `follower_entity_id`, `leader_entity_id`, `leader_enabled`, `toggle`, `error_mode` — standard pass-through.

**Contextual state:** the script computes `media_playing` by inspecting `media_player` entities in the resolved scope (area or floor — mirrors the `labeled_feature_generics` scope set), with any entities matched by the leader's Exclude label filtered out first. This is the only contextual signal it uses; other button-style features like night-mode awareness now live as their own generic features and are dispatched the same way as everything else.

**Scoping and Exclude:** the somrig script builds the same scope entity set that `labeled_feature_generics` uses (`area_entities` + `device_entities` for `area`, union over `floor_areas` for `floor`). When `leader_feature` is set, entities labeled `<leader_feature> Exclude: True` or `<scope-prefix><leader_feature> Exclude: True` and which fall inside the scope set are removed from the `media_playing` check. The same `leader_feature` is then forwarded as `exclude_feature` on every dispatched `labeled_feature_generics` call, so Exclude is consistently keyed on the leader's feature name (e.g. `Area Night Buttons Exclude: True` opts an entity out of every action the Night Buttons leader can dispatch — `Lights Off`, `Media Pause`, `Fan On`, `Night`, …).

**Event → generic-feature mapping:**

| Event | Playing | Not Playing |
|---|---|---|
| `1_short_release` | `Lights Off` (floor scope) + `Media Pause` | `Lights Off` (floor scope) |
| `2_short_release` | `Media Pause` | `Media Play` |
| `1_double_press` | `Media Seek Back` | `Fan On` (with `toggle: true`) |
| `2_double_press` | `Media Seek Forward` | `Night` |
| `1_long_press` | `Volume Up` | `Media Input` (with `toggle: true`) |
| `2_long_press` | `Volume Down` | `Ads` |

Only the canonical "user did the thing" events — `*_short_release`, `*_double_press`, and `*_long_press` — are tracked. All other event variants from the device (`*_initial_press`, `*_long_release`, etc.) are deliberately ignored.

The `1_double_press` Not-Playing branch (`Fan On`) and the `1_long_press` Not-Playing branch (`Media Input`) always call `labeled_feature_generics` with `toggle: true` so the target flips state regardless of the caller-passed toggle value. Every other branch passes through the incoming `toggle` value unchanged (so a `Toggle: True` label on the button entity itself is still honored everywhere it makes sense).

**Long-press repeat behavior:** the two *stepping* long-press branches — `1_long_press` Playing (`Volume Up`) and `2_long_press` Playing (`Volume Down`) — dispatch the matching generic feature exactly once each, passing `leader_entity_id` through. The repeat-while-held loop lives in `labeled_feature_generics` (see [Stepping / hold loop](/tech/home-assistant/label-based-features/generic-features/)), so somrig does not need its own loop — it just forwards `leader_entity_id` and the generic dispatcher takes care of holding the action open until the button is released. The Not-Playing long-press branches are not stepping features and run once: `1_long_press` Not-Playing dispatches `Media Input` as a toggle that fires once, exactly like the `2_long_press` Not-Playing `Ads` toggle. `Media Input` is user-defined (no `feature_meta` entry) and resolves via `(Area |Floor |)Follower: Media Input` labels, like `Screen`/`TV Input` on symfonisk.

`Lights Off` is the one feature the somrig script does not dispatch at the caller's scope: both the Playing and Not-Playing `1_short_release` branches forward `scope: floor` (with `scope_id` set to the leader's resolved floor). This is intentional — a single short-press on any button in the house should clear every light on that floor, not just the area the button happens to live in. Every other generic feature dispatched from somrig uses the scope passed in by the leader automation. Exclude on the leader's feature (`<scope-prefix><leader_feature> Exclude: True`) still applies to the floor-scoped `Lights Off` call because `exclude_feature` is forwarded independently of `scope` / `scope_id`.

## `script.labeled_feature_styrbar`
Maps the IKEA STYRBAR (4-button + dimmer wheel) device events into generic feature calls. STYRBAR produces these events: `on`, `off`, `brightness_move_up`, `brightness_move_down`, `brightness_stop`, `arrow_left_click`, `arrow_left_hold`, `arrow_left_release`, `arrow_right_click`, `arrow_right_hold`, `arrow_right_release`.

The arrow events are implemented: `arrow_left_click` toggles house-wide night mode (generic `Night` at global scope, forced `toggle: true` — mirrors symfonisk `dots_2_double_press`), `arrow_left_hold` turns off the area's lights, and the right arrow dispatches the user-defined label-only features `Eating` (area scope) on click and `Bright` (floor scope) on hold. `Eating` and `Bright` have no `feature_meta` entries — they resolve entirely via `(Area |Floor |)Follower: Eating` / `(Area |Floor |)Follower: Bright` labels on the target entities.

The `*_release` and `brightness_stop` events are deliberately not represented at all. The hold loop inside `labeled_feature_generics` already exits on the leader's state change (see [Stepping / hold loop](/tech/home-assistant/label-based-features/generic-features/)), so the explicit "the user just let go" event isn't needed by this script.

**Inputs:** identical to `labeled_feature_somrig` (`feature`, `leader_feature`, `scope`, `scope_id`, `follower_entity_id`, `leader_entity_id`, `leader_enabled`, `toggle`, `error_mode`). All standard pass-through fields are forwarded on every downstream `labeled_feature_generics` call. `leader_feature` is forwarded as `exclude_feature` on every dispatched call, exactly as in somrig, so `(Area |Floor |)<leader_feature> Exclude: True` on an entity opts it out of every action this script can dispatch.

**Event → generic-feature mapping (scopes mixed — area default; Night global; Bright floor):**

| Event | Action |
|---|---|
| `on` | `Lights On` (one-shot) |
| `off` | `Lights Off` (one-shot) |
| `brightness_move_up` | `Lights Up` — forwards `leader_entity_id`, so generics runs the hold loop until the wheel stops moving |
| `brightness_move_down` | `Lights Down` — hold loop |
| `brightness_stop` | ignored (loop exits on state change) |
| `arrow_left_click` | `Night` with `toggle: true`, `scope: none` (global — toggles house-wide night mode, mirrors symfonisk `dots_2_double_press`) |
| `arrow_left_hold` | `Lights Off` (one-shot, area scope) |
| `arrow_right_click` | `Eating` (area scope, label-only user feature) |
| `arrow_right_hold` | `Bright` (floor scope resolved from leader/follower via `floor_areas()`, label-only user feature — same floor-wide `Bright` as symfonisk `dots_1_long_press`) |
| `arrow_left_release`, `arrow_right_release`, all `*_initial_press` | not represented; falls through silently |

The script still does not compute `media_playing` — it has no media-dependent branches — but the prologue now also resolves the leader's floor id (mirroring the symfonisk prologue) so the floor-scoped `Bright` branch has a `scope_id` to dispatch with.

**Wiring** is identical to somrig — replace `script.labeled_feature_somrig` with `script.labeled_feature_styrbar` in the label set on the button entity:

```
Feature Leader
Area Leader: <button_feature_name>
Area <button_feature_name> Script: script.labeled_feature_styrbar
Area <button_feature_name> Arg feature: leaders.current_value
```

## `script.labeled_feature_symfonisk`
Maps the IKEA SYMFONISK Gen 2 Sound Remote events into generic feature calls. SYMFONISK produces these events: `toggle`, `track_previous`, `track_next`, `volume_up`, `volume_down`, `volume_up_hold`, `volume_down_hold`, `dots_1_initial_press`, `dots_1_long_press`, `dots_1_short_release`, `dots_1_long_release`, `dots_1_double_press`, `dots_2_initial_press`, `dots_2_long_press`, `dots_2_short_release`, `dots_2_long_release`, `dots_2_double_press`.

This script **mixes scopes per event** — the transport keys go global, the volume rocker is split between area-light control on short taps and area-vs-global on long-hold (depending on whether media is playing), and the two `dots_*` buttons each carry their own user-tuned scope. The full prologue from `labeled_feature_somrig` is reused so the volume_*_hold branches can read the same `media_playing` signal somrig uses (including Exclude filtering and the 4-step `Media Player` Provides resolver).

**Inputs:** identical to `labeled_feature_somrig`. `leader_feature` is forwarded as `exclude_feature` on every dispatched call.

**Ignored events:** `*_initial_press` and `*_long_release` for both dots — not represented in the choose: at all.

**Event → generic-feature mapping:**

| Event | media_playing | Scope used | Action |
|---|---|---|---|
| `toggle` | n/a | `none` (global) | `Media Toggle` |
| `track_previous` | n/a | `none` | `Media Previous` |
| `track_next` | n/a | `none` | `Media Next` |
| `volume_up` | n/a | caller's scope (area) | `Lights On` — single taps always control area lights, regardless of whether anything is playing |
| `volume_down` | n/a | caller's scope (area) | `Lights Off` |
| `volume_up_hold` | playing | `none` | `Volume Up` — forwards `leader_entity_id` (hold loop in generics) |
| `volume_up_hold` | not playing | caller's scope (area) | `Lights Up` — hold loop |
| `volume_down_hold` | playing | `none` | `Volume Down` — hold loop |
| `volume_down_hold` | not playing | caller's scope (area) | `Lights Down` — hold loop |
| `dots_1_short_release` | n/a | caller's scope (area) | `Screen` with `toggle: true` |
| `dots_1_double_press` | n/a | caller's scope (area) | `TV Input` with `toggle: true` |
| `dots_1_long_press` | n/a | `floor` (resolved from `leader_entity_id`/`follower_entity_id`) | `Bright` with `toggle: true` |
| `dots_2_short_release` | n/a | caller's scope (area) | `Ads` with `toggle: true` |
| `dots_2_double_press` | n/a | `none` (global) | `Night` with `toggle: true` |
| `dots_2_long_press` | n/a | caller's scope (area) | `Accent` with `toggle: true` |

The `Screen`, `TV Input`, `Bright`, and `Accent` features are user-defined: they have no entries in `feature_meta`, so they resolve entirely via `(Area |Floor |)Follower: <FeatureName>` (or `Provides:` shorthand) labels on the target entities. `Ads` and `Night` carry the same toggle semantics as everywhere else (`homeassistant.toggle` on whatever's labeled in scope). All six dots_* branches force `toggle: true` regardless of the caller-passed value — every dots button on this remote is explicitly a toggle action.

The volume rocker is deliberately rebound:

- **Single taps** (`volume_up` / `volume_down`) always control **area lights**, on the theory that grabbing the remote and tapping volume in a room with nothing playing should turn the lights on/off, not be a no-op.
- **Long-hold** (`volume_up_hold` / `volume_down_hold`) branches on `media_playing` in the resolved scope: if anything is playing it acts as global volume (so the remote's volume keys feel "right" regardless of where you're standing); if nothing is playing it dims the area's lights (the natural extension of the single-tap behavior).

The transport keys (`toggle`, `track_previous`, `track_next`) are always **global** (`scope: none`) so the remote works as a house-wide transport regardless of which area it's pressed in. This matches the muscle-memory of a sound-remote: pressing skip should always do the right thing on whatever is currently playing.

`dots_1_long_press` is the only event that **uses floor scope** — the user's `Bright` feature is intentionally a floor-wide toggle. The script resolves the floor id from `leader_entity_id` / `follower_entity_id` via `floor_areas()` in the prologue, so it works regardless of whether the caller passed `scope_id`.

**Wiring** mirrors somrig and styrbar:

```
Feature Leader
Area Leader: <button_feature_name>
Area <button_feature_name> Script: script.labeled_feature_symfonisk
Area <button_feature_name> Arg feature: leaders.current_value
```

## Adding a new button mapping script
For a different button family (e.g. IKEA STYRBAR, Hue dimmer, custom MQTT button):

1. Create a new script named `script.labeled_feature_<device_family>`.
2. Accept the same standard fields (`feature`, `scope`, `scope_id`, `follower_entity_id`, `leader_entity_id`, `leader_enabled`, `toggle`, `error_mode`).
3. Use a `choose:` block to branch on the raw event names this device produces.
4. For each branch, evaluate whatever contextual state makes sense for that device family (media playing, time of day, etc.) and call `script.labeled_feature_generics` once per generic feature you want to dispatch.
5. Wire it in to your button entity using the same no-tag-`Script`-on-a-Leader pattern described in **Wiring a Button** above.

The generic catalog lives in `labeled_feature_generics`; mapping scripts should never run service calls directly — they should always go through the generic dispatcher so that label resolution, Exclude, and the `toggle` modifier work consistently.

{{< examples title="Example labels" >}}
