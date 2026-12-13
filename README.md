# DeepSeek V4.1 Flash · DSpark K=3

[PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [Suite 1d8f2d7e](https://github.com/lwDavid/pypto-lib/tree/1d8f2d7edd786e1458b8c2e8916b21f24222f885/scripts/v41_dspark_eval) · [Model a7ae8a02](https://github.com/hw-native-sys/pypto-lib/commit/a7ae8a02fdb5f9807f4b2fb6282077206005ebe1)

| 测试 / Test | 中文报告 | English report | 现场打屏 / Device log | 结果回放 / Replay |
|---|---|---|---|---|
| 128K · 40/40 · 原生 EP8 每卡 8–128 · 等效 EP64 每卡 8–256 | [精度与性能](main/zh/report.md) | [Accuracy and performance](main/en/report.md) | [128K](main/run-zh.log) | [中文](main/zh/report.log) · [English](main/en/report.log) |
| 纯问答 / Chat · 48/48 | [模型回答](chat/zh/report.md) | [Model answer](chat/en/report.md) | [实时吐词 / Stream](chat/run-zh.log) | [中文](chat/zh/report.log) · [English](chat/en/report.log) |

[性能 CSV](main/zh/performance.csv) · [128K JSON](main/en/report.json) · [Chat JSON](chat/en/report.json)

[单卡显存 / Device capacity](diagnostics/hbm.log) · [中文自检](diagnostics/doctor-zh.log) · [English checks](diagnostics/doctor-en.log) · [解码程序预编译 / Decode builds](diagnostics)

[PyPTO 0fe61b9c](https://github.com/hw-native-sys/pypto/commit/0fe61b9c6c0487761a68ef2076e8a5ed836c5b64) · [simpler 6fd84a3e](https://github.com/hw-native-sys/simpler/commit/6fd84a3e4271acacba80d0241442b5c7e89fffd4)

## 128K · DSpark K=3 · EPLB · 3.5

| 每卡 B / Card | 全局 GB / Global | EP8 TPOT (ms) | EP8 tok/s | 等效 EP64 TPOT (ms) | 等效 EP64 tok/s |
|---:|---:|---:|---:|---:|---:|
| 8 | 64 | 3.5578 | 17,988.8 | 2.7889 | 22,947.8 |
| 16 | 128 | 4.1031 | 31,196.0 | 3.5069 | 36,499.9 |
| 32 | 256 | 5.4622 | 46,867.8 | 5.0447 | 50,746.5 |
| 64 | 512 | 8.6690 | 59,061.0 | 8.2094 | 62,367.5 |
| 128 | 1024 | 15.7162 | 65,155.6 | 15.0314 | 68,123.9 |
| 256 | 2048 | 显存不足 / HBM limit | — | 28.8114 | 71,083.0 |

TPOT 按最慢卡的设备单步时延中位数计算。吞吐量为八卡合计。

TPOT uses the slowest rank’s median device step time. Throughput covers the eight physical cards.

精度采用原生 EP8，关闭 EPLB，按模型自然接受数核对。性能采用原生 EP8 及等效 EP64，开启 EPLB，固定每步每请求平均接受 3.5 个 token。每卡 1 条原始请求，扩批时复制到独立 KV 页面，每轮一次整批解码。两组均使用 8 张 A5 和完整 Engram。

Accuracy uses native EP8 with EPLB off and natural acceptance. Performance uses native EP8 and equivalent EP64 on eight A5 devices with EPLB on and 3.5 accepted tokens per request per step. Each rank starts with one prefilled request, replicates it to disjoint KV pages and runs a single full-batch decode per round. Both use full Engram tables.

真实 EP8 每卡 256 条时，常驻张量合计 99.07 GiB，超过每卡 96 GiB 显存预算。报告将这一项标为 `skipped_hbm`，其余 11 项为实测。

At 256 requests per card, native EP8 requires 99.07 GiB of resident tensors alone, exceeding the 96 GiB per-card budget. The report labels this row `skipped_hbm` and includes 11 measured cases.

## 与上轮对比 / Change from the previous run

两次测试都使用同一份 128K 快照、真实路由、3 轮预热、10 轮测量。变化按八卡吞吐计算。两次测量的差异不能单独归因于某个仓。

Both runs used the same 128K snapshot, real routing, three warmups and ten measured rounds. Changes refer to eight-card throughput. These runs do not isolate the effect of one component.

| EP | 每卡 B / Card | 上轮 TPOT (ms) | 本轮 TPOT (ms) | 上轮 tok/s | 本轮 tok/s | 吞吐变化 / Change |
|---|---:|---:|---:|---:|---:|---:|
| EP8 | 8 | 4.8457 | 3.5578 | 13,207.5 | 17,988.8 | +36.20% |
| EP8 | 16 | 5.5517 | 4.1031 | 23,055.8 | 31,196.0 | +35.31% |
| EP8 | 32 | 6.8874 | 5.4622 | 37,169.2 | 46,867.8 | +26.09% |
| EP8 | 64 | 9.8071 | 8.6690 | 52,207.0 | 59,061.0 | +13.13% |
| EP8 | 128 | 17.1079 | 15.7162 | 59,855.4 | 65,155.6 | +8.85% |
| 等效 EP64 | 8 | 3.4318 | 2.7889 | 18,649.0 | 22,947.8 | +23.05% |
| 等效 EP64 | 16 | 5.0361 | 3.5069 | 25,416.3 | 36,499.9 | +43.61% |
| 等效 EP64 | 32 | 6.4658 | 5.0447 | 39,592.9 | 50,746.5 | +28.17% |
| 等效 EP64 | 64 | 8.8773 | 8.2094 | 57,675.3 | 62,367.5 | +8.14% |
| 等效 EP64 | 128 | 15.8063 | 15.0314 | 64,784.3 | 68,123.9 | +5.15% |
| 等效 EP64 | 256 | 30.2287 | 28.8114 | 67,750.1 | 71,083.0 | +4.92% |

[对照数据 / Comparison CSV](main/comparison.csv)

新组合使用套件的 A5 内核加载兼容处理，保留 ELF 对齐信息，并将两个外部内核的断言失败处理为直接终止。两者的计算代码和权重来源保持不变。

The suite preserves ELF alignment for the new A5 loader. Two external kernels use traps on assertion failure so the loader can use self-contained code. Both runs use the same model sources and weights.

本次复用[上轮报告](https://github.com/lwDavid/pypto-lib/tree/6435375428e54924cb81ce79cf0cb3cf44f86de5)的真实 KV 快照和 serving 参考轨迹。采集时使用 PyPTO `531f7a18` 和 simpler `ceb99e6a`，模型保持 `a7ae8a02`。本轮重新编译独立解码程序，重跑精度、短问答与两组性能。现场日志从加载快照开始，已隐去主机、路径、进程编号和重复驱动诊断。

This rerun uses the same KV snapshots and serving reference traces as the [previous run](https://github.com/lwDavid/pypto-lib/tree/6435375428e54924cb81ce79cf0cb3cf44f86de5). Capture used PyPTO `531f7a18` and simpler `ceb99e6a`. The model remains `a7ae8a02`. Standalone decode was rebuilt for the selected toolchain. Accuracy, chat and both performance sweeps were rerun. Device logs begin with snapshot replay. Machine paths, host names, process IDs and repeated driver diagnostics are omitted.

解压后将 BUNDLE 设为此目录，OUTPUT 设为新的输出目录，使用报告中的命令即可从已保存结果重新生成报告。

To replay the reports, point BUNDLE at this directory and OUTPUT at a new directory. Use the command inside each report from the suite checkout.
