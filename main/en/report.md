# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-14T01:40:55+08:00 · 2026-12-13T17:40:55+00:00 UTC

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
| Sequence lengths at capture | 131080, 131081, 131078, 131081, 131079, 131077, 131081, 131079 |
| Requests per card / total | 1, 8 |
| KV snapshot | $OUTPUT/snapshots/full_128k_r1 |
| Verification time | 50.72s |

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
| 0 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 1 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.875 |
| 2 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.125 |
| 3 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 4 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 5 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 6 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.500 |
| 7 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 8 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 9 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 10 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 11 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 12 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 13 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 14 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 15 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 16 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 17 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.875 |
| 18 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 19 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 20 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 21 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 22 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.625 |
| 23 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 24 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 25 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 26 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.375 |
| 27 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 28 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 29 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 30 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 31 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.125 |
| 32 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 33 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 34 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 35 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 36 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 37 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 38 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 39 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |

## Decode performance

| Setting | Configuration |
|---|---|
| Entry points | l3_decode_fwd_dspark_eval |
| Context tokens | 131072 |
| KV source | $OUTPUT/snapshots/full_128k_r1 |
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
| EP8 native | 8 | 64 | 32 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 3.4897 | 3.4636 | 2,292.4 | 18,339.5 |
| EP8 native | 16 | 128 | 64 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 4.0053 | 3.9841 | 3,994.7 | 31,957.5 |
| EP8 native | 32 | 256 | 128 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 5.3617 | 5.3433 | 5,968.3 | 47,746.4 |
| EP8 native | 64 | 512 | 256 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 8.6426 | 8.6059 | 7,405.2 | 59,241.6 |
| EP8 native | 128 | 1024 | 512 | 1 | 128, 128 | 3.50000 | 3.50000 | 15.6482 | 15.6238 | 8,179.8 | 65,438.7 |
| EP64 equivalent | 8 | 64 | 32 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 2.6705 | 2.6309 | 2,995.7 | 23,965.7 |
| EP64 equivalent | 16 | 128 | 64 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 3.3819 | 3.3594 | 4,731.1 | 37,849.0 |
| EP64 equivalent | 32 | 256 | 128 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 4.9043 | 4.8900 | 6,524.9 | 52,199.6 |
| EP64 equivalent | 64 | 512 | 256 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 8.1413 | 8.1218 | 7,861.2 | 62,889.6 |
| EP64 equivalent | 128 | 1024 | 512 | 1 | 128, 128 | 3.50000 | 3.50000 | 14.9733 | 14.9422 | 8,548.5 | 68,388.2 |
| EP64 equivalent | 256 | 2048 | 1024 | 1 | 128, 128 | 3.50000 | 3.50000 | 28.3949 | 28.3303 | 9,015.7 | 72,125.7 |

### Step latency (ms)

| EP | B/card | GB | Timing source | Fastest | Slowest | Collective | Host | Launch skew |
|---|---|---|---|---:|---:|---:|---:|---:|
| EP8 native | 8 | 64 | aicore_wall_us | 12.123 | 12.214 | 12.214 | 50.343 | 0.135 |
| EP8 native | 16 | 128 | aicore_wall_us | 13.944 | 14.019 | 14.019 | 51.797 | 0.196 |
| EP8 native | 32 | 256 | aicore_wall_us | 18.701 | 18.766 | 18.768 | 57.179 | 0.202 |
| EP8 native | 64 | 512 | aicore_wall_us | 30.121 | 30.249 | 30.250 | 70.200 | 0.180 |
| EP8 native | 128 | 1024 | aicore_wall_us | 54.683 | 54.769 | 54.769 | 94.542 | 0.209 |
| EP64 equivalent | 8 | 64 | aicore_wall_us | 9.208 | 9.347 | 9.347 | 46.241 | 0.163 |
| EP64 equivalent | 16 | 128 | aicore_wall_us | 11.758 | 11.836 | 11.852 | 49.981 | 0.155 |
| EP64 equivalent | 32 | 256 | aicore_wall_us | 17.115 | 17.165 | 17.170 | 57.596 | 0.191 |
| EP64 equivalent | 64 | 512 | aicore_wall_us | 28.426 | 28.494 | 28.505 | 66.267 | 0.169 |
| EP64 equivalent | 128 | 1024 | aicore_wall_us | 52.298 | 52.407 | 52.408 | 93.640 | 0.192 |
| EP64 equivalent | 256 | 2048 | aicore_wall_us | 99.156 | 99.382 | 99.382 | 145.314 | 0.178 |

### Median step latency by rank (ms)

