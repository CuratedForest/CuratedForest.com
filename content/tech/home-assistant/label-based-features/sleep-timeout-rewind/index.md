---
title: Sleep Timeout & Rewind
type: docs
weight: 120
author_reviewed: false
editor_reviewed: false
---

`script.labeled_feature_sleep_timeout` is a composite-action feature that gradually fades media volume, mutes, holds the playback position with seek-back ticks, then unmutes and restores the original volume — typically used to wind down audio at night without abruptly cutting it off.

It composes with the rest of the system via the standard Leader/Follower dispatch loop. Unlike the per-button mapping scripts it carries no per-event mapping; it's a single resumable side-effect-ful sequence wrapped in `mode: restart`. Cancellation is handled **in-script** — there is no companion automation. Restarting the script during a fade re-evaluates the gate and either restarts the fade or cancel-restores.

## Gate rule
On every invocation (whether first-call or `mode: restart` re-entry) the script reads fresh values for two features from `sensor.labeled_features_state.features`:

```
should_run = night_enabled AND media_playing_enabled
```

- `night_enabled` — `features[<feature_night>][<scope>][<scope_id>].enabled`. `<feature_night>` defaults to `Night`.
- `media_playing_enabled` — `features[<feature_media_playing>][<scope>][<scope_id>].enabled`. `<feature_media_playing>` defaults to `Media Playing`.

The `leader_enabled` value passed by the dispatch loop is intentionally **ignored**. The script is dispatched from multiple entry points (button leader, Night follower, Media Playing follower) and each carries its own `leader_enabled`; reading both gate features fresh from the sensor guarantees consistent behavior regardless of which entry point fired.

## Re-trigger prelude — two branches

Before any gate evaluation runs, the script applies a **two-branch re-trigger prelude** that depends on *what the user did*. Both branches are gated on `original_volumes` being non-empty (i.e. a fade is already in flight):

- **Branch A — stepping interaction in progress (Volume Up/Down hold, Lights Up/Down hold).** The user is actively dialing the volume (or brightness). The hold loop inside `labeled_feature_generics` is writing `media_player.volume_set` against the same player every 300ms. If we restored to the snapshotted "original" we'd race those writes and the volume would bounce. Instead we **re-baseline the snapshot** to whatever `volume_level` currently reads — the user's new "original" is wherever they're dialing to. Subsequent cancel-restore paths (Night-off, Media-off) then correctly restore to this new baseline, not the pre-hold value. One-tick-behind is fine — the user's net interaction (start → hold → release) re-baselines at both press-start and press-release events, so the release dispatch always carries the final committed value.

- **Branch B — discrete event (button short press, Night flip, Media Playing flip).** Restore the snapshotted volume and fall through to the gate, **keeping** the snapshot as the baseline — no clear, and no `volume_level` re-read. Re-reading immediately after the restore would race the integration's state echo (lnxlink / MQTT players can lag seconds behind a `volume_set`) and could capture the still-halved / still-muted level as the new "original", progressively corrupting the baseline toward 0 on every reset press. This is the "reset the timer" / "cancel the timer" semantic, depending on what the gate then evaluates to: gate true → Step 4 is a no-op and the fade re-arms at the true original baseline; gate false → Step 3 restores again (idempotent) and clears the snapshot.

The classifier is `_is_stepping`, evaluated against the **triggering leader's current state**:

```jinja
{{ states(leader_entity_id) | lower | regex_search('(long_press|long_release|hold|_move_)') is not none }}
```

This matches the canonical hold-in-progress / just-released event names emitted by the IKEA button families currently wired (`*_long_press`, `*_long_release`, `volume_up_hold`, `volume_down_hold`, `brightness_move_up`, `brightness_move_down`, `brightness_stop`). On a state-domain leader (`input_boolean.night_mode`, `media_player.bedroom_main_audio`) the live state is `on`/`off`/`playing`/`paused`/etc and never matches → Branch B runs, which is the correct behavior for Night-off and Media-Playing-off cancels.

After whichever branch ran (or neither, if there was no snapshot in flight), the script falls through to the gate evaluation as if it were a fresh first call — no `stop:`.

Then the gate decides what happens next:

