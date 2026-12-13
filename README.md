# DeepSeek V4.1 Flash · DSpark K=3

[PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [Suite e5d186da](https://github.com/lwDavid/pypto-lib/tree/e5d186da2edaa41295ed4f916281d47e9fd26cb9/scripts/v41_dspark_eval) · [Model a7ae8a02](https://github.com/hw-native-sys/pypto-lib/commit/a7ae8a02fdb5f9807f4b2fb6282077206005ebe1)

| 测试 / Test | 中文报告 | English report | 现场打屏 / Device log | 结果回放 / Replay |
|---|---|---|---|---|
| 128K · 40/40 · 每卡 B8–256 · GB64–2048 | [精度与性能](main/zh/report.md) | [Accuracy and performance](main/en/report.md) | [128K](main/run-zh.log) | [中文](main/zh/report.log) · [English](main/en/report.log) |
| 纯问答 / Chat · 48/48 | [模型回答](chat/zh/report.md) | [Model answer](chat/en/report.md) | [实时吐词 / Stream](chat/run-zh.log) | [中文](chat/zh/report.log) · [English](chat/en/report.log) |

[性能 CSV](main/zh/performance.csv) · [128K JSON](main/en/report.json) · [Chat JSON](chat/en/report.json)

[中文自检](diagnostics/doctor-zh.log) · [English checks](diagnostics/doctor-en.log) · [128K 预编译](diagnostics/serving.log) · [Chat 预编译](diagnostics/serving-chat.log) · [解码程序预编译 / Decode builds](diagnostics)

精度采用原生 EP8、关闭 EPLB 的自然解码。性能采用 8 张 A5 模拟等效 EP64，启用 EPLB，每步每请求平均接受 3.5 个 token。每轮每卡一次解码处理全部请求。每卡 1 条预填充请求，扩批时复制到独立的 KV 页面。中英文报告中保留了模型实际输出的中文内容。

Accuracy uses natural acceptance on native EP8 with EPLB off. Performance uses equivalent EP64 on eight A5 devices with EPLB on and a mean of 3.5 accepted tokens per request per step. Each rank processes its full batch in one decode call per round. Each rank starts with one prefilled request and copies it to separate KV pages for larger batches. Both languages preserve the original model output.

128K 快照采集使用脚本 `9746e5b3`。精度回放、性能测量和直接问答使用页首列出的脚本版本。全部使用同一个模型提交 `a7ae8a02` 和完整的 Engram 表。

The 128K input snapshot was captured with driver `9746e5b3`. Accuracy replay, performance and chat use the suite revision linked above. Every stage uses model `a7ae8a02` and the full Engram tables.

现场日志按执行顺序合并，保留断点续跑的记录。主机名和本地路径已脱敏，省略重复的驱动诊断和进程编号。报告回放时间仅表示重新生成报告的时间。

Device logs combine the original transcripts in execution order, including prefill resumes. Machine paths and host names are masked. Repetitive driver diagnostics and process IDs are omitted. Replay timestamps refer to report generation.

解压后将 BUNDLE 设为此目录，OUTPUT 设为新的输出目录，使用报告中的命令即可从已保存结果重新生成报告。

To replay the reports, point BUNDLE at this directory and OUTPUT at a new directory. Use the command inside each report from the suite checkout.
