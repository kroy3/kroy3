---
name: kushal-scientific-voice
description: Editorial system for Kushal Raj Roy's public technical surfaces (GitHub profile README, project READMEs, technical docs, self-hosted SVG assets). Obsidian/cyan high-contrast layout, 6-digit telemetry section codes, macro-to-micro contrast, declarative metric-first prose. Use when writing or restyling README.md, assets/*.svg, or other documentation in this repository. Not for manuscript prose, peer reviews or literature critiques: use the account-level scientific voice skill for those.
---

# kushal-scientific-voice // editorial architecture

```
+ 000-00 // SCOPE + 001-00 // SYSTEM + 002-00 // INDEXING + 003-00 // CONTRAST + 004-00 // AUTHORITY + 005-00 // ASSETS +
```

## 000-00 // SCOPE

Applies to: `README.md`, `assets/*.svg`, project READMEs, docs pages, release notes.

Does not apply to: manuscripts, reviews, grant text, cover letters. Telemetry codes and `+` delimiters do not belong in journal prose. That register is owned by the account-level voice profile (metric-dense, mechanism-first, caveat-paired paragraphs). This skill inherits its evidence rules and adds a visual and structural layer on top.

## 001-00 // SYSTEM TOKENS

High-contrast editorial layout: dark canvas, one luminous accent, monospace telemetry, visible grid.

| Token | Value | Use |
|---|---|---|
| `canvas` | `#050505` | Obsidian background for every banner and figure |
| `accent` | `#00F5D4` | Bioluminescent cyan. Live signal, active codes, pulse nodes. One accent only. |
| `ink` | `#E5E7EB` | Primary type on canvas |
| `ink-dim` | `#9CA3AF` | Secondary type, captions |
| `rule` | `#E5E7EB` at 6-12% opacity | Grid lines, frames |
| `mono` | `ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace` | Codes, labels, telemetry |
| `display` | `"Helvetica Neue", Helvetica, Arial, sans-serif`, weight 700-800, tracked | Names and section titles |

Glyph set, and nothing else as decoration:

- `+` grid delimiter and corner registration mark
- `//` separator between a code and its label (`002A-00 // DECANT`)
- `▸` pointer for an action, transition or readout line
- `■` terminal marker for an item or end of block

No emojis. No gradients beyond accent glow. No second accent colour.

## 002-00 // INDEXING

Every top-level section carries a 6-character telemetry code: three digits, a hyphen, two digits. Sub-items take a letter suffix.

| Code | Section |
|---|---|
| `000-00` | Index: hero, live readout, navigation, status badges |
| `001-00` | Thesis: research statement and empirical pillars (`01A` to `01D`) |
| `002-00` | Specimen index: `002A-00` to `002E-00` project dossiers |
| `003-00` | Empirical telemetry: activity and contribution data |
| `004-00` | Instrumentation: tools, split by domain |
| `005-00` | Transmission: publications, contact codes `000-01` to `000-04`, closing manifest |

Headings take the form `## 001-00 // THESIS` so the GitHub anchor is `#001-00--thesis`. Keep codes stable once published: other pages and links address sections by code.

## 003-00 // MACRO-TO-MICRO CONTRAST

Open at the scale of the problem, then drop to the mechanism that resolves it. One sentence each. The mechanism must be the specific one used, not a category.

| Macro | Micro |
|---|---|
| Single-cell atlases misassign cell-type markers | Ambient RNA in single-nucleus droplets, modelled per sample inside the negative binomial mean (`mu = native + ambient`) instead of subtracted |
| Hearing loss is studied in bulk tissue | Blood-labyrinth barrier transcriptional states resolved per nucleus in the cochlea |
| Accurate molecular ML needs large labelled sets | E(3)-equivariant GNN pretrained across QM9 and MD17 geometries, fine-tuned on 50 rMD17 conformations per molecule |
| Reaction optimisation burns bench time | Weisfeiler-Lehman message passing with reactant-product cross-attention and evidential (Normal-Inverse-Gamma) uncertainty |

Name the mechanism the code actually implements. GeoShift is cross-geometry pretraining for molecular property prediction, not electrostatics or operator learning. ReactionForge's temporal GRU memory exists but has not been evaluated, so do not lead with "temporal".

## 004-00 // DECLARATIVE AUTHORITY

State results as facts with their conditions attached. Authority comes from the number and the scope, not from adjectives.

Remove:

- Hedges with no content: "may", "potentially", "it is believed", "arguably", "we hope to".
- Superlatives without a number: "state-of-the-art", "groundbreaking", "powerful", "cutting-edge".
- Filler emojis, exclamation marks, "passionate about", "love to".
- Em-dash clutter in prose. Use `//` in labels, full stops in sentences.

Keep, always:

- **Scope conditions.** "Removal 0.891 against DecontX 0.655 on held-out human/mouse mixtures; no gain yet shown in real tissue" is declarative. Dropping the second clause is overclaiming, and the linked repository will contradict the profile one click later. A scope clause is not a hedge.
- **Status labels** from the source repository: `experimental`, `simulation only`, `single split, single seed`, `in preparation`.

Evidence rules:

1. Every number must trace to a repository README, a benchmark file or a published paper. No number is written from memory or rounded upward.
2. When the repository and the paper disagree (ReactionForge: R² 0.835 reproducible from code against 0.968 in the paper on a different dataset), the profile uses the reproducible number and says which dataset.
3. Schematic figures are labelled `SCHEMATIC` and carry no fabricated axes or values.
4. Counts that change over time (merged PRs, papers) are dated or pulled from a live badge.

Sentence pattern for a dossier entry:

```
<what it is, one clause>. <mechanism, named>. <metric> on <dataset> (<comparator metric>). <boundary condition>.
```

## 005-00 // ASSET RULES (SVG)

GitHub serves README images through its camo proxy and strips scripts, so every asset is a static file with declarative animation.

- No `<script>`, no `<foreignObject>`, no external `href`, no web fonts. System font stacks only.
- Animate with CSS `@keyframes` inside a `<style>` block. Use `transform-box: fill-box; transform-origin: center` for scale and rotate.
- Wrap all motion in `@media (prefers-reduced-motion: reduce) { * { animation: none !important; } }`.
- `role="img"`, a `<title>`, and an `aria-label` that states the content, not the decoration.
- Canvas `#050505`, grid at 40 px with `+` registration marks, one accent.
- Keep each file under 12 KB. Validate with `xmllint --noout assets/*.svg` before committing.
- Third-party generated cards (stats, streaks, typing readouts) can time out behind camo. Self-host anything that is part of the identity; keep third-party cards to the telemetry section, where a failed load costs one image and not the layout.

■ END OF SKILL
