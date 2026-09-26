---
title: Generic Features
type: docs
weight: 30
author_reviewed: false
editor_reviewed: false
---

`script.labeled_feature_generics` is a *generic feature dispatcher* — it knows nothing about specific button devices. Given a generic feature name (e.g. `Lights Off`, `Volume Up`, `Fan On`, `Night`, …) plus a scope it resolves the right entities in the scope and runs the correct service call against them.

## Labeled Feature Generics
`script.labeled_feature_generics` is called by mapping scripts (or directly) with `feature: <FeatureName>` and runs the matching generic action.

### Resolution algorithm
For each call, the script resolves a target entity set as follows:

1. **Scope set**: build the candidate set of entities in `scope`/`scope_id`:
   - `area` → all entities in `area_entities(scope_id)` plus entities of all devices in `area_devices(scope_id)`
   - `floor` → union of the above across all areas in `floor_areas(scope_id)`
   - `none` → empty (no scope filter)
2. **Label-resolved targets**: entities labeled `(Area |Floor |)Follower: <FeatureName>` that are in the scope set.
3. **Excluded**: entities labeled `<scope-prefix><FeatureName> Exclude: True` (e.g. `Area Lights Off Exclude: True`).
4. **If `label_targets - excluded` is non-empty → use that as the final target set.**
5. **Else → fallback**: enumerate entities in the scope set whose `domain` matches the feature's *default domain* (see table below), minus the excluded set.
6. **If still empty and the feature has no domain fallback** (e.g. `Ads`, `Night`) → trigger Error Mode.
7. **Run the feature's action** against the final target set.

This means a user can opt-in entities by labeling them `Area Follower: <Feature>` (most precise), or just rely on the domain default (e.g. all `light` entities in the area for `Lights Off`), and use `Exclude: True` to remove a specific entity from the fallback. Exclude has no effect when explicit follower labels are present because at that point the user has already deliberately opted-in the desired entities.

### `toggle` modifier
`labeled_feature_generics` accepts a `toggle` boolean field (passed through automatically by `labeled_feature_follower` and by mapping scripts that wish to force a toggle for a given action). When `toggle: true`, generics **does not** dispatch a single service call against the resolved entities. Instead, for each entity in `final_targets` it:

1. Evaluates whether the feature is currently enabled on that entity, using the same truth function the Labeled Features State template sensor applies to Leaders:
   - `(scope-prefix)<F> Enable: <v>` / `Disable: <v>` labels on the entity, first;
   - else the default truth — `state == <F>` (case-sensitive) OR `state in ['on','true','home','open','detected','active','unlocked']`;
   - `(scope-prefix)<F> Invert: True` flips the result after.
2. Calls `script.labeled_feature_follower` with `leader_enabled` set to the opposite of currently_enabled and `toggle: false` (the direction has already been computed; the follower just runs its standard per-entity action).

Per-feature toggle semantics live in the follower (which already owns Enable/Disable/Invert/domain action for the standard Leader → Follower flow), not in generics. There is **no** per-domain "toggle service" branch (`light.toggle`, `fan.toggle`, `media_player.media_play_pause`, `homeassistant.toggle`); the follower picks the right action per entity based on its labels and domain.

Evaluation is **per-entity, not aggregate**: a `Screen` feature resolved to 3 followers (two currently enabled, one disabled) dispatches one "set disabled" call to the two enabled entities and one "set enabled" call to the disabled one. If you want aggregate "any-on wins" semantics, that has to be a per-feature design decision — set Enable/Disable values that line up on the same direction for all followers.

### Generic feature catalog

