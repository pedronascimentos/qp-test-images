# qp-test-images

Test fixture for **QuestionPunk concept_label** end-to-end validation (v1 + v2).

140 square (800x800) photographs total: 50 legacy standalone images for v1 aesthetic-preference ranking, plus 90 themed images grouped into 3 categories for v2 multi-mode testing.

## Purpose

This repo exists to validate the QuestionPunk pipeline:

```
GitHub repo (this) -> QP integration fetch -> per-question image set -> UI (4 modes) -> ranking + analytics
```

Use it to smoke-test the GitHub-as-image-source flow without needing to upload assets through the QP UI.

## Layout

```
images/
  image-001.jpg ... image-050.jpg      # 50 legacy standalone (v1)
  category-A-urban/
    image-A-01.jpg ... image-A-30.jpg  # 30 urban environments
  category-B-pathways/
    image-B-01.jpg ... image-B-30.jpg  # 30 walking pathways
  category-C-mixed/
    image-C-01.jpg ... image-C-30.jpg  # 30 mixed urban + pathway conditions
manifest.json                          # machine-readable inventory (all 140 entries)
HOW_TO_CONNECT.md                      # QP integration notes (now covers all 4 modes)
LICENSE
.gitattributes
```

## Categories and test-mode mapping (v2)

The v2 concept_label feature exposes four respondent UI modes. Each category is tuned for one or more of them. The user's real-world reference scenario is "Brasilia photographs ranked by perceived safety/danger"; we use license-safe Lorem Picsum substitutes that still admit intuitive subjective danger judgments for QA.

| Category | Theme | Best-fit mode(s) |
|---|---|---|
| `images/category-A-urban/` | Urban environments — plazas, alleys, streets, lots (broad subjective danger range) | Mode 1 (single image + question battery), Mode 3 (swipe) |
| `images/category-B-pathways/` | Walking paths under different conditions (lit, unlit, isolated, busy) | Mode 2 (two-image side-by-side / pairwise) |
| `images/category-C-mixed/` | Mixed urban + pathway scenes for cross-attribute comparison | Mode 4 (matrix sets — pair with A and B) |
| `images/image-NNN.jpg` (standalone) | Legacy varied photography | v1 aesthetic-preference ranking |

Substitute imagery rationale: actual Brasilia photography would require licensing, while Lorem Picsum gives reproducible, license-clean Unsplash photos that still produce meaningful pairwise "more dangerous?" judgments across urban / pathway compositions.

## Image source and license

All 140 images come from [Lorem Picsum](https://picsum.photos/), which redistributes photos from [Unsplash](https://unsplash.com/) under the [Unsplash License](https://unsplash.com/license).

Unsplash License highlights:
- Free for commercial and non-commercial use
- No permission required, no attribution required (but appreciated)
- Cannot sell unaltered copies or compile photos to replicate a competing service

Per-image source URLs (seeded picsum endpoints) are recorded in `manifest.json`.

## Stats

- 140 images total (50 standalone + 30 + 30 + 30)
- ~15MB on disk
- All images <500KB; largest single file ~170KB
- Fits well under the 50MB repo ceiling