| EP | B/card | GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | Spread | Collective min / mean / max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP8 native | 8 | 64 | 12.214 | 12.123 | 12.125 | 12.201 | 12.188 | 12.208 | 12.206 | 12.177 | 0.091 | 11.895 / 12.206 / 12.376 |
| EP8 native | 16 | 128 | 14.007 | 14.019 | 13.997 | 14.000 | 13.995 | 13.992 | 13.944 | 13.973 | 0.074 | 13.838 / 14.053 / 14.227 |
| EP8 native | 32 | 256 | 18.766 | 18.738 | 18.718 | 18.742 | 18.730 | 18.759 | 18.705 | 18.701 | 0.064 | 18.596 / 18.812 / 19.388 |
| EP8 native | 64 | 512 | 30.231 | 30.249 | 30.121 | 30.225 | 30.203 | 30.203 | 30.203 | 30.170 | 0.128 | 30.055 / 30.254 / 30.563 |
| EP8 native | 128 | 1024 | 54.718 | 54.769 | 54.746 | 54.747 | 54.700 | 54.739 | 54.711 | 54.683 | 0.086 | 54.321 / 54.897 / 55.885 |
| EP64 equivalent | 8 | 64 | 9.347 | 9.296 | 9.296 | 9.320 | 9.208 | 9.252 | 9.257 | 9.250 | 0.138 | 9.324 / 9.353 / 9.391 |
| EP64 equivalent | 16 | 128 | 11.836 | 11.832 | 11.818 | 11.830 | 11.805 | 11.785 | 11.799 | 11.758 | 0.079 | 11.800 / 11.848 / 11.914 |
| EP64 equivalent | 32 | 256 | 17.155 | 17.130 | 17.140 | 17.143 | 17.165 | 17.145 | 17.154 | 17.115 | 0.050 | 17.073 / 17.181 / 17.323 |
| EP64 equivalent | 64 | 512 | 28.485 | 28.492 | 28.449 | 28.494 | 28.445 | 28.436 | 28.434 | 28.426 | 0.068 | 28.266 / 28.510 / 28.652 |
| EP64 equivalent | 128 | 1024 | 52.407 | 52.357 | 52.377 | 52.316 | 52.349 | 52.340 | 52.298 | 52.304 | 0.109 | 51.696 / 52.366 / 52.793 |
| EP64 equivalent | 256 | 2048 | 99.267 | 99.239 | 99.350 | 99.345 | 99.382 | 99.288 | 99.156 | 99.264 | 0.226 | 98.165 / 99.276 / 99.949 |

### Cases skipped for HBM capacity

Per-card estimates use compiled tensors, cache geometry and the runtime heap. Communication and driver overhead are excluded. These cases have no performance measurements.

| Group | EP | B/card | GB | Weights | Engram | KV | Other tensors | Resident | Heap | Total | Budget |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Primary | EP8 native | 256 | 2048 | 45.27 GiB | 23.60 GiB | 30.03 GiB | 0.18 GiB | 99.07 GiB | 4.00 GiB | 103.07 GiB | 96.00 GiB |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 13.72s | 25.32 | 23.60 GiB / 10.57s | 0.13 GiB / 0.70s | real_snapshot_exact | Verified | 67.27 GiB | 2.00 GiB |
| EP8 native · GB 64 | MAP_SHARED-DMA | 45.27 GiB / 14.11s | 25.66 | 23.60 GiB / 12.31s | 0.94 GiB / 0.86s | real_snapshot_expanded | Verified | 69.91 GiB | 2.00 GiB |
| EP8 native · GB 128 | MAP_SHARED-DMA | 45.27 GiB / 12.83s | 28.23 | 23.60 GiB / 10.34s | 1.88 GiB / 1.20s | real_snapshot_expanded | Verified | 70.85 GiB | 2.00 GiB |
| EP8 native · GB 256 | MAP_SHARED-DMA | 45.27 GiB / 13.61s | 26.61 | 23.60 GiB / 11.70s | 3.76 GiB / 1.83s | real_snapshot_expanded | Verified | 72.73 GiB | 4.00 GiB |
| EP8 native · GB 512 | MAP_SHARED-DMA | 45.27 GiB / 14.06s | 25.75 | 23.60 GiB / 12.89s | 7.51 GiB / 3.48s | real_snapshot_expanded | Verified | 76.49 GiB | 4.00 GiB |
| EP8 native · GB 1024 | MAP_SHARED-DMA | 45.27 GiB / 13.29s | 27.24 | 23.60 GiB / 10.31s | 15.01 GiB / 6.68s | real_snapshot_expanded | Verified | 84.02 GiB | 4.00 GiB |
| EP64 equivalent · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 6.40s | 18.73 | 23.60 GiB / 11.51s | 0.94 GiB / 0.78s | real_snapshot_expanded | Verified | 39.63 GiB | 2.00 GiB |
| EP64 equivalent · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 6.69s | 17.92 | 23.60 GiB / 11.80s | 1.88 GiB / 1.16s | real_snapshot_expanded | Verified | 40.57 GiB | 2.00 GiB |
| EP64 equivalent · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 7.24s | 16.55 | 23.60 GiB / 11.04s | 3.76 GiB / 2.91s | real_snapshot_expanded | Verified | 42.45 GiB | 4.00 GiB |
| EP64 equivalent · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 6.72s | 17.84 | 23.60 GiB / 10.75s | 7.51 GiB / 4.10s | real_snapshot_expanded | Verified | 46.21 GiB | 8.00 GiB |
| EP64 equivalent · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 6.44s | 18.62 | 23.60 GiB / 10.12s | 15.01 GiB / 7.37s | real_snapshot_expanded | Verified | 53.74 GiB | 16.00 GiB |
| EP64 equivalent · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 6.70s | 17.88 | 23.60 GiB / 10.21s | 30.03 GiB / 12.78s | real_snapshot_expanded | Verified | 68.79 GiB | 16.00 GiB |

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
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 7341f58f46b1bc534a89b2c099c11d332c6ef69b | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | 16d15428bfe76ca621795834e00f78704e2ac76c | 16d15428bfe76ca621795834e00f78704e2ac76c | Matched | HEAD | No | $PYPTO_LIB_ROOT |
| pypto | 0fe61b9c6c0487761a68ef2076e8a5ed836c5b64 | 0fe61b9c6c0487761a68ef2076e8a5ed836c5b64 | Matched | HEAD | No | $PYPTO_SRC |
| simpler | 6fd84a3e4271acacba80d0241442b5c7e89fffd4 | 6fd84a3e4271acacba80d0241442b5c7e89fffd4 | Matched | HEAD | No | $SIMPLER_ROOT |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | Matched | main | No | $PYPTO_SERVING |
| PTO ISA | b226bae3f4908b808f460882563df14c4d11b01f | b226bae3f4908b808f460882563df14c4d11b01f | Matched | HEAD | No | $PTO_ISA_ROOT |
| PTOAS | 0.80 | 0.80 | Matched | — | — | $PTOAS_ROOT/ptoas.sh |