| Feature | Default Domain Fallback | Action (toggle = false) | Action (toggle = true) |
|---|---|---|---|
| `Media Toggle` | `media_player` (most-recently-active — see below) | `media_player.media_play_pause` | same |
| `Media Play` | `media_player` (most-recently-active) | `media_player.media_play` | `media_player.media_play_pause` |
| `Media Pause` | `media_player` (most-recently-active) | `media_player.media_pause` | `media_player.media_play_pause` |
| `Media Next` | `media_player` (most-recently-active) | `media_player.media_next_track` | Error Mode (toggle invalid) |
| `Media Previous` | `media_player` (most-recently-active) | `media_player.media_previous_track` | Error Mode |
| `Media Seek Back` | `media_player` (most-recently-active) | `media_player.media_seek` `seek_position: max(current − 30s, 0)` — **silently falls back to `media_player.media_previous_track`** when the target's `supported_features` doesn't have the `SUPPORT_SEEK` bit (2) set | Error Mode |
| `Media Seek Forward` | `media_player` (most-recently-active) | `media_player.media_seek` `seek_position: current + 30s` — **silently falls back to `media_player.media_next_track`** when the target lacks `SUPPORT_SEEK` (2) | Error Mode |
| `Volume Up` | `media_player` (most-recently-active) | `media_player.volume_set` w/ `volume_level: min(current + 0.05, 1.0)` (5% step, single target) — **stepping** (see below) | Error Mode |
| `Volume Down` | `media_player` (most-recently-active) | `media_player.volume_set` w/ `volume_level: max(current − 0.05, 0.0)` (5% step, single target) — **stepping** | Error Mode |
| `Lights On` | `light` | `light.turn_on` | `light.toggle` |
| `Lights Off` | `light` | `light.turn_off` | `light.toggle` |
| `Lights Up` | `light` | `light.turn_on` w/ `brightness_step_pct: +10` — **stepping** | `light.toggle` |
| `Lights Down` | `light` | `light.turn_on` w/ `brightness_step_pct: -10` — **stepping** | `light.toggle` |
| `Fan On` | `fan` | `fan.turn_on` | `fan.toggle` |
| `Fan Off` | `fan` | `fan.turn_off` | `fan.toggle` |
| `Fan Up` | `fan` | `fan.increase_speed` | — (toggle delegates to follower; see below) |
| `Fan Down` | `fan` | `fan.decrease_speed` | — (toggle delegates to follower; see below) |

