# DeepSeek V4.1 Flash · Single-request low-latency decode

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| 16K | 20.5228 | 0/99 | 303.845 | [SVG](host-16k.svg) · [Perfetto JSON](host-16k.json) |
| 128K | 20.9413 | 0/99 | 303.845 | [SVG](host-128k.svg) · [Perfetto JSON](host-128k.json) |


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
| 1 | AICore wall | R5 6.751 | 6.856 | 7.114 | 9.228 | 8.646 | 1.729 | 578.32 |
| 1 | Device wall | R5 6.777 | 6.882 | 7.140 | 9.252 | 8.672 | 1.734 | 576.57 |
| 2 | AICore wall | R7 6.891 | 7.003 | 7.259 | 7.545 | 6.976 | 1.395 | 716.75 |
| 2 | Device wall | R3 6.919 | 7.028 | 7.284 | 7.572 | 7.002 | 1.400 | 714.09 |

## Run details

- **1** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `8e7ee95bfa7641a1b70baf4e5e1e1709` · rank 0 · request 0
  - model `5623019e86f8e30ba98c342c24a0e45cc9ee9773` · PyPTO `b480386c961bfcade77c71a7c79bb28e13beef57` · Simpler `804099e82379dac9bcb1c9f9bbcbc58bc933a08e` · `latest` · build `46d13c0009ce56642b85625b6c33dedbf5d671bd3c249f569512a2588e6fc870` · trace `strace.log`
- **2** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `91e8721935ee45a9a62ffcbb2f11ef13` · rank 0 · request 0
  - model `5623019e86f8e30ba98c342c24a0e45cc9ee9773` · PyPTO `b480386c961bfcade77c71a7c79bb28e13beef57` · Simpler `804099e82379dac9bcb1c9f9bbcbc58bc933a08e` · `latest` · build `46d13c0009ce56642b85625b6c33dedbf5d671bd3c249f569512a2588e6fc870` · trace `strace.log`

### 16K

![16K Host swimlane](host-16k.svg)

### 128K

![128K Host swimlane](host-128k.svg)
