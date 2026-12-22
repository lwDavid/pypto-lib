# DeepSeek V4.1 Flash · Single-request low-latency decode

Natural-language cutover baseline from the initial B arm of the paired trial. The components were selected on 2026-12-21. The final measured results were recorded at 2026-12-22T09:24:57+08:00. The daily refresh did not produce these data.

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| 16K | 16.0261 | 0/99 | 193.833 | [SVG](host-16k.svg) · [Perfetto JSON](host-16k.json) |
| 128K | 15.9777 | 0/99 | 193.833 | [SVG](host-128k.svg) · [Perfetto JSON](host-128k.json) |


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
| 1 | AICore wall | R6 4.087 | 4.154 | 4.219 | 4.285 | 4.149 | 0.830 | 1205.10 |
| 1 | Device wall | R6 4.105 | 4.172 | 4.238 | 4.304 | 4.168 | 0.834 | 1199.70 |
| 2 | AICore wall | R6 4.156 | 4.225 | 4.292 | 4.357 | 4.236 | 0.847 | 1180.32 |
| 2 | Device wall | R6 4.176 | 4.245 | 4.313 | 4.377 | 4.256 | 0.851 | 1174.77 |

## Run details

- **1** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `82854ab747b14bc6b9d4b1eeaf8d7f84` · rank 0 · request 0
  - model `5623019e86f8e30ba98c342c24a0e45cc9ee9773` · PyPTO `b480386c961bfcade77c71a7c79bb28e13beef57` · Simpler `804099e82379dac9bcb1c9f9bbcbc58bc933a08e` · `latest` · build `a4a8366253b1573ab3d530b454d18802cc2f4cec1aa99e3a7d2c25bd4fb93631` · trace `strace.log`
- **2** · A5 `[0, 1, 2, 3, 4, 5, 6, 7]` · seed 0 · temperature 0.0 · top_p 1.0 · Engram `device` · snapshot `4493c1a4bed24a6cade404c864f075af` · rank 0 · request 0
  - model `5623019e86f8e30ba98c342c24a0e45cc9ee9773` · PyPTO `b480386c961bfcade77c71a7c79bb28e13beef57` · Simpler `804099e82379dac9bcb1c9f9bbcbc58bc933a08e` · `latest` · build `a4a8366253b1573ab3d530b454d18802cc2f4cec1aa99e3a7d2c25bd4fb93631` · trace `strace.log`

自然语言输入基线 · 题库 `047d69583934` · 两种长度均使用第 0 题。切换前的旧输入数据单独比较。

### 16K

![16K Host swimlane](host-16k.svg)

### 128K

![128K Host swimlane](host-128k.svg)
