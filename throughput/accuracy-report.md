# DeepSeek V4.1 Flash · DSpark 评测报告

2026-12-25T15:17:04+08:00 · 2026-12-25T07:17:04+00:00 UTC

## 结果概览

- **精度通过  ·  转测精度  ·  8/8 条请求一致，16/16 个输出 token 一致**

表格中的破折号表示未记录或不适用。

## 精度验证

| 项目 | 记录值 |
|---|---|
| EP / EPLB | 原生 EP8, 关闭 |
| 路由 | 真实路由 |
| Engram / LM-head TP | device-full, 8 |
| Engram 各层有效行数 | 384006168, 384016682 |
| Engram 哈希指纹 | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| 提示词长度（token） | 131072 |
| 快照中的序列长度 | 131072, 131072, 131072, 131072, 131072, 131072, 131072, 131072 |
| 解码步数 | 40 |
| 提交方式 | ordered_two_inflight |
| 逐步状态来源 | step_feedback |
| 首步后 Host 结果间隔中位数 (ms) | 11.264066 |
| 每卡请求数 / 全局请求数 | 1, 8 |
| KV 快照 | $LOCAL |
| 快照标识 | 66eb4b4991d14314984b3a53622a75f1 |
| 验证耗时 | 47.98s |

### 逐卡吐词

| 卡号 | 参考答案 | 实际首字符 | 答案及 EOS 一致 |
|---:|---:|---:|---:|
| 0 | 3 | 3 | 是 |
| 1 | 1 | 1 | 是 |
| 2 | 4 | 4 | 是 |
| 3 | 8 | 8 | 是 |
| 4 | 2 | 2 | 是 |
| 5 | 7 | 7 | 是 |
| 6 | 5 | 5 | 是 |
| 7 | 9 | 9 | 是 |

### 转测精度

转测精度  ·  8/8 条请求一致，16/16 个输出 token 一致

各请求分别按顺序比较快照后前 64 个有效输出 token ID，忽略填充和每步接受长度差异。提前结束时，双方须在同一位置输出相同的 EOS（计入比较）。未到 EOS 且长度不足时无法通过。

| 卡号 | 卡内请求 | 实测长度 | 参考长度 | 一致数 / 应核数 | 首次差异位置（从 1 开始） | 通过 |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 2 | 2 | 2 / 2 | — | 是 |
| 1 | 0 | 2 | 2 | 2 / 2 | — | 是 |
| 2 | 0 | 2 | 2 | 2 / 2 | — | 是 |
| 3 | 0 | 2 | 2 | 2 / 2 | — | 是 |
| 4 | 0 | 2 | 2 | 2 / 2 | — | 是 |
| 5 | 0 | 2 | 2 | 2 / 2 | — | 是 |
| 6 | 0 | 2 | 2 | 2 / 2 | — | 是 |
| 7 | 0 | 2 | 2 | 2 / 2 | — | 是 |

### 草稿诊断

MTP 草稿 Top-10 集合重合率 98.12%，可比位置 16 个（仅诊断）

仅比较核验窗口内输出历史和此前草稿相同的已发布候选，按分数选取，忽略顺序。该指标来自 MTP 草稿，低于 90% 提示排查，不影响判定。

## 数据加载与单卡 HBM

| 测试 | 传输方式 | 权重/耗时 | 总带宽 GiB/s | Engram/耗时 | KV/耗时 | KV 模式 | CRC32 | 常驻张量 | 环形堆 |
|---|---|---|---|---|---|---|---|---|---|
| 精度 | MAP_SHARED-DMA | 43.43 GiB / 15.74s | 22.07 | 23.60 GiB / 13.96s | 0.13 GiB / 0.74s | real_snapshot_exact | 已校验 | 67.27 GiB | 2.00 GiB |

## 指标口径

DSpark 每步提议 3 个 token，每个请求的验证宽度为 4。

## 测量环境

- 精度 · 卡号 0,1,2,3,4,5,6,7
- 测量日志 $LOCAL

组件模式 · `latest`