PyPTO records `ceb99e6a1b484c4dc94145ad17194dd1c69eb96c` for runtime. This run pins simpler separately at `6fd84a3e4271acacba80d0241442b5c7e89fffd4`.

Verified the loaded simpler native extension at `6fd84a3e4271acacba80d0241442b5c7e89fffd4`.

| Runtime | Recorded value |
|---|---|
| Host and OS | [host redacted], Linux (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $ASCEND_HOME_PATH, $PTOAS_ROOT |
| Checkpoint | $MODEL_DIR |
| Working directory | $OUTPUT |

## Report generation environment

These versions were detected when writing this report. Measurement records identify the tested versions.

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 7341f58f46b1bc534a89b2c099c11d332c6ef69b | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | 16d15428bfe76ca621795834e00f78704e2ac76c | 16d15428bfe76ca621795834e00f78704e2ac76c | Matched | HEAD | No | $PYPTO_LIB_ROOT |
| pypto | 0fe61b9c6c0487761a68ef2076e8a5ed836c5b64 | 0fe61b9c6c0487761a68ef2076e8a5ed836c5b64 | Matched | HEAD | No | $PYPTO_SRC |
| simpler | 6fd84a3e4271acacba80d0241442b5c7e89fffd4 | 6fd84a3e4271acacba80d0241442b5c7e89fffd4 | Matched | HEAD | No | $SIMPLER_ROOT |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | Matched | main | No | $PYPTO_SERVING |
| PTO ISA | b226bae3f4908b808f460882563df14c4d11b01f | b226bae3f4908b808f460882563df14c4d11b01f | Matched | HEAD | No | $PTO_ISA_ROOT |
| PTOAS | 0.80 | 0.80 | Matched | — | — | $PTOAS_ROOT/ptoas.sh |

PyPTO records `ceb99e6a1b484c4dc94145ad17194dd1c69eb96c` for runtime. This run pins simpler separately at `6fd84a3e4271acacba80d0241442b5c7e89fffd4`.

| Runtime | Recorded value |
|---|---|
| Host and OS | [host redacted], Linux (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $ASCEND_HOME_PATH, $PTOAS_ROOT |
| Checkpoint | $MODEL_DIR |
| Working directory | $OUTPUT |

## Report files and command

| Item | Value |
|---|---|
| Report ID | v41_dspark_eval_20261214_014055 |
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
| 0 | 0 | 88 | device-full  ·  full tables |

**Question**

~~~text
请用两句话解释 KV 缓存为什么能加快语言模型的解码速度。
~~~

**Model answer (excerpt)**

~~~text
第一句：KV 缓存把已生成 token 的键和值保存下来，解码新 token 时只需计算当前 token 的 Q/K/V 并复用历史 K/V，避免对全部前缀重复做注意力投影，从而把每步解码的计算量从随序列长度平方增长降为线性增长。第二句：由于自回归解码每步只生成一个 token、计算高度受内存带宽限制，KV 缓存用额外显存换取大幅
~~~
