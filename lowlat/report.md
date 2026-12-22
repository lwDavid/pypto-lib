# DeepSeek V4.1 Flash · Single-request low-latency decode

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| 16K | 12.1232 | 0/99 | 185.328 | [SVG](host-16k.svg) · [Perfetto JSON](host-16k.json) |
| 128K | 12.0901 | 0/99 | 185.328 | [SVG](host-128k.svg) · [Perfetto JSON](host-128k.json) |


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
| 1 | AICore wall | R7 4.116 | 4.199 | 4.268 | 4.368 | 4.218 | 0.844 | 1185.33 |
| 1 | Device wall | R7 4.134 | 4.219 | 4.287 | 4.388 | 4.237 | 0.847 | 1180.00 |
| 2 | AICore wall | R7 4.193 | 4.238 | 4.303 | 4.363 | 4.246 | 0.849 | 1177.61 |
| 2 | Device wall | R7 4.211 | 4.257 | 4.323 | 4.384 | 4.265 | 0.853 | 1172.40 |

## Run details

- **1** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `82854ab747b14bc6b9d4b1eeaf8d7f84` · rank 0 · request 0 · dataset `047d69583934ecb69753f208264ce6bf0980392826ae380e7fd30cfe91ad240e` · prompt bank `e2b5d8c3c1f85485bb790d9002d54134410dce073924846a9acabc1cb4dd6bf1`
  - model `d514928ce101ca6f1c819a50eb58916707094aff` · PyPTO `bd242fb22b689291d2333834b7f9922945f8b426` · Simpler `e45fb411cfda992de3ecf3a63bc9a04f65c083c1` · `latest` · build `d4a10ed5e15153072ab5f6f029beebc09a1c20bd6ec1f17d929e5f91877ffaef` · trace `strace.log`
- **2** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `4493c1a4bed24a6cade404c864f075af` · rank 0 · request 0 · dataset `047d69583934ecb69753f208264ce6bf0980392826ae380e7fd30cfe91ad240e` · prompt bank `c488e708d2e2984bd0d100bbd21b61dd8456644d9d4f3d2eae08d9fd688466cb`
  - model `d514928ce101ca6f1c819a50eb58916707094aff` · PyPTO `bd242fb22b689291d2333834b7f9922945f8b426` · Simpler `e45fb411cfda992de3ecf3a63bc9a04f65c083c1` · `latest` · build `d4a10ed5e15153072ab5f6f029beebc09a1c20bd6ec1f17d929e5f91877ffaef` · trace `strace.log`

自然语言输入基线 · 题库 `047d69583934` · 两种长度均使用第 0 题。切换前的旧输入数据单独比较。

### 16K

![16K Host swimlane](host-16k.svg)

### 128K

![128K Host swimlane](host-128k.svg)
