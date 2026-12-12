# DeepSeek V4.1 Flash · DSpark evaluation report

2026-12-13T01:40:18+08:00 · 2026-12-12T17:40:18+00:00 UTC

## Results at a glance

- **Accuracy PASS**. 48 of 48 steps passed and 48 matched bit for bit.

A dash indicates an unrecorded or inapplicable value.

## Accuracy verification

| Setting | Recorded value |
|---|---|
| EP / EPLB | EP8 native, Off |
| Engram / LM-head TP | device-full, 8 |
| Engram rows per layer | 384006168, 384016682 |
| Engram hash identity | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| Prompt tokens | 21 |
| Sequence lengths at capture | 22, 22, 22, 22, 22, 22, 22, 22 |
| Requests per card / total | 1, 8 |
| KV snapshot | $OUTPUT/snapshots/chat_d2c3a181e8d8b965 |
| Verification time | 45.96s |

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
| 0 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 1 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 2 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 3 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.000 |
| 4 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 5 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 6 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 7 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 8 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 9 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 10 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 11 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 12 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 13 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 14 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 15 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.000 |
| 16 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 17 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 18 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 19 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 20 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 21 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 22 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 23 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 24 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 25 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 26 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 27 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 28 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 29 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.000 |
| 30 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 31 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 32 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 33 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 34 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 35 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.000 |
| 36 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 37 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 38 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 39 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 40 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |
| 41 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 42 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.000 |
| 43 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 3.000 |
| 44 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 45 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 4.000 |
| 46 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 2.000 |
| 47 | EXACT | Yes | Yes | Yes | Yes | Yes | Yes | 0.000e+00 | 0.000e+00 | None | 1.000 |

## Data loading and HBM per card

| Case | Transfer | Weights/time | Total GiB/s | Engram/time | KV/time | KV mode | CRC32 | Resident tensors | Ring heap |
|---|---|---|---|---|---|---|---|---|---|
| Accuracy | MAP_SHARED-DMA | 43.43 GiB / 13.01s | 26.71 | 23.60 GiB / 11.11s | 0.02 GiB / 0.17s | real_snapshot_exact | Verified | 67.06 GiB | 5.50 GiB |

## Metric definitions

DSpark proposes 3 tokens per step with a verification width of 4 per request.

## Measurement environments

- Accuracy · devices 0,1,2,3,4,5,6,7
- Measurement log chat/run-zh.log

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
| Report ID | v41_dspark_eval_20261213_014018 |
| Schema | v41_dspark_eval_report/v1 |
| Markdown | chat/en/report.md |
| JSON | chat/en/report.json |
| Terminal log | chat/en/report.log |

Command used for this report

~~~bash
python3 scripts/v41_dspark_eval/eval.py report --show-sample --lang en --accuracy "$BUNDLE/chat/accuracy" --output-dir "$OUTPUT/chat/en" --log-file "$OUTPUT/chat/en/report.log"
~~~

## Model output sample

Prefill supplied the first token. The remaining tokens came from verified decode steps.

| Rank | Request | Accepted tokens | Engram |
|---|---|---|---|
| 0 | 0 | 41 | device-full  ·  full tables |

**Question**

~~~text
下雨后为什么有时会出现彩虹？请用两句简单的中文向小学生解释。
~~~

**Model answer**

~~~text
雨后的空气里有很多小水珠，阳光穿过它们时会像穿过小棱镜一样被分成七种颜色。这些颜色排成弯弯的弧形照到我们眼里，就变成了彩虹。
~~~
