<!-- pypto-lib-2198-prefill -->
### 整网 Prefill · EP8 · 128K

**自然语言输入基线** · 题库 `047d69583934ecb69753f208264ce6bf0980392826ae380e7fd30cfe91ad240e`。性能档按卡使用题号 0–7，精度档八卡统一使用题号 0。此前使用旧输入的结果需单独比较。

2026-12-24 19:41 至 2026-12-25 01:28 北京时间 · 8 × A5 · DP8 · CP1 · LM Head TP1 · EPLB · 均衡路由

| 新增 token/卡 | 请求数 × 新增 token | DSpark/DFlash | PyPTO ms | DeepInfer 基线 ms | 耗时变化 | PyPTO tok/s/卡 | DeepInfer 基线 tok/s/卡 |
|---:|---:|:---:|---:|---:|---:|---:|---:|
| 2K | 1 × 2048 | 开 | 70.37 | 80.38 | -12.45% | 29,102 | 25,480 |
| 4K | 1 × 4096 | 开 | 125.85 | 141.08 | -10.79% | 32,546 | 29,034 |
| 8K | 2 × 4096 | 开 | 245.37 | 261.10 | -6.02% | 33,386 | 31,374 |
| 16K | 4 × 4096 | 关 | 494.63 | 505.22 | -2.09% | 33,124 | 32,430 |
| 32K | 8 × 4096 | 关 | 989.85 | 985.74 | +0.42% | 33,104 | 33,242 |

**DeepInfer 固定基线**取自 2026-12-22 同输入复测，每档选取五轮中位数最低的完整一组。日更沿用这些性能数据和回放输入，独立的首字符精度检查照常执行。

**首字符精度 · 通过**　自然路由，使用真实 Engram，独立 4K 回放，期望 `3`。按采样前 logits 贪心选择，rank 0 的 PyPTO 输出 `3`（ID 21），DeepInfer 输出 `3`（ID 21）。八卡命中期望值的数量为 PyPTO 8/8、DeepInfer 8/8。两端首字符一致 8/8，首 token ID 一致 8/8。

性能档使用固定 Engram 表值和强制均衡路由，首字命中 PyPTO 0/8、DeepInfer 0/8，仅供排查，不计入精度判定。

两端各取五轮，每轮取八卡中最慢一张的设备耗时，再取五轮中位数。PyPTO 丢弃首轮，计首个 AICore 任务开始到末个任务结束。DeepInfer 计首个到末个设备 kernel，含采样和 EPLB。每卡吞吐按表中设备耗时折算。耗时变化为（PyPTO ÷ DeepInfer − 1）× 100%，负值表示 PyPTO 更快。

两端使用真实的 40 层权重。性能档使用四分之一词表和固定 Engram 表值，精度档用完整词表计算地址并读取真实权重和缩放值。每请求上下文 131072，YoCo 保留 140 个 token，2K 固定取请求末段。PyPTO 回放 DeepInfer 输入及历史 KV。已检查输入对齐、路由、有限值和草稿 KV 写入范围，首字符检查不覆盖后续生成。

追新 · [PyPTO-Lib `687bdc51`](https://github.com/hw-native-sys/pypto-lib/commit/687bdc51ab8d91fec77a09c2511757affe4337f3) · [PyPTO `ac9ce316`](https://github.com/hw-native-sys/pypto/commit/ac9ce316ecb2ffb2333189f665eb77e0f1fe3ca3) · [Simpler `4d347410`](https://github.com/hw-native-sys/simpler/commit/4d347410a417d8e0dacced460a9c8fee2e71e6e0) · [PTO ISA `0beeffdd`](https://github.com/hw-native-sys/pto-isa/commit/0beeffddf404c17dc7ff26e88c3e90bee1e3413a) · [DeepInfer `68f0edbe`](https://github.com/deepseek-ai/DeepInfer/commit/68f0edbe7f273b2465303b014a5b763b0d3643df) · [测试脚本 `5514aa93`](https://github.com/lwDavid/pypto-lib/commit/5514aa9318940f246d7e608ce2649cf9e8ee7e5c) · [16K 分阶段写入适配 `e46f79a1`](https://github.com/lwDavid/pypto-lib/commit/e46f79a18a6227c955043e09bc2bcaabc8253832) · PTOAS 0.85

16K 档使用[分阶段写入适配](https://github.com/lwDavid/pypto-lib/blob/e46f79a18a6227c955043e09bc2bcaabc8253832/scripts/v41_prefill_eval/provision.py)，在本地槽位容量边界选择分阶段写入，其他档位沿用各自的写入路径。

### PyPTO 设备计时与 HostTrace

| 新增 token/卡 | AICore wall ms | Device wall ms |
|---:|---:|---:|
| 2K | 70.373472 | 70.433045 |
| 4K | 125.851410 | 125.912446 |
| 8K | 245.374204 | 245.438987 |
| 16K | 494.632914 | 494.700478 |
| 32K | 989.851864 | 989.953657 |

AICore wall 与 Device wall 均取每步八卡最大值，再取五个正式步的中位数。Device wall 来自同卡执行计数器，包含 AICore 执行窗口以外的设备开销。

[终端打屏](terminal.log) · [HostTrace 原始泳道图合集](HostTrace.zip)

[2K](HostTrace-2K.json) · [4K](HostTrace-4K.json) · [8K](HostTrace-8K.json) · [16K](HostTrace-16K.json) · [32K](HostTrace-32K.json) · [accuracy](HostTrace-accuracy.json)

Perfetto JSON 保留全部轨道、预热、事件、相对时间和连线。进程、线程与卡号已映射到逻辑编号。
