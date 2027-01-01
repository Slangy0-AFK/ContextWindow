# Zeta ContextWindow vs real benchmarks

All numbers measured locally with `~/workspace/.zetaenv/bin/python` (Python 3.12.3, torch 2.16.0+cpu, Linux-7.0.0-58-generic-x86_64-with-glibc2.39). No repo or existing file was modified; harness outputs were written to this folder.

## Part A — the repo's own published context-ability suite

The repo ships its own benchmark harnesses and hosted result files. The harnesses were run **unmodified**, using only the toolkit's zeta (log-scaling) configurations, at the full published configuration, and scored exactly as the harness records them. Subset run: **both log-scaling variants × all 10 published seeds (42–51) for both tasks = 40 harness runs** — the complete zeta subset. The non-log variants (rope-full, rope-window) were not re-run; their hosted records ship in the repo.

- Char: `benchmarks/context_char.py`, steps 500, train_length 256, window 64, sinks 4, batch 16, eval lengths 256/512/1024/4096/16384. Dataset: tiny Shakespeare, SHA-256 verified by the harness itself against its pinned digest. (The harness's in-process download timed out once; the byte-identical file — hash matches the harness's own `DATA_SHA256` — was placed at its default cache path first.)
- Successor: `benchmarks/context_successor.py` in reporting mode, steps 500, samples 8, lengths 256/512/1024/4096; candidate per method selected by the harness's own `select_candidates()` from the repo's hosted tuning records (candidate 0 for both log methods, matching the hosted report).
- Hosted environment for comparison: torch 2.15.0+cpu, Python 3.14.10, Azure (per the hosted records). The small residuals below are consistent with the torch/CPU version difference; the harness is seed-deterministic.
- One interruption: a runtime restart killed the first launch after 7 records per task. The harnesses are resumable by design (they skip records already in the output file), so relaunching the identical commands completed the sets with no duplicated or partial records.

### Char — mean perplexity over 10 seeds (lower is better)

| Variant | Eval mode | Length | Local | Hosted | \|diff\| |
|---|---|---:|---:|---:|---:|
| rope-log-full | full | 256 | 11.240 | 11.240 | 0.0004 |
| rope-log-full | full | 512 | 11.921 | 11.921 | 0.0001 |
| rope-log-full | full | 1024 | 13.412 | 13.410 | 0.0012 |
| rope-log-full | full | 4096 | 16.120 | 16.117 | 0.0034 |
| rope-log-full | full | 16384 | 16.849 | 16.844 | 0.0047 |
| rope-log-full | window | 256 | 11.252 | 11.253 | 0.0006 |
| rope-log-full | window | 512 | 11.552 | 11.552 | 0.0003 |
| rope-log-full | window | 1024 | 11.263 | 11.264 | 0.0010 |
| rope-log-full | window | 4096 | 11.586 | 11.586 | 0.0002 |
| rope-log-full | window | 16384 | 11.582 | 11.582 | 0.0003 |
| rope-log-window | full | 256 | 11.131 | 11.131 | 0.0002 |
| rope-log-window | full | 512 | 12.063 | 12.063 | 0.0000 |
| rope-log-window | full | 1024 | 13.613 | 13.612 | 0.0007 |
| rope-log-window | full | 4096 | 16.402 | 16.401 | 0.0018 |
| rope-log-window | full | 16384 | 17.075 | 17.075 | 0.0008 |
| rope-log-window | window | 256 | 10.945 | 10.945 | 0.0001 |
| rope-log-window | window | 512 | 11.203 | 11.202 | 0.0008 |
| rope-log-window | window | 1024 | 10.963 | 10.963 | 0.0000 |
| rope-log-window | window | 4096 | 11.289 | 11.289 | 0.0002 |
| rope-log-window | window | 16384 | 11.272 | 11.271 | 0.0005 |

Reading: local reproduces hosted to ≤0.0047 in every cell. On the substance: under window evaluation, perplexity stays ≈11.3–11.6 out to 16,384 for both log variants, while full evaluation degrades to ≈16.8–17.1 — in this task the windowed evaluation is the better long-length score, exactly as the hosted records show.

### Successor — mean accuracy / perplexity over 10 seeds (accuracy higher is better)

