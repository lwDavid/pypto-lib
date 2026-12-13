# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-13T19:35:27+08:00 · 2026-12-13T11:35:27+00:00 UTC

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
| KV snapshot | $OUTPUT/snapshots/full_128k_r1 |
| Verification time | 49.14s |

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
| EP8 native | 8 | 64 | 32 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 3.5578 | 3.5070 | 2,248.6 | 17,988.8 |
| EP8 native | 16 | 128 | 64 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 4.1031 | 4.0535 | 3,899.5 | 31,196.0 |
| EP8 native | 32 | 256 | 128 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 5.4622 | 5.4246 | 5,858.5 | 46,867.8 |
| EP8 native | 64 | 512 | 256 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 8.6690 | 8.6323 | 7,382.6 | 59,061.0 |
| EP8 native | 128 | 1024 | 512 | 1 | 128, 128 | 3.50000 | 3.50000 | 15.7162 | 15.6780 | 8,144.4 | 65,155.6 |
| EP64 equivalent | 8 | 64 | 32 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 2.7889 | 2.7588 | 2,868.5 | 22,947.8 |
| EP64 equivalent | 16 | 128 | 64 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 3.5069 | 3.4827 | 4,562.5 | 36,499.9 |
| EP64 equivalent | 32 | 256 | 128 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 5.0447 | 5.0137 | 6,343.3 | 50,746.5 |
| EP64 equivalent | 64 | 512 | 256 | 1 | 32768, 32768 | 3.50000 | 3.50000 | 8.2094 | 8.1835 | 7,795.9 | 62,367.5 |
| EP64 equivalent | 128 | 1024 | 512 | 1 | 128, 128 | 3.50000 | 3.50000 | 15.0314 | 15.0064 | 8,515.5 | 68,123.9 |
| EP64 equivalent | 256 | 2048 | 1024 | 1 | 128, 128 | 3.50000 | 3.50000 | 28.8114 | 28.7975 | 8,885.4 | 71,083.0 |

### Step latency (ms)

| EP | B/card | GB | Timing source | Fastest | Slowest | Collective | Host | Launch skew |
|---|---|---|---|---:|---:|---:|---:|---:|
| EP8 native | 8 | 64 | aicore_wall_us | 12.275 | 12.452 | 12.452 | 40.740 | 0.165 |
| EP8 native | 16 | 128 | aicore_wall_us | 14.187 | 14.361 | 14.373 | 44.763 | 0.225 |
| EP8 native | 32 | 256 | aicore_wall_us | 18.986 | 19.118 | 19.118 | 49.748 | 0.235 |
| EP8 native | 64 | 512 | aicore_wall_us | 30.213 | 30.341 | 30.341 | 60.816 | 0.240 |
| EP8 native | 128 | 1024 | aicore_wall_us | 54.873 | 55.007 | 55.008 | 88.600 | 0.139 |
| EP64 equivalent | 8 | 64 | aicore_wall_us | 9.656 | 9.761 | 9.761 | 37.272 | 0.123 |
| EP64 equivalent | 16 | 128 | aicore_wall_us | 12.190 | 12.274 | 12.295 | 44.472 | 0.327 |
| EP64 equivalent | 32 | 256 | aicore_wall_us | 17.548 | 17.656 | 17.660 | 47.700 | 0.177 |
| EP64 equivalent | 64 | 512 | aicore_wall_us | 28.642 | 28.733 | 28.733 | 58.188 | 0.199 |
| EP64 equivalent | 128 | 1024 | aicore_wall_us | 52.522 | 52.610 | 52.613 | 83.777 | 0.182 |
| EP64 equivalent | 256 | 2048 | aicore_wall_us | 100.791 | 100.840 | 100.840 | 133.814 | 0.170 |

### Median step latency by rank (ms)

| EP | B/card | GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | Spread | Collective min / mean / max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP8 native | 8 | 64 | 12.443 | 12.452 | 12.420 | 12.380 | 12.419 | 12.391 | 12.404 | 12.275 | 0.178 | 12.192 / 12.474 / 12.958 |
| EP8 native | 16 | 128 | 14.358 | 14.361 | 14.319 | 14.335 | 14.352 | 14.315 | 14.352 | 14.187 | 0.174 | 14.222 / 14.447 / 14.953 |
| EP8 native | 32 | 256 | 19.070 | 19.008 | 19.118 | 19.116 | 19.114 | 19.084 | 19.048 | 18.986 | 0.131 | 18.957 / 19.208 / 19.591 |
| EP8 native | 64 | 512 | 30.301 | 30.341 | 30.299 | 30.218 | 30.213 | 30.308 | 30.214 | 30.317 | 0.128 | 29.872 / 30.298 / 30.624 |
| EP8 native | 128 | 1024 | 54.885 | 55.007 | 54.960 | 54.953 | 54.944 | 54.941 | 54.907 | 54.873 | 0.134 | 54.685 / 55.189 / 56.258 |
| EP64 equivalent | 8 | 64 | 9.761 | 9.737 | 9.738 | 9.709 | 9.661 | 9.686 | 9.656 | 9.687 | 0.106 | 9.677 / 9.752 / 9.789 |
| EP64 equivalent | 16 | 128 | 12.273 | 12.274 | 12.258 | 12.245 | 12.253 | 12.213 | 12.197 | 12.190 | 0.084 | 12.174 / 12.287 / 12.383 |
| EP64 equivalent | 32 | 256 | 17.656 | 17.652 | 17.645 | 17.617 | 17.629 | 17.548 | 17.561 | 17.599 | 0.108 | 17.562 / 17.665 / 17.810 |
| EP64 equivalent | 64 | 512 | 28.733 | 28.703 | 28.694 | 28.669 | 28.694 | 28.642 | 28.676 | 28.680 | 0.091 | 28.381 / 28.709 / 29.025 |
| EP64 equivalent | 128 | 1024 | 52.610 | 52.588 | 52.593 | 52.581 | 52.596 | 52.522 | 52.591 | 52.564 | 0.088 | 52.360 / 52.653 / 53.354 |
| EP64 equivalent | 256 | 2048 | 100.810 | 100.840 | 100.812 | 100.794 | 100.807 | 100.803 | 100.791 | 100.800 | 0.049 | 100.457 / 100.934 / 102.264 |

