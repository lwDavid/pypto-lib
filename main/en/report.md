# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-14T14:39:23+08:00 · 2026-12-14T06:39:23+00:00 UTC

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
| KV snapshot | $CAPTURE_DIR/snapshots/full_128k_r1 |
| Snapshot ID | 0b2922a16d6f45c7917af73fd5bd7452 |
| Verification time | 1m02.0s |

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
| EP64 equivalent | Forced balance | Off | — | 1 | 0b2922a16d6f45c7917af73fd5bd7452 | $CAPTURE_DIR/snapshots/full_128k_r1 |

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
| EP64 equivalent | 48 | 6 | 16 | 2 | 8, 16, 32, 64, 128, 256 | 64, 128, 256, 512, 1024, 2048 |

One decode call processes the entire batch per step. Verification covers every active request's width and accepted count on every round, and its final decode position after timing.

### Step latency, TPOT and throughput

| EP | B/card | GB | Routing | EPLB | Measured acceptance | AICore wall (ms) | Device wall (ms) | Host wall (ms) | Primary TPOT (ms) | Fastest TPOT (ms) | tok/s/card | 8-card tok/s |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | Forced balance | Off | 3.50000 | 8.6461 | 8.6872 | 50.6715 | 2.4703 | 2.4394 | 3,238.4 | 25,907.6 |
| EP64 equivalent | 16 | 128 | Forced balance | Off | 3.50000 | 9.7606 | 9.8008 | 49.6624 | 2.7887 | 2.7701 | 5,737.4 | 45,898.8 |
| EP64 equivalent | 32 | 256 | Forced balance | Off | 3.50000 | 13.6530 | 13.6955 | 55.0847 | 3.9009 | 3.8617 | 8,203.3 | 65,626.6 |
| EP64 equivalent | 64 | 512 | Forced balance | Off | 3.50000 | 22.5781 | 22.6221 | 63.8677 | 6.4509 | 6.4325 | 9,921.1 | 79,368.9 |
| EP64 equivalent | 128 | 1024 | Forced balance | Off | 3.50000 | 41.7386 | 41.7820 | 85.3781 | 11.9253 | 11.9026 | 10,733.5 | 85,867.8 |
| EP64 equivalent | 256 | 2048 | Forced balance | Off | 3.50000 | 78.6571 | 78.6973 | 124.4601 | 22.4735 | 22.4386 | 11,391.2 | 91,129.7 |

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

| EP | B/card | GB | Timing source | Fastest | Slowest | Collective | Host | Launch skew |
|---|---|---|---|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | aicore_wall_us | 8.538 | 8.646 | 8.646 | 50.672 | 0.142 |
| EP64 equivalent | 16 | 128 | aicore_wall_us | 9.695 | 9.761 | 9.767 | 49.662 | 0.154 |
| EP64 equivalent | 32 | 256 | aicore_wall_us | 13.516 | 13.653 | 13.653 | 55.085 | 0.211 |
| EP64 equivalent | 64 | 512 | aicore_wall_us | 22.514 | 22.578 | 22.581 | 63.868 | 0.182 |
| EP64 equivalent | 128 | 1024 | aicore_wall_us | 41.659 | 41.739 | 41.739 | 85.378 | 0.154 |
| EP64 equivalent | 256 | 2048 | aicore_wall_us | 78.535 | 78.657 | 78.680 | 124.460 | 0.257 |

### Median step latency by rank (ms)

