# ContextWindow — the million run (measured results)

Doug's own context window test as ONE system: his `zeta_scaling_toolkit`
from the fresh ContextWindow checkout, run as-is, same setup as the pilot
(`pilot.py`). Forward-only (`torch.no_grad()`), batch 1, heads 4,
head_dim 64, float32, 2 threads, fixed seed 2026, on this VM
(torch 2.16.0+cpu). Windowed path = `NonCollapsingAttention.forward_streaming`,
window 64, sinks 4, `length_scaling="log"`, `train_length=64`. Full causal =
the reference implementation in `benchmarks/window_speed.py`. Raw data:
`run1m_results.json`. Script: `run1m.py`.

## 1. Speed factor at length 16,384 (median of 5, after 1 warmup)

| Length | Full causal | Windowed | Ratio |
|---:|---:|---:|---:|
| 16,384 | 2,420.73 ms | 107.64 ms | **22.49×** |

Extends the pilot's curve (2,048 → 1.80×, 4,096 → 5.05×, 8,192 → 8.37×)
by one point, same method. Forward-only ratios on this machine; not
comparable to the repo RESULTS.md table (forward + backward, different
hardware).

## 2. The million run

- **1,000,000 positions**, streamed through the windowed path in
  4,096-position chunks — **245 chunks**, one continuous run
- **Total wall time: 11.17 s → 89,536 positions/second** (wall time
  includes generating the input tensors, so the pure attention rate is
  at least this)
- Peak memory: **387 MB**

This measures the attention module alone. It is not a full language-model
run — Doug's recorded 100k-token run (~10.7 tok/s) was a whole model
pipeline, a different quantity. The two numbers must not be conflated.

## 3. Width floor at the million

W(T) = 1 + 314.16 / ln(T), computed at T = 1,000,000:

**W(1,000,000) = 23.7397**

## 4. Sanity check (end of run, setup unchanged)

At length 2,048, on the 68 rows whose full causal key set lies entirely
inside the sinks + window, the windowed output matches full causal
**exactly — max error 0.0**, identical to the pilot. Over the whole tensor
the max difference is 2.07, which is by design: beyond the window, keys
are intentionally not attended.

## What did not run / fail

Nothing. The 16,384 point completed well inside the 120 s per-call limit
(slowest single call: 2.51 s, full causal), and the million-position
stream ran to completion in one pass.