| 组件 | 指定版本 | 实际版本或提交 | 核验 | 分支 | 本地修改 | 路径 |
|---|---|---|---|---|---|---|
| 评测脚本 | — | aa1260b259ea22fe0c98b11e23a2557bb4cfd9af | — | lwDavid/test-scripts | 否 | $LOCAL |
| pypto-lib | 687bdc51ab8d91fec77a09c2511757affe4337f3 | 687bdc51ab8d91fec77a09c2511757affe4337f3 | 匹配 | HEAD | 否 | $LOCAL |
| pypto | ac9ce316ecb2ffb2333189f665eb77e0f1fe3ca3 | ac9ce316ecb2ffb2333189f665eb77e0f1fe3ca3 | 匹配 | HEAD | 否 | $LOCAL |
| simpler | 4d347410a417d8e0dacced460a9c8fee2e71e6e0 | 4d347410a417d8e0dacced460a9c8fee2e71e6e0 | 匹配 | HEAD | 否 | $LOCAL |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | 匹配 | main | 否 | $LOCAL |
| PTO ISA | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 匹配 | HEAD | 否 | $LOCAL |
| PTOAS | 0.85 | 0.85 | 匹配 | — | — | $LOCAL |

PyPTO 的 runtime 子模块记录为 `16dcd92481e0a886f291910ee1ab3e837a9cb058`，本次独立锁定的 simpler 为 `4d347410a417d8e0dacced460a9c8fee2e71e6e0`。

已核验加载的 simpler 原生扩展版本 `4d347410a417d8e0dacced460a9c8fee2e71e6e0`。

| 运行环境 | 记录值 |
|---|---|
| 主机与系统 | [host], Linux 6.6.0-72.0.0.76.r1561_118.hce3.aarch64 (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $LOCAL, $LOCAL |
| 模型目录 | $LOCAL |
| 工作目录 | $LOCAL |

## 报告生成环境

下表记录生成本报告时检测到的版本。原始测量使用的版本以上面的测量记录为准。

组件模式 · `latest`

| 组件 | 指定版本 | 实际版本或提交 | 核验 | 分支 | 本地修改 | 路径 |
|---|---|---|---|---|---|---|
| 评测脚本 | — | aa1260b259ea22fe0c98b11e23a2557bb4cfd9af | — | lwDavid/test-scripts | 否 | $LOCAL |
| pypto-lib | 687bdc51ab8d91fec77a09c2511757affe4337f3 | 687bdc51ab8d91fec77a09c2511757affe4337f3 | 匹配 | HEAD | 否 | $LOCAL |
| pypto | ac9ce316ecb2ffb2333189f665eb77e0f1fe3ca3 | ac9ce316ecb2ffb2333189f665eb77e0f1fe3ca3 | 匹配 | HEAD | 否 | $LOCAL |
| simpler | 4d347410a417d8e0dacced460a9c8fee2e71e6e0 | 4d347410a417d8e0dacced460a9c8fee2e71e6e0 | 匹配 | HEAD | 否 | $LOCAL |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | 匹配 | main | 否 | $LOCAL |
| PTO ISA | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 匹配 | HEAD | 否 | $LOCAL |
| PTOAS | 0.85 | 0.85 | 匹配 | — | — | $LOCAL |

PyPTO 的 runtime 子模块记录为 `16dcd92481e0a886f291910ee1ab3e837a9cb058`，本次独立锁定的 simpler 为 `4d347410a417d8e0dacced460a9c8fee2e71e6e0`。

已核验加载的 simpler 原生扩展版本 `4d347410a417d8e0dacced460a9c8fee2e71e6e0`。

| 运行环境 | 记录值 |
|---|---|
| 主机与系统 | [host], Linux 6.6.0-72.0.0.76.r1561_118.hce3.aarch64 (aarch64) |
| Python / PyTorch | 3.11.6, 2.7.1+cpu |
| CANN / PTOAS | $LOCAL, $LOCAL |
| 模型目录 | $LOCAL |
| 工作目录 | $LOCAL |

## 报告文件与命令

| 项目 | 内容 |
|---|---|
| 报告标识 | v41_dspark_eval_20261225_151704 |
| 数据格式 | v41_dspark_eval_report/v2 |
| Markdown | $LOCAL |
| JSON | $LOCAL |
| 终端日志 | $LOCAL |

本次执行命令

~~~bash
python3 $LOCAL accuracy --config $LOCAL --version-mode latest --lang zh -d 0,1,2,3,4,5,6,7 --prepacked-dir $LOCAL --snapshot-dir $LOCAL --output-dir $LOCAL --artifacts-root $LOCAL --show-sample --host-trace --log-file $LOCAL --accuracy-mode token --max-steps 40 --lm-head-tp 8
~~~


## EP8 异步回放

| 解码步数 | Host 缓冲区 | 首步后提前提交 | 步间隔 P50 / 最大 ms |
|---:|---:|---:|---:|
| 40 | 2 | 38/38 | 0.0989 / 192.3604 |


![Host](accuracy.svg)

[HostTrace](accuracy-HostTrace-EP8.json)
