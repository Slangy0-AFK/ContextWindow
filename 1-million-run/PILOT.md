# ContextWindow pilot — measured results

One system: Doug's `zeta_scaling_toolkit` from the fresh ContextWindow
checkout, run as-is. Forward-only (`torch.no_grad()`), batch 1, heads 4,
head_dim 64, float32, 2 threads, fixed seed, on this VM (torch 2.16.0+cpu).
Windowed path = `NonCollapsingAttention.forward_streaming`, window 64,
sinks 4, `length_scaling="log"`, `train_length=64` — the configuration in
`benchmarks/window-streaming-comparison.json`. Full causal = the reference
implementation in `benchmarks/window_speed.py`. Raw data:
`pilot_results.json`.

## 1. Speed factor (median of 5, after 1 warmup)

| Length | Full causal | Windowed | Ratio |
|---:|---:|---:|---:|
| 2,048 | 36.38 ms | 20.24 ms | **1.80×** |
| 4,096 | 186.05 ms | 36.81 ms | **5.05×** |
| 8,192 | 618.03 ms | 73.87 ms | **8.37×** |

The ratio grows with length, as expected: full-causal work grows
quadratically, windowed work grows linearly. These are **forward-only**
ratios on this machine. They are not comparable to the 18.63× in the
repo's RESULTS.md table, which was forward **and backward** on different
hardware — a different measurement, not a contradiction.

## 2. Sustained stream (pilot for the 1M run)

- 200,000 positions, fed in 4,096-position chunks through the windowed path
- **2.82 s total → 70,950 positions/second** (wall time includes generating
  the input tensors, so the pure attention rate is at least this)
- Peak memory: **331 MB**
- Projected time for 1,000,000 positions at this rate: **≈14 seconds**

This measures the attention module alone. It is not a full language-model
run — Doug's recorded 100k-token run (~10.7 tok/s) was a whole model
pipeline, a different quantity. The two numbers must not be conflated.

## 3. Sanity check

At length 2,048, on the 68 rows whose full causal key set lies entirely
inside the sinks + window, the windowed output matches full causal
**exactly — max error 0.0**. (The recorded ~7e-7 figure was for a
different, sparse-path comparison.) Over the whole tensor the max
difference is 2.07, which is by design: beyond the window, keys are
intentionally not attended.

## What did not run / fail

Nothing. All lengths completed; no call came near the 120 s limit.
