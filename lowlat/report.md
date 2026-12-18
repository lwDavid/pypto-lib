# DeepSeek V4.1 Flash · Single-request low-latency decode

Each TP group serves one request. Warmup advances state and is excluded from timings and token totals.

## Cases

| Case | Mode / stage | TP | Prompt tokens | Measured positions [start, end) | Warmup / rounds | Accepted tokens | Tokens/step | Serving check | Repeat check |
|---|---|---:|---:|---|---|---:|---:|---|---|
| 1 | Real · B1 K7 fixed 5 / perf | 8 | 16384 | [16434, 16934) | 10 / 100 | 500 | 5.000 | Performance only | — |
| 2 | Real · B1 K7 fixed 5 / perf | 8 | 131072 | [131125, 131625) | 10 / 100 | 500 | 5.000 | Performance only | — |

## Latency

Percentiles and means use the maximum rank time per step. The fastest rank has the lowest individual median. TPOT divides total measured time by accepted tokens counted once per TP group.

| Case | Metric | Fastest rank median ms | P50 ms | P90 ms | P99 ms | Mean ms | TPOT ms | token/s |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | AICore wall | R7 8.136 | 8.383 | 8.733 | 9.398 | 8.377 | 1.675 | 596.89 |
| 1 | Device wall | R7 8.155 | 8.406 | 8.753 | 9.418 | 8.396 | 1.679 | 595.51 |
| 2 | AICore wall | R2 8.346 | 8.663 | 8.886 | 9.054 | 8.635 | 1.727 | 579.04 |
| 2 | Device wall | R2 8.365 | 8.683 | 8.905 | 9.072 | 8.654 | 1.731 | 577.80 |

## Run details

- **1** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `8e7ee95bfa7641a1b70baf4e5e1e1709` · rank 0 · request 0
  - model `c067ab5267402c79cb704121ecf436ad42ec22a6` · Simpler `959e440f3b2aed675884daa4ba30cbde06c0ad6e` · build `a7c4ed49f1eddae49aee26dfefba499d187d0f24bc772858b10c3be1fefab478` · trace `strace.log`
- **2** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `91e8721935ee45a9a62ffcbb2f11ef13` · rank 0 · request 0
  - model `c067ab5267402c79cb704121ecf436ad42ec22a6` · Simpler `959e440f3b2aed675884daa4ba30cbde06c0ad6e` · build `a7c4ed49f1eddae49aee26dfefba499d187d0f24bc772858b10c3be1fefab478` · trace `strace.log`
