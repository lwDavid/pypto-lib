# DeepSeek V4.1 Flash · 128K DSpark K=3

[PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [Measurement b437df91](https://github.com/lwDavid/pypto-lib/tree/b437df91c50e0e6c7162f2bc1fc4b578533bfaa3/scripts/v41_dspark_eval) · [Report de1c6b7a](https://github.com/lwDavid/pypto-lib/tree/de1c6b7a2bde1239bd058579ccdc2821eba8c661/scripts/v41_dspark_eval) · [Model 16d15428](https://github.com/hw-native-sys/pypto-lib/commit/16d15428bfe76ca621795834e00f78704e2ac76c) · [PyPTO 0fe61b9c](https://github.com/hw-native-sys/pypto/commit/0fe61b9c6c0487761a68ef2076e8a5ed836c5b64) · [simpler 6fd84a3e](https://github.com/hw-native-sys/simpler/commit/6fd84a3e4271acacba80d0241442b5c7e89fffd4)

| 测试 / Test | 逐位一致 / Exact steps | 中文 | English | 现场打屏 / Live log | 报告回放 / Replay |
|---|---:|---|---|---|---|
| 128K · 真实 KV · 精度与性能 | 40/40 | [报告](main/zh/report.md) | [Report](main/en/report.md) | [128K](main/run-zh.log) | [中文](main/zh/report.log) · [English](main/en/report.log) |
| 纯问答 / Direct chat | 48/48 | [模型回答](chat/zh/report.md) | [Model answer](chat/en/report.md) | [实时吐词 / Streaming](chat/run-zh.log) | [中文](chat/zh/report.log) · [English](chat/en/report.log) |

[性能 CSV](main/zh/performance.csv) · [128K JSON](main/en/report.json) · [Chat JSON](chat/en/report.json) · [测量环境与准备 / Diagnostics](diagnostics)

## 性能实测 / Performance

| EP | 每卡 B | 八卡 GB | AICore wall (ms) | Device wall (ms) | Host wall (ms) | TPOT (ms) | 八卡 tok/s |
|---|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 8.6461 | 8.6872 | 50.6715 | 2.4703 | 25,907.63 |
| 等效 EP64 | 16 | 128 | 9.7606 | 9.8008 | 49.6624 | 2.7887 | 45,898.82 |
| 等效 EP64 | 32 | 256 | 13.6530 | 13.6955 | 55.0847 | 3.9009 | 65,626.60 |
| 等效 EP64 | 64 | 512 | 22.5781 | 22.6221 | 63.8677 | 6.4509 | 79,368.95 |
| 等效 EP64 | 128 | 1024 | 41.7386 | 41.7820 | 85.3781 | 11.9253 | 85,867.76 |
| 等效 EP64 | 256 | 2048 | 78.6571 | 78.6973 | 124.4601 | 22.4735 | 91,129.73 |

本轮跳过原生 EP8 性能测试。表内六档均为等效 EP64 实测，采用强制均衡路由，关闭 EPLB。在 8 张物理卡上将每卡目标专家数调整为 6，草稿专家数调整为 2。通信仅限这 8 张卡。

This run omits native EP8 performance. All six measurements use equivalent EP64 with forced balanced routing and EPLB off. Each physical card holds six target experts and two draft experts. Communication stays within the eight physical cards.

精度和问答使用原生 EP8、真实路由和自然接受数，关闭 EPLB。两次独立解码均从同版本的已核验 serving 快照开始。性能每轮调用一次整批解码，每步每请求平均接受 3.5 个 token。每个测点预热 3 轮、计时 10 轮。

Accuracy and chat use native EP8 with real routing, EPLB off and natural acceptance. Both standalone runs start from verified serving snapshots of the same model. Each performance step uses one full-batch decode averaging 3.5 accepted tokens per request. Each case includes three warmup rounds and ten measured rounds.

AICore wall 统计执行核耗时，Device wall 统计设备端整次调度耗时。两列分别取八卡各自时延中位数的最大值。Host wall 为主机端调用 `worker.run` 到返回的耗时中位数。三列范围有重叠，不能相加。TPOT 为 AICore wall 除以 3.5，吞吐为八卡合计。

AICore wall covers the compute cores. Device wall covers the on-device dispatch. Both columns independently take the largest of eight rank medians. Host wall is the median duration of the entire `worker.run` call. The intervals overlap. TPOT uses AICore wall divided by 3.5. Throughput covers all eight cards.

## 与上轮的配置和结果对照 / Changes from the previous run

| 测试 / Test | 上轮 / Previous | 本轮 / Current |
|---|---|---|
| 等效 / Equivalent EP64 | Real · EPLB ON · 1 request/card | Forced balanced · EPLB OFF · 1 request/card |

等效 EP64 沿用上轮真实 KV。每卡的 1 条原始请求按批量扩展到独立 KV 页。强制均衡分发仅用于性能测量。

Equivalent EP64 reuses the verified KV from the previous run. Each card expands one source request into private KV pages for each batch entry. Forced balanced dispatch applies only to performance measurements.

模型、权重、PyPTO 和 simpler 均保持不变。下表对比的是两组配置，包含分开上板的运行波动，无法从等效 EP64 的数据单独推断路由或 EPLB 的贡献。

The model, weights, PyPTO and simpler are unchanged. These measurements include run-to-run variation. The equivalent EP64 comparison combines the effects of routing and EPLB.

[上轮报告 / Previous report](https://github.com/lwDavid/pypto-lib/tree/b9ebf9da0ef376ac8fa37aa1572d63cce8ad591d) · [对照 CSV / Comparison](main/comparison.csv)

各列按上轮 → 本轮排列。Values run from previous → current.

| EP | 每卡 B | AICore wall (ms) | Device wall (ms) | Host wall (ms) | TPOT (ms) | 八卡 tok/s | 吞吐变化 / Change |
|---|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 9.3467 → 8.6461 | 9.3856 → 8.6872 | 46.2409 → 50.6715 | 2.6705 → 2.4703 | 23,965.68 → 25,907.63 | +8.10% |
| 等效 EP64 | 16 | 11.8365 → 9.7606 | 11.8754 → 9.8008 | 49.9806 → 49.6624 | 3.3819 → 2.7887 | 37,849.03 → 45,898.82 | +21.27% |
| 等效 EP64 | 32 | 17.1649 → 13.6530 | 17.2054 → 13.6955 | 57.5965 → 55.0847 | 4.9043 → 3.9009 | 52,199.55 → 65,626.60 | +25.72% |
| 等效 EP64 | 64 | 28.4944 → 22.5781 | 28.5362 → 22.6221 | 66.2668 → 63.8677 | 8.1413 → 6.4509 | 62,889.55 → 79,368.95 | +26.20% |
| 等效 EP64 | 128 | 52.4067 → 41.7386 | 52.4476 → 41.7820 | 93.6398 → 85.3781 | 14.9733 → 11.9253 | 68,388.20 → 85,867.76 | +25.56% |
| 等效 EP64 | 256 | 99.3821 → 78.6571 | 99.4224 → 78.6973 | 145.3136 → 124.4601 | 28.3949 → 22.4735 | 72,125.66 → 91,129.73 | +26.35% |

吞吐几何平均变化 / Geometric mean throughput change

- 等效 EP64 / Equivalent EP64 · 6 cases · **+22.02%**

性能测试期间记录到设备告警 `81AF8009`，对测量的影响未确定。

Device health checks recorded `81AF8009` during the performance runs. The effect on timing is unknown.

[中文自检](diagnostics/doctor-zh.log) · [English checks](diagnostics/doctor-en.log)

下载后将 `BUNDLE` 设为解压目录，`OUTPUT` 设为新的输出目录。在套件仓库运行报告末尾的回放命令。

Set `BUNDLE` to the extracted archive and `OUTPUT` to a new directory. Run the replay commands from the suite checkout.
