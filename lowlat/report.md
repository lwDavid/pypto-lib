# DeepSeek V4.1 Flash · Single-request low-latency decode

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| 16K | 16.8575 | 0/99 | 199.762 | [SVG](host-16k.svg) · [Perfetto JSON](host-16k.json) |
| 128K | 16.5182 | 0/99 | 199.762 | [SVG](host-128k.svg) · [Perfetto JSON](host-128k.json) |


Each TP group serves one request. Warmup advances state and is excluded from timings and token totals.

## Cases

| Case | Mode / stage | TP | Prompt tokens | Measured positions [start, end) | Warmup / rounds | Accepted tokens | Tokens/step | Serving check | Repeat check |
|---|---|---:|---:|---|---|---:|---:|---|---|
| 1 | Real · NZ · B1 K7 fixed 5 / perf | 8 | 16384 | [16434, 16934) | 10 / 100 | 500 | 5.000 | Performance only | — |
| 2 | Real · NZ · B1 K7 fixed 5 / perf | 8 | 131072 | [131125, 131625) | 10 / 100 | 500 | 5.000 | Performance only | — |

## Latency

Percentiles and means use the maximum rank time per step. The fastest rank has the lowest individual median. TPOT divides total measured time by accepted tokens counted once per TP group.

| Case | Metric | Fastest rank median ms | P50 ms | P90 ms | P99 ms | Mean ms | TPOT ms | token/s |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | AICore wall | R7 4.169 | 4.290 | 4.357 | 4.475 | 4.335 | 0.867 | 1153.28 |
| 1 | Device wall | R7 4.190 | 4.309 | 4.377 | 4.495 | 4.355 | 0.871 | 1148.09 |
| 2 | AICore wall | R5 4.238 | 4.362 | 4.469 | 4.516 | 4.362 | 0.872 | 1146.34 |
| 2 | Device wall | R5 4.257 | 4.380 | 4.488 | 4.535 | 4.381 | 0.876 | 1141.33 |

## Run details

- **1** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `8e7ee95bfa7641a1b70baf4e5e1e1709` · rank 0 · request 0
  - model `5623019e86f8e30ba98c342c24a0e45cc9ee9773` · PyPTO `b480386c961bfcade77c71a7c79bb28e13beef57` · Simpler `804099e82379dac9bcb1c9f9bbcbc58bc933a08e` · `latest` · build `fb525e7dbb875153da2fb92519bdbf7b856ad0d76916e74bf829ba1bd7620fd0` · trace `strace.log`
- **2** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `91e8721935ee45a9a62ffcbb2f11ef13` · rank 0 · request 0
  - model `5623019e86f8e30ba98c342c24a0e45cc9ee9773` · PyPTO `b480386c961bfcade77c71a7c79bb28e13beef57` · Simpler `804099e82379dac9bcb1c9f9bbcbc58bc933a08e` · `latest` · build `fb525e7dbb875153da2fb92519bdbf7b856ad0d76916e74bf829ba1bd7620fd0` · trace `strace.log`

### 16K

![16K Host swimlane](host-16k.svg)

### 128K

![128K Host swimlane](host-128k.svg)
