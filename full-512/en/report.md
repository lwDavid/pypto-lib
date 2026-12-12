# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-12T23:50:14+08:00 · 2026-12-12T15:50:14+00:00 UTC

## Results at a glance

- **Accuracy PASS**. 40 of 40 steps passed and 40 matched bit for bit.

A dash indicates an unrecorded or inapplicable value.

## Accuracy verification

| Setting | Recorded value |
|---|---|
| EP / EPLB | EP8 native, Off |
| Engram / LM-head TP | device-full, 8 |
| Engram rows per layer | 384006168, 384016682 |
| Engram hash identity | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| Prompt tokens | 512 |
| Sequence lengths at capture | 513, 513, 513, 513, 513, 513, 513, 513 |
| Requests per card / total | 1, 8 |
| KV snapshot | $OUTPUT/snapshots/full_512_r1 |
| Verification time | 46.04s |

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
| 0 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.125 |
| 1 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.125 |
| 2 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.250 |
| 3 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.375 |
| 4 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.250 |
| 5 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.375 |
| 6 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.125 |
| 7 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.500 |
| 8 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.625 |
| 9 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 10 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 11 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.375 |
| 12 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.375 |
| 13 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.500 |
| 14 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 15 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 16 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.875 |
| 17 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.625 |
| 18 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.375 |
| 19 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.500 |
| 20 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 21 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 22 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 23 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 24 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 25 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 26 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.750 |
| 27 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 28 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 29 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 30 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.125 |
| 31 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 32 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 33 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 34 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 35 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.250 |
| 36 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.375 |
| 37 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |
| 38 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.500 |
| 39 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.625 |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 13.28s | 26.16 | 23.60 GiB / 11.07s | 0.02 GiB / 0.15s | real_snapshot_exact | Verified | 67.07 GiB | 5.50 GiB |

## Metric definitions

DSpark proposes 3 tokens per step with a verification width of 4 per request.

## Measurement environments

- Accuracy · devices 0,1,2,3,4,5,6,7
- Measurement log full-512/run-zh.log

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
| Working directory | $OUTPUT |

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
| Report ID | v41_dspark_eval_20261212_235014 |
| Schema | v41_dspark_eval_report/v1 |
| Markdown | full-512/en/report.md |
| JSON | full-512/en/report.json |
| Terminal log | full-512/en/report.log |

Command used for this report

~~~bash
python3 scripts/v41_dspark_eval/eval.py report --accuracy "$BUNDLE/full-512/accuracy" --lang en --output-dir "$OUTPUT/full-512/en" --log-file "$OUTPUT/full-512/en/report.log"
~~~
