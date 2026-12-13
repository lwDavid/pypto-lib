# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-13T17:05:41+08:00 · 2026-12-13T09:05:41+00:00 UTC

## Results at a glance

- **Accuracy PASS**. 40 of 40 steps passed and 40 matched bit for bit.
- **Performance** covers 11 cases across EP8 native, EP64 equivalent.
- 1 additional case(s) exceeded the per-card HBM budget and were excluded from measurements.

A dash indicates an unrecorded or inapplicable value.

## Accuracy verification

| Setting | Recorded value |
|---|---|
| EP / EPLB | EP8 native, Off |
| Engram / LM-head TP | device-full, 8 |
| Engram rows per layer | 384006168, 384016682 |
| Engram hash identity | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| Prompt tokens | 131072 |
| Sequence lengths at capture | 131080, 131081, 131078, 131081, 131079, 131077, 131081, 131081 |
| Requests per card / total | 1, 8 |
| KV snapshot | $WORKDIR/snapshots/full_128k_r1 |
| Verification time | 46.17s |

Each step checks live request state and MTP cache rows. The committed field checks proposal publication.
Output and MTP confidences use an absolute tolerance. All other checked tensors, including recorded step 0 hidden states, must match bit for bit.
Confidence error limit 1.00e-04

### Step 0 hidden states

| Tensor | Bitwise match | Max absolute error | Mean absolute error | Cosine similarity |
|---|---|---:|---:|---:|
| draft_head_hidden | Yes | 0.000000e+00 | 0.000000e+00 | 1.00000000 |
| target_hidden_padded | Yes | 0.000000e+00 | 0.000000e+00 | 1.00000000 |

### Step checks

| Step | Result | Width | Counts | Accepted IDs | Last sample | Draft IDs | Committed | Max confidence error | Max MTP error | State differences | Mean accepted |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 1 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 2 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.875 |
| 3 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 4 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 5 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 6 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 7 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 8 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 9 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 10 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.875 |
| 11 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.250 |
| 12 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 13 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 14 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 15 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 16 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 17 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 18 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 19 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 20 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.250 |
| 21 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 22 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 23 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 24 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 25 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 26 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 27 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 28 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 29 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 30 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 31 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 32 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 33 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 34 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 35 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 36 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 37 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 38 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 39 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |

## Decode performance

| Setting | Configuration |
|---|---|
| Entry points | l3_decode_fwd_dspark_eval |
| Context tokens | 131072 |
| KV source | $WORKDIR/snapshots/full_128k_r1 |
| EPLB / max replicas | On, 8 |
| Routing / LM-head TP | Real, 1 |
| Engram mode / zero fill | device-full, No |
| Engram rows per layer | 384006168, 384016682 |
| Engram hash identity | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| Synthetic weights / requested packed routed view | No, Yes |
| Weight banks (target / draft) | 40, 3 |
| Warmup / measured rounds | 3, 10 |
| Controlled acceptance / target | On, 3.5 |

The snapshot contains 1 source request(s) per card. Larger batches reuse their decode states cyclically with separate KV pages for each copy.

B counts requests per physical card. GB = 8 × B. Equivalent EP adjusts local experts and keeps communication on eight cards.

| EP | Target experts | Target slots/card | Draft experts | Draft slots/card | B/card | Global batches |
|---|---:|---:|---:|---:|---:|---:|
| EP8 native | 384 | 49 | 128 | 17 | 8, 16, 32, 64, 128 | 64, 128, 256, 512, 1024 |
| EP64 equivalent | 48 | 7 | 16 | 3 | 8, 16, 32, 64, 128, 256 | 64, 128, 256, 512, 1024, 2048 |

One decode call processes the entire batch per step. Verification covers every active request's width and accepted count on every round, and its final decode position after timing.

### Throughput and time per output token

| EP | B/card | GB | Verify rows/card | Calls/step | Panel bytes (target / draft) | Planned acceptance | Measured acceptance | Primary TPOT (ms) | Fastest TPOT (ms) | tok/s/card | 8-card tok/s |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP8 native | 8 | 64 | 32 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 4.8457 | 4.3193 | 1,650.9 | 13,207.5 |
| EP8 native | 16 | 128 | 64 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 5.5517 | 5.2596 | 2,882.0 | 23,055.8 |
| EP8 native | 32 | 256 | 128 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 6.8874 | 6.2123 | 4,646.1 | 37,169.2 |
| EP8 native | 64 | 512 | 256 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 9.8071 | 9.2852 | 6,525.9 | 52,207.0 |
| EP8 native | 128 | 1024 | 512 | 1 | 128, 128 | 3.50000 | 3.50000 | 17.1079 | 16.3330 | 7,481.9 | 59,855.4 |
| EP64 equivalent | 8 | 64 | 32 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 3.4318 | 3.3277 | 2,331.1 | 18,649.0 |
| EP64 equivalent | 16 | 128 | 64 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 5.0361 | 4.4713 | 3,177.0 | 25,416.3 |
| EP64 equivalent | 32 | 256 | 128 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 6.4658 | 5.5895 | 4,949.1 | 39,592.9 |
| EP64 equivalent | 64 | 512 | 256 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 8.8773 | 8.7157 | 7,209.4 | 57,675.3 |
| EP64 equivalent | 128 | 1024 | 512 | 1 | 128, 128 | 3.50000 | 3.50000 | 15.8063 | 15.6980 | 8,098.0 | 64,784.3 |
| EP64 equivalent | 256 | 2048 | 1024 | 1 | 128, 128 | 3.50000 | 3.50000 | 30.2287 | 29.9678 | 8,468.8 | 67,750.1 |

