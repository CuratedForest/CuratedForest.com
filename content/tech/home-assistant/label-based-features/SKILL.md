---
name: labeled-features
description: Use when working on the Label Based Features system — the label grammar (Leader/Follower/Provides labels), the labeled_features custom component, the labeled_feature_* YAML scripts and automations, feature dispatch, button mappings, area-generated MQTT entities, or any leader/follower wiring question. Also use when docs-vs-YAML parity matters.
---

# Label Based Features (Spencer's Lab)

A maintainable, scalable, dynamic way to drive Home Assistant automations from
area/floor metadata and entity labels: configure a device's area and its
entities' labels, and features "just work".

This folder is the system's specification (a Hugo section of
CuratedForest.com). This SKILL.md is the agent overlay on top of it:
implementation status, the rules that bite, and a map of the subpages. The
subpages are the canonical full reference — this file deliberately does not
duplicate them, so when a detail is missing here, read the page, don't guess.

## Implementation status — read this first

The system is mid-transition from pure YAML to a native custom component.
**The docs describe the target design; the YAML is the current production
behavior; where they disagree, reproduce the YAML** (see the component
README's `KNOWN_DIVERGENCES`).

| Layer | Implementation | Where |
|---|---|---|
| Labeled Features State sensor | **Custom component** (`custom_components/labeled_features`) — replaces the trigger-based template sensor | `sensor.labeled_features_state` |
| Labeled Feature Areas State sensor | **Custom component** — replaces the template sensor | `sensor.labeled_feature_areas_state` |
| Error handling (silent/log/alert/stop tiers) | **Both** — component handles its own paths (`errors.py`, `labeled_features.error_mode` action); existing YAML scripts keep calling `script.labeled_feature_error_mode` — do not replace it in the scripts | component `errors.py` + `packages/package_labeled_features_error_mode.yaml` |
| Leaders automation, Areas automation | YAML (unchanged consumers) | `/home/coder/HomeAssistant/packages/package_labeled_features_dispatch.yaml`, `package_labeled_features_areas.yaml` |
| Follower / Generics / Area / Entities / button-mapping / Sleep Timeout scripts | YAML (unchanged consumers) | `/home/coder/HomeAssistant/packages/package_labeled_features_*.yaml` (one package per subsystem; see `production-objects.md` in this folder) |

The component is Phase 1 (state layer only). Migrating the
automations/scripts into the component is Phase 2+ and requires explicit
approval.

## The one rule that bites everyone

**All label matching is case-sensitive.**

- Feature names capitalized exactly everywhere: `Area Leader: Screen`,
  `Area Follower: Screen`, `Area Screen Only: Enable` must match.
- Booleans capitalized: `True` / `False`, never `true` / `false`.
- Label keywords capitalized: `Toggle`, `Invert`, `Increasing`, `Decreasing`,
  `Only`, `Between`, `Not Between`, `Enable`, `Disable`, `Script`, `Arg`,
  `Error Mode`, `Provides`, `Provides Option(s)`, `Provides Initial/Icon/
  Component/Min/Max/Step/Unit/Device Class`, `Exclude`.
- Optional labels must carry the same scope prefix as the grouping label:
  `Area Leader: Night` pairs with `Area Night Enable: …`, never bare
  `Night Enable: …`.

## Core concepts

- **Leader** — entity labeled `Feature Leader` + `(Area |Floor |)Leader: <F>`.
  Its state changes drive feature evaluation.
- **Follower** — entity labeled `(Area |Floor |)Follower: <F>`, acted on by
  the dispatch loop.
- **Feature** — a named capability (`Night`, `Lights On`, `Screen`), resolved
  per scope.
- **Triple** — `(feature, scope, scope_id)`, the key of the `features`
  attribute; scope is `area` / `floor` / `global` (global scope_id is `''`).
- **Provides** — one label, two meanings by location: on an **entity** it is
  domain-grouping shorthand (`Area Provides: Media Player` opts the entity
  into every media feature); on an **area** it generates an MQTT-discovery
  entity (`Area Provides: Audio Mode` → `select.<area>_audio_mode`).
  Disambiguation is by location, never by name.
- **Resolution modes** — per triple: `Leader` (default, the driving leader
  only), `Any` (OR across leaders), `All` (AND), set via
  `<Scoped F> Mode: Leader|Any|All` on the state sensor entity (or subentry /
  config option; labels win).

## Where to read next (subpages of this folder)

One focused page per topic; each page's `examples.md` page resource holds its
copy-paste label snippets. Read only what the task touches.

| Question | Read |
|---|---|
| System objects and their contracts; full `features` / `leaders` / `snapshots` shapes and examples | `theory/index.md` → "What blueprints are necessary" |
| Label grammar: mandatory labels, Provides (both contexts), optional/gate labels, default truth function | `features-and-labels/index.md` |
| Dispatch loop, Script/Feature/Arg labels, tags, argument substitutions | `custom-scripts/index.md` |
| Generic feature catalog (the 17), media target selection, stepping/hold loops, `Set Feature` / `Set Snapshot` | `generic-features/index.md` |
| Error Mode tiers (`script.labeled_feature_error_mode`), Script Call Mode (Blocking/NonBlocking) | `global-features/index.md` |
| Button mapping scripts (Somrig / Styrbar / Symfonisk), button wiring | `button-label-mapping/index.md` |
| Sleep Timeout fade sequence, gate rule, re-trigger prelude, screen-off piggyback | `sleep-timeout-rewind/index.md` |
| Area stack: pipeline layers, built-in feature catalog, deletion semantics, adding features | `area-based-features/index.md` |
| Area `Provides` label catalog, scope semantics, static/dynamic option pools | `area-label-mapping/index.md` |
| Whole Home Audio script behavior | `whole-home-audio/index.md` |
| Ad detection (early notes) | `audio-ad-detection/index.md` (draft) |
| All label examples on one page | `example-labels/index.md` |

## Frozen state-attribute contract (YAML consumers index into it)

`sensor.labeled_features_state`:

- `feature_meta` — static catalog `{<Feature>: {domain, kind, domain_label}}`
  (17 built-in generic features; see `generic-features/index.md`).
- `leaders` — `{entity_id: {current_value, previous_value,
  last_changed_timestamp}}`.
- `features` — `{feature: {scope: {scope_id: {enabled, mode,
  last_changed_timestamp, triggering_leader}}}}`; `triggering_leader: ''`
  marks manual overrides (exempt from orphan-drop).
- `snapshots` — `{snapshot_name: <mapping>}`, persistence for `mode: restart`
  scripts (written via `Set Snapshot`).

`sensor.labeled_feature_areas_state`:

- `label_map` — `{"<scope_id>||<label>": {scope_id, label, scope, component,
  declaring_area_id, label_data}}`. Trigger surface only; all feature-specific
  resolution happens in `script.labeled_feature_area` at dispatch.

Never change an attribute name, nesting, or value type without explicit
approval.

## Production objects

`production-objects.md` in this folder is the live inventory: which package
file each automation/script lives in, cutover status, and the legacy objects
to ignore. It is agent-facing (contains machine paths) and excluded from the
published site — keep it current when production changes.

## Source material

- Spec docs (target design): this folder. It is also a Hugo section of
  CuratedForest.com — **edits here publish to the website**. Follow that
  repo's AGENTS.md, and don't edit docs pages as a side effect of component
  work.
- Production YAML (current behavior): `/home/coder/HomeAssistant/` — the
  Label Based Features objects live in
  `packages/package_labeled_features_*.yaml` — read-only, outside the
  component repo.
- Component contract: `custom_components/labeled_features/AGENTS.md` and
  README `KNOWN_DIVERGENCES` in
  `/home/coder/Home-Assistant-Label-based-Features/`.
