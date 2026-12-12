# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-12T22:32:53+08:00 · 2026-12-12T14:32:53+00:00 UTC

## Results at a glance

> **Historical reduced-table run. Only 16 million rows per layer were used with a different hash mapping. Accuracy measures agreement between two reduced-table runs. Timings do not represent the full model.**

- 16/16 reduced-table replay steps met the original criteria.
- **Performance** covers 2 cases across EP64 equivalent.

A dash indicates an unrecorded or inapplicable value.

## Accuracy verification

| Setting | Recorded value |
|---|---|
| EP / EPLB | EP8 native, Off |
| Engram / LM-head TP | deepinfer, 8 |
| Engram rows per layer | — |
| Engram hash identity | — |
| Prompt tokens | 131072 |
| Sequence lengths at capture | 131075, 131075, 131075, 131075, 131075, 131075, 131075, 131075 |
| Requests per card / total | 1, 8 |
| KV snapshot | $EVAL_WORKDIR/snapshots/real_128k_r1 |
| Verification time | 2m48.9s |

Post-decode state was not checked.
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
| 0 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 1 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 2 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 3 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.125 |
| 4 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 5 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 6 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 7 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.125 |
| 8 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 9 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 10 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.250 |
| 11 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 12 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 13 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 14 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |
| 15 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | — | — | 1.000 |

## Decode performance

| Setting | Configuration |
|---|---|
| Entry points | l3_decode_fwd_dspark_eval |
| Context tokens | 131072 |
| KV source | $EVAL_WORKDIR/snapshots/real_128k_r1 |
| EPLB / max replicas | On, 8 |
| Routing / LM-head TP | Real, 1 |
| Engram mode / zero fill | deepinfer, No |
| Engram rows per layer | — |
| Engram hash identity | — |
| Synthetic weights / packed routed view | No, Yes |
| Weight banks (target / draft) | 40, 3 |
| Warmup / measured rounds | 3, 10 |
| Controlled acceptance / target | On, 3.4 |

Global batch (GB) sums requests on eight physical cards. Equivalent EP changes the experts per card while communication stays on eight cards.

| EP | Target experts | Target slots/card | Draft experts | Draft slots/card | Global batches |
|---|---:|---:|---:|---:|---:|
| EP64 equivalent | 48 | 7 | 16 | 3 | 8, 64 |

GB 8 uses one active request per card and leaves the second compiled slot inactive.

### Throughput and time per output token

| EP | GB | Requests/card | Verify rows/card | Planned acceptance | Measured acceptance | Primary TPOT (ms) | Fastest TPOT (ms) | tok/s/card | 8-card tok/s |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 1 | 4 | 3.40000 | 3.40000 | 3.9201 | 3.1414 | 255.1 | 2,040.8 |
| EP64 equivalent | 64 | 8 | 32 | 3.40000 | 3.40000 | 3.6670 | 3.3604 | 2,181.6 | 17,453.0 |

### Step latency (ms)

| EP | GB | Timing source | Fastest | Slowest | Collective | Host | Launch skew |
|---|---|---|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | aicore_wall_us | 10.681 | 13.328 | 13.360 | 57.267 | 0.206 |
| EP64 equivalent | 64 | aicore_wall_us | 11.425 | 12.468 | 12.468 | 31.824 | 0.250 |

### Median step latency by rank (ms)

| EP | GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | Spread | Collective min / mean / max |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EP64 equivalent | 8 | 12.686 | 13.328 | 12.423 | 11.199 | 11.050 | 12.210 | 10.681 | 12.013 | 2.647 | 10.850 / 12.582 / 13.804 |
| EP64 equivalent | 64 | 12.379 | 11.768 | 12.468 | 11.952 | 11.691 | 11.425 | 11.951 | 11.854 | 1.043 | 12.006 / 12.846 / 15.011 |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 2m25.7s | 2.39 | 1.97 GiB / 9.48s | 0.13 GiB / 0.72s | real_snapshot_exact | Verified | 45.63 GiB | 5.50 GiB |
| EP64 equivalent · GB 8 | MAP_SHARED-DMA | 14.98 GiB / 15.35s | 7.81 | 1.97 GiB / 4.00s | 0.12 GiB / 2.77s | real_snapshot_expanded | Verified | 17.17 GiB | 5.50 GiB |
| EP64 equivalent · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 5.93s | 20.20 | 1.97 GiB / 2.04s | 0.94 GiB / 16.82s | real_snapshot_expanded | Verified | 17.99 GiB | 5.50 GiB |

