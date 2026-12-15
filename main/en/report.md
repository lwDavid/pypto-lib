# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-15T10:38:21+08:00 · 2026-12-15T02:38:21+00:00 UTC

## Results at a glance

- **Accuracy passed (token)  ·  Token agreement  ·  8/8 requests, 512/512 matching output tokens  ·  Strict checks 40/40 steps passed, 40 bit-exact**
- **Performance** covers 6 cases across EP64 equivalent.

A dash indicates an unrecorded or inapplicable value.

## Accuracy verification

| Setting | Recorded value |
|---|---|
| EP / EPLB | EP8 native, Off |
| Routing | Real routing |
| Engram / LM-head TP | device-full, 8 |
| Engram rows per layer | 384006168, 384016682 |
| Engram hash identity | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| Prompt tokens | 131072 |
| Sequence lengths at capture | 131080, 131081, 131078, 131081, 131079, 131077, 131081, 131079 |
| Requests per card / total | 1, 8 |
| KV snapshot | $OUTPUT/snapshots/full_128k_r1 |
| Snapshot ID | 91e8721935ee45a9a62ffcbb2f11ef13 |
| Verification time | 38.77s |

### Token agreement

Token agreement  ·  8/8 requests, 512/512 matching output tokens

Compare the first 64 accepted output IDs per request after capture, ignoring padding and step boundaries. Early EOS must match at the same position and counts as a token. A shorter prefix without EOS fails.

Derived offline from the matching reference trace and exact count and ID checks at every measured step. No inference was rerun.

| Rank | Request | Actual length | Reference length | Matched / required | First mismatch (1-based) | Passed |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 64 | 64 | 64 / 64 | — | Yes |
| 1 | 0 | 64 | 64 | 64 / 64 | — | Yes |
| 2 | 0 | 64 | 64 | 64 / 64 | — | Yes |
| 3 | 0 | 64 | 64 | 64 / 64 | — | Yes |
| 4 | 0 | 64 | 64 | 64 / 64 | — | Yes |
| 5 | 0 | 64 | 64 | 64 / 64 | — | Yes |
| 6 | 0 | 64 | 64 | 64 / 64 | — | Yes |
| 7 | 0 | 64 | 64 | 64 / 64 | — | Yes |

### Draft diagnostic

MTP draft Top-10 overlap 100.00% over 660 comparable positions (diagnostic only)

Rank published MTP candidates by score and compare sets only for matching output and prior draft prefixes within the window. Overlap below 90% is a warning only.

### Strict step checks

Only token agreement determines the verdict. Step checks are diagnostic.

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

| EP | Routing | EPLB | Max replicas | Source requests/card | Snapshot ID | KV source |
|---|---|---|---|---|---|---|
| EP64 equivalent | Forced balance | On | 8 | 1 | 91e8721935ee45a9a62ffcbb2f11ef13 | $OUTPUT/snapshots/full_128k_r1 |

| Setting | Configuration |
|---|---|
| Entry points | l3_decode_fwd_dspark_eval |
| Context tokens | 131072 |
| LM-head TP | 1 |
| Engram mode / zero fill | device-full, No |
| Engram rows per layer | 384006168, 384016682 |
| Engram hash identity | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| Synthetic weights / requested packed routed view | No, Yes |
| Weight banks (target / draft) | 40, 3 |
| Warmup / measured rounds | 3, 10 |
| Controlled acceptance / target | On, 3.5 |

Batches larger than the source request count reuse each card's states cyclically with private KV pages per copy.

Forced balancing retains the gate weights and assigns expert IDs deterministically for timing only. Model output samples come from a separate accuracy check.

B counts requests per physical card. GB = 8 × B. Equivalent EP adjusts local experts and keeps communication on eight cards.

| EP | Target experts | Target slots/card | Draft experts | Draft slots/card | B/card | Global batches |
|---|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 48 | 7 | 16 | 3 | 8, 16, 32, 64, 128, 256 | 64, 128, 256, 512, 1024, 2048 |

One decode call processes the entire batch per step. Verification covers every active request's width and accepted count on every round, and its final decode position after timing.

### Device performance (Device wall)

This table divides Device wall by measured acceptance and uses unrounded TPOT for all throughputs. The detailed table below retains the original timing source.

