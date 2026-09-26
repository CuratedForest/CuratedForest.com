# Split label-based-features dispatch-loop page & reorg section

## Goal
`content/tech/home-assistant/label-based-features/dispatch-loop/index.md` (729 lines) does too much. Split it and the two rough-note pages into a flatter, focused page structure. All pages stay direct children of `label-based-features/` (no nesting — avoids depth-5 sidebar auto-collapse).

## Decisions (confirmed with user)
1. **Area Label Mapping** = the label-wiring half of the Area stack: move `Scope semantics`, `Label catalog (Area Based)`, and `Static + dynamic option pools` out of `area-based-features/index.md`.
2. **Rename directories to match titles** (URLs change; all internal links fixed in the same change). Use `git mv` for renames to preserve history.
3. **Rough notes move as-is, stay published** — no prose rewriting. `author_reviewed: false` already covers them.
4. Page order/weights follow the user's list (below). De facto link style in this section is absolute markdown paths (`/tech/home-assistant/...`) — use that, matching existing pages (no `ref` usage exists anywhere in `content/`).

## Final structure
All under `content/tech/home-assistant/label-based-features/`. Every page: `type: docs`, unique weight, `author_reviewed: false`, `editor_reviewed: false`, ends with `{{< examples title="Example labels" >}}`, bundle includes `examples.md`.

| # | Directory | Title | Weight | Source |
|---|---|---|---|---|
| 1 | `theory/` | Theory | 10 | unchanged (link fixes only) |
| 2 | `features-and-labels/` | Features & Labels | 20 | unchanged (1 cross-ref fix) |
| 3 | `global-generic-features/` | Global/Generic Features | 30 | dispatch-loop L215–399 |
| 4 | `running-custom-scripts/` | Running Custom Scripts, Automations, and Scenes | 40 | dispatch-loop L1–163 (renamed dir) |
| 5 | `button-based-features/` | Button Based Features | 50 | dispatch-loop L169–213 + generic wiring from L443–456 |
| 6 | `button-label-mapping/` | Button Label Mapping | 60 | dispatch-loop L401–441, 458–540, 716–726 |
| 7 | `area-based-features/` | Area Based Features | 70 | existing, minus moved-out sections |
| 8 | `area-label-mapping/` | Area Label Mapping | 80 | area-based-features L48–67, 80–103, 105–112 |
| 9 | `whole-home-audio/` | Whole Home Audio | 90 | `audio-modes/` renamed + loud-sensor notes |
| 10 | `sleep-timeout-rewind/` | Sleep Timeout & Rewind | 100 | dispatch-loop L542–714 |
| 11 | `audio-ad-detection/` | Audio Based Ad Detection | 110 | loud-and-ad-sensors L17–27 |
| 12 | `example-labels/` | All Example Labels | 120 | weight bump 70→120 only |

