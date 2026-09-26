---
title: Global Features
type: docs
weight: 40
author_reviewed: false
editor_reviewed: false
---

Cross-cutting mechanisms shared by everything in the Labeled Features stack: how errors are handled, and whether script dispatches block the leader automation or fire-and-forget.

## Labeled Feature Error Mode
`script.labeled_feature_error_mode` is the shared Error Mode handler used by `labeled_feature_generics`, the per-device mapping scripts, and any future Labeled Feature script that wants consistent error reporting.

**Fields:**

- `error_mode` (string, default `log`) — `silent | log | alert | stop`.
- `message` (string, required) — human-readable message describing what went wrong.
- `source` (string, default `Labeled Feature`) — short label prefixed onto logs/alerts (e.g. `Labeled Feature Generics`, `Labeled Feature Somrig`).
- `severity` (string, default `medium`) — severity for the `alert` tier.

**Behavior per tier:**

| Tier   | Action                                                                                              |
|--------|-----------------------------------------------------------------------------------------------------|
| silent | No-op.                                                                                              |
| log    | `system_log.write` at `warning` with `"{source}: {message}"`.                                       |
| alert  | `script.send_alert` with `alert_severity: {severity}`, `alert_title: {source}`, `alert_message`.    |
| stop   | `system_log.write` at `error` with the message. **Caller must follow up with its own `stop: error: true`** to actually halt parent execution. |

The caller pattern looks like:

```yaml
- action: script.labeled_feature_error_mode
  data:
    error_mode: '{{ _err_mode }}'
    source: Labeled Feature Generics
    message: "No targets resolved for feature '{{ _feature }}'."
- if:
    - condition: template
      value_template: '{{ _err_mode == "stop" }}'
  then:
    - stop: "Labeled Feature Generics: no targets for '{{ _feature }}'."
      error: true
```

## Script Call Mode (on `sensor.labeled_features_state`)

```
(Area |Floor |)FEATURE_NAME Script Call Mode: (Blocking|NonBlocking)
Script Call Mode: (Blocking|NonBlocking)
```

Controls whether the leader automation **awaits** the `script.*` action items it dispatches.

- **Blocking** (default) — the `script.*` ref is invoked directly. The leader automation's outer `for_each` iteration awaits the script's completion before moving on. This preserves the historical behavior and is the right choice when downstream work depends on the script having finished.
- **NonBlocking** — the script is invoked via `script.turn_on`, which fire-and-forgets when the target script's mode is `parallel` or `restart`. Required for long-running scripts (e.g. `labeled_feature_sleep_timeout`'s 15-minute fade) so they don't block the leader automation's queued iteration and stall every other feature dispatch for the duration of the script.

Labels live on the `sensor.labeled_features_state` entity (not the leader entity, not the automation). The resolver tries each prefix in turn and uses the first match found:

1. `<scope_prefix><F> Script Call Mode: <X>` — per-feature, scoped (`Area Sleep Timer Script Call Mode: NonBlocking`)
2. `<F> Script Call Mode: <X>` — per-feature, unscoped (`Sleep Timer Script Call Mode: NonBlocking`)
3. `Script Call Mode: <X>` — sensor-wide default
4. Hardcoded fallback: `Blocking`

The same resolver runs on `script.labeled_feature_follower`, so cross-feature script dispatches from followers honor the same mode. `automation.*` and `scene.*` refs are unaffected — they're always invoked directly (the underlying actions are already fire-and-forget on the trigger side). Safe only for scripts whose `mode:` is `parallel` or `restart`; `single`/`queued` scripts still block via `script.turn_on`.

{{< examples title="Example labels" >}}
