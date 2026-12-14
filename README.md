# DeepSeek V4.1 Flash · DSpark K=3 · 128K

2026-12-15（UTC+8） · [PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [评测脚本 0260b846](https://github.com/lwDavid/pypto-lib/blob/0260b8464984915b13b414f8c045729cc8d81453/scripts/v41_dspark_eval/README.md) · [pypto-lib 主线 c9e13c9a](https://github.com/hw-native-sys/pypto-lib/commit/c9e13c9a489d78d937b6b530480ee29f86d51b51)

## 原生 EP8 精度 / Accuracy

原生 EP8，真实路由，关闭 EPLB，LM-head TP8，自然接受。对 [8 条预设请求](https://github.com/lwDavid/pypto-lib/blob/0260b8464984915b13b414f8c045729cc8d81453/scripts/v41_dspark_eval/requests.txt) 分别执行 131,072 token 的 Prefill，预热 2 步，保存真实 KV 和解码状态，再记录 40 步参考输出。使用真实权重和完整 Engram 表。pypto-lib 从新快照独立解码。

**40/40 步通过，40/40 步逐位一致，状态差异 0 步。共接受 742 个 token，每请求每步平均 2.319 个。输出与 MTP 置信度最大绝对误差均为 0。**

快照 ID `91e8721935ee45a9a62ffcbb2f11ef13`。本轮在主线 `c9e13c9a` 上用脚本 `b82c5785` 采集，随后 PR 更新了权重缓存。脚本 `0260b846` 已核对快照中的输入、模型源码、权重与 Engram 哈希。精度和六档性能数据均取自 `0260b846` 的复测。

Both decode tests use the same newly captured and verified 128K snapshot. The driver update changed weight caching. The measured model revision, request file, and serving capture code are identical across the two drivers.

[逐步报告](main/zh/report.md) · [English report](main/en/report.md) · [Prefill 日志](main/prefill-zh.log) · [精度与性能日志](main/run-zh.log)

## 解码性能 / Decode performance

8 卡等效 EP64，强制均衡路由，静态 EPLB，LM-head TP1。每卡 7 个目标槽位和 3 个草稿槽位，各含 1 个冗余槽位。仅含八卡内通信。每卡从 1 条请求扩至 B 条，每个副本使用独立 KV 页。每档预热 3 轮、计时 10 轮，每步整批调用一次解码，实测平均每请求每步接受 3.5 个 token。

下表使用 **Device wall** 计算 TPOT 和吞吐量。两列时延分别取八卡各自 10 轮中位数的最大值。套件原始报告中的 TPOT 和每卡吞吐按 AICore wall 计算。

| B / card | AICore wall (ms) | Device wall (ms) | TPOT (ms) | tok/s/user | tok/s/card | tok/s/8 cards |
|---:|---:|---:|---:|---:|---:|---:|
| 8 | 8.8868 | 8.9235 | 2.5496 | 392.22 | 3,137.78 | 25,102.26 |
| 16 | 10.0052 | 10.0422 | 2.8692 | 348.53 | 5,576.47 | 44,611.74 |
| 32 | 13.6892 | 13.7264 | 3.9218 | 254.98 | 8,159.46 | 65,275.67 |
| 64 | 22.5558 | 22.5948 | 6.4557 | 154.90 | 9,913.79 | 79,310.28 |
| 128 | 41.3353 | 41.3755 | 11.8216 | 84.59 | 10,827.66 | 86,621.31 |
| 256 | 78.8865 | 78.9274 | 22.5507 | 44.34 | 11,352.20 | 90,817.64 |

![Device wall throughput and per-user speed](main/device-wall.svg)

TPOT = Device wall / 3.5. Throughput per physical card = B × 1,000 / TPOT (ms). Eight-card throughput uses the unrounded per-card value. Equivalent EP64 uses eight physical devices and static replica placement. It does not include communication beyond these eight cards.

设备健康检查出现告警 `81AF8009`，对计时的影响未单独测定。

[Device wall 换算 CSV](main/device-wall.csv) · [脚本原始 CSV](main/zh/performance.csv) · [原始数据](main/perf/ep64) · [精度数据](main/accuracy/accuracy_result.json) · [中文回放](main/zh/report.log) · [English replay](main/en/report.log)

## 复现 / Reproduction

8 × Ascend A5，每卡 96 GiB HBM，Linux aarch64。CANN `9.3.0`，PTOAS `0.80`，Python `3.11.6`，PyTorch `2.7.1+cpu`。

| 组件 / Component | Commit |
|---|---|
| PR #2198 · Prefill 与参考记录 | `b82c5785115129383db7917ab9ff4958b5be0442` |
| PR #2198 · 两项解码测试与报告 | `0260b8464984915b13b414f8c045729cc8d81453` |
| pypto-lib · 模型主线 | `c9e13c9a489d78d937b6b530480ee29f86d51b51` |
| PyPTO | `0fe61b9c6c0487761a68ef2076e8a5ed836c5b64` |
| simpler | `6fd84a3e4271acacba80d0241442b5c7e89fffd4` |
| pypto-serving | `e4173a7bc00de475894555ca1ca7e08a06e91ce3` |
| PTO ISA | `b226bae3f4908b808f460882563df14c4d11b01f` |

复现时使用独立锁定的 simpler `6fd84a3e`。已核对实际加载的原生扩展。使用新的工作目录，按[评测说明](https://github.com/lwDavid/pypto-lib/blob/0260b8464984915b13b414f8c045729cc8d81453/scripts/v41_dspark_eval/README.md)准备依赖和权重。初始化时显式选择本次模型版本。

```bash
EVAL=scripts/v41_dspark_eval/eval.py
python3 "$EVAL" init-config -o eval_config.json --pypto-lib-commit c9e13c9a489d78d937b6b530480ee29f86d51b51
```

按照套件说明完成 `sync`、`doctor` 和 `prepare --serving-precompile`，再用所附请求文件采集 40 步参考记录。精度验证设置 `--max-steps 40`。性能参数为 `--ep-mode 64 --routing-mode balanced --eplb --batches 8,16,32,64,128,256 --warmup 3 --rounds 10 --accept-control --target-accept-rate 3.5`。

[版本与编译日志](diagnostics) · [Previous run, lib 2ad8c30d](https://github.com/lwDavid/pypto-lib/blob/66f68fd7464ce1e636f7d1028c7f04678f6799f5/README.md) · [Earlier short chat, separate run](https://github.com/lwDavid/pypto-lib/blob/4c55aa6a45acbcf9249b87e037f66d88039c5f58/chat/zh/report.md)

Run the CLI from the PR checkout. To replay without devices, set `BUNDLE` to the extracted results and `OUTPUT` to a fresh directory. Use the commands in the Chinese or English report. Log paths and machine identifiers have been redacted.