### Step latency (ms)

| EP | B/card | GB | Timing source | Fastest | Slowest | Collective | Host | Launch skew |
|---|---|---|---|---:|---:|---:|---:|---:|
| EP8 native | 8 | 64 | aicore_wall_us | 15.117 | 16.960 | 17.021 | 50.833 | 0.254 |
| EP8 native | 16 | 128 | aicore_wall_us | 18.409 | 19.431 | 19.596 | 69.475 | 0.164 |
| EP8 native | 32 | 256 | aicore_wall_us | 21.743 | 24.106 | 24.190 | 74.121 | 0.157 |
| EP8 native | 64 | 512 | aicore_wall_us | 32.498 | 34.325 | 34.855 | 70.627 | 0.217 |
| EP8 native | 128 | 1024 | aicore_wall_us | 57.165 | 59.878 | 60.216 | 95.315 | 0.185 |
| EP64 equivalent | 8 | 64 | aicore_wall_us | 11.647 | 12.011 | 12.022 | 25.663 | 0.137 |
| EP64 equivalent | 16 | 128 | aicore_wall_us | 15.649 | 17.627 | 17.627 | 67.911 | 0.210 |
| EP64 equivalent | 32 | 256 | aicore_wall_us | 19.563 | 22.630 | 22.630 | 68.374 | 0.185 |
| EP64 equivalent | 64 | 512 | aicore_wall_us | 30.505 | 31.070 | 31.082 | 51.411 | 0.138 |
| EP64 equivalent | 128 | 1024 | aicore_wall_us | 54.943 | 55.322 | 55.384 | 76.168 | 0.146 |
| EP64 equivalent | 256 | 2048 | aicore_wall_us | 104.887 | 105.801 | 105.851 | 124.233 | 0.204 |

### Median step latency by rank (ms)

| EP | B/card | GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | Spread | Collective min / mean / max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP8 native | 8 | 64 | 15.789 | 15.117 | 16.244 | 16.542 | 16.960 | 15.747 | 15.125 | 15.816 | 1.843 | 15.183 / 17.246 / 22.174 |
| EP8 native | 16 | 128 | 19.272 | 19.396 | 19.431 | 19.174 | 19.236 | 19.070 | 19.267 | 18.409 | 1.022 | 17.322 / 19.747 / 22.103 |
| EP8 native | 32 | 256 | 21.743 | 23.647 | 22.279 | 22.762 | 23.047 | 23.432 | 22.604 | 24.106 | 2.363 | 21.592 / 23.629 / 26.100 |
| EP8 native | 64 | 512 | 34.325 | 32.997 | 33.965 | 34.081 | 33.500 | 33.357 | 33.979 | 32.498 | 1.827 | 32.913 / 34.663 / 36.455 |
| EP8 native | 128 | 1024 | 59.878 | 59.607 | 58.982 | 57.165 | 59.420 | 59.277 | 59.357 | 58.345 | 2.712 | 57.251 / 59.920 / 62.558 |
| EP64 equivalent | 8 | 64 | 12.011 | 11.765 | 11.793 | 11.905 | 11.726 | 11.957 | 11.647 | 11.891 | 0.364 | 11.739 / 12.729 / 14.561 |
| EP64 equivalent | 16 | 128 | 17.627 | 17.506 | 17.397 | 16.700 | 17.315 | 17.302 | 15.649 | 17.480 | 1.977 | 15.016 / 17.461 / 18.105 |
| EP64 equivalent | 32 | 256 | 22.365 | 22.205 | 19.791 | 22.630 | 22.538 | 19.563 | 21.926 | 20.259 | 3.067 | 20.069 / 21.817 / 23.395 |
| EP64 equivalent | 64 | 512 | 31.033 | 30.800 | 30.978 | 30.805 | 31.070 | 30.658 | 30.872 | 30.505 | 0.565 | 30.702 / 32.106 / 34.246 |
| EP64 equivalent | 128 | 1024 | 55.023 | 55.322 | 55.035 | 54.943 | 55.184 | 55.301 | 55.261 | 55.234 | 0.379 | 54.859 / 56.038 / 57.801 |
| EP64 equivalent | 256 | 2048 | 105.559 | 104.887 | 105.392 | 105.801 | 105.665 | 105.064 | 105.072 | 105.254 | 0.913 | 103.712 / 106.036 / 109.122 |