### Cases skipped for HBM capacity

Per-card estimates use compiled tensors, cache geometry and the runtime heap. Communication and driver overhead are excluded. These cases have no performance measurements.

| Group | EP | B/card | GB | Weights | Engram | KV | Other tensors | Resident | Heap | Total | Budget |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Primary | EP8 native | 256 | 2048 | 45.27 GiB | 23.60 GiB | 30.03 GiB | 0.18 GiB | 99.07 GiB | 4.00 GiB | 103.07 GiB | 96.00 GiB |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 14.50s | 23.97 | 23.60 GiB / 11.00s | 0.13 GiB / 2.14s | real_snapshot_exact | Verified | 67.27 GiB | 2.00 GiB |
| EP8 native · GB 64 | MAP_SHARED-DMA | 45.27 GiB / 14.52s | 24.95 | 23.60 GiB / 10.82s | 0.94 GiB / 0.84s | real_snapshot_expanded | Verified | 69.91 GiB | 2.00 GiB |
| EP8 native · GB 128 | MAP_SHARED-DMA | 45.27 GiB / 14.51s | 24.96 | 23.60 GiB / 10.67s | 1.88 GiB / 1.18s | real_snapshot_expanded | Verified | 70.85 GiB | 2.00 GiB |
| EP8 native · GB 256 | MAP_SHARED-DMA | 45.27 GiB / 13.90s | 26.05 | 23.60 GiB / 10.29s | 3.76 GiB / 1.96s | real_snapshot_expanded | Verified | 72.73 GiB | 4.00 GiB |
| EP8 native · GB 512 | MAP_SHARED-DMA | 45.27 GiB / 39.48s | 9.17 | 23.60 GiB / 9.82s | 7.51 GiB / 3.12s | real_snapshot_expanded | Verified | 76.49 GiB | 4.00 GiB |
| EP8 native · GB 1024 | MAP_SHARED-DMA | 45.27 GiB / 14.46s | 25.04 | 23.60 GiB / 11.43s | 15.01 GiB / 7.54s | real_snapshot_expanded | Verified | 84.02 GiB | 4.00 GiB |
| EP64 equivalent · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 6.43s | 18.63 | 23.60 GiB / 9.96s | 0.94 GiB / 0.80s | real_snapshot_expanded | Verified | 39.63 GiB | 2.00 GiB |
| EP64 equivalent · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 7.26s | 16.52 | 23.60 GiB / 9.87s | 1.88 GiB / 1.13s | real_snapshot_expanded | Verified | 40.57 GiB | 2.00 GiB |
| EP64 equivalent · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 7.00s | 17.12 | 23.60 GiB / 10.36s | 3.76 GiB / 1.88s | real_snapshot_expanded | Verified | 42.45 GiB | 4.00 GiB |
| EP64 equivalent · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 6.72s | 17.83 | 23.60 GiB / 10.00s | 7.51 GiB / 3.59s | real_snapshot_expanded | Verified | 46.21 GiB | 8.00 GiB |
| EP64 equivalent · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 7.17s | 16.72 | 23.60 GiB / 10.32s | 15.01 GiB / 7.16s | real_snapshot_expanded | Verified | 53.74 GiB | 16.00 GiB |
| EP64 equivalent · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 6.77s | 17.71 | 23.60 GiB / 10.49s | 30.03 GiB / 13.67s | real_snapshot_expanded | Verified | 68.79 GiB | 16.00 GiB |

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
| Evaluation suite | — | 1d8f2d7edd786e1458b8c2e8916b21f24222f885 | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | a7ae8a02fdb5f9807f4b2fb6282077206005ebe1 | a7ae8a02fdb5f9807f4b2fb6282077206005ebe1 | Matched | HEAD | No | $PYPTO_LIB_ROOT |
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
| Evaluation suite | — | 1d8f2d7edd786e1458b8c2e8916b21f24222f885 | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | a7ae8a02fdb5f9807f4b2fb6282077206005ebe1 | a7ae8a02fdb5f9807f4b2fb6282077206005ebe1 | Matched | HEAD | No | $PYPTO_LIB_ROOT |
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
| Report ID | v41_dspark_eval_20261213_193527 |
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