## Metric definitions

DSpark proposes 3 tokens per step with a verification width of 4 per request.

- **Acceptance** is the mean number of committed tokens per active request per step. Controlled runs round the measured token budget to the nearest integer.
- **Device time** sums dispatches per rank and round. The first complete metric is used in order of aicore_wall_us, device_wall_us and effective_us.
- **Fastest and slowest** are the minimum and maximum of rank medians. Collective latency is the median of the per-round maxima.
- **Host latency** is the median duration of worker.run. Launch skew is the median gap between the earliest and latest rank starts of chip.run in each round.
- **TPOT** = step latency in ms / measured acceptance. The primary metric uses the slowest rank, or host time for host-only rows.
- **Eight-card throughput** = GB × 1,000 / primary TPOT. Per-card throughput divides this by eight.

## Measurement environments

- Accuracy · devices 0,1,2,3,4,5,6,7
- Performance · EP64 · devices 0,1,2,3,4,5,6,7 · GB 8, 64

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| pypto-lib | — | 9e19a72fa4 | — | lwDavid/test-scripts | No | $PYPTO_LIB_ROOT |
| pypto | — | 531f7a18e8 | — | HEAD | No | $PYPTO_SRC |
| simpler | — | ceb99e6a1b | — | HEAD | No | $SIMPLER_ROOT |
| pypto-serving | — | e4173a7bc0 | — | main | No | $PYPTO_SERVING |
| PTO ISA | — | — | — | — | — | — |
| PTOAS | — | — | — | — | — | — |

| Runtime | Recorded value |
|---|---|
| Host and OS | [host redacted], Linux (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $ASCEND_HOME_PATH, $PTOAS_ROOT |
| Checkpoint | $MODEL_DIR |
| Working directory | $EVAL_WORKDIR |

## Report generation environment

These versions were detected when writing this report. Measurement records identify the tested versions.

| Component | Requested | Actual version or commit | Check | Branch | Modified | Path |
|---|---|---|---|---|---|---|
| Evaluation suite | — | 762a144da1c2eca0599a6ef63b8520ec2c308fef | — | lwDavid/test-scripts | No | $PYPTO_LIB_ROOT |
| pypto-lib | 05f3321f95a7b9a0bb2f1d969d2d0a19232af69b | 762a144da1c2eca0599a6ef63b8520ec2c308fef | Matched | lwDavid/test-scripts | No | $PYPTO_LIB_ROOT |
| pypto | 531f7a18e8128114472f01978aa87769b65bd63f | 531f7a18e8128114472f01978aa87769b65bd63f | Matched | HEAD | No | $PYPTO_SRC |
| simpler | ceb99e6a1b484c4dc94145ad17194dd1c69eb96c | ceb99e6a1b484c4dc94145ad17194dd1c69eb96c | Matched | HEAD | No | $SIMPLER_ROOT |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | Matched | main | No | $PYPTO_SERVING |
| PTO ISA | b226bae3f4908b808f460882563df14c4d11b01f | b226bae3f4908b808f460882563df14c4d11b01f | Matched | HEAD | No | $PTO_ISA_ROOT |
| PTOAS | 0.80 | 0.80 | Matched | — | — | $PTOAS_ROOT/ptoas.sh |

The pypto-lib checkout differs from the pin. Its model and golden sources match the pinned revision.

| Runtime | Recorded value |
|---|---|
| Host and OS | [host redacted], Linux (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $ASCEND_HOME_PATH, $PTOAS_ROOT |
| Checkpoint | $MODEL_DIR |
| Working directory | $EVAL_WORKDIR |

## Report files and command

| Item | Value |
|---|---|
| Report ID | v41_dspark_eval_20261212_223253 |
| Schema | v41_dspark_eval_report/v1 |
| Markdown | en/report.md |
| JSON | en/report.json |
| CSV | en/performance.csv |
| Terminal log | en/report.log |

Command used for this report

~~~bash
python3 scripts/v41_dspark_eval/eval.py report --accuracy "$BUNDLE/measurements/accuracy" --perf-dir "$BUNDLE/measurements/perf" --lang en --output-dir "$OUTPUT/en" --log-file "$OUTPUT/en/report.log"
~~~
