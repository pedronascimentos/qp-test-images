# qp-test-images

Test fixture for **QuestionPunk concept_label** end-to-end validation.

50 square (800x800) photographs intended for pairwise ranking validation in QuestionPunk's concept_label feature. Images are visually diverse (landscapes, textures, architecture, nature) so subjective aesthetic preference is a meaningful signal in pairwise comparisons.

## Purpose

This repo exists to validate the QuestionPunk pipeline:

```
GitHub repo (this) -> QP integration fetch -> per-question image set -> pairwise UI -> ranking + analytics
```

Use it to smoke-test the GitHub-as-image-source flow without needing to upload assets through the QP UI.

## Contents

- `images/image-001.jpg` ... `images/image-050.jpg` — 50 JPEG images, 800x800, ~30-170KB each
- `manifest.json` — machine-readable list with filename, dimensions, source URL, license per image
- `HOW_TO_CONNECT.md` — instructions for plugging this repo into QuestionPunk locally
- `LICENSE` — MIT (covers this repo's code/metadata; image rights detailed below)
- `.gitattributes` — declares JPEGs as binary

## Image source and license

All 50 images come from [Lorem Picsum](https://picsum.photos/), which redistributes photos from [Unsplash](https://unsplash.com/) under the [Unsplash License](https://unsplash.com/license).

Unsplash License highlights:
- Free for commercial and non-commercial use
- No permission required, no attribution required (but appreciated)
- Cannot sell unaltered copies or compile photos to replicate a competing service

Per-image source URLs are recorded in `manifest.json`.

## Theme rationale

"Varied photography" was chosen over a single subject (e.g. yoga poses) because:
- Picsum's seeded random endpoint reliably returns 50 distinct, non-curated photos with no API key
- Aesthetic preference across heterogeneous photos is genuinely subjective, which is the property a pairwise ranking test needs
- License is unambiguous and fixture is reproducible (seeds documented in manifest)

## Stats

- 50 images
- ~3.8MB total
- Largest single file: ~170KB (well under the 1MB push-readiness ceiling)