- `should_run == true` → snapshot the media player's current volume (only if the current target isn't baselined yet — a mid-fade reset keeps the existing baseline; if the Media Playing `triggering_leader` changed mid-fade, the new player's current volume is *merged* into the baseline so the old player's entry still restores on cancel), then run the fade sequence:
  1. Wait `sleep_timeout_minutes` (default 15)
  2. Halve the volume
  3. Wait 1 minute
  4. "Mute" via `volume_set: 0` (see **Mute via volume_set: 0** below)
  5. Wait 1 minute
  6. Seek back 30 s every 0.5 s × 20 iterations (≈ 10 s) — keeps the playback position "live" during the silent hold; **silently falls back to `media_player.media_previous_track`** when the target's `supported_features` doesn't include `SUPPORT_SEEK` (bit `0x02`) — same pattern as [`Media Seek Back`](/tech/home-assistant/label-based-features/generic-features/) in `labeled_feature_generics`
  7. Restore the snapshot's volume (pre-pause) — lands while the player is still in its playing state, which several integrations (Music Assistant, Squeezebox, lnxlink, some MQTT players) require for the write to commit; this also "unmutes" (the `volume_set: 0` is undone here)
  8. **Pause the player** via `media_player.media_pause`, guarded — skipped when the target doesn't advertise `SUPPORT_PAUSE` (bit `0x01`); after the call the script waits up to 5 s for the state to land in `paused` / `idle` / `off` / `standby`. When pause is unsupported or the verification fails, the failure is routed through the script's `error_mode` and the optional `pause_fallback` entity is dispatched (`button.*` → `button.press`, `script.*` → `script.turn_on`; never a toggle — a toggle would resume an already-paused player). By this point we've seek-back'd well into the past, and the gate has remained `true` for the full timeout window, so the desired end-state is *silent and paused*, not silent-then-resume-mid-show
  9. Restore the snapshot's volume again (post-pause) — belt-and-suspenders so the end state is the original level regardless of which player state the integration accepts volume writes in; a harmless no-op where a paused player rejects `volume_set`
  10. Clear the snapshot
- `should_run == false` → cancel-restore. Restores the snapshot again if one survived the prelude (idempotent — Branch B already restored), clears the snapshot, then stops.

## Screen-off piggyback (Step 1c)

When the dispatching leader's most recent event matches the `screen_off_event` field (default `1_short_release`, case-insensitive — read from `sensor.labeled_features_state.leaders[<eid>].current_value`, so it works on event-domain button entities) **and** the Night gate passes, the script additionally dispatches `feature: <screen_off_feature>` (default `Screen`) through `script.labeled_feature_generics` with `leader_enabled: false` / `toggle: false`, forcing every `(Area )Follower: Screen` entity in the scope into its disable path. This runs *alongside* (not instead of) the normal arm/cancel/restore flow — no `stop:` — so a Night-mode short-press both arms the sleep timer and turns the area's screens off. Set `screen_off_event` to `''` to disable the branch entirely. The dispatch goes direct through generics rather than `Set Feature` so repeat presses fire every time — the manual-override path would no-op once the entry is already `enabled: false`.

## How re-trigger semantics work per entry point

The prelude + gate combination handles every cancellation and arming case. Walking through the cases:

- **Sleep Timer button short-press (mid-fade)** — Trigger state is `*_short_release` → not stepping → Branch B: restore (snapshot kept as the baseline). Gate evaluates `Night AND Media Playing` — both still true (audio still playing, Night still on) → arm a fresh 15-minute timer at the true original volume. The button becomes the natural "reset the timer" gesture.
- **Sleep Timer button press (nothing armed yet)** — Prelude both branches skip (snapshot empty). Gate evaluates; arms a fade if both gate features are true.
- **Volume Up button held (mid-fade)** — Trigger state is `*_long_press` → stepping → Branch A: re-baseline snapshot to current volume. Snapshot now tracks what the user is dialing to (one tick behind). 15-min delay restarts in Step 5. Volume Up's own hold loop continues writing volume_set unimpeded — no race.
- **Volume Up button just released (mid-fade)** — Trigger state is `*_long_release` → stepping → Branch A: re-baseline snapshot to the volume the user settled on. This is the dispatch that "commits" the new baseline.
- **Night-off mid-fade** — Trigger state is `off` (or `Day`, from `input_select.house_mode`) → not stepping → Branch B: restore (snapshot kept). Gate evaluates `false AND true = false` → Step 3 cancel-restore (restore is an idempotent no-op after Branch B) + clear, stops. Volume restored, timer cancelled.
- **Media Playing → false mid-fade (pause / stop)** — Trigger state is `paused`/`idle`/etc → not stepping → Branch B: restore (snapshot kept). Gate evaluates false → Step 3 cancel-restore (idempotent no-op) + clear, stops.
- **Media Playing → true (fresh arm via the bedroom speaker turning on)** — Prelude both branches skip (no snapshot yet). Gate evaluates `Night AND true = true` → arm. **This is the primary arming path for the bedroom use case**: the button's other follower turns on the media player, the media player going `off → playing` flips `Media Playing.enabled` false → true, the leader automation dispatches this script via the Media Playing follower wiring, and the gate arms the fade. The user doesn't have to press the Sleep Timer button directly.
- **Play resumed after a Night-off cancel** — Prelude branches skip (Night-off already cleared the snapshot). Gate evaluates `false AND true = false` → no-op cancel-restore, stops. Timer does **not** re-arm. The gate is what protects this case; no separate guard is required.

