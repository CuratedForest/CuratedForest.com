---
title: Custom Scripts, Automations, and Scenes
type: docs
weight: 50
author_reviewed: false
editor_reviewed: false
---

When more logic and customization is needed, scripts, automations, and scenes can all be triggered by features. They can be the scripts created by these blueprints, or users can create and use their own. This section documents the shared dispatch model used by both `automation.labeled_feature_leaders` and `script.labeled_feature_follower`, plus how arguments and substitutions work.

> [!NOTE] Note
> Throughout this section I refer to "scripts" generically. The same labels work for `script.*`, `automation.*`, and `scene.*` references — the only difference is that `automation.*` and `scene.*` calls don't accept the `Arg` labels because they don't take variables.

## The Dispatch Loop
**One execution loop, shared between Leaders and Followers.** Both the Leader automation (running against the leader entity's labels) and the Follower script (running against the follower entity's labels) build a single ordered list of *action items* from labels and walk it through one `repeat:`. The only difference between the two contexts is what the implicit `feature` action item does (Leader → fan out to followers; Follower → set the entity's value / toggle / call the resolved domain action).

This eliminates the duplicate code paths the legacy implementation had between leaders and followers, and makes the dispatch order — including custom scripts mixed in with the implicit feature dispatch — completely user-configurable via label tags.

### Step 1 — Sort the features
The list of features active for the entity is sorted **alphabetically by feature name**. This gives deterministic ordering when two features fire simultaneously — e.g. `Day` always runs before `Night`. It's intentionally a simple lexical sort; if you need stricter ordering, name the features to sort correctly (e.g. `Day Enable` < `Night Disable` works out of the box).

### Step 2 — Build the action list per feature
For each feature, the entity's labels are parsed into a list of *action items*. Each item is one of two **kinds**:

- **`script`** — a script, automation, or scene to call. Sourced from these labels:
  - `<F> [Enable|Disable] Script <tag>: <ref>` — **replaces** the implicit feature action (any Script label present causes the implicit feature item to be dropped from the array).
  - `<F> [Enable|Disable] Extra Script <tag>: <ref>` — **adds** to the array without dropping the implicit feature item.
- **`feature`** — a feature dispatch. Sourced from these labels:
  - **Implicit** — one item generated automatically per feature, with the feature name set to `<F>`. Dropped from the array if any `<F> [Enable|Disable] Script <tag>: …` (replacement-style) label is present.
  - `<F> [Enable|Disable] Feature <tag>: <other_feature>` — **replaces** the implicit feature item with one targeting `<other_feature>`. If multiple `Feature` labels are declared they all live in the array, but the implicit one is dropped. Empty value means "the current feature" (`<F>`).
  - `<F> [Enable|Disable] Extra Feature <tag>: <other_feature>` — **adds** a feature item without dropping the implicit one. Empty value means "the current feature" (`<F>`).

`<tag>` is a free-form word placed immediately after the `Script` / `Extra Script` / `Feature` / `Extra Feature` keyword. Labels with no tag are sorted *last* — see Step 3.

> [!WARNING] Tag values must be single words
> Tags are parsed as the single whitespace-separated token following the `Script` / `Extra Script` / `Feature` / `Extra Feature` keyword. **Tags with spaces are not supported** (e.g. `Setup A` is not a valid tag — the parser would treat `A` as the start of the value). If you need multi-word tags, use a separator like `-` or `_` (e.g. `Setup-A`, `setup_a`).

> [!NOTE] Replacement vs Additive
> The `Script` / `Feature` keywords are **replacement-style** — declaring any of them tells the loop "I want to control what dispatches for this state; don't auto-fire the implicit feature." The `Extra Script` / `Extra Feature` keywords are **additive** — they add to whatever the loop was already going to do (which may or may not include the implicit feature depending on whether any non-Extra Script/Feature label is present).

> [!NOTE] `<F>: <state_value>` on Leaders
> On a leader entity, a label of the form `<F>: <state_value>` (no `Script` / `Feature` / `Extra` / `Enable` / `Disable` keyword between the feature name and the colon) is treated as a **shorthand implicit-feature item**. When the leader's `current_value` matches `<state_value>` at trigger time, the loop emits a `feature` action item targeting `<F>` with `leader_enabled = true`. This lets a single button-style leader carry several state→feature mappings without writing explicit `Feature` labels for each one. The shorthand sits with the no-tag, no-variant items in the sort order. Any matching shorthand counts as a "replacement-style" declaration — it drops *that feature's* implicit item the same way an explicit `<F> Script: …` would.
>
> **Scope to the current feature's iteration.** The dispatch loop runs the shorthand resolution *per `(feature, scope, scope_id)` triple being dispatched on the current tick*, and the shorthand item is only emitted into the iteration whose `feature_name` matches the shorthand's target `<F>`. This matters when a single leader carries shorthand labels for multiple features (e.g. `input_select.house_mode` with both `Day: Day` and `Night: Night`, plus `Leader: Day` and `Leader: Night`): on a `Night → Day` transition the sensor flips both triples in the same tick (`Day.global.''.enabled = true`, `Night.global.''.enabled = false`), and the loop runs once per triple. Only the Day iteration sees the `Day: Day` shorthand replacing its implicit item; the Night iteration still sees its own implicit feature dispatch with `leader_enabled = false`. Without this scoping, the shorthand for the currently-active state would suppress the implicit dispatch of every other feature flipping on the same tick (the historical "Night never disables when state goes to Day" bug).

### Step 3 — Sort the action list
Items in the array are sorted:

1. **Primary key — tag** — lexicographic. Labels with no tag sort *last*.
2. **Secondary key — variant** — `Enable` first, then *normal* (no variant qualifier), then `Disable`.

So given:
```
Screen Enable Script Pre:   script.warmup
Screen Script Pre:          script.log
Screen Disable Script Pre:  script.cooldown
Screen Enable Extra Script: script.foo    # no tag → last in its variant
Screen Script:              script.bar    # no tag, no variant
```

After sort:
```
1. Screen Enable Script Pre:   script.warmup    # tag "Pre", Enable
2. Screen Script Pre:          script.log       # tag "Pre", Normal
3. Screen Disable Script Pre:  script.cooldown  # tag "Pre", Disable
4. Screen Enable Extra Script: script.foo       # no tag, Enable
5. Screen Script:              script.bar       # no tag, Normal
(implicit feature item drops here because a Script label is present)
```

### Step 4 — Filter to current state
The sorted array is filtered against the current evaluation:
- `Enable`-variant items are dropped when `leader_enabled` is `false`.
- `Disable`-variant items are dropped when `leader_enabled` is `true`.
- Normal-variant items and the implicit feature item are always kept.

### Step 5 — Execute the loop
A single `repeat:` walks the surviving array. Each iteration:

- **For `script` items** — call the script reference with the resolved args (see "Passing Arguments to Scripts" below). The reference's domain determines dispatch:
  - `automation.*` / `scene.*` → plain `action: <ref>` with no data
  - `script.*` with no args → `action: <ref>` with the std fields dict
  - `script.*` with args → `script.turn_on` with `variables:` so args propagate
  Args validation runs against the target script's declared fields; invalid args trigger Error Mode per the feature's `Error Mode:` label.

- **For `feature` items**:
  - **On a Leader** — resolve the feature's follower set (via the standard `(Area |Floor |)Follower:` + `(Area |Floor |)Provides:` resolver) and iterate `script.labeled_feature_follower` once per follower, passing `follower_entity_id`, `feature`, `leader_entity_id`, `leader_enabled`, `toggle`, `error_mode`, `scope`, `scope_id`.
  - **On a Follower** — run the resolved direct entity action: bare-value via the domain's set-value service, Enable/Disable-value (`<F> [Enable|Disable]: <value>` → set), Toggle (`<F> Toggle: True` → `homeassistant.toggle` / domain-specific variant), or the implicit on/off based on `follower_enabled`. Behaves as a no-op when current state already matches.
  - **No-ref Extra Feature on a follower** is documented as a no-op — the follower's "act on this entity per the feature" semantics don't compose with itself. (Use a real `<other_feature>` ref to dispatch something different through `labeled_feature_generics`, or use Extra Script if you want to layer additional behavior.)

After each iteration, the feature's resolved `Error Mode` (per-feature label → entity / leader → automation default) controls the response:
- `silent` — no-op
- `log` — `system_log.write` at `error`
- `alert` — `script.send_alert`
- `stop` — log + a manual `stop: error: true` halts this feature's action loop (the outer feature loop continues to the next feature).

All call sites use `continue_on_error: true` so error handling is owned by the loop, not by HA's default propagation.

### Step 6 — Continue with the next feature
Errors in one feature's action loop don't stop other features from dispatching — only `Error Mode: stop` halts the current feature's loop, and even then the outer feature loop continues.

## Script / Feature label reference

| Label Function                                  | Format                                                          | Function                                                                                                                                                                                                                                                                            | Notes                                                                                                                                                                                                                                                                                                                                                       |
| ----------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Script                                          | `<F> [Enable\|Disable] Script <tag>: <ref>`                      | **Replacement-style.** Adds a `script` item to the action array; the presence of any `Script` label drops the implicit `feature` item. Variant qualifier (`Enable` / `Disable`) restricts dispatch to the matching state.                                                            | `<tag>` is optional and free-form. Multiple Script labels for the same feature with different tags all sit in the array. `<ref>` is `script.X`, `automation.X`, or `scene.X`.                                                                                                                                                                              |
| Extra Script                                    | `<F> [Enable\|Disable] Extra Script <tag>: <ref>`                | **Additive.** Adds a `script` item without dropping the implicit feature item.                                                                                                                                                                                                       | Use this to layer additional behavior on top of the standard feature dispatch (e.g. log a message in addition to setting a follower's value).                                                                                                                                                                                                              |
| Feature                                         | `<F> [Enable\|Disable] Feature <tag>: <other_feature>`           | **Replacement-style.** Adds a `feature` item targeting `<other_feature>` and drops the implicit feature item. Empty value means "the current feature" (`<F>`).                                                                                                                       | When `<other_feature>` resolves on a follower, it goes through `labeled_feature_generics` for the entity-action mapping. Follower set is resolved per the *referenced* feature's labels, not the current feature.                                                                                                                                          |
| Extra Feature                                   | `<F> [Enable\|Disable] Extra Feature <tag>: <other_feature>`     | **Additive.** Adds a `feature` item without dropping the implicit one. Empty value means "the current feature" (`<F>`).                                                                                                                                                              | On a follower, an Extra Feature with no `<other_feature>` is a documented no-op (acting on the same entity twice). On a leader, the no-ref form simply re-fans the same feature, which is rarely useful but allowed.                                                                                                                                       |
| Arg                                             | `<F> [Enable\|Disable] Arg <tag> <field>: <value>`               | Provides a per-script argument. Args are pooled by tag + variant — every Script / Extra Script item with the same `<tag>` and matching variant receives the same args. The no-tag pool feeds the no-tag items.                                                                       | `<field>` must match a declared field on the target script (or be one of the standard pass-through fields). Invalid fields trigger Error Mode. See "Passing Arguments to Scripts" below.                                                                                                                                                                   |
| (no tag forms)                                  | `<F> [Enable\|Disable] Script: <ref>`<br>`<F> Arg <field>: <value>` | Same as the tagged forms but with no `<tag>` — these sort *last* (after every tagged item).                                                                                                                                                                                          | The no-tag, no-variant form (`<F> Script: <ref>`) is the simplest case and matches the legacy "default script" behavior.                                                                                                                                                                                                                                   |

> [!NOTE] Scope prefix still required
> Like every other optional label, Script/Feature/Arg labels must carry the same scope prefix as the grouping label. `Area Leader: Screen` → `Area Screen Script Pre: script.foo`, not just `Screen Script Pre: script.foo`. The bare feature name (without prefix) is what gets passed to scripts via the `feature` field.

## Passing Arguments to Scripts
Scripts by themselves are helpful, but what really makes them shine is when they have context. The preferred way to get this context into scripts is by passing arguments into fields. The dispatch loop does this by:

- Reading every Arg label for the current feature and variant, keyed by tag. Args bind to the Script / Extra Script items that share their `<tag>` and variant (no-tag args bind to no-tag scripts).
- For each Arg `<field>`:
  - If the target script declares a field by that name, the value (after substitution if dynamic — see below) is added to the call.
  - Otherwise the feature's `Error Mode` is triggered for an invalid arg.
- Additionally, these **standard pass-through fields** are added automatically if the target script declares them (no Error Mode for missing ones — they're assumed optional):
  - `feature` / `leader_feature`
  - `scope` / `scope_id`
  - `follower_entity_id` / `leader_entity_id`
  - `leader_enabled`
  - `toggle` (true when the follower is in toggle mode; scripts that declare a `toggle` field receive it automatically)

### Missing fields & Error Mode
When an Arg's `<field>` isn't declared by the target script, the feature's resolved `Error Mode` controls the response — `silent`/`log`/`alert` log and proceed with the valid args; `stop` halts the loop for that feature.

### Argument Substitutions
Args support a substitution syntax to pull values from `sensor.labeled_features_state`. It works on Arg label values against any attribute on the sensor (`leaders`, `features`, `feature_meta`, anything added later).

Format:
```
<F> [Enable|Disable] Arg <tag> <field>: <attribute>.<dotted.path>
```

Examples:
```
Area Night Buttons Arg feature: leaders.current_value
Area Night Buttons Arg feature: leaders.previous_value
Area Night Buttons Arg enabled: features.Night.floor.first_floor.enabled
Area Night Buttons Arg timestamp: features.Night.global..last_changed_timestamp
Area Night Buttons Arg domain: feature_meta.Lights Off.domain
```

Resolution rules:

1. The value must match `^[A-Za-z_][A-Za-z0-9_]*\.` to be treated as a substitution — anything else is passed through as a literal string.
2. The first segment names a top-level attribute on `sensor.labeled_features_state`. The remaining dot-separated segments walk into that attribute's nested dicts. An empty segment (`..`) is a literal empty-string key — used for `global` scope's `''` scope_id (see `features.Night.global..enabled`).
3. Special case for `leaders`. If the first path segment is not a key already present in the `leaders` dict (i.e. it's not an entity_id like `binary_sensor.front_door`), the parser splices the triggering leader's entity_id in as the first key. So `leaders.current_value` resolves to `leaders[<triggering_leader>].current_value` without having to bake the entity_id into the label.

## Best Practices
When just labels, it's pretty hard to stray from the intended use. With scripts that's a whole different story. Users are welcome to go about scripts anyway they wish (I'm curious to see the possibilities!), but this is a list of practices I try to adhere to when working with scripts.

> [!NOTE] Best Practice
> The script should aim to check the current state and bring it into alignment with what's desired rather than blindly turning things on or off.

> [!NOTE] Best Practice
> Prefer tags over relying on label name to imply order. Even if you only have one script today, giving it a tag (`Screen Script Main: script.foo`) makes it explicit how it'll sort relative to anything added later. The exception is the simplest "just one default" case — leaving the tag off is fine when there really is only one.

## Related pages

- [Generic Features](/tech/home-assistant/label-based-features/generic-features/) — the generic feature dispatcher that the button stack calls into.
- [Global Features](/tech/home-assistant/label-based-features/global-features/) — error handling tiers and blocking/nonblocking script dispatch.
- [Button Label Mapping](/tech/home-assistant/label-based-features/button-label-mapping/) — button-driven features built on this dispatch model.
- [Sleep Timeout & Rewind](/tech/home-assistant/label-based-features/sleep-timeout-rewind/) — a long-running composite feature dispatched through this loop.

{{< examples title="Example labels" >}}
