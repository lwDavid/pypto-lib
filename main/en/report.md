# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-13T03:24:25+08:00 · 2026-12-12T19:24:25+00:00 UTC

## Results at a glance

- **Accuracy PASS**. 40 of 40 steps passed and 40 matched bit for bit.
- **Performance** covers 6 cases across EP64 equivalent.

A dash indicates an unrecorded or inapplicable value.

## Accuracy verification

| Setting | Recorded value |
|---|---|
| EP / EPLB | EP8 native, Off |
| Engram / LM-head TP | device-full, 8 |
| Engram rows per layer | 384006168, 384016682 |
| Engram hash identity | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| Prompt tokens | 131072 |
| Sequence lengths at capture | 131078, 131080, 131078, 131081, 131079, 131080, 131081, 131081 |
| Requests per card / total | 1, 8 |
| KV snapshot | $OUTPUT/snapshots/full_128k_r1 |
| Verification time | 45.77s |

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
| 0 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 1 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 2 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.125 |
| 3 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 4 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 5 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 6 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 7 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 8 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 9 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 10 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 11 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.250 |
| 12 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 13 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 14 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 15 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 16 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 17 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 18 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 19 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 20 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 21 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.000 |
| 22 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 23 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 24 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 25 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 26 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 27 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 28 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 29 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 30 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 31 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 32 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 33 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 34 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.500 |
| 35 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.875 |
| 36 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.375 |
| 37 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 38 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.750 |
| 39 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |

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
| Synthetic weights / packed routed view | No, Yes |
| Weight banks (target / draft) | 40, 3 |
| Warmup / measured rounds | 3, 10 |
| Controlled acceptance / target | On, 3.5 |

The snapshot contains 1 source request(s) per card. Larger batches reuse their decode states cyclically with separate KV pages for each copy.

Global batch (GB) sums requests on eight physical cards. Equivalent EP changes the experts per card while communication stays on eight cards.

| EP | Target experts | Target slots/card | Draft experts | Draft slots/card | Global batches |
|---|---:|---:|---:|---:|---:|
| EP64 equivalent | 48 | 7 | 16 | 3 | 8, 16, 32, 64, 128, 256 |

GB 8 uses one active request per card and leaves the second compiled slot inactive.

### Throughput and time per output token

| EP | GB | Requests/card | Verify rows/card | Planned acceptance | Measured acceptance | Primary TPOT (ms) | Fastest TPOT (ms) | tok/s/card | 8-card tok/s |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 1 | 4 | 3.50000 | 3.50000 | 3.7219 | 3.2925 | 268.7 | 2,149.4 |
| EP64 equivalent | 16 | 2 | 8 | 3.50000 | 3.50000 | 3.5332 | 3.0398 | 566.1 | 4,528.5 |
| EP64 equivalent | 32 | 4 | 16 | 3.50000 | 3.50000 | 3.8612 | 3.4247 | 1,036.0 | 8,287.6 |
| EP64 equivalent | 64 | 8 | 32 | 3.50000 | 3.50000 | 4.1493 | 3.6031 | 1,928.0 | 15,424.1 |
| EP64 equivalent | 128 | 16 | 64 | 3.50000 | 3.50000 | 5.1845 | 4.5457 | 3,086.2 | 24,689.2 |
| EP64 equivalent | 256 | 32 | 128 | 3.50000 | 3.50000 | 6.5699 | 5.5891 | 4,870.7 | 38,965.5 |

### Step latency (ms)

| EP | GB | Timing source | Fastest | Slowest | Collective | Host | Launch skew |
|---|---|---|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | aicore_wall_us | 11.524 | 13.027 | 13.133 | 56.038 | 0.181 |
| EP64 equivalent | 16 | aicore_wall_us | 10.639 | 12.366 | 12.379 | 44.597 | 0.169 |
| EP64 equivalent | 32 | aicore_wall_us | 11.986 | 13.514 | 13.519 | 56.780 | 0.155 |
| EP64 equivalent | 64 | aicore_wall_us | 12.611 | 14.523 | 14.960 | 59.889 | 0.174 |
| EP64 equivalent | 128 | aicore_wall_us | 15.910 | 18.146 | 18.146 | 68.372 | 0.175 |
| EP64 equivalent | 256 | aicore_wall_us | 19.562 | 22.995 | 23.065 | 76.617 | 0.180 |

### Median step latency by rank (ms)

