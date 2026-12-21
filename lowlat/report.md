# DeepSeek V4.1 Flash · Single-request low-latency decode

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| 16K | 20.9245 | 0/99 | 551.138 | [SVG](host-16k.svg) · [Perfetto JSON](host-16k.json) |
| 128K | 20.9481 | 0/99 | 551.138 | [SVG](host-128k.svg) · [Perfetto JSON](host-128k.json) |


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
| 1 | AICore wall | R3 7.792 | 7.914 | 8.157 | 8.496 | 7.941 | 1.588 | 629.67 |
| 1 | Device wall | R3 7.812 | 7.934 | 8.177 | 8.515 | 7.962 | 1.592 | 628.00 |
| 2 | AICore wall | R1 8.008 | 8.125 | 8.346 | 8.503 | 8.117 | 1.623 | 616.02 |
| 2 | Device wall | R1 8.027 | 8.146 | 8.366 | 8.523 | 8.136 | 1.627 | 614.53 |

## Run details

- **1** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `8e7ee95bfa7641a1b70baf4e5e1e1709` · rank 0 · request 0
  - model `38ebe0a80b29f4156302362fa9ea93066269b7ce` · PyPTO `2832ce59addb99f754aedecf0d07b17edb0d4aad` · Simpler `4eba9e4e52fce9879e80dd495c9035e53558d1c8` · `latest` · build `221a659a81a2552ebe4bd2c6e4a8694fdeb03a344e2d5891693d53da4092e243` · trace `strace.log`
- **2** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `91e8721935ee45a9a62ffcbb2f11ef13` · rank 0 · request 0
  - model `38ebe0a80b29f4156302362fa9ea93066269b7ce` · PyPTO `2832ce59addb99f754aedecf0d07b17edb0d4aad` · Simpler `4eba9e4e52fce9879e80dd495c9035e53558d1c8` · `latest` · build `221a659a81a2552ebe4bd2c6e4a8694fdeb03a344e2d5891693d53da4092e243` · trace `strace.log`

### 16K

![16K Host swimlane](host-16k.svg)

### 128K

![128K Host swimlane](host-128k.svg)
