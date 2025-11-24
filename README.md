# BARF: Generative 4D Completion

**Transform monocular video into complete, explorable 360° 4D experiences.**

## The Problem

Current 4D reconstruction methods (4DGaussians, CAT4D, NeoVerse) can turn a phone video into a 3D scene — but **only what the camera saw**. Film someone from the front? The back of their head is **empty**. You can't walk behind them in VR.

| Current SOTA | BARF |
|---|---|
| Reconstructs visible surfaces only | Generates missing back-sides with AI |
| ~180° field of view from camera | Complete 360° explorable scene |
| Empty gaps when you rotate around | Temporally consistent fills |
| Can't "walk behind" objects in VR | Full free-viewpoint navigation |

## Architecture

```
Input: Monocular video (1 camera angle)
   ↓
[1] 4D Reconstruction (4DGaussians / Shape-of-Motion)
   ↓
[2] Gap Detection (voxel-based)
   ↓
[3] Novel View Generation (Zero123++ / SV3D)
   ↓
[4] Temporal Consistency (sliding denoising) ← key innovation
   ↓
Output: Complete 360° 4D scene
```

## Repository Structure

```
TemporalForge/
├── core/                        # Integration pipeline + temporal consistency
│   ├── pipeline.py              # End-to-end orchestration
│   ├── temporal_smooth.py       # EMA + optical flow smoother
│   ├── architecture.md          # System design
│   └── README.md
├── datasets/                    # Data processing: DAVIS, Sintel, depth maps, COLMAP
├── diffusion_experiments/       # Novel view synthesis experiments (Zero123++, SV3D)
├── reconstructions/             # 4D point clouds + gap detection
├── research/                    # SOTA benchmark analysis (CAT4D, CAP4D, NeoVerse, Vivid4D)
├── benchmark_outputs/           # Visual evidence and benchmark reports
├── viewer/                      # Web-based 3D viewer with gap visualization
├── 4DGS_Automation_Runner.ipynb  # 4DGaussians automation notebook
└── requirements.txt
```

## Quick Start

```bash
git clone https://github.com/purna-reddy6/TemporalForge
cd TemporalForge
pip install -r requirements.txt
```

### Run the full pipeline

```bash
python core/pipeline.py --input video.mp4 --output output_dir/
```

### Temporal smoothing only

```bash
python core/temporal_smooth.py \
    --input generated_views/ \
    --output smoothed_views/ \
    --method ema \
    --strength 0.7
```

## Key Innovation — Temporal Consistency

The core problem with generative back-view synthesis is **flickering** — each frame is generated independently, producing spatially plausible but temporally incoherent sequences. The temporal smoother solves this with a sliding-window approach:

- **EMA (Exponential Moving Average)** — fast, numpy-only, good quality
- **RAFT Optical Flow warping** — better quality, requires torchvision
- **Combined** — best quality, EMA on flow-warped frames

| Method | Quality | Speed |
|---|---|---|
| `ema` | Good | Fast (numpy only) |
| `flow` | Better | Slower (RAFT) |
| `combined` | Best | Slowest |

## Pipeline Stages

1. **Data Processing** — Frame extraction, Depth Anything V2 depth maps, COLMAP camera poses
2. **4D Reconstruction** — 4DGaussians training → partial point clouds with known gaps
3. **Gap Detection** — Voxel analysis → gap region JSON for targeted in-filling
4. **Novel View Generation** — SV3D / Zero123++ synthesizes back-views for gap regions
5. **Temporal Consistency** — Sliding-window smoothing eliminates flickering
6. **Merge** — Combines partial reconstruction + generated views → complete 360° scene

## Benchmarks

Validated against CAT4D, CAP4D, NeoVerse, and Vivid4D on DAVIS and Sintel datasets. Visual evidence and per-method reports are in `benchmark_outputs/`. All four methods exhibit the back-view gap problem BARF addresses.

## Tech Stack

| Component | Technology |
|---|---|
| 4D Reconstruction | 4DGaussians, Shape-of-Motion |
| Depth Estimation | Depth Anything V2 |
| Camera Poses | COLMAP |
| Novel View Synthesis | Zero123++, SV3D, Stable Video Diffusion |
| Temporal Consistency | RAFT optical flow, EMA |
| 3D Viewer | Three.js |

## Research Questions

1. Can diffusion models generate plausible back-views from monocular video?
2. How do we maintain temporal consistency across generated frames?
3. What is the gap between reconstruction-only vs generative completion?
4. Is this fast enough for practical VR applications?

## Future Work

- VR integration (Meta Quest)
- Real-time optimization for 90 FPS VR
- D4RT API integration
- Quantitative gap coverage metrics

## License

MIT
