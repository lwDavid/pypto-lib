# DeepSeek V4.1 Flash · DSpark K=3

[PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [Suite 120bd5d8](https://github.com/lwDavid/pypto-lib/tree/120bd5d8f4a1e321d92cd14d15693387fd8613f9/scripts/v41_dspark_eval) · [Model 2c802cff](https://github.com/lwDavid/pypto-lib/commit/2c802cff6fa9c5b9dd64777d0b70377080e2dc17)

| 测试 / Test | 中文报告 | English report | 现场打屏 / Device log | 结果回放 / Replay |
|---|---|---|---|---|
| 128K · 40/40 · GB8–256 | [精度与性能](main/zh/report.md) | [Accuracy and performance](main/en/report.md) | [128K](main/run-zh.log) | [中文](main/zh/report.log) · [English](main/en/report.log) |
| 纯问答 / Chat · 48/48 | [模型回答](chat/zh/report.md) | [Model answer](chat/en/report.md) | [实时吐词 / Stream](chat/run-zh.log) | [中文](chat/zh/report.log) · [English](chat/en/report.log) |

[性能 CSV](main/zh/performance.csv) · [128K JSON](main/en/report.json) · [Chat JSON](chat/en/report.json)

精度采用原生 EP8、关闭 EPLB 的自然解码。性能采用 8 张 A5 模拟等效 EP64，启用 EPLB，每步每请求平均接受 3.5 个 token。每卡 1 条预填充请求，扩批时复制到独立的 KV 页面。中英文报告中保留了模型实际输出的中文内容。

Accuracy uses natural acceptance on native EP8 with EPLB off. Performance uses equivalent EP64 on eight A5 devices with EPLB on and a mean of 3.5 accepted tokens per request per step. Each rank starts with one prefilled request and copies it to separate KV pages for larger batches. Both languages preserve the original model output.

现场日志按执行顺序合并，保留断点续跑和 GB256 重新调度的记录。主机名和本地路径已脱敏，省略重复的驱动诊断和进程编号。报告回放时间仅表示重新生成报告的时间。

Device logs combine the original transcripts in execution order, including prefill resumes and the separate GB256 run. Machine paths and host names are masked. Repetitive driver diagnostics and process IDs are omitted. Replay timestamps refer to report generation.

解压后将 BUNDLE 设为此目录，OUTPUT 设为新的输出目录，使用报告中的命令即可从已保存结果重新生成报告。

To replay the reports, point BUNDLE at this directory and OUTPUT at a new directory. Use the command inside each report from the suite checkout.