The `Volume Up` / `Volume Down` step is fixed at 5% and is applied via `volume_set` (rather than the integration's `volume_up` / `volume_down` defaults) so the increment is deterministic across integrations. Volume holds tick every 500 ms; lights hold every 300 ms (lights use `brightness_step_pct` so a shorter cadence feels right). The `Lights Up` / `Lights Down` step is fixed at 10% for now.

**Unknown / label-only features** (anything not in the catalog above — for example `Screen`, `TV Input`, `Bright`, `Accent`, `Ads`, `Night`, or any user-defined feature) resolve through the standard 4-step Provides resolver and then **delegate per-entity to `script.labeled_feature_follower`**. The follower applies the entity's own `(scope-prefix)<F> Enable:` / `Disable:` / `Invert:` / `Toggle:` labels and dispatches the correct domain-specific action. This is how a single `Area Provides: Screen` (or `(Area)Follower: Screen` plus `Screen Enable: HDMI1` / `Screen Disable: standby`) label on an entity is enough to make the feature work — no catalog entry is required, no service-call branch in generics is needed.

The catalog is therefore reserved for features that need *non-trivial* dispatch logic — media-player transport (most-recently-active target selection), seek with fallback to track-skip, stepping (hold loop + accumulator), light brightness step, etc. Plain "on/off/toggle this thing" features are covered by the unknown-feature follower-delegation path and don't need entries.

#### Media-player target selection (transport + volume + seek)

Every `media_player` generic feature — `Media Toggle`, `Media Play`, `Media Pause`, `Media Next`, `Media Previous`, `Media Seek Back`, `Media Seek Forward`, `Volume Up`, `Volume Down` — collapses the resolved follower set down to a **single, most-recently-active** `media_player` entity before dispatching the underlying service call. This avoids fan-out across an area's full speaker set, which otherwise causes double-press toggles (the second player flips the state the first one just set), volume drift on idle members of a speaker group, and seek/next/prev firing on whichever player happens to be sorted first rather than the one the user is actually listening on.

The selection algorithm runs once per call against `final_targets` (after Provides resolution, Exclude filtering and domain fallback). It picks the entity by these tiebreakers in order:

1. **Currently playing or buffering**, sorted by `last_changed` descending — the player that most recently transitioned into an active state wins.
2. Otherwise, the entity with the most recent `last_changed` overall (excluding `unknown` / `unavailable` / `none`).
3. As a final fallback (e.g. every candidate is unknown), `final_targets | first`.

Because the algorithm uses `last_changed`, "most recently active" survives the player going idle: if music played on the kitchen speaker an hour ago and on the office speaker five minutes ago and nothing is playing now, a `Volume Up` press in the kitchen still routes to the kitchen speaker because that's the one with the most recent state transition inside the kitchen's scope. It only crosses over when the office speaker becomes the most-recent across the *resolved scope's* media-player set.

This is also what makes the seek-fallback behaviour useful: the seek check inspects exactly one entity's `supported_features` bitmask. If `SUPPORT_SEEK` (2 / `MediaPlayerEntityFeature.SEEK`) is clear — common on Music Assistant queues, Snapcast, and some Squeezebox/streaming surfaces — the script silently dispatches `media_player.media_previous_track` (back) or `media_player.media_next_track` (forward) against the same selected target instead. No log line is emitted, because falling back to track skip is the desired behaviour on those integrations.

Lights, fans, and `Ads` / `Night` features are unaffected — they still target the full `final_targets` set.

### Stepping / hold loop (Volume Up/Down, Lights Up/Down)

Four features in the catalog are *stepping* features: `Volume Up`, `Volume Down`, `Lights Up`, `Lights Down`. Each one runs in one of two modes depending on whether the caller passed a `leader_entity_id`:

- **One-shot** — caller did not pass `leader_entity_id` (manual dispatch, or a mapping script that just wants a single step). The script fires the underlying service call exactly once.
- **Held / repeating** — caller passed `leader_entity_id` (typically the button entity that mapped into this dispatch). The script enters a repeat loop that exits as soon as `states(leader_entity_id)` changes off its initial value — i.e. the user releases the button, or the button entity fires another event. The tick cadence is **500 ms** for `Volume Up`/`Volume Down` and **300 ms** for `Lights Up`/`Lights Down` (volume needs a slower step to feel comfortable since it's auditory feedback; brightness wants the snappier rate). A 200-iteration safety cap (~60-100 s of continuous holding at those rates) protects against a stuck leader.

The two modes are chosen automatically — mapping scripts (and any future button-family dispatcher) just need to forward `leader_entity_id` to get repeat-while-held behavior for free. There is no per-feature "loop" flag and no per-mapping-script loop code; the loop lives in `labeled_feature_generics` exactly once.

Inside the loop:

- **Scope, Provides resolution, Exclude filtering, and most-recently-active media-player target selection all run once before the loop starts.** Every tick reuses the same resolved `final_targets` (lights) or `_media_target` (volume).
- The inter-tick wait uses `wait_template:` watching `states(leader_entity_id) != _hold_initial`, with `timeout: 500 ms` (volume) or `300 ms` (lights) and `continue_on_timeout: true`. On timeout the loop ticks forward and re-fires the service call; on the leader emitting a new event (typically `*_long_release` ~50–150 ms after physical release), the wait resolves immediately, the `while:` re-evaluates, and the loop exits with <50 ms latency instead of waiting out a full inter-step interval. (`wait_template:` is used rather than `wait_for_trigger:` because trigger entity_ids cannot be templated at script-load time.)

**Volume Up / Volume Down use a local accumulator** (not a re-read of `state_attr(target, 'volume_level')` each tick). Before the loop the script snapshots the starting volume level once into `_vol_start`; each iteration computes `[_vol_start ± 0.05, 0.0..1.0] | min/max` into the same `_vol_start` local and calls `media_player.volume_set` with that absolute value. State is never read inside the loop. This is critical for integrations like `lnxlink` whose state echoes lag the write — reading mid-loop would race the echo, causing the value to stall or oscillate; the accumulator pattern guarantees each `volume_set` call carries a unique, monotonically increasing (or decreasing) absolute value.

**Lights Up / Lights Down use HA's built-in `brightness_step_pct`** on each iteration's `light.turn_on` call. The light integration owns the relative arithmetic, so no accumulator is needed — the script just re-fires the same call each tick.

Fan Up / Fan Down (`fan.increase_speed` / `fan.decrease_speed`) intentionally stay one-shot — the integration already owns a coarse speed table, so repeat-while-held isn't meaningful.

### Calling `labeled_feature_generics` directly
The script accepts these fields (most are pass-through metadata from the caller):

- `feature` (required) — must match one of the catalog entries above (case-sensitive).
- `exclude_feature` (optional, defaults to `feature`) — the feature name used to build the Exclude label (`(Area |Floor |)<exclude_feature> Exclude: True`). This exists so that mapping scripts (like `labeled_feature_somrig`) can thread the *leader's* feature name through dispatched generic calls, keeping Exclude keyed on the leader (e.g. `Area Night Buttons Exclude: True` excludes an entity from every action dispatched by the Night Buttons leader) rather than on the dispatched generic action (`Area Lights Off Exclude: True`). When you call `labeled_feature_generics` directly you almost always want to leave this empty and let it default to `feature`.
- `scope`, `scope_id` — for area/floor resolution.
- `follower_entity_id`, `leader_entity_id` — used as fallback for area resolution when `scope_id` is empty.
- `leader_enabled` — pass-through for consistency.
- `toggle` (boolean, default `false`) — see the modifier section above.
- `error_mode` — `silent | log | alert | stop`. Standard Error Mode tiers as elsewhere.

When wired in via the standard Leader → Follower flow, all of these are passed automatically by `labeled_feature_follower` via its dispatch loop's `script` action items (see [The Dispatch Loop](/tech/home-assistant/label-based-features/custom-scripts/)).

### Persistent Snapshots — the `Set Snapshot` catalog entry
`Set Snapshot` is a catalog entry that writes a mapping payload into `sensor.labeled_features_state.snapshots[<snapshot_name>]` from inside a script — typically used by long-running scripts that need their working state to survive `mode: restart` re-entries.

The snapshots attribute is keyed by a short script-chosen identifier (e.g. `sleep_timeout`) → an arbitrary mapping payload whose schema is owned by the calling script. Passing `payload: {}` deletes the entry.

Fields (in addition to the standard ones):

- `feature: Set Snapshot` (selects this branch).
- `snapshot_name` (required) — the key under `snapshots`. Convention: short script-specific identifier like `sleep_timeout`, `audio_mood_in_flight`.
- `payload` (required, mapping) — the value to store. Empty mapping (`{}`) means "delete the entry."

Behavior:

1. Fires the `labeled_feature_snapshot_set` event with payload `{snapshot_name, payload, timestamp: now().timestamp()}`.
2. `sensor.labeled_features_state` listens for that event and merges (or, on empty payload, removes) the entry under `snapshots[snapshot_name]`.
3. Other ticks (`state_changed`, `labeled_feature_set`) carry the snapshots dict through unchanged.

Calling pattern:

```yaml
- action: script.labeled_feature_generics
  data:
    feature: Set Snapshot
    snapshot_name: sleep_timeout
    payload:
      media_player.bedroom_main_audio: 0.45
```

To clear:

```yaml
- action: script.labeled_feature_generics
  data:
    feature: Set Snapshot
    snapshot_name: sleep_timeout
    payload: {}
```

Reading back:

```jinja
{{ state_attr('sensor.labeled_features_state', 'snapshots').get('sleep_timeout', {}) }}
```

This is the persistence surface used by [`script.labeled_feature_sleep_timeout`](/tech/home-assistant/label-based-features/sleep-timeout-rewind/) to survive `mode: restart` re-entries. The fade snapshot needs to be read fresh on every dispatch (button mash, Night flip, Media Playing flip), and HA's script-local `variables:` block resets on every restart — so the sensor-attribute round-trip via Set Snapshot is the persistence layer.

### Manual Overrides — the `Set Feature` catalog entry
`Set Feature` is a catalog entry that writes an entry into `sensor.labeled_features_state.features` from outside the leader/follower flow. It does not dispatch anything against a domain pool. Use it when scripts, dashboards, or REST clients need to flip a feature without maintaining a synthetic leader entity.

Fields (in addition to the standard ones):

- `feature: Set Feature` (selects this branch).
- `target_feature` (required) — the feature name whose state to write (e.g. `Night`).
- `scope` — `area | floor | global`. Matches the `features` attribute's second-level key.
- `scope_id` — area_id, floor_id, or empty for `global`.
- `enabled` (boolean, required) — the value to record.

Behavior:

1. Fires the `labeled_feature_set` event with payload `{target_feature, scope, scope_id, enabled, timestamp: now().timestamp()}`.
2. `sensor.labeled_features_state` listens for that event and writes the entry into `features[target_feature][scope][scope_id] = {enabled, mode, last_changed_timestamp, triggering_leader: ''}`. `mode` is preserved from the existing entry if any; otherwise defaults to `leader`.
3. `automation.labeled_feature_leaders` sees the change via its normal `attribute: features` trigger and dispatches followers exactly as if a leader had driven the change. The empty `triggering_leader` means leader-label parsing is skipped — only the implicit feature dispatch fires.

Override durability: a manual override on a given `(target_feature, scope, scope_id)` triple is sticky until a leader mapped to that same triple actually changes state. Leader changes for different features (or different scopes of the same feature) do not clobber it. Features with no backing leaders at all remain manual-only because the sensor's drop-orphans logic only drops entries when no leader maps to them; manual entries with `triggering_leader: ''` are exempt.

Calling pattern:

```yaml
- action: script.labeled_feature_generics
  data:
    feature: Set Feature
    target_feature: Night
    scope: global
    scope_id: ''
    enabled: true
```

{{< examples title="Example labels" >}}
