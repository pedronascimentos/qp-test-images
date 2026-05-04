# How to connect this fixture to QuestionPunk locally

This document explains how to plug `qp-test-images` into a local QuestionPunk dev environment to validate the `concept_label` GitHub -> images -> pairwise -> ranking pipeline.

## Status as of 2026-04-29

The `concept_label` feature is **deferred** in the active concept-engine plan
(see `questionpunk/docs/concept-engine/concept-engine-plan.md` section 4.2:
"Concept Label flow + report tab is deferred to a follow-up PR after Concept
Test v1 ships"). There is currently **no GitHub-as-image-source fetcher
implemented** in the QP repo on the `fix/chart-axis-html-tags` branch. This
document therefore describes:

1. The repo shape this fixture provides (stable contract for the future fetcher).
2. The recommended connection mechanism, grounded in existing QP integration patterns.
3. Where in the codebase the fetcher should land when concept_label is implemented.

## 1. What this repo offers as a contract

```
qp-test-images/
  images/image-001.jpg ... image-050.jpg   # 800x800 JPEGs, < 200KB each
  manifest.json                            # authoritative list (filename, dims, source, license)
  README.md
  LICENSE
  .gitattributes
```

A consumer can choose between three fetch strategies:

| Strategy | Mechanism | Auth needed | Pros | Cons |
|---|---|---|---|---|
| **A. Manifest-driven** | `GET https://raw.githubusercontent.com/<owner>/qp-test-images/main/manifest.json`, then fetch each `images[].path` from raw.githubusercontent.com | None for public repo | Stable, ordered, embeds metadata | Requires manifest to stay in sync |
| **B. GitHub Tree API** | `GET https://api.github.com/repos/<owner>/qp-test-images/git/trees/main?recursive=1`, filter `path` starting with `images/` | None for public; PAT for private or higher rate limits | Discovers files dynamically | 60 req/hour unauth; no metadata |
| **C. Raw URL convention** | Hardcode `https://raw.githubusercontent.com/<owner>/qp-test-images/main/images/image-{NNN}.jpg` for `NNN in 001..050` | None for public | Zero API calls | Brittle if filenames change |

**Recommended: Strategy A (manifest-driven).** Rationale: the manifest already exists in this repo, carries license/source metadata QP needs to honor, avoids GitHub API rate limits, and keeps the contract explicit.

## 2. Recommended QP-side wiring

### 2.1 Where it should live in the codebase

Based on existing QP integration patterns:

- **API route**: `questionpunk/app/api/v1/concept-label/images/route.ts` (new) — POST `{ githubRepo: "owner/qp-test-images", branch: "main" }`, returns the resolved image list.
- **Server utility**: `questionpunk/app/utilities/integrations/github/fetchManifest.ts` (new) — performs the manifest fetch and validates with Zod.
- **Schema**: extend `ConceptLabelQuestion` (or whatever the question DB model becomes) with `imageSourceRepo: string` + `imageSourceBranch: string` fields.

The pattern to copy from: `questionpunk/app/utilities/ppt/scripts/downloadIllustrations.ts` (existing GitHub raw downloader; uses `https://raw.githubusercontent.com/...` directly with `fetch`). API route shape should follow `app/api/v1/integrations/_lib/` conventions and `parseRequestJson` + `asyncWrapper` (see `docs/agents/modules/04-backend-api-and-validation-standards.md`).

### 2.2 Permissions

For this **public** fixture repo:
- No GitHub auth needed.
- Direct anonymous `fetch()` from the QP server (or browser) against `raw.githubusercontent.com` works.
- Optionally set `GITHUB_TOKEN` env var if you anticipate >60 unauthenticated API calls/hour from your dev box (only relevant if Strategy B is used).

For **private** repos (future-proofing):
- Add `GITHUB_TOKEN` to `questionpunk/.env.local` with `repo:read` scope.
- Server-side fetch with `Authorization: Bearer ${GITHUB_TOKEN}` header.
- Never expose token to browser — proxy image bytes through QP's API or use short-lived signed URLs.

### 2.3 Fetch sequence (Strategy A)

```ts
// 1. Fetch manifest
const manifestUrl = `https://raw.githubusercontent.com/${owner}/${repo}/${branch}/manifest.json`;
const manifest = ManifestSchema.parse(await (await fetch(manifestUrl)).json());

// 2. Build raw image URLs
const imageUrls = manifest.images.map(
  (i) => `https://raw.githubusercontent.com/${owner}/${repo}/${branch}/${i.path}`
);

// 3. Either: stream URLs to client for direct <img src=...>
//    Or:    proxy + cache via questionpunk/app/api/v1/concept-label/image-proxy/[...path]/route.ts
//    Or:    pre-download into public storage (S3/R2) on test creation
```

Direct `<img>` tags pointing at `raw.githubusercontent.com` work fine for local dev. For production, mirror images to QP's existing upload bucket to avoid GitHub rate limits and remove a runtime dependency.

## 3. Step-by-step local validation

Once the fetcher is implemented:

1. Push this repo to a public GitHub repo, e.g. `https://github.com/<your-handle>/qp-test-images`.
2. In QP local dev (`questionpunk/`), open a survey, add a `concept_label` question.
3. In the question editor's "Image source" field (TBD UI), enter `<your-handle>/qp-test-images`.
4. Save — the API route fetches `manifest.json` and persists 50 image references on the question.
5. Open the respondent preview, complete pairwise comparisons.
6. Open the Report tab, confirm Concept Label sub-tab renders ranking + win matrix.

## 4. Open questions for the implementer

- Does QP cache image bytes server-side (S3) or stream raw URLs to the client?
- Is the GitHub repo URL stored per-survey, per-question, or per-org?
- Pairwise pair selection algorithm — round-robin, adaptive (TrueSkill-like), or random sampling?
- How are 50 images sub-sampled per respondent (you cannot show all C(50,2)=1225 pairs to one user)?

These decisions belong to the concept_label implementation PR, not to this fixture.