| EP | B/card | GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | Spread | Collective min / mean / max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 64 | 8.576 | 8.646 | 8.616 | 8.614 | 8.611 | 8.610 | 8.610 | 8.538 | 0.108 | 8.627 / 8.650 / 8.690 |
| EP64 equivalent | 16 | 128 | 9.760 | 9.748 | 9.747 | 9.761 | 9.746 | 9.708 | 9.724 | 9.695 | 0.065 | 9.753 / 9.773 / 9.800 |
| EP64 equivalent | 32 | 256 | 13.653 | 13.619 | 13.637 | 13.599 | 13.611 | 13.585 | 13.516 | 13.560 | 0.137 | 13.612 / 13.649 / 13.685 |
| EP64 equivalent | 64 | 512 | 22.578 | 22.578 | 22.531 | 22.544 | 22.547 | 22.520 | 22.514 | 22.535 | 0.064 | 22.533 / 22.577 / 22.608 |
| EP64 equivalent | 128 | 1024 | 41.722 | 41.673 | 41.689 | 41.739 | 41.702 | 41.710 | 41.659 | 41.687 | 0.080 | 41.534 / 41.710 / 41.764 |
| EP64 equivalent | 256 | 2048 | 78.657 | 78.641 | 78.637 | 78.614 | 78.601 | 78.535 | 78.561 | 78.650 | 0.122 | 78.338 / 78.656 / 78.897 |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 14.12s | 24.61 | 23.60 GiB / 10.68s | 0.13 GiB / 2.88s | real_snapshot_exact | Verified | 67.27 GiB | 2.00 GiB |
| EP64 equivalent · GB 64 | MAP_SHARED-DMA | 14.23 GiB / 6.75s | 16.86 | 23.60 GiB / 13.57s | 0.94 GiB / 2.87s | real_snapshot_expanded | Verified | 38.87 GiB | 2.00 GiB |
| EP64 equivalent · GB 128 | MAP_SHARED-DMA | 14.23 GiB / 7.05s | 16.14 | 23.60 GiB / 11.39s | 1.88 GiB / 2.82s | real_snapshot_expanded | Verified | 39.81 GiB | 2.00 GiB |
| EP64 equivalent · GB 256 | MAP_SHARED-DMA | 14.23 GiB / 6.46s | 17.62 | 23.60 GiB / 10.50s | 3.76 GiB / 2.07s | real_snapshot_expanded | Verified | 41.70 GiB | 4.00 GiB |
| EP64 equivalent · GB 512 | MAP_SHARED-DMA | 14.23 GiB / 6.33s | 17.99 | 23.60 GiB / 10.97s | 7.51 GiB / 3.55s | real_snapshot_expanded | Verified | 45.46 GiB | 8.00 GiB |
| EP64 equivalent · GB 1024 | MAP_SHARED-DMA | 14.23 GiB / 6.75s | 16.87 | 23.60 GiB / 10.99s | 15.01 GiB / 8.81s | real_snapshot_expanded | Verified | 52.98 GiB | 16.00 GiB |
| EP64 equivalent · GB 2048 | MAP_SHARED-DMA | 14.23 GiB / 6.44s | 17.67 | 23.60 GiB / 11.14s | 30.03 GiB / 15.38s | real_snapshot_expanded | Verified | 68.04 GiB | 16.00 GiB |

## Metric definitions

DSpark proposes 3 tokens per step with a verification width of 4 per request.

- **Acceptance** is the mean number of committed tokens per active request per step over measured rounds.
- **Device time** uses dispatch durations per rank and round. The first complete metric is used in order of aicore_wall_us, device_wall_us and effective_us.
- **Fastest and slowest** are the minimum and maximum of rank medians. Collective latency is the median of the per-round maxima.
- **AICore wall** and **Device wall** each take the largest of eight rank medians. The former uses AICore spans and the latter uses the on-device runner_run.device_wall span. Their slowest ranks can differ.
- **Host wall** is the median elapsed time of the blocking worker.run call. These three intervals overlap and cannot be added. Missing values leave the primary timing source unchanged.
- **Launch skew** is the median gap between the earliest and latest rank starts of chip.run in each round.
- **TPOT** = step latency in ms / measured acceptance. The primary metric uses the slowest rank, or host time for host-only rows.
- **Eight-card throughput** = GB × 1,000 / primary TPOT. Per-card throughput divides this by eight.

## Measurement environments

- Accuracy · devices 0,1,2,3,4,5,6,7
- Performance · EP64 · devices 0,1,2,3,4,5,6,7 · GB 64, 128, 256, 512, 1024, 2048
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log
- Measurement log main/run-zh.log

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | b437df91c50e0e6c7162f2bc1fc4b578533bfaa3 | — | lwDavid/test-scripts | No | $SUITE |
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
| Evaluation suite | — | de1c6b7a2bde1239bd058579ccdc2821eba8c661 | — | lwDavid/test-scripts | No | $SUITE |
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
| Report ID | v41_dspark_eval_20261214_143923 |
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