### Cases skipped for HBM capacity

Per-card estimates use compiled tensors, cache geometry and the runtime heap. Communication and driver overhead are excluded. These cases have no performance measurements.

| Group | EP | B/card | GB | Weights | Engram | KV | Other tensors | Resident | Heap | Total | Budget |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Primary | EP8 native | 256 | 2048 | 45.27 GiB | 23.60 GiB | 30.03 GiB | 0.18 GiB | 99.07 GiB | 4.00 GiB | 103.07 GiB | 96.00 GiB |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 14.46s | 24.04 | 23.60 GiB / 9.55s | 0.13 GiB / 0.67s | real_snapshot_exact | Verified | 67.27 GiB | 2.00 GiB |
| EP8 native · GB 64 | MAP_SHARED-DMA | 45.27 GiB / 14.61s | 24.78 | 23.60 GiB / 10.15s | 0.94 GiB / 0.86s | real_snapshot_expanded | Verified | 69.91 GiB | 2.00 GiB |
| EP8 native · GB 128 | MAP_SHARED-DMA | 45.27 GiB / 14.05s | 25.77 | 23.60 GiB / 10.25s | 1.88 GiB / 1.14s | real_snapshot_expanded | Verified | 70.85 GiB | 2.00 GiB |
| EP8 native · GB 256 | MAP_SHARED-DMA | 45.27 GiB / 13.35s | 27.13 | 23.60 GiB / 10.48s | 3.76 GiB / 2.06s | real_snapshot_expanded | Verified | 72.73 GiB | 4.00 GiB |
| EP8 native · GB 512 | MAP_SHARED-DMA | 45.27 GiB / 14.46s | 25.03 | 23.60 GiB / 11.03s | 7.51 GiB / 3.93s | real_snapshot_expanded | Verified | 76.49 GiB | 4.00 GiB |
| EP8 native · GB 1024 | MAP_SHARED-DMA | 45.27 GiB / 13.72s | 26.39 | 23.60 GiB / 9.46s | 15.01 GiB / 7.29s | real_snapshot_expanded | Verified | 84.02 GiB | 4.00 GiB |
| EP64 equivalent · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 7.06s | 16.98 | 23.60 GiB / 10.40s | 0.94 GiB / 0.81s | real_snapshot_expanded | Verified | 39.63 GiB | 2.00 GiB |
| EP64 equivalent · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 7.23s | 16.59 | 23.60 GiB / 11.00s | 1.88 GiB / 1.28s | real_snapshot_expanded | Verified | 40.57 GiB | 2.00 GiB |
| EP64 equivalent · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 5.64s | 21.24 | 23.60 GiB / 10.12s | 3.76 GiB / 1.98s | real_snapshot_expanded | Verified | 42.45 GiB | 4.00 GiB |
| EP64 equivalent · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 6.47s | 18.53 | 23.60 GiB / 10.42s | 7.51 GiB / 3.70s | real_snapshot_expanded | Verified | 46.21 GiB | 8.00 GiB |
| EP64 equivalent · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 5.99s | 20.01 | 23.60 GiB / 9.24s | 15.01 GiB / 6.89s | real_snapshot_expanded | Verified | 53.74 GiB | 16.00 GiB |
| EP64 equivalent · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 7.02s | 17.08 | 23.60 GiB / 10.89s | 30.03 GiB / 13.30s | real_snapshot_expanded | Verified | 68.79 GiB | 16.00 GiB |

## Metric definitions

DSpark proposes 3 tokens per step with a verification width of 4 per request.

- **Acceptance** is the mean number of committed tokens per active request per step over measured rounds.
- **Device time** uses dispatch durations per rank and round. The first complete metric is used in order of aicore_wall_us, device_wall_us and effective_us.
- **Fastest and slowest** are the minimum and maximum of rank medians. Collective latency is the median of the per-round maxima.
- **Host latency** is the median duration of worker.run. Launch skew is the median gap between the earliest and latest rank starts of chip.run in each round.
- **TPOT** = step latency in ms / measured acceptance. The primary metric uses the slowest rank, or host time for host-only rows.
- **Eight-card throughput** = GB × 1,000 / primary TPOT. Per-card throughput divides this by eight.

