# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-14T22:28:54+08:00 · 2026-12-14T14:28:54+00:00 UTC

## Results at a glance

- **Accuracy PASS**. 40 of 40 steps passed and 40 matched bit for bit.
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
| Snapshot ID | e8f4b5e385b440aca4f09736d7dd3c4b |
| Verification time | 2m13.9s |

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
| EP64 equivalent | Forced balance | On | 8 | 1 | e8f4b5e385b440aca4f09736d7dd3c4b | $OUTPUT/snapshots/full_128k_r1 |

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

### Step latency, TPOT and throughput

| EP | B/card | GB | Routing | EPLB | Measured acceptance | AICore wall (ms) | Device wall (ms) | Primary TPOT (ms) | Fastest TPOT (ms) | DPS/card (tok/s) |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | Forced balance | On | 3.50000 | 8.8996 | 8.9420 | 2.5427 | 2.4985 | 3,146.21 |
| EP64 equivalent | 16 | 128 | Forced balance | On | 3.50000 | 10.0359 | 10.0728 | 2.8674 | 2.8331 | 5,579.97 |
| EP64 equivalent | 32 | 256 | Forced balance | On | 3.50000 | 13.7010 | 13.7384 | 3.9146 | 3.8900 | 8,174.59 |
| EP64 equivalent | 64 | 512 | Forced balance | On | 3.50000 | 22.6067 | 22.6436 | 6.4591 | 6.4291 | 9,908.57 |
| EP64 equivalent | 128 | 1024 | Forced balance | On | 3.50000 | 41.2306 | 41.2677 | 11.7802 | 11.7611 | 10,865.72 |
| EP64 equivalent | 256 | 2048 | Forced balance | On | 3.50000 | 79.2904 | 79.3308 | 22.6544 | 22.5167 | 11,300.23 |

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
| EP64 equivalent | 8 | 64 | aicore_wall_us | 8.745 | 8.900 | 8.910 | 0.140 |
| EP64 equivalent | 16 | 128 | aicore_wall_us | 9.916 | 10.036 | 10.039 | 0.167 |
| EP64 equivalent | 32 | 256 | aicore_wall_us | 13.615 | 13.701 | 13.711 | 0.169 |
| EP64 equivalent | 64 | 512 | aicore_wall_us | 22.502 | 22.607 | 22.607 | 0.221 |
| EP64 equivalent | 128 | 1024 | aicore_wall_us | 41.164 | 41.231 | 41.240 | 0.198 |
| EP64 equivalent | 256 | 2048 | aicore_wall_us | 78.808 | 79.290 | 79.290 | 0.158 |

### Median step latency by rank (ms)

| EP | B/card | GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | Spread | Collective min / mean / max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | 8.831 | 8.874 | 8.900 | 8.896 | 8.745 | 8.784 | 8.767 | 8.866 | 0.155 | 8.895 / 8.920 / 8.974 |
| EP64 equivalent | 16 | 128 | 10.026 | 9.969 | 10.023 | 10.036 | 9.972 | 9.916 | 9.944 | 9.996 | 0.120 | 10.020 / 10.049 / 10.101 |
| EP64 equivalent | 32 | 256 | 13.664 | 13.665 | 13.701 | 13.676 | 13.668 | 13.659 | 13.651 | 13.615 | 0.086 | 13.662 / 13.724 / 13.822 |
| EP64 equivalent | 64 | 512 | 22.607 | 22.502 | 22.525 | 22.575 | 22.567 | 22.533 | 22.530 | 22.542 | 0.105 | 22.570 / 22.607 / 22.637 |
| EP64 equivalent | 128 | 1024 | 41.231 | 41.177 | 41.213 | 41.164 | 41.217 | 41.195 | 41.176 | 41.174 | 0.067 | 41.183 / 41.238 / 41.288 |
| EP64 equivalent | 256 | 2048 | 78.988 | 78.894 | 79.158 | 78.954 | 78.870 | 78.957 | 78.808 | 79.290 | 0.482 | 77.664 / 79.302 / 80.708 |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 1m42.2s | 3.40 | 23.60 GiB / 12.58s | 0.13 GiB / 0.71s | real_snapshot_exact | Verified | 67.27 GiB | 2.00 GiB |
| EP64 equivalent · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 5.12s | 23.41 | 23.60 GiB / 14.05s | 0.94 GiB / 0.81s | real_snapshot_expanded | Verified | 39.63 GiB | 2.00 GiB |
| EP64 equivalent · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 5.92s | 20.26 | 23.60 GiB / 10.82s | 1.88 GiB / 1.08s | real_snapshot_expanded | Verified | 40.57 GiB | 2.00 GiB |
| EP64 equivalent · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 5.82s | 20.60 | 23.60 GiB / 21.88s | 3.76 GiB / 2.09s | real_snapshot_expanded | Verified | 42.45 GiB | 4.00 GiB |
| EP64 equivalent · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 6.05s | 19.80 | 23.60 GiB / 15.33s | 7.51 GiB / 4.13s | real_snapshot_expanded | Verified | 46.21 GiB | 8.00 GiB |
| EP64 equivalent · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 5.83s | 20.55 | 23.60 GiB / 10.51s | 15.01 GiB / 7.15s | real_snapshot_expanded | Verified | 53.74 GiB | 16.00 GiB |
| EP64 equivalent · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 5.89s | 20.34 | 23.60 GiB / 9.94s | 30.03 GiB / 16.40s | real_snapshot_expanded | Verified | 68.79 GiB | 16.00 GiB |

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
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | abca55aa8e2334a9c7c8fcfbd28b978e2c236daf | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | 2ad8c30d3b764feeffd7e52ea7695e2976504591 | 2ad8c30d3b764feeffd7e52ea7695e2976504591 | Matched | HEAD | No | $PYPTO_LIB_ROOT |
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
| Evaluation suite | — | abca55aa8e2334a9c7c8fcfbd28b978e2c236daf | — | lwDavid/test-scripts | No | $SUITE |
| pypto-lib | 2ad8c30d3b764feeffd7e52ea7695e2976504591 | 2ad8c30d3b764feeffd7e52ea7695e2976504591 | Matched | HEAD | No | $PYPTO_LIB_ROOT |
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
| Report ID | v41_dspark_eval_20261214_222854 |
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