This is more sophisticated than the previous "Media-Playing-when-in-flight guard." That guard correctly handled the play-after-Night-off re-arm case but blocked the primary arming path through Media Playing (button → media on → Media Playing flips → script dispatched and stopped). The two-branch prelude gets the same protection via the gate (Night is off, gate says `false` regardless of Media Playing) and additionally handles the Volume Up race that a simple universal restore would create.

## Mute via volume_set: 0
The script doesn't use `media_player.volume_mute` anywhere. Instead, the "mute" step is just `media_player.volume_set: 0`, and the restore step at the end of the fade (and in cancel-restore) is `media_player.volume_set: <snapshot>` — which naturally "unmutes" since the prior step only set the volume to 0.

Why: some `media_player` integrations (notably some MQTT players and `lnxlink` in certain configs) advertise `SUPPORT_VOLUME_MUTE` via `supported_features` but the underlying device rejects the call at runtime. Rather than capability-checking the bitmask (which can lie), the script sidesteps the question entirely. `volume_set` works on every integration.

The audible result is identical to a real mute: silent during the seek-back hold, restored at the original level on completion. There is no separate "unmute" step in the fade sequence — it's collapsed into the restores. (The fade also pauses the player between the two restores — steps 7–9 above — so when the user comes back the next morning the player is sitting paused at the original volume rather than mid-track at the volume the fade halved down to.)

## Seek-back loop tick rate
The seek-back loop runs **20 iterations at 0.5 s cadence**, with each iteration seeking back 30 s. That's a very tight ~10 s total hold (down from the original 10-minute version), but the rapid back-step keeps the player's cursor pinned well in the past so any auto-advance to the next track or end-of-queue during the silent step is undone before it can take effect.

Seek calls match the [`Media Seek Back`](/tech/home-assistant/label-based-features/generic-features/) pattern in `labeled_feature_generics`:

- **Supported** (`SUPPORT_SEEK` / bit `0x02` of `supported_features` is set) — `media_player.media_seek` with the back-stepped position, wrapped in `continue_on_error: true` so a transient seek failure doesn't stall the loop.
- **Not supported** — silently falls back to `media_player.media_previous_track` on the same target, also `continue_on_error: true`.

## Fields

| Field | Required | Default | Description |
|---|---|---|---|
| `media_player` | no | — | **Override.** When set, the script targets this entity_id directly. Otherwise resolved from the Media Playing feature's `triggering_leader`. |
| `feature_night` | no | `Night` | Feature name to read for the Night gate. |
| `feature_media_playing` | no | `Media Playing` | Feature name to read for the playing gate. The script also reads `triggering_leader` from this triple to resolve the target media player. |
| `sleep_timeout_minutes` | no | `15` | Wait before the fade begins. |
| `scope`, `scope_id` | no | `area` / — | Pass-through from the dispatch loop. Used to key the sensor lookup. |
| `leader_enabled`, `leader_entity_id`, `follower_entity_id`, `feature`, `leader_feature`, `toggle` | no | — | Standard pass-through. `leader_enabled` and `toggle` are intentionally ignored. |
| `error_mode` | no | `log` | `silent / log / alert / stop`. Used for the "couldn't resolve media_player" guard and the pause-verification failure. |
| `pause_fallback` | no | `''` | Entity dispatched when the target doesn't advertise `SUPPORT_PAUSE` or the post-pause state verification fails (e.g. lnxlink-style players). `button.*` → `button.press`, `script.*` → `script.turn_on`; never a toggle. Empty = only surface via `error_mode`. |
| `screen_off_event` | no | `1_short_release` | Button event name that triggers the Step 1c screen-off dispatch when the Night gate passes. Empty string disables Step 1c. |
| `screen_off_feature` | no | `Screen` | Feature name dispatched by the Step 1c screen-off path. |

## Required label wiring (minimal — zero Args)

The script has sensible defaults for every Arg, and resolves the target media player from the `Media Playing` feature's `triggering_leader`. **No Args are needed in the normal case** — wire labels only.

**1. Bedroom media player entity (e.g. `media_player.bedroom_main_audio`).**
Declares the player as the `Media Playing` leader for its area. Its `Enable: playing` label is what makes the sensor record `triggering_leader = <this entity_id>` for the `Media Playing.area.<bedroom>` triple — which is what the script reads to find the player.
```
Feature Leader
Area Leader: Media Playing
Area Media Playing Enable: playing
```