| EP | GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | Spread | Collective min / mean / max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 12.212 | 12.161 | 12.024 | 13.027 | 12.006 | 12.865 | 11.524 | 12.386 | 1.503 | 11.290 / 12.796 / 13.920 |
| EP64 equivalent | 16 | 12.366 | 11.568 | 11.258 | 11.177 | 11.130 | 11.313 | 11.282 | 10.639 | 1.727 | 10.937 / 12.374 / 14.302 |
| EP64 equivalent | 32 | 12.238 | 12.533 | 13.514 | 13.478 | 13.141 | 13.238 | 12.843 | 11.986 | 1.528 | 11.217 / 13.047 / 14.482 |
| EP64 equivalent | 64 | 13.620 | 13.607 | 12.889 | 14.523 | 12.698 | 14.332 | 12.611 | 13.112 | 1.912 | 12.235 / 14.183 / 15.054 |
| EP64 equivalent | 128 | 18.146 | 18.000 | 16.917 | 17.564 | 17.475 | 17.043 | 15.910 | 17.366 | 2.236 | 14.702 / 17.544 / 18.762 |
| EP64 equivalent | 256 | 22.995 | 19.828 | 19.883 | 21.552 | 20.773 | 20.838 | 20.354 | 19.562 | 3.433 | 20.036 / 22.197 / 24.268 |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 13.24s | 26.24 | 23.60 GiB / 9.89s | 0.13 GiB / 0.71s | real_snapshot_exact | Verified | 67.27 GiB | 5.50 GiB |
| EP64 equivalent · GB 8 | MAP_SHARED-DMA | 14.98 GiB / 6.74s | 17.78 | 23.60 GiB / 19.15s | 0.12 GiB / 4.49s | real_snapshot_expanded | Verified | 38.80 GiB | 5.50 GiB |
| EP64 equivalent · GB 16 | MAP_SHARED-DMA | 14.98 GiB / 6.77s | 17.72 | 23.60 GiB / 10.84s | 0.24 GiB / 3.68s | real_snapshot_expanded | Verified | 38.92 GiB | 5.50 GiB |
| EP64 equivalent · GB 32 | MAP_SHARED-DMA | 14.98 GiB / 6.23s | 19.24 | 23.60 GiB / 10.17s | 0.47 GiB / 9.48s | real_snapshot_expanded | Verified | 39.16 GiB | 5.50 GiB |
| EP64 equivalent · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 6.41s | 18.71 | 23.60 GiB / 10.00s | 0.94 GiB / 18.51s | real_snapshot_expanded | Verified | 39.63 GiB | 5.50 GiB |
| EP64 equivalent · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 6.48s | 18.51 | 23.60 GiB / 10.27s | 1.88 GiB / 36.66s | real_snapshot_expanded | Verified | 40.57 GiB | 5.50 GiB |
| EP64 equivalent · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 6.56s | 18.28 | 23.60 GiB / 9.79s | 3.76 GiB / 1m00.2s | real_snapshot_expanded | Verified | 42.45 GiB | 7.50 GiB |

## Metric definitions

DSpark proposes 3 tokens per step with a verification width of 4 per request.

- **Acceptance** is the mean number of committed tokens per active request per step over measured rounds.
- **Device time** sums dispatches per rank and round. The first complete metric is used in order of aicore_wall_us, device_wall_us and effective_us.
- **Fastest and slowest** are the minimum and maximum of rank medians. Collective latency is the median of the per-round maxima.
- **Host latency** is the median duration of worker.run. Launch skew is the median gap between the earliest and latest rank starts of chip.run in each round.
- **TPOT** = step latency in ms / measured acceptance. The primary metric uses the slowest rank, or host time for host-only rows.
- **Eight-card throughput** = GB × 1,000 / primary TPOT. Per-card throughput divides this by eight.

## Measurement environments

- Accuracy · devices 0,1,2,3,4,5,6,7
- Performance · EP64 · devices 0,1,2,3,4,5,6,7 · GB 8, 16, 32, 64, 128, 256
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 120bd5d8f4a1e321d92cd14d15693387fd8613f9 | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | 2c802cff6fa9c5b9dd64777d0b70377080e2dc17 | 2c802cff6fa9c5b9dd64777d0b70377080e2dc17 | Matched | fix/v41-decode-generation | No | $PYPTO_LIB_ROOT |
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
| Working directory | $OUTPUT |

## Report generation environment

These versions were detected when writing this report. Measurement records identify the tested versions.

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 120bd5d8f4a1e321d92cd14d15693387fd8613f9 | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | 2c802cff6fa9c5b9dd64777d0b70377080e2dc17 | 2c802cff6fa9c5b9dd64777d0b70377080e2dc17 | Matched | fix/v41-decode-generation | No | $PYPTO_LIB_ROOT |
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
| Working directory | $OUTPUT |

## Report files and command

| Item | Value |
|---|---|
| Report ID | v41_dspark_eval_20261213_032425 |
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

Serving generated the initial token and 5 warmup tokens. The rest comes from verified standalone decode.

| Rank | Request | Accepted tokens | Engram |
|---|---|---|---|
| 0 | 0 | 63 | device-full  ·  full tables |

**Question**

~~~text
请用两句话解释 KV 缓存为什么能加快语言模型的解码速度。
~~~

**Model answer**

~~~text
KV 缓存保存了此前 token 的键和值张量，因此解码新 token 时无需重新计算整个前缀的注意力投影，只需计算当前 token 的查询并与缓存中的键值做注意力。这样每步解码从随上下文长度平方增长的计算降为线性读取缓存，显著减少重复计算和延迟。
~~~
