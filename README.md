# DeepSeek V4.1 Flash · DSpark K=3 · 128K

2026-12-14（UTC+8） · [PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [评测脚本 abca55aa](https://github.com/lwDavid/pypto-lib/blob/abca55aa8e2334a9c7c8fcfbd28b978e2c236daf/scripts/v41_dspark_eval/README.md) · [pypto-lib 主线 2ad8c30d](https://github.com/hw-native-sys/pypto-lib/commit/2ad8c30d3b764feeffd7e52ea7695e2976504591)

## 原生 EP8 精度 / Accuracy

原生 EP8，真实路由，关闭 EPLB，LM-head TP8，自然接受。对 [8 条预设请求](https://github.com/lwDavid/pypto-lib/blob/abca55aa8e2334a9c7c8fcfbd28b978e2c236daf/scripts/v41_dspark_eval/requests.txt) 分别执行 131,072 token 的 Prefill，预热 2 步，保存真实 KV 和解码状态，再记录 40 步参考输出。使用真实权重和完整 Engram 表。pypto-lib 从新快照独立解码。

**40/40 步通过，40/40 步逐位一致，状态差异 0 步。共接受 742 个 token，每请求每步平均 2.319 个。输出与 MTP 置信度最大绝对误差均为 0。**

Snapshot ID `e8f4b5e385b440aca4f09736d7dd3c4b`. The two tests share one verified snapshot from the measured model revision.

[逐步报告](main/zh/report.md) · [English report](main/en/report.md) · [Prefill 日志](main/prefill-zh.log) · [精度与性能日志](main/run-zh.log)

## 解码性能 / Decode performance

8 卡等效 EP64，强制均衡路由，静态 EPLB，LM-head TP1。每卡 7 个目标槽位和 3 个草稿槽位，各含 1 个冗余槽位。仅含八卡内通信。每卡从 1 条请求扩至 B 条，每个副本使用独立 KV 页。每档预热 3 轮、计时 10 轮，每步整批调用一次解码，实测平均每请求每步接受 3.5 个 token。

下表使用 **Device wall** 计算 TPOT 和吞吐量。两列时延分别取八卡各自 10 轮中位数的最大值。评测脚本原始报告中的 TPOT 和每卡吞吐按 AICore wall 计算。

| B / card | AICore wall (ms) | Device wall (ms) | TPOT (ms) | tok/s/user | tok/s/card | tok/s/8 cards |
|---:|---:|---:|---:|---:|---:|---:|
| 8 | 8.8996 | 8.9420 | 2.5549 | 391.41 | 3,131.29 | 25,050.32 |
| 16 | 10.0359 | 10.0728 | 2.8779 | 347.47 | 5,559.53 | 44,476.21 |
| 32 | 13.7010 | 13.7384 | 3.9253 | 254.76 | 8,152.33 | 65,218.66 |
| 64 | 22.6067 | 22.6436 | 6.4696 | 154.57 | 9,892.42 | 79,139.36 |
| 128 | 41.2306 | 41.2677 | 11.7908 | 84.81 | 10,855.95 | 86,847.58 |
| 256 | 79.2904 | 79.3308 | 22.6659 | 44.12 | 11,294.48 | 90,355.83 |

![Device wall throughput and per-user speed](main/device-wall.svg)

TPOT = Device wall / 3.5. Throughput per physical card = B × 1,000 / TPOT (ms). Eight-card throughput uses the unrounded per-card value. Equivalent EP64 uses eight physical devices and static replica placement. It does not include communication beyond these eight cards.

设备健康检查出现告警 `81AF8009`，对计时的影响未单独测定。

[Device wall 换算 CSV](main/device-wall.csv) · [脚本原始 CSV](main/zh/performance.csv) · [原始数据](main/perf/ep64) · [精度数据](main/accuracy/accuracy_result.json) · [中文回放](main/zh/report.log) · [English replay](main/en/report.log)

## 复现 / Reproduction

8 × Ascend A5，每卡 96 GiB HBM，Linux aarch64。CANN `9.3.0`，PTOAS `0.80`，Python `3.11.6`，PyTorch `2.7.1+cpu`。

| 组件 / Component | Commit |
|---|---|
| PR #2198 · 评测与报告 | `abca55aa8e2334a9c7c8fcfbd28b978e2c236daf` |
| pypto-lib · 模型主线 | `2ad8c30d3b764feeffd7e52ea7695e2976504591` |
| PyPTO | `0fe61b9c6c0487761a68ef2076e8a5ed836c5b64` |
| simpler | `6fd84a3e4271acacba80d0241442b5c7e89fffd4` |
| pypto-serving | `e4173a7bc00de475894555ca1ca7e08a06e91ce3` |
| PTO ISA | `b226bae3f4908b808f460882563df14c4d11b01f` |

复现时使用独立锁定的 simpler `6fd84a3e`。已核对实际加载的原生扩展。使用新的工作目录，按[评测说明](https://github.com/lwDavid/pypto-lib/blob/abca55aa8e2334a9c7c8fcfbd28b978e2c236daf/scripts/v41_dspark_eval/README.md)准备依赖和权重。初始化时显式选择本次模型版本。

```bash
EVAL=scripts/v41_dspark_eval/eval.py
python3 "$EVAL" init-config -o eval_config.json --pypto-lib-commit 2ad8c30d3b764feeffd7e52ea7695e2976504591
```

按照套件说明完成 `sync`、`doctor` 和 `prepare --serving-precompile`，再用所附请求文件采集 40 步参考记录。精度验证设置 `--max-steps 40`。性能参数为 `--ep-mode 64 --routing-mode balanced --eplb --batches 8,16,32,64,128,256 --warmup 3 --rounds 10 --accept-control --target-accept-rate 3.5`。

[版本与编译日志](diagnostics) · [Previous run, 6/2 slots](https://github.com/lwDavid/pypto-lib/blob/4c55aa6a45acbcf9249b87e037f66d88039c5f58/README.md) · [Earlier short chat, separate run](https://github.com/lwDavid/pypto-lib/blob/4c55aa6a45acbcf9249b87e037f66d88039c5f58/chat/zh/report.md)

Run the CLI from the PR checkout. To replay without devices, set `BUNDLE` to the extracted results and `OUTPUT` to a fresh directory. Use the commands in the Chinese or English report. Log paths and machine identifiers have been redacted.