**2. The script entity (`script.labeled_feature_sleep_timeout`).**
Assign the script to the bedroom area in the entity registry, then apply both follower wirings so the script reacts to Night flipping *and* media stopping mid-fade:
```
Area Follower: Night
Area Night Script: script.labeled_feature_sleep_timeout

Area Follower: Media Playing
Area Media Playing Script: script.labeled_feature_sleep_timeout
```
`Area Night Script:` / `Area Media Playing Script:` are replacement-style — they suppress the implicit feature action (which would try `script.turn_on` / `script.turn_off`) and dispatch the script directly.

**3. (Primary trigger — button press.) Button event entity.**
Add alongside the existing somrig wiring:
```
Area Leader: Sleep Timer
Area Sleep Timer Script: script.labeled_feature_sleep_timeout
```
Any state change on the button fires the script. The gate rule (Night enabled AND Media Playing enabled, both read fresh from the sensor) then decides whether to start a fade or cancel-restore. The existing somrig labels (`Area Leader: Night Buttons` + its Script/Arg) continue to handle the per-event light/media actions independently — the two features dispatch in parallel via the leaders automation.

## Full-override variant (all Args declared)

Useful when you want to pin behavior explicitly — e.g. force a specific media player regardless of the Media Playing leader, use non-default feature names, or change the timeout per-trigger:

```
# On the script entity (Night follower path):
Area Follower: Night
Area Night Script: script.labeled_feature_sleep_timeout
Area Night Arg media_player: media_player.bedroom_main_audio
Area Night Arg feature_night: Night
Area Night Arg feature_media_playing: Media Playing
Area Night Arg sleep_timeout_minutes: 20

# On the script entity (Media Playing follower path):
Area Follower: Media Playing
Area Media Playing Script: script.labeled_feature_sleep_timeout
Area Media Playing Arg media_player: media_player.bedroom_main_audio
Area Media Playing Arg feature_night: Night
Area Media Playing Arg feature_media_playing: Media Playing
Area Media Playing Arg sleep_timeout_minutes: 20

# On the button entity (Sleep Timer leader path):
Area Leader: Sleep Timer
Area Sleep Timer Script: script.labeled_feature_sleep_timeout
Area Sleep Timer Arg media_player: media_player.bedroom_main_audio
Area Sleep Timer Arg feature_night: Night
Area Sleep Timer Arg feature_media_playing: Media Playing
Area Sleep Timer Arg sleep_timeout_minutes: 20
```

Args are pooled per dispatched feature, so each path needs its own copy of any Arg you want applied — there is no shared pool across features.

## Snapshot semantics across restart
`original_volumes` is persisted in **`sensor.labeled_features_state.snapshots.sleep_timeout`** — the shared snapshot store maintained by the trigger-based template sensor. The script reads it back via `state_attr('sensor.labeled_features_state', 'snapshots')['sleep_timeout']` in Step 0 and writes back via `script.labeled_feature_generics` with [`feature: Set Snapshot`](/tech/home-assistant/label-based-features/generic-features/), `snapshot_name: sleep_timeout, payload: <dict>`. Passing `{}` as the payload deletes the entry. The same [Set Snapshot](/tech/home-assistant/label-based-features/generic-features/) path is what every other long-running script uses when it needs state across `mode: restart`.

We deliberately do NOT use the script's own top-level `variables:` block as the persistence surface. HA's template engine doesn't reliably expose `variables:` assignments as state attributes across `mode: restart` — the next run sees the variables block re-initialize to its declared default before Step 0 has a chance to read the previous run's value, so any snapshot stored there gets clobbered. The sensor-attribute round-trip avoids that race because the sensor's render is triggered by the `labeled_feature_snapshot_set` event independently of the script's lifecycle.

The snapshot is cleared at the end of a successful fade *and* at the end of every cancel-restore branch so the next fresh full-run snapshots cleanly.

### Step 1b classifier reads from the sensor, not `states()`
The re-trigger prelude classifies "stepping in progress" vs. "discrete event" by reading the button leader's most recent event name. **The classifier reads from `sensor.labeled_features_state.leaders[<leader_entity_id>].current_value`, not from `states(leader_entity_id)`.** For `event`-domain entities (every IKEA button entity in this house), `states()` returns the ISO timestamp of the last event, not the event name. The sensor stores the actual event name in `current_value` via the `attributes.event_type | default(state)` accessor. Reading `states()` would never match the stepping regex on a button leader, causing every Volume Up/Down hold to fall through to the "restore" branch and producing visible volume bouncing at the start of every hold.

There is one subtle window: if a restart fires *between* step 4 (mute) and step 7 (restore) and the gate now says `should_run == true` (e.g. play resumed mid-fade and Night is still on), the script re-uses the snapshot but re-starts from step 1 — so the user gets another 15 minute timer at the muted volume. The next interaction (resume play → mute timeout → unmute or button press) will then run a proper restore. This is the documented trade-off of the in-script cancel model.

{{< examples title="Example labels" >}}
