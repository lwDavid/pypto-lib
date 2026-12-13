# DeepSeek V4.1 Flash · DSpark K=3

[PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [Suite 9efff4e1](https://github.com/lwDavid/pypto-lib/tree/9efff4e11aa1e7d2d630e6edfb00319cecc83416/scripts/v41_dspark_eval) · [Model a7ae8a02](https://github.com/hw-native-sys/pypto-lib/commit/a7ae8a02fdb5f9807f4b2fb6282077206005ebe1)

| 测试 / Test | 中文报告 | English report | 现场打屏 / Device log | 结果回放 / Replay |
|---|---|---|---|---|
| 128K · 40/40 · 原生 EP8 每卡 8–128 · 等效 EP64 每卡 8–256 | [精度与性能](main/zh/report.md) | [Accuracy and performance](main/en/report.md) | [128K](main/run-zh.log) | [中文](main/zh/report.log) · [English](main/en/report.log) |
| 纯问答 / Chat · 48/48 | [模型回答](chat/zh/report.md) | [Model answer](chat/en/report.md) | [实时吐词 / Stream](chat/run-zh.log) | [中文](chat/zh/report.log) · [English](chat/en/report.log) |

[性能 CSV](main/zh/performance.csv) · [128K JSON](main/en/report.json) · [Chat JSON](chat/en/report.json)

[单卡显存 / Device capacity](diagnostics/hbm.log) · [中文自检](diagnostics/doctor-zh.log) · [English checks](diagnostics/doctor-en.log) · [128K 预编译](diagnostics/serving.log) · [Chat 预编译](diagnostics/serving-chat.log) · [解码程序预编译 / Decode builds](diagnostics)

## 128K · DSpark K=3 · EPLB · 3.5

| 每卡 B / Card | 全局 GB / Global | EP8 TPOT (ms) | EP8 tok/s | 等效 EP64 TPOT (ms) | 等效 EP64 tok/s |
|---:|---:|---:|---:|---:|---:|
| 8 | 64 | 4.8457 | 13,207.5 | 3.4318 | 18,649.0 |
| 16 | 128 | 5.5517 | 23,055.8 | 5.0361 | 25,416.3 |
| 32 | 256 | 6.8874 | 37,169.2 | 6.4658 | 39,592.9 |
| 64 | 512 | 9.8071 | 52,207.0 | 8.8773 | 57,675.3 |
| 128 | 1024 | 17.1079 | 59,855.4 | 15.8063 | 64,784.3 |
| 256 | 2048 | 显存不足 / HBM limit | — | 30.2287 | 67,750.1 |

TPOT 按最慢卡的设备单步时延中位数计算。吞吐量为八卡合计。

TPOT uses the slowest rank’s median device step time. Throughput covers the eight physical cards.

精度采用原生 EP8，关闭 EPLB，按模型自然接受数核对。性能采用原生 EP8 及等效 EP64，开启 EPLB，固定每步每请求平均接受 3.5 个 token。每卡 1 条原始请求，扩批时复制到独立 KV 页面，每轮一次整批解码。两组均使用 8 张 A5 和完整 Engram。

Accuracy uses native EP8 with EPLB off and natural acceptance. Performance uses native EP8 and equivalent EP64 on eight A5 devices with EPLB on and 3.5 accepted tokens per request per step. Each rank starts with one prefilled request, replicates it to disjoint KV pages and runs a single full-batch decode per round. Both use full Engram tables.

真实 EP8 每卡 256 条时，常驻张量合计 99.07 GiB，超过每卡 96 GiB 显存预算。报告将这一项标为 `skipped_hbm`，其余 11 项为实测。

At 256 requests per card, native EP8 requires 99.07 GiB of resident tensors alone, exceeding the 96 GiB per-card budget. The report labels this row `skipped_hbm` and includes 11 measured cases.

128K 和问答的真实 KV 快照分别由脚本 `9746e5b3` 和 `e5d186da` 采集。精度与问答回放、两组性能测量均使用本次脚本提交。全部使用同一个模型提交 `a7ae8a02`。

The 128K and chat KV snapshots were captured with drivers `9746e5b3` and `e5d186da` respectively. Accuracy replay, chat replay and both performance sweeps use the suite revision linked above. All stages use model `a7ae8a02`.

现场日志按执行顺序合并，保留断点续跑的记录。主机名和本地路径已脱敏，省略重复的驱动诊断和进程编号。报告回放时间仅表示重新生成报告的时间。

Device logs combine the original transcripts in execution order, including prefill resumes. Machine paths and host names are masked. Repetitive driver diagnostics and process IDs are omitted. Replay timestamps refer to report generation.

解压后将 BUNDLE 设为此目录，OUTPUT 设为新的输出目录，使用报告中的命令即可从已保存结果重新生成报告。

To replay the reports, point BUNDLE at this directory and OUTPUT at a new directory. Use the command inside each report from the suite checkout.
