---
change: plate-slices
generated_at: 2026-11-27T11:13:38.003Z
delta_hash: sha256:27458ab0923d3b9d5ff05b4439b72cd2f5156e56d751389cf2950b63043c350b
ready_for_approval: true
---

# Planning: plate-slices

Written by `kotta plan`. Every conflict below is a candidate awaiting a human's judgement, not a verdict; nothing here was decided by the machine except what section (f) lists.

## Delta

Added: none

Changed:
- Each macro has its own colour, and words state the situation (BR-6j5a0yxa) — business-rule, .kotta/changes/plate-slices/model/business-rules/each-macro-has-its-own-colour-and-words-state-the-situation-6j5a0yxa.md
- Going over a goal is shown, never praised (BR-9ffze1v5) — business-rule, .kotta/changes/plate-slices/model/business-rules/going-over-a-goal-is-shown-never-praised-9ffze1v5.md
- Each third of the plate fills with its own food, one portion per entry (BR-hg8a6720) — business-rule, .kotta/changes/plate-slices/model/business-rules/the-plate-fills-each-third-by-area-one-layer-per-entry-hg8a6720.md
- Each third holds its own food (EX-179esg8j) — example, .kotta/changes/plate-slices/model/examples/each-third-holds-its-own-food-179esg8j.md
- Fat over the cap reaches over the rim of the plate (EX-nb3ga68e) — example, .kotta/changes/plate-slices/model/examples/fat-over-the-cap-spills-onto-the-rim-of-the-plate-nb3ga68e.md
- Half of the protein goal fills half of the protein third (EX-jyz1at22) — example, .kotta/changes/plate-slices/model/examples/half-of-the-protein-goal-fills-half-of-the-protein-third-jyz1at22.md
- Sugar over the carb goal reaches over the rim onto the table (EX-99vznk9w) — example, .kotta/changes/plate-slices/model/examples/rice-over-the-carb-goal-spills-onto-the-rim-and-the-table-99vznk9w.md
- The fat third shows the cap (EX-bcjm3w2z) — example, .kotta/changes/plate-slices/model/examples/the-fat-bar-shows-the-cap-and-not-a-pace-bcjm3w2z.md
- See where I am against the day's pace (US-jf6crb2z) — user-story, .kotta/changes/plate-slices/model/user-stories/see-where-i-am-against-the-days-pace-jf6crb2z.md

Removed: none

## (a) Structure of the delta

Every delta node satisfies its form: sections, required edges, id and provenance.

## (b) The merged view

The accepted model with this delta applied validates as a whole.

## (c) Conflict candidates

1. **Pace figure compares eaten calories with the plan for the time of day (EX-h390z7z9)** — names the changed node in 'subjects' (references-changed; because of See where I am against the day's pace (US-jf6crb2z)). Awaits judgement.
2. **The home shows the day as a plate and a glass (EX-a79pbphx)** — names the changed node in 'subjects' (references-changed; because of See where I am against the day's pace (US-jf6crb2z)). Awaits judgement.
3. **The line says how far under the plan, and nothing turns red (EX-9km40rqw)** — names the changed node in 'subjects' (references-changed; because of Each macro has its own colour, and words state the situation (BR-6j5a0yxa)). Awaits judgement.
4. **Within 120 kcal of the plan the line says on the plan (EX-pe89stx5)** — names the changed node in 'subjects' (references-changed; because of Each macro has its own colour, and words state the situation (BR-6j5a0yxa)). Awaits judgement.
5. **When the day is closed the line says the day is done (EX-fsqz9p9v)** — names the changed node in 'subjects' (references-changed; because of Each macro has its own colour, and words state the situation (BR-6j5a0yxa)). Awaits judgement.
6. **Water fills the glass in blue, hatched where it lags (EX-d670w4h9)** — names the changed node in 'subjects' (references-changed; because of Each macro has its own colour, and words state the situation (BR-6j5a0yxa)). Awaits judgement.
7. **Water fills the glass in blue, hatched where it lags (EX-d670w4h9)** — names the changed node in 'subjects' (references-changed; because of Each third of the plate fills with its own food, one portion per entry (BR-hg8a6720)). Awaits judgement.
8. **Calories over the goal say how far over, not done (EX-f8rpdk03)** — names the changed node in 'subjects' (references-changed; because of Going over a goal is shown, never praised (BR-9ffze1v5)). Awaits judgement.
9. **The glass shows its litres under it (EX-cnqvbd6g)** — names the changed node in 'subjects' (references-changed; because of Each macro has its own colour, and words state the situation (BR-6j5a0yxa)). Awaits judgement.
10. **Phone user (A-5mm438zp)** — is named by the changed node (referenced-by-changed; because of See where I am against the day's pace (US-jf6crb2z)). Awaits judgement.

32 lower-ranked candidates are not listed; the 10 above rank highest.

The machine's candidates are mechanical and narrow. Contradictions the agent found by comparing every claim of the delta with the accepted nodes it touches, each marked `judged`:

<!-- kotta:judged — the agent's own findings; `kotta plan` keeps this block as written -->
- `judged` Tapping an entry highlights its layer on the plate (EX-thkx9e6e): an entry's layer is now its band of the slice; the band stays strong and the others fade. No conflict.
- `judged` Choosing a suggestion previews it on the plate (EX-03fp9ff2): the preview is a dashed band added to each slice. No conflict.
- `judged` Each third holds its own food (EX-179esg8j) names the legend; the legend rule (shown on every screen) is unchanged, only its words. Changed in the delta.
- `judged` The line examples (EX-9km40rqw, EX-pe89stx5, EX-fsqz9p9v, EX-f8rpdk03, EX-h390z7z9) and the glass (EX-d670w4h9, EX-cnqvbd6g): about the line and the glass, untouched. No conflict.
- `judged` The home shows the day as a plate and a glass (EX-a79pbphx): names thirds and the centre, not grains. No conflict.
- `judged` Load the new version from the home-screen app (US-ehb7tx57) names the "three grains" icon; the icon is outside this change and stays. Said in the proposal.
<!-- /kotta:judged -->

## (d) Silences

No open decision, and no question a form asks is left unanswered.

## (e) Narrative drift

No narrative requirement bound to a node says something else than the node.

## (f) Provenance

9 delta nodes: 0 stated, 9 partly-inferred, 0 inferred.
Decided by: 0 human, 9 agent-proposed-human-approved, 0 agent-decided.

What the machine decided alone:

- nothing

Conversation: .kotta/changes/plate-slices/conversation.md, cited 36 times. Read it for the why before calling anything inferred.
