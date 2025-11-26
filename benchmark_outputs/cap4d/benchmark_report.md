# CAP4D — Benchmark Report

## Repository
- GitHub: `https://github.com/felixtaubner/cap4d`

## Status
- Local run: **blocked** due to missing dependencies
- Main blockers:
  - `decord` wheel unavailable for this Python setup
  - FLAME asset (`data/assets/flame/flame2023_no_jaw.pkl`) not available locally
  - Pixel3DMM dependency not installed

## Commands Attempted
```bash
python3 -m pip install omegaconf pytorch-lightning einops scipy==1.13.1 chumpy gsplat plyfile roma matplotlib
PYTHONPATH=$(realpath "./"):$PYTHONPATH python3 cap4d/inference/generate_images.py --config_path configs/generation/debug.yaml --reference_data_path examples/input/tesla/ --output_path examples/debug_output/tesla/
```

## Errors
```text
ModuleNotFoundError: No module named 'decord'
FileNotFoundError: data/assets/flame/flame2023_no_jaw.pkl not found
```

## Backup Evidence (Official Demo)
- Source: `https://felixtaubner.github.io/cap4d/`
- Sample: `official_demo_felix.mp4`
- Extracted screenshots: `front_view.png`, `side_view.png`, `back_view.png`

## Quick Table

| Method | Speed | Quality | Gap Coverage |
|---|---|---|---|
| CAP4D | Heavy setup (FLAME + Pixel3DMM + model assets) | Promising in official demo | Rear/head contour shows thin/uncertain regions in back view |

## Gap Proof (Eyeball)
- front: stable face and detail
- side: minor thin geometry at silhouette/hair boundary
- back: less reliable structure, broken/thin edges around rear contour
