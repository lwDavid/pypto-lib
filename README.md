# DeepSeek V4.1 Flash · 128K DSpark K=3

[PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [Suite 7341f58f](https://github.com/lwDavid/pypto-lib/tree/7341f58f46b1bc534a89b2c099c11d332c6ef69b/scripts/v41_dspark_eval) · [Model 16d15428](https://github.com/hw-native-sys/pypto-lib/commit/16d15428bfe76ca621795834e00f78704e2ac76c) · [PyPTO 0fe61b9c](https://github.com/hw-native-sys/pypto/commit/0fe61b9c6c0487761a68ef2076e8a5ed836c5b64) · [simpler 6fd84a3e](https://github.com/hw-native-sys/simpler/commit/6fd84a3e4271acacba80d0241442b5c7e89fffd4)

| 测试 / Test | 逐位一致 / Exact steps | 中文 | English | 现场打屏 / Live log | 报告回放 / Replay |
|---|---:|---|---|---|---|
| 128K · 真实 KV · 精度与性能 | 40/40 | [报告](main/zh/report.md) | [Report](main/en/report.md) | [128K](main/run-zh.log) | [中文](main/zh/report.log) · [English](main/en/report.log) |
| 纯问答 / Direct chat | 48/48 | [模型回答](chat/zh/report.md) | [Model answer](chat/en/report.md) | [实时吐词 / Streaming](chat/run-zh.log) | [中文](chat/zh/report.log) · [English](chat/en/report.log) |

[性能 CSV](main/zh/performance.csv) · [128K JSON](main/en/report.json) · [Chat JSON](chat/en/report.json) · [测量环境与准备 / Diagnostics](diagnostics) · [HBM](diagnostics/hbm.log)

## 性能实测 / Performance

| 每卡 B | 八卡 GB | EP8 单步 ms | EP8 TPOT ms | EP8 tok/s | 等效 EP64 单步 ms | 等效 EP64 TPOT ms | 等效 EP64 tok/s |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 8 | 64 | 12.2141 | 3.4897 | 18,339.46 | 9.3467 | 2.6705 | 23,965.68 |
| 16 | 128 | 14.0186 | 4.0053 | 31,957.54 | 11.8365 | 3.3819 | 37,849.03 |
| 32 | 256 | 18.7658 | 5.3617 | 47,746.43 | 17.1649 | 4.9043 | 52,199.55 |
| 64 | 512 | 30.2490 | 8.6426 | 59,241.63 | 28.4944 | 8.1413 | 62,889.55 |
| 128 | 1024 | 54.7688 | 15.6482 | 65,438.72 | 52.4067 | 14.9733 | 68,388.20 |
| 256 | 2048 | 超出显存 / HBM limit | — | — | 99.3821 | 28.3949 | 72,125.66 |

原生 EP8 每卡 B256 的常驻张量需要 99.07 GiB，超过单卡 96 GiB，故跳过。其他 11 组均为实测。等效 EP64 通过减少每卡专家数在 8 张物理卡上测量，未模拟跨节点通信。

Native EP8 at B256 per card needs 99.07 GiB for resident tensors alone, exceeding the 96 GiB per-card budget. The other 11 cases were measured. Equivalent EP64 reduces the experts per card on eight physical devices and does not model inter-node communication.

精度使用原生 EP8，关闭 EPLB，按自然接受数校验。性能开启 EPLB，每卡从 1 条真实请求扩展到独立 KV 页面，每轮调用一次整批解码，每步每请求平均接受 3.5 个 token。单步取八卡各自 10 轮设备时延中位数的最大值，预热 3 轮。TPOT 为单步时延除以 3.5，吞吐为八卡合计。

Accuracy uses native EP8 with EPLB off and natural acceptance. Performance enables EPLB, replicates one prefilled request per card into private KV pages, and uses one full-batch decode per round with 3.5 accepted tokens per request per step. Step latency is the slowest rank median over ten measured rounds after three warmups. TPOT divides that latency by 3.5. Throughput covers all eight cards.

## 与上轮对比 / Change from the previous run

两轮的真实权重、请求和测试配置相同。自然预热后，第 8 条请求的起始序列长度从 131,081 变为 131,079，其余 7 条相同。本轮换用 `16d15428`，重新采集两组 KV 和 serving 参考轨迹，完成独立回放。两次运行分开占卡，耗时变化包含运行波动。

Both runs use the same weights, requests and measurement settings. After natural warmup, the eighth sequence started at 131,079 tokens versus 131,081 previously. The other seven lengths matched. This run uses `16d15428` and newly captured KV and serving traces for both tasks. The measurements were made in separate allocations and include run-to-run variation.

[上轮报告 / Previous report](https://github.com/lwDavid/pypto-lib/tree/248fd605c9980818be987affa7655e754ec573b9) · [对照 CSV / Comparison](main/comparison.csv)

| EP | 每卡 B | 上轮单步 ms | 本轮单步 ms | 上轮 TPOT ms | 本轮 TPOT ms | 上轮 tok/s | 本轮 tok/s | 吞吐变化 / Change |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| EP8 | 8 | 12.4522 | 12.2141 | 3.5578 | 3.4897 | 17,988.79 | 18,339.46 | +1.95% |
| EP8 | 16 | 14.3608 | 14.0186 | 4.1031 | 4.0053 | 31,196.03 | 31,957.54 | +2.44% |
| EP8 | 32 | 19.1176 | 18.7658 | 5.4622 | 5.3617 | 46,867.81 | 47,746.43 | +1.87% |
| EP8 | 64 | 30.3415 | 30.2490 | 8.6690 | 8.6426 | 59,061.02 | 59,241.63 | +0.31% |
| EP8 | 128 | 55.0068 | 54.7688 | 15.7162 | 15.6482 | 65,155.58 | 65,438.72 | +0.43% |
| 等效 EP64 | 8 | 9.7613 | 9.3467 | 2.7889 | 2.6705 | 22,947.76 | 23,965.68 | +4.44% |
| 等效 EP64 | 16 | 12.2740 | 11.8365 | 3.5069 | 3.3819 | 36,499.92 | 37,849.03 | +3.70% |
| 等效 EP64 | 32 | 17.6564 | 17.1649 | 5.0447 | 4.9043 | 50,746.47 | 52,199.55 | +2.86% |
| 等效 EP64 | 64 | 28.7329 | 28.4944 | 8.2094 | 8.1413 | 62,367.53 | 62,889.55 | +0.84% |
| 等效 EP64 | 128 | 52.6100 | 52.4067 | 15.0314 | 14.9733 | 68,123.93 | 68,388.20 | +0.39% |
| 等效 EP64 | 256 | 100.8399 | 99.3821 | 28.8114 | 28.3949 | 71,082.97 | 72,125.66 | +1.47% |

吞吐几何平均变化 / Geometric mean throughput change

- EP8 · 5 cases · **+1.40%**
- 等效 EP64 / Equivalent EP64 · 6 cases · **+2.27%**

性能测试期间记录到设备告警 `81AF8009`，对测量的影响未确定。

Device health checks recorded `81AF8009` during the performance runs. The effect on timing is unknown.

[中文自检](diagnostics/doctor-zh.log) · [English checks](diagnostics/doctor-en.log) · [128K serving build](diagnostics/compile-serving-eval.log) · [Chat serving build](diagnostics/compile-serving-qa.log)

下载后将 `BUNDLE` 设为解压目录，`OUTPUT` 设为新的输出目录。在套件仓库运行报告末尾的回放命令。

Set `BUNDLE` to the extracted archive and `OUTPUT` to a new directory. Run the replay commands from the suite checkout.