## Measurement environments

- Accuracy · devices 0,1,2,3,4,5,6,7
- Performance · EP8 · devices 0,1,2,3,4,5,6,7 · GB 64, 128, 256, 512, 1024
- Performance · EP64 · devices 0,1,2,3,4,5,6,7 · GB 64, 128, 256, 512, 1024, 2048
- HBM check · EP8 · devices 0,1,2,3,4,5,6,7 · GB 2048
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 9efff4e11aa1e7d2d630e6edfb00319cecc83416 | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | a7ae8a02fdb5f9807f4b2fb6282077206005ebe1 | a7ae8a02fdb5f9807f4b2fb6282077206005ebe1 | Matched | HEAD | No | $PYPTO_LIB_ROOT |
| pypto | 531f7a18e8128114472f01978aa87769b65bd63f | 531f7a18e8128114472f01978aa87769b65bd63f | Matched | HEAD | No | $PYPTO_SRC |
| simpler | ceb99e6a1b484c4dc94145ad17194dd1c69eb96c | ceb99e6a1b484c4dc94145ad17194dd1c69eb96c | Matched | HEAD | No | $SIMPLER_ROOT |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | Matched | main | No | $PYPTO_SERVING |
| PTO ISA | b226bae3f4908b808f460882563df14c4d11b01f | b226bae3f4908b808f460882563df14c4d11b01f | Matched | HEAD | No | $PTO_ISA_ROOT |
| PTOAS | 0.80 | 0.80 | Matched | — | — | $PTOAS_ROOT/ptoas.sh |

| Runtime | Recorded value |
|---|---|
| Host and OS | [host redacted], Linux (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $ASCEND_HOME_PATH, $PTOAS_ROOT |
| Checkpoint | $MODEL_DIR |
| Working directory | $WORKDIR |

## Report generation environment

These versions were detected when writing this report. Measurement records identify the tested versions.

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 9efff4e11aa1e7d2d630e6edfb00319cecc83416 | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | a7ae8a02fdb5f9807f4b2fb6282077206005ebe1 | a7ae8a02fdb5f9807f4b2fb6282077206005ebe1 | Matched | HEAD | No | $PYPTO_LIB_ROOT |
| pypto | 531f7a18e8128114472f01978aa87769b65bd63f | 531f7a18e8128114472f01978aa87769b65bd63f | Matched | HEAD | No | $PYPTO_SRC |
| simpler | ceb99e6a1b484c4dc94145ad17194dd1c69eb96c | ceb99e6a1b484c4dc94145ad17194dd1c69eb96c | Matched | HEAD | No | $SIMPLER_ROOT |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | Matched | main | No | $PYPTO_SERVING |
| PTO ISA | b226bae3f4908b808f460882563df14c4d11b01f | b226bae3f4908b808f460882563df14c4d11b01f | Matched | HEAD | No | $PTO_ISA_ROOT |
| PTOAS | 0.80 | 0.80 | Matched | — | — | $PTOAS_ROOT/ptoas.sh |

| Runtime | Recorded value |
|---|---|
| Host and OS | [host redacted], Linux (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $ASCEND_HOME_PATH, $PTOAS_ROOT |
| Checkpoint | $MODEL_DIR |
| Working directory | $WORKDIR |

## Report files and command

| Item | Value |
|---|---|
| Report ID | v41_dspark_eval_20261213_170541 |
| Schema | v41_dspark_eval_report/v1 |
| Markdown | main/en/report.md |
| JSON | main/en/report.json |
| CSV | main/en/performance.csv |
| Terminal log | main/en/report.log |

Command used for this report

~~~bash
python3 scripts/v41_dspark_eval/eval.py report --show-sample --lang en --accuracy "$BUNDLE/main/accuracy" --perf-dir "$BUNDLE/main/perf" --output-dir "$OUTPUT/main/en" --log-file "$OUTPUT/main/en/report.log"
~~~

## Model output sample

Serving generated the initial token and 7 warmup tokens. The rest comes from verified standalone decode.

| Rank | Request | Accepted tokens | Engram |
|---|---|---|---|
| 0 | 0 | 90 | device-full  ·  full tables |

**Question**

~~~text
请用两句话解释 KV 缓存为什么能加快语言模型的解码速度。
~~~

**Model answer (excerpt)**

~~~text
第一句：KV 缓存把已生成 token 的 Key/Value 张量按层保存下来，解码新 token 时只需计算当前 token 的 Q/K/V 并与缓存拼接，避免对全部历史 token 重复做前向投影，从而把每步注意力计算从与序列长度平方相关降为与序列长度线性相关。第二句：这样每步解码的主要开销从重复的矩阵乘计算转为一次缓存读取加增量计算，显著
~~~
