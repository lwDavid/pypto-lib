# DeepSeek V4.1 Flash · Single-request low-latency decode

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| 16K | 7.4489 | 0/99 | 170.679 | [SVG](host-16k.svg) · [Perfetto JSON](host-16k.json) |
| 128K | 7.3976 | 0/99 | 170.679 | [SVG](host-128k.svg) · [Perfetto JSON](host-128k.json) |


Each TP group serves one request. Warmup advances state and is excluded from timings and token totals.

## Cases

| Case | Mode / stage | TP | Prompt tokens | Measured positions [start, end) | Warmup / rounds | Accepted tokens | Tokens/step | Serving check | Repeat check |
|---|---|---:|---:|---|---|---:|---:|---|---|
| 1 | Real · NZ · B1 K7 fixed 5 / perf | 8 | 16384 | [16433, 16933) | 10 / 100 | 500 | 5.000 | Performance only | — |
| 2 | Real · NZ · B1 K7 fixed 5 / perf | 8 | 131072 | [131121, 131621) | 10 / 100 | 500 | 5.000 | Performance only | — |

## Latency

Percentiles and means use the maximum rank time per step. The fastest rank has the lowest individual median. TPOT divides total measured time by accepted tokens counted once per TP group.

| Case | Metric | Fastest rank median ms | P50 ms | P90 ms | P99 ms | Mean ms | TPOT ms | token/s |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | AICore wall | R6 4.106 | 4.160 | 4.228 | 4.293 | 4.158 | 0.832 | 1202.61 |
| 1 | Device wall | R6 4.125 | 4.178 | 4.247 | 4.312 | 4.176 | 0.835 | 1197.20 |
| 2 | AICore wall | R7 4.176 | 4.221 | 4.275 | 4.329 | 4.225 | 0.845 | 1183.57 |
| 2 | Device wall | R7 4.195 | 4.240 | 4.293 | 4.347 | 4.243 | 0.849 | 1178.32 |

## Run details

- **1** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `82854ab747b14bc6b9d4b1eeaf8d7f84` · rank 0 · request 0 · dataset `047d69583934ecb69753f208264ce6bf0980392826ae380e7fd30cfe91ad240e` · prompt bank `e2b5d8c3c1f85485bb790d9002d54134410dce073924846a9acabc1cb4dd6bf1`
  - model `687bdc51ab8d91fec77a09c2511757affe4337f3` · PyPTO `ac9ce316ecb2ffb2333189f665eb77e0f1fe3ca3` · Simpler `4d347410a417d8e0dacced460a9c8fee2e71e6e0` · `latest` · build `479993b288eb1410b1dd48a372f7e961a5973c7569c939914019906988585e87` · trace `strace.log`
- **2** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `4493c1a4bed24a6cade404c864f075af` · rank 0 · request 0 · dataset `047d69583934ecb69753f208264ce6bf0980392826ae380e7fd30cfe91ad240e` · prompt bank `c488e708d2e2984bd0d100bbd21b61dd8456644d9d4f3d2eae08d9fd688466cb`
  - model `687bdc51ab8d91fec77a09c2511757affe4337f3` · PyPTO `ac9ce316ecb2ffb2333189f665eb77e0f1fe3ca3` · Simpler `4d347410a417d8e0dacced460a9c8fee2e71e6e0` · `latest` · build `479993b288eb1410b1dd48a372f7e961a5973c7569c939914019906988585e87` · trace `strace.log`

自然语言输入基线 · 题库 `047d69583934` · 两种长度均使用第 0 题。切换前的旧输入数据单独比较。

### 16K

![16K Host swimlane](host-16k.svg)

### 128K

![128K Host swimlane](host-128k.svg)