| EP | B/card | Accepted | Device wall (ms) | TPOT (ms/token) | User (tok/s) | Card (tok/s) | 8 cards (tok/s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 3.5 | 8.9235 | 2.5496 | 392.22 | 3,137.78 | 25,102.26 |
| EP64 equivalent | 16 | 3.5 | 10.0422 | 2.8692 | 348.53 | 5,576.47 | 44,611.74 |
| EP64 equivalent | 32 | 3.5 | 13.7264 | 3.9218 | 254.98 | 8,159.46 | 65,275.67 |
| EP64 equivalent | 64 | 3.5 | 22.5948 | 6.4557 | 154.90 | 9,913.79 | 79,310.28 |
| EP64 equivalent | 128 | 3.5 | 41.3755 | 11.8216 | 84.59 | 10,827.66 | 86,621.31 |
| EP64 equivalent | 256 | 3.5 | 78.9274 | 22.5507 | 44.34 | 11,352.20 | 90,817.64 |

### Step latency, TPOT and throughput

| EP | B/card | GB | Routing | EPLB | Measured acceptance | AICore wall (ms) | Device wall (ms) | Primary TPOT (ms) | Fastest TPOT (ms) | DPS/card (tok/s) |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | Forced balance | On | 3.50000 | 8.8868 | 8.9235 | 2.5391 | 2.5053 | 3,150.74 |
| EP64 equivalent | 16 | 128 | Forced balance | On | 3.50000 | 10.0052 | 10.0422 | 2.8586 | 2.8174 | 5,597.09 |
| EP64 equivalent | 32 | 256 | Forced balance | On | 3.50000 | 13.6892 | 13.7264 | 3.9112 | 3.8869 | 8,181.63 |
| EP64 equivalent | 64 | 512 | Forced balance | On | 3.50000 | 22.5558 | 22.5948 | 6.4445 | 6.4271 | 9,930.93 |
| EP64 equivalent | 128 | 1024 | Forced balance | On | 3.50000 | 41.3353 | 41.3755 | 11.8101 | 11.7599 | 10,838.19 |
| EP64 equivalent | 256 | 2048 | Forced balance | On | 3.50000 | 78.8865 | 78.9274 | 22.5390 | 22.4522 | 11,358.09 |

### Decode and verification

| EP | B/card | GB | Verify rows/card | Calls/step | Panel bytes (target / draft) | Planned acceptance | Measured acceptance |
|---|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | 32 | 1 | 32768, 32768 | 3.50000 | 3.50000 |
| EP64 equivalent | 16 | 128 | 64 | 1 | 32768, 32768 | 3.50000 | 3.50000 |
| EP64 equivalent | 32 | 256 | 128 | 1 | 32768, 32768 | 3.50000 | 3.50000 |
| EP64 equivalent | 64 | 512 | 256 | 1 | 32768, 32768 | 3.50000 | 3.50000 |
| EP64 equivalent | 128 | 1024 | 512 | 1 | 128, 128 | 3.50000 | 3.50000 |
| EP64 equivalent | 256 | 2048 | 1024 | 1 | 128, 128 | 3.50000 | 3.50000 |

### Step latency (ms)

| EP | B/card | GB | Timing source | Fastest | Slowest | Collective | Launch skew |
|---|---|---|---|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | aicore_wall_us | 8.769 | 8.887 | 8.888 | 0.162 |
| EP64 equivalent | 16 | 128 | aicore_wall_us | 9.861 | 10.005 | 10.005 | 0.133 |
| EP64 equivalent | 32 | 256 | aicore_wall_us | 13.604 | 13.689 | 13.690 | 0.196 |
| EP64 equivalent | 64 | 512 | aicore_wall_us | 22.495 | 22.556 | 22.569 | 0.149 |
| EP64 equivalent | 128 | 1024 | aicore_wall_us | 41.160 | 41.335 | 41.349 | 0.333 |
| EP64 equivalent | 256 | 2048 | aicore_wall_us | 78.583 | 78.886 | 78.953 | 0.152 |

### Median step latency by rank (ms)

| EP | B/card | GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | Spread | Collective min / mean / max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | 8.881 | 8.769 | 8.835 | 8.777 | 8.887 | 8.883 | 8.825 | 8.816 | 0.118 | 8.873 / 8.892 / 8.916 |
| EP64 equivalent | 16 | 128 | 9.980 | 10.005 | 9.912 | 9.959 | 9.932 | 9.861 | 9.938 | 9.892 | 0.144 | 9.956 / 10.002 / 10.062 |
| EP64 equivalent | 32 | 256 | 13.689 | 13.683 | 13.652 | 13.631 | 13.655 | 13.641 | 13.604 | 13.616 | 0.085 | 13.669 / 13.695 / 13.765 |
| EP64 equivalent | 64 | 512 | 22.550 | 22.556 | 22.555 | 22.538 | 22.495 | 22.547 | 22.497 | 22.542 | 0.061 | 22.545 / 22.570 / 22.600 |
| EP64 equivalent | 128 | 1024 | 41.335 | 41.273 | 41.332 | 41.253 | 41.187 | 41.281 | 41.275 | 41.160 | 0.176 | 41.215 / 41.458 / 42.449 |
| EP64 equivalent | 256 | 2048 | 78.830 | 78.816 | 78.886 | 78.702 | 78.583 | 78.787 | 78.677 | 78.864 | 0.304 | 77.715 / 78.841 / 79.715 |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 12.14s | 28.62 | 23.60 GiB / 9.74s | 0.13 GiB / 0.69s | real_snapshot_exact | Verified | 67.27 GiB | 2.00 GiB |
| EP64 equivalent · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 5.68s | 21.10 | 23.60 GiB / 10.46s | 0.94 GiB / 0.71s | real_snapshot_expanded | Verified | 39.63 GiB | 2.00 GiB |
| EP64 equivalent · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 5.82s | 20.60 | 23.60 GiB / 10.72s | 1.88 GiB / 1.12s | real_snapshot_expanded | Verified | 40.57 GiB | 2.00 GiB |
| EP64 equivalent · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 5.79s | 20.70 | 23.60 GiB / 10.32s | 3.76 GiB / 1.96s | real_snapshot_expanded | Verified | 42.45 GiB | 4.00 GiB |
| EP64 equivalent · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 5.48s | 21.86 | 23.60 GiB / 10.28s | 7.51 GiB / 3.71s | real_snapshot_expanded | Verified | 46.21 GiB | 8.00 GiB |
| EP64 equivalent · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 5.49s | 21.83 | 23.60 GiB / 10.61s | 15.01 GiB / 6.12s | real_snapshot_expanded | Verified | 53.74 GiB | 16.00 GiB |
| EP64 equivalent · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 5.81s | 20.62 | 23.60 GiB / 10.75s | 30.03 GiB / 14.12s | real_snapshot_expanded | Verified | 68.79 GiB | 16.00 GiB |

## Metric definitions

DSpark proposes 3 tokens per step with a verification width of 4 per request.

- **Acceptance** is the mean number of committed tokens per active request per step over measured rounds.
- **Device time** uses dispatch durations per rank and round. The first complete metric is used in order of aicore_wall_us, device_wall_us and effective_us.
- **Fastest and slowest** are the minimum and maximum of rank medians. Collective latency is the median of the per-round maxima.
- **AICore wall** and **Device wall** each take the largest of eight rank medians. The former uses AICore spans and the latter uses the on-device runner_run.device_wall span. Their slowest ranks can differ.
- **Launch skew** is the median gap between the earliest and latest rank starts of chip.run in each round.
- **TPOT** = step latency in ms / measured acceptance. The primary metric uses the slowest rank, or host time for host-only rows.
- **DPS/card (tok/s)** = batch per card × 1,000 / primary TPOT (ms). Equivalent EP64 also uses eight physical cards.

## Measurement environments

- Accuracy · devices 0,1,2,3,4,5,6,7
- Performance · EP64 · devices 0,1,2,3,4,5,6,7 · GB 64, 128, 256, 512, 1024, 2048
- Measurement log main/run-zh.log

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 0260b8464984915b13b414f8c045729cc8d81453 | — | HEAD | No | $SUITE |
| pypto-lib | c9e13c9a489d78d937b6b530480ee29f86d51b51 | c9e13c9a489d78d937b6b530480ee29f86d51b51 | Matched | HEAD | No | $PYPTO_LIB_ROOT |
| pypto | 0fe61b9c6c0487761a68ef2076e8a5ed836c5b64 | 0fe61b9c6c0487761a68ef2076e8a5ed836c5b64 | Matched | HEAD | No | $PYPTO_SRC |
| simpler | 6fd84a3e4271acacba80d0241442b5c7e89fffd4 | 6fd84a3e4271acacba80d0241442b5c7e89fffd4 | Matched | HEAD | No | $SIMPLER_ROOT |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | Matched | main | No | $PYPTO_SERVING |
| PTO ISA | b226bae3f4908b808f460882563df14c4d11b01f | b226bae3f4908b808f460882563df14c4d11b01f | Matched | HEAD | No | $PTO_ISA_ROOT |
| PTOAS | 0.80 | 0.80 | Matched | — | — | $PTOAS_ROOT/ptoas.sh |

PyPTO records `ceb99e6a1b484c4dc94145ad17194dd1c69eb96c` for runtime. This run pins simpler separately at `6fd84a3e4271acacba80d0241442b5c7e89fffd4`.

Verified the loaded simpler native extension at `6fd84a3e4271acacba80d0241442b5c7e89fffd4`.

| Runtime | Recorded value |
|---|---|
| Host and OS | &#91;host redacted&#93;, Linux (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $ASCEND_HOME_PATH, $PTOAS_ROOT |
| Checkpoint | $MODEL_DIR |
| Working directory | $OUTPUT |

## Report generation environment

These versions were detected when writing this report. Measurement records identify the tested versions.

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 65a3647425b51df8146a5b26b6ea5eecaaf81fd5 | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | c9e13c9a489d78d937b6b530480ee29f86d51b51 | c9e13c9a489d78d937b6b530480ee29f86d51b51 | Matched | HEAD | No | $PYPTO_LIB_ROOT |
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
| Report ID | v41_dspark_eval_20261215_103821 |
| Schema | v41_dspark_eval_report/v2 |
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