Delete: `loud-and-ad-sensors/` (content split into #9 and #11).

## Task list (ordered)

### 1. Rename existing dirs
- `git mv dispatch-loop running-custom-scripts`
- `git mv audio-modes whole-home-audio`

### 2. Trim `running-custom-scripts/index.md` (was dispatch-loop)
- Keep L1–163: front matter, intro + NOTE, `## The Dispatch Loop` (steps 1–6), `## Script / Feature label reference`, `## Passing Arguments to Scripts`, `## Best Practices`.
- Delete L164–726 (everything after Best Practices except the `{{< examples >}}` line, which stays last).
- Add a short "Related pages" pointer block at the bottom (plain absolute links): Global/Generic Features, Button Based Features, Sleep Timeout & Rewind.

### 3. Create `global-generic-features/index.md`
- Move dispatch-loop L215–399 (`### Labeled Feature Generics` through end of `#### Manual Overrides — Set Feature`).
- Promote headings one level for a standalone page (`###` → `##` intro section "Labeled Feature Generics", `####` → `###`).
- New intro line: generic feature dispatcher concept (reuse wording from theory's bullet L117–120).
- Fix internal refs: "see **The Dispatch Loop**" (old L322) → link `/tech/home-assistant/label-based-features/running-custom-scripts/`; Set Snapshot's sleep-timeout mention (old L368) → link `/tech/home-assistant/label-based-features/sleep-timeout-rewind/`.
- New placeholder `examples.md` (copy the comment template from any existing `examples.md`).

### 4. Create `button-based-features/index.md`
- Move dispatch-loop L169–213 (`## Button Based Features` intro + `### Labeled Feature Error Mode`).
- Fix intro ref: "**Running Custom Scripts** section above" → absolute link to `running-custom-scripts/`.
- Add `## Wiring a Button` section generalized from old L443–456: the 4-label block with `script.labeled_feature_<device_family>` placeholder, the replacement-style no-tag Script explanation, and the follower-participation paragraph. Keep it device-agnostic.
- New placeholder `examples.md`.

### 5. Create `button-label-mapping/index.md`
- Move dispatch-loop L401–408 (`### Button Mapping Scripts` intro → page intro), L409–441 (somrig mapping/behavior), L458–491 (styrbar), L493–540 (symfonisk), L716–726 (`#### Adding a new button mapping script` → final section).
- Keep each device's wiring block as-is.
- Fix cross-refs: "see **The Dispatch Loop**" (old L412) → link `running-custom-scripts/`; "see **Stepping / hold loop** above" (old L437, L463) → link `global-generic-features/` (page-level link — see anchor note below).
- New placeholder `examples.md`.

### 6. Create `sleep-timeout-rewind/index.md`
- Move dispatch-loop L542–714 (`### Labeled Feature Sleep Timeout` through end of `##### Step 1b classifier…` incl. L704–714 snapshot semantics). Title: `Sleep Timeout & Rewind`.
- Keep internal sub-references (Gate rule, prelude, mute-via-volume_set, seek-back loop, fields, wiring variants) intact; they stay on-page.
- Fix outward refs: "Set Snapshot" persistence mentions → link `global-generic-features/`; "`Media Seek Back` pattern in `labeled_feature_generics`" → link `global-generic-features/`.
- New placeholder `examples.md`.

### 7. Split area pages
- Create `area-label-mapping/index.md`: move `area-based-features/index.md` L48–67 (`## Scope semantics`), L80–103 (`## Label catalog (Area Based)`), L105–112 (`## Static + dynamic option pools`). New placeholder `examples.md`.
- Edit `area-based-features/index.md`: remove those three sections; where the label catalog was, add a one-line pointer: full Provides label catalog lives on the Area Label Mapping page (absolute link). Keep intro, Architecture, Built-in feature catalog, Deletion semantics, Adding a new built-in area feature. Weight 40→70.

### 8. Audio pages
- `whole-home-audio/index.md` (renamed audio-modes): title `Whole Home Audio`, weight 50→90. Keep existing Audio Control / Audio Mood content verbatim; append `## Loud Sensor` section with loud-and-ad-sensors L10–16 verbatim. Keep its existing `examples.md`.
- Create `audio-ad-detection/index.md`: title `Audio Based Ad Detection`, weight 110, move loud-and-ad-sensors L17–27 verbatim under `## Ad detection`. New placeholder `examples.md`.
- `git rm -r loud-and-ad-sensors/`.

### 9. Section landing page `_index.md`
Replace the button block with all 11 pages in table order (keep `mb-1` arg style), keep the `example-labels/` button and surrounding prose. Update the "split into smaller focused pages" sentence's list implicitly via buttons.

### 10. Fix inbound links
- `theory/index.md`:
  - L116 `/dispatch-loop/` → `/tech/home-assistant/label-based-features/running-custom-scripts/`
  - L120 `/dispatch-loop/#labeled-feature-generics` → `/tech/home-assistant/label-based-features/global-generic-features/`
  - L123 `/dispatch-loop/#button-mapping-scripts` → `/tech/home-assistant/label-based-features/button-label-mapping/`
- `features-and-labels/index.md` L188: "documented in the **Area Based Features → Label catalog** section below" → repoint to the Area Label Mapping page.
- `example-labels/index.md`: no change needed (`all-examples` shortcode walks siblings automatically).

## Anchor note
Hugo/goldmark auto-heading-IDs mangle headings with `/` and parens (e.g. "Stepping / hold loop (Volume Up/Down, Lights Up/Down)"). Cross-page links must point at the **page root**, not deep anchors. If a deep anchor is wanted, add an explicit `{#stepping-hold-loop}` heading ID in the target page — otherwise avoid.

## Validation (no hugo binary in this env)
1. `grep -rn "dispatch-loop\|audio-modes\|loud-and-ad-sensors" content/` → zero hits (all old paths replaced).
2. Every `index.md` under the section has: `title`, `type: docs`, unique `weight` (10–120 per table), both review flags, trailing `{{< examples title="Example labels" >}}`, and a sibling `examples.md`.
3. `ls` the section: exactly 12 bundles (11 pages + example-labels), no `loud-and-ad-sensors/`.
4. No content lost: diff moved line-ranges against new pages (dispatch-loop L164–726 fully accounted for in pages 3/4/5/6/10; area sections in page 8; loud/ad notes in pages 9/11).
5. All new cross-page links are absolute `/tech/home-assistant/label-based-features/<dir>/` paths; no raw `.md` links, no wikilinks.
6. Netlify build is the real gate after merge — HUGO_VERSION unchanged, no layout changes, so build risk is limited to broken `ref`/links (none introduced if the above holds).

## Out of scope
- Rewriting/expanding the rough audio notes.
- Populating any `examples.md` beyond placeholders.
- Theme, shortcode, CSS/JS changes.
