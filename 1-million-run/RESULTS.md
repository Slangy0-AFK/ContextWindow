# 1 Million Run — Results
December 31, 2026

## Million-position stream (ContextWindow alone)
- 1,000,000 positions, one continuous stream: **11.17 s** (89,536 positions/s), peak memory **387 MB**
- Speed vs full-causal attention: **1.80x** at 2,048 · **5.05x** at 4,096 · **8.37x** at 8,192 · **22.49x** at 16,384
- W(1,000,000) = 23.7397 · sanity re-check after the run: max error 0.0
- Detail: RUN1M.md · run1m_results.json · chart: charts/speed_factor.png

## Full stack run (all 9 tools, one process)
- 1,000,000 positions in **47.70 s** (20,965 positions/s end-to-end), peak memory 327 MB
- 413 actions proposed: **173 allowed, 240 blocked**
- Mean check times: InvariantGate 0.20 ms · PromptGate 1.46 ms · ParadoxGate 1.67 ms · ToolCall Gate 81.9 ms
- ParadoxGate log verified (413 entries) · ToolCall chain verified · Recall evidence validation: VALID
- Detail: STACKRUN.md · stack_results.json

## Repo benchmark suite, reproduced
- The repo's own context-ability harnesses, unmodified, 40 runs, 10 seeds: local scores match the hosted records — max deviation **0.0047** perplexity (char), **0.0002** accuracy (successor)
- Char task at 16,384: windowed perplexity **~11.3–11.6**, full evaluation **~16.8–17.1**
- Successor at 4,096: log-window accuracy **0.95**, log-full **0.31**
- Detail: BENCH.md · bench_real_results.json · chart: charts/perplexity.png

## Needle-in-a-Haystack
- Sink region and recent window: retrieved at **~0.994 weight, rank #1**, at 4,096 / 16,384 / 65,536 — no decay with length
- Mid-context (outside the window): weight 0.0 at every length
- Full-attention control retrieved at every position
- Detail: BENCH.md

## Pilot measurements
- Detail: PILOT.md · pilot_results.json
