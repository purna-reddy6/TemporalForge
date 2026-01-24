# Research — SOTA Benchmark Analysis

This folder contains benchmark outputs from running and evaluating SOTA 4D reconstruction methods, used to establish the baseline gap that BARF's generative completion addresses.

## Contents

- `benchmark_outputs/` — Visual evidence and reports from CAT4D, CAP4D, Vivid4D, NeoVerse
- `benchmark_comparison.md` — Speed, quality, and gap comparison table across methods
- `gap_evidence.md` — Screenshots demonstrating missing back-view regions in existing methods

## Setup Notes

Several dependency issues were resolved during environment setup:

1. **`decord`** — No macOS ARM64 wheels. Replaced with `eva-decord` (same API, ARM64 support).
2. **`chumpy`** — Fails under pip build isolation. Removed from main requirements; install separately with `--no-build-isolation`.
3. **`xformers`** — Requires PyTorch ≥ 2.10, unavailable. Removed; code runs without it.
4. **`triton`** — macOS unsupported. Removed.

Install with:
```bash
bash install.sh
```