| Method | Stream | Length | Local acc | Hosted acc | \|Δacc\| | Local ppl | Hosted ppl |
|---|---|---:|---:|---:|---:|---:|---:|
| rope-log-full | 3_digit_train_range_cyclic | 256 | 0.8468 | 0.8469 | 0.0000 | 1.662 | 1.662 |
| rope-log-full | 3_digit_train_range_cyclic | 512 | 0.7337 | 0.7338 | 0.0000 | 2.480 | 2.480 |
| rope-log-full | 3_digit_train_range_cyclic | 1024 | 0.5157 | 0.5157 | 0.0000 | 7.039 | 7.041 |
| rope-log-full | 3_digit_train_range_cyclic | 4096 | 0.3138 | 0.3138 | 0.0000 | 21.431 | 21.437 |
| rope-log-full | 4_digit_held_out | 256 | 0.3911 | 0.3910 | 0.0000 | 7.891 | 7.892 |
| rope-log-full | 4_digit_held_out | 512 | 0.3750 | 0.3750 | 0.0001 | 9.185 | 9.187 |
| rope-log-full | 4_digit_held_out | 1024 | 0.3644 | 0.3645 | 0.0000 | 11.457 | 11.459 |
| rope-log-full | 4_digit_held_out | 4096 | 0.2583 | 0.2582 | 0.0001 | 28.098 | 28.095 |
| rope-log-window | 3_digit_train_range_cyclic | 256 | 0.9212 | 0.9210 | 0.0002 | 1.347 | 1.347 |
| rope-log-window | 3_digit_train_range_cyclic | 512 | 0.9433 | 0.9433 | 0.0000 | 1.258 | 1.258 |
| rope-log-window | 3_digit_train_range_cyclic | 1024 | 0.9542 | 0.9543 | 0.0001 | 1.222 | 1.222 |
| rope-log-window | 3_digit_train_range_cyclic | 4096 | 0.9529 | 0.9529 | 0.0000 | 1.221 | 1.221 |
| rope-log-window | 4_digit_held_out | 256 | 0.4250 | 0.4251 | 0.0001 | 8.566 | 8.566 |
| rope-log-window | 4_digit_held_out | 512 | 0.4436 | 0.4437 | 0.0001 | 7.871 | 7.871 |
| rope-log-window | 4_digit_held_out | 1024 | 0.4525 | 0.4525 | 0.0000 | 7.598 | 7.599 |
| rope-log-window | 4_digit_held_out | 4096 | 0.4410 | 0.4410 | 0.0000 | 7.951 | 7.951 |

Reading: local reproduces hosted to ≤0.0002 accuracy and ≤0.006 perplexity in every cell. On the substance: rope-log-window holds ≈0.95 accuracy on the in-range cyclic stream out to length 4,096 while rope-log-full falls to 0.31; on the held-out 4-digit stream both are far lower (0.44 vs 0.26 at 4,096) — the windowed log variant is the strong long-length configuration in the repo's own suite.

## Part B — Needle-in-a-Haystack probe of the streaming windowed attention

Configuration (the pilot's): `NonCollapsingAttention.forward_streaming`, window 64, sinks 4, scaling="log", train_length=64, batch 1, heads 4, head_dim 64, float32, 2 threads, seed 2026+length. The needle is a key vector set exactly equal to the final query vector in every head (cosine exactly 1) — under full attention it is the uniquely correct retrieval target. Weights are the final query's softmax weights over exactly the key set `forward_streaming` attends to (4 sinks + last 64 keys), computed with the toolkit's own scaling; the replication was validated against `forward_streaming`'s actual output row (max abs diff ≤ 1.19e-06 in all nine cells). The full-attention control uses the toolkit's full-causal scaling over all keys.

| Length | Placement | Needle pos | In attended set | Streaming needle weight (mean of 4 heads) | Rank in attended set | Retrieved (top in all heads) | Full-attention control: weight / rank |
|---:|---|---:|:---:|---:|:---:|:---:|---|
| 4096 | sink_region | 1 | yes | 0.994263 | 1 | YES | 0.999811 / 1 |
| 4096 | mid_context | 2048 | no | 0.000000 | — | NO | 0.999811 / 1 |
| 4096 | recent_window | 4086 | yes | 0.994425 | 1 | YES | 0.999810 / 1 |
| 16384 | sink_region | 1 | yes | 0.993587 | 1 | YES | 0.999930 / 1 |
| 16384 | mid_context | 8192 | no | 0.000000 | — | NO | 0.999929 / 1 |
| 16384 | recent_window | 16374 | yes | 0.993484 | 1 | YES | 0.999928 / 1 |
| 65536 | sink_region | 1 | yes | 0.993597 | 1 | YES | 0.999970 / 1 |
| 65536 | mid_context | 32768 | no | 0.000000 | — | NO | 0.999969 / 1 |
| 65536 | recent_window | 65526 | yes | 0.993651 | 1 | YES | 0.999969 / 1 |

The boundary, as found: a needle in the sink region or in the recent window is retrieved with weight ≈0.994 at every length tested (4,096 / 16,384 / 65,536), unchanged as length grows. A needle mid-context — outside the 4 sinks and the 64-wide window — receives weight exactly 0.0 and is not retrieved, at every length, even though the same needle under full attention is rank 1 with weight ≈0.9998+. That is the design's real trade, measured: bounded memory and flat per-position cost, in exchange for no access to anything between the sinks and the window.

## Files

- `bench_real.py` — aggregation + Part B probe (Part A harness runs were invoked unmodified from the repo).
- `bench_real_results.json` — every measured number, including per-seed char values and per-head needle values.
- `partA-char-local.jsonl`, `partA-successor-local.jsonl` — raw local harness records (the harness's own output format).
