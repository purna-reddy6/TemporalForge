# CAT4D — Benchmark Report

## Repository
- GitHub: `https://github.com/nerfstudio-project/cat4d`

## Status
- Benchmark path: **official demo evidence**
- Demo video: `demo.mp4`

## Extracted Screenshots
- `front_view.png`
- `side_view.png`
- `back_view.png`

## Quick Table

| Method | Speed | Quality | Gap Coverage |
|---|---|---|---|
| CAT4D | Moderate setup; local inference not timed in this pass | Good reconstruction quality in official demo | Back/side views show missing regions — gap hypothesis confirmed |

## Gap Proof (Eyeball)
- front: stable geometry and detail
- side: minor thin regions at silhouette boundary
- back: noticeably sparser structure than front view
