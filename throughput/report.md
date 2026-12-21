# DeepSeek V4.1 Flash · DSpark 评测报告

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| B8 | 13.8558 | 0/9 | 347.816 | [SVG](host-b8.svg) · [Perfetto JSON](host-b8.json) |
| B16 | 13.9142 | 0/9 | 336.031 | [SVG](host-b16.svg) · [Perfetto JSON](host-b16.json) |
| B32 | 14.2477 | 0/9 | 364.660 | [SVG](host-b32.svg) · [Perfetto JSON](host-b32.json) |
| B64 | 14.0684 | 0/9 | 360.301 | [SVG](host-b64.svg) · [Perfetto JSON](host-b64.json) |
| B128 | 14.3621 | 0/9 | 367.080 | [SVG](host-b128.svg) · [Perfetto JSON](host-b128.json) |
| B256 | 15.9122 | 0/9 | 361.796 | [SVG](host-b256.svg) · [Perfetto JSON](host-b256.json) |


2026-12-20T12:05:36+08:00 · 2026-12-20T04:05:36+00:00 UTC

## 结果概览

- **性能测量已完成**
- **性能**覆盖 6 组配置，包含等效 EP64。

表格中的破折号表示未记录或不适用。

## 解码性能

| EP | 路由 | EPLB | 最大副本数 | 每卡原始请求数 | 快照标识 | KV 来源 |
|---|---|---|---|---|---|---|
| 等效 EP64 | 强制均衡 | 开启 | 8 | 1 | 91e8721935ee45a9a62ffcbb2f11ef13 | $LOCAL |

| 项目 | 配置 |
|---|---|
| 运行入口 | l3_decode_fwd_dspark_eval |
| 上下文长度（token） | 131072 |
| LM-head TP | 1 |
| Engram 模式 / 零填充 | device-full, 否 |
| Engram 各层有效行数 | 384006168, 384016682 |
| Engram 哈希指纹 | 78bc1e066534b78fde0b6562857a36fbc9e5066002bb7d6e30d910b8598fa094 |
| 合成权重 / 请求打包路由权重 | 否, 是 |
| 权重库层数（目标 / 草稿） | 40, 3 |
| 预热 / 测量轮数 | 3, 10 |
| 接受数控制 / 目标值 | 开启, 3.5 |

每卡批量超过该配置的原始请求数时，按卡循环使用快照中的解码状态，每个副本独占 KV 页面。

强制均衡模式保留门控权重，按固定规则分配专家 ID，仅用于性能测试。模型回答来自独立的精度验证。

B 是每张物理卡的请求数，GB = 8 × B。等效 EP 通过调整每卡专家数模拟，通信仍在 8 卡之间进行。

| EP | 目标逻辑专家数 | 目标槽位/卡 | 草稿逻辑专家数 | 草稿槽位/卡 | 每卡 B | 全局 GB |
|---|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 48 | 7 | 16 | 3 | 8, 16, 32, 64, 128, 256 | 64, 128, 256, 512, 1024, 2048 |

每步对整批请求发起一次解码。每轮检查全部请求的验证宽度和接受数，计时结束后逐个核对解码位置。

### 转测性能（Device wall）

本表用 Device wall 除以实测接受数得到 TPOT，按未舍入的 TPOT 换算单用户速度、单卡与八卡吞吐。下方详细表沿用原始计时源。

| EP | 每卡 B | 平均接受长度 | Device wall (ms) | TPOT (ms/token) | 单用户 (tok/s) | 单卡 (tok/s) | 八卡 (tok/s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 3.5 | 8.5244 | 2.4355 | 410.59 | 3,284.69 | 26,277.51 |
| 等效 EP64 | 16 | 3.5 | 9.5063 | 2.7161 | 368.18 | 5,890.83 | 47,126.64 |
| 等效 EP64 | 32 | 3.5 | 13.1616 | 3.7605 | 265.93 | 8,509.60 | 68,076.83 |
| 等效 EP64 | 64 | 3.5 | 21.8660 | 6.2474 | 160.07 | 10,244.21 | 81,953.72 |
| 等效 EP64 | 128 | 3.5 | 39.9372 | 11.4106 | 87.64 | 11,217.61 | 89,740.89 |
| 等效 EP64 | 256 | 3.5 | 76.4905 | 21.8544 | 45.76 | 11,713.87 | 93,710.98 |

### 单步时延、TPOT 与吞吐

| EP | 每卡 B | 全局 GB | 路由 | EPLB | 实测接受数 | AICore wall (ms) | Device wall (ms) | 主 TPOT (ms) | 最快卡 TPOT (ms) | 每卡 DPS (tok/s) |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 强制均衡 | 开启 | 3.50000 | 8.4925 | 8.5244 | 2.4264 | 2.3981 | 3,297.03 |
| 等效 EP64 | 16 | 128 | 强制均衡 | 开启 | 3.50000 | 9.4736 | 9.5063 | 2.7067 | 2.6955 | 5,911.16 |
| 等效 EP64 | 32 | 256 | 强制均衡 | 开启 | 3.50000 | 13.1322 | 13.1616 | 3.7521 | 3.7217 | 8,528.65 |
| 等效 EP64 | 64 | 512 | 强制均衡 | 开启 | 3.50000 | 21.8348 | 21.8660 | 6.2385 | 6.2209 | 10,258.85 |
| 等效 EP64 | 128 | 1024 | 强制均衡 | 开启 | 3.50000 | 39.9074 | 39.9372 | 11.4021 | 11.3739 | 11,225.99 |
| 等效 EP64 | 256 | 2048 | 强制均衡 | 开启 | 3.50000 | 76.4638 | 76.4905 | 21.8468 | 21.7722 | 11,717.96 |

### 解码与验证

| EP | 每卡 B | 全局 GB | 验证行/卡 | 调用/步 | 面板字节数（目标 / 草稿） | 计划接受数 | 实测接受数 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 32 | 1 | 32768, 32768 | 3.50000 | 3.50000 |
| 等效 EP64 | 16 | 128 | 64 | 1 | 32768, 32768 | 3.50000 | 3.50000 |
| 等效 EP64 | 32 | 256 | 128 | 1 | 32768, 32768 | 3.50000 | 3.50000 |
| 等效 EP64 | 64 | 512 | 256 | 1 | 32768, 32768 | 3.50000 | 3.50000 |
| 等效 EP64 | 128 | 1024 | 512 | 1 | 128, 128 | 3.50000 | 3.50000 |
| 等效 EP64 | 256 | 2048 | 1024 | 1 | 128, 128 | 3.50000 | 3.50000 |

### 单步时延（ms）

| EP | 每卡 B | 全局 GB | 计时来源 | 最快卡 | 最慢卡 | 集体完成 | 启动偏差 |
|---|---|---|---|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | aicore_wall_us | 8.393 | 8.492 | 8.492 | 0.164 |
| 等效 EP64 | 16 | 128 | aicore_wall_us | 9.434 | 9.474 | 9.476 | 0.195 |
| 等效 EP64 | 32 | 256 | aicore_wall_us | 13.026 | 13.132 | 13.133 | 0.187 |
| 等效 EP64 | 64 | 512 | aicore_wall_us | 21.773 | 21.835 | 21.835 | 0.142 |
| 等效 EP64 | 128 | 1024 | aicore_wall_us | 39.809 | 39.907 | 39.907 | 0.156 |
| 等效 EP64 | 256 | 2048 | aicore_wall_us | 76.203 | 76.464 | 76.631 | 0.177 |

### 各卡单步时延中位数（ms）

| EP | 每卡 B | 全局 GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | 极差 | 集体完成最小 / 均值 / 最大 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 8.492 | 8.479 | 8.448 | 8.440 | 8.418 | 8.396 | 8.437 | 8.393 | 0.099 | 8.449 / 8.495 / 8.581 |
| 等效 EP64 | 16 | 128 | 9.463 | 9.474 | 9.457 | 9.443 | 9.450 | 9.454 | 9.472 | 9.434 | 0.039 | 9.468 / 9.481 / 9.502 |
| 等效 EP64 | 32 | 256 | 13.132 | 13.128 | 13.086 | 13.089 | 13.103 | 13.026 | 13.040 | 13.050 | 0.106 | 13.110 / 13.133 / 13.168 |
| 等效 EP64 | 64 | 512 | 21.835 | 21.810 | 21.819 | 21.773 | 21.779 | 21.797 | 21.821 | 21.806 | 0.062 | 21.769 / 21.832 / 21.882 |
| 等效 EP64 | 128 | 1024 | 39.907 | 39.850 | 39.889 | 39.879 | 39.836 | 39.809 | 39.861 | 39.852 | 0.099 | 39.827 / 39.897 / 39.932 |
| 等效 EP64 | 256 | 2048 | 76.281 | 76.261 | 76.464 | 76.203 | 76.203 | 76.258 | 76.240 | 76.265 | 0.261 | 75.703 / 76.478 / 76.921 |

## 数据加载与单卡 HBM

| 测试 | 传输方式 | 权重/耗时 | 总带宽 GiB/s | Engram/耗时 | KV/耗时 | KV 模式 | CRC32 | 常驻张量 | 环形堆 |
|---|---|---|---|---|---|---|---|---|---|
| 等效 EP64 · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 5.54s | 21.64 | 23.60 GiB / 9.98s | 0.94 GiB / 2.57s | real_snapshot_expanded | 已校验 | 39.63 GiB | 2.00 GiB |
| 等效 EP64 · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 6.71s | 17.85 | 23.60 GiB / 10.84s | 1.88 GiB / 1.11s | real_snapshot_expanded | 已校验 | 40.57 GiB | 2.00 GiB |
| 等效 EP64 · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 5.80s | 20.65 | 23.60 GiB / 9.19s | 3.76 GiB / 2.30s | real_snapshot_expanded | 已校验 | 42.45 GiB | 4.00 GiB |
| 等效 EP64 · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 7.14s | 16.79 | 23.60 GiB / 9.63s | 7.51 GiB / 3.45s | real_snapshot_expanded | 已校验 | 46.21 GiB | 8.00 GiB |
| 等效 EP64 · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 6.67s | 17.98 | 23.60 GiB / 9.57s | 15.01 GiB / 6.79s | real_snapshot_expanded | 已校验 | 53.74 GiB | 16.00 GiB |
| 等效 EP64 · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 6.22s | 19.28 | 23.60 GiB / 9.35s | 30.03 GiB / 14.91s | real_snapshot_expanded | 已校验 | 68.79 GiB | 16.00 GiB |

## 指标口径

DSpark 每步提议 3 个 token，每个请求的验证宽度为 4。

- **接受数**为每个活跃请求每步平均提交的 token 数。只统计正式测量轮次。
- **设备计时**按每卡每轮统计调度耗时，依次选择数据完整的 aicore_wall_us、device_wall_us 或 effective_us。
- **最快卡与最慢卡**分别取各卡单步时延中位数的最小值和最大值。集体完成时延先取每轮各卡最大值，再取各轮中位数。
- **AICore wall** 和 **Device wall** 分别取八卡时延中位数的最大值。前者来自每步 AICore 计时，后者来自设备端的 runner_run.device_wall。两项可能对应不同的卡。
- **启动偏差**为各轮首个 chip.run 在不同卡间的最大启动时间差的中位数。
- **TPOT** = 单步时延（ms）÷ 实测接受数。主指标使用最慢卡时延，主机回退行使用主机时延。
- **每卡 DPS（tok/s）** = 每卡 B × 1,000 ÷ 主 TPOT（ms）。等效 EP64 同样按 8 张物理卡折算。

## 测量环境

- 性能 · EP64 · 卡号 0,1,2,3,4,5,6,7 · GB 64, 128, 256, 512, 1024, 2048
- 测量日志 $LOCAL
- 测量日志 $LOCAL
- 测量日志 $LOCAL

组件模式 · `latest`

| 组件 | 指定版本 | 实际版本或提交 | 核验 | 分支 | 本地修改 | 路径 |
|---|---|---|---|---|---|---|
| 评测脚本 | — | de3a8b3d7d5e6a3424cc1195e15b86ba3193a027 | — | HEAD | 否 | $LOCAL |
| pypto-lib | 38ebe0a80b29f4156302362fa9ea93066269b7ce | 38ebe0a80b29f4156302362fa9ea93066269b7ce | 匹配 | HEAD | 否 | $LOCAL |
| pypto | 2832ce59addb99f754aedecf0d07b17edb0d4aad | 2832ce59addb99f754aedecf0d07b17edb0d4aad | 匹配 | HEAD | 否 | $LOCAL |
| simpler | 4eba9e4e52fce9879e80dd495c9035e53558d1c8 | 4eba9e4e52fce9879e80dd495c9035e53558d1c8 | 匹配 | HEAD | 否 | $LOCAL |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | 匹配 | main | 否 | $LOCAL |
| PTO ISA | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 匹配 | HEAD | 否 | $LOCAL |
| PTOAS | 0.80 | 0.80 | 匹配 | — | — | $LOCAL |

PyPTO 的 runtime 子模块记录为 `57b8638de8d7604a3f103889574044cd881bb15f`，本次独立锁定的 simpler 为 `4eba9e4e52fce9879e80dd495c9035e53558d1c8`。

已核验加载的 simpler 原生扩展版本 `4eba9e4e52fce9879e80dd495c9035e53558d1c8`。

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
| 评测脚本 | — | de3a8b3d7d5e6a3424cc1195e15b86ba3193a027 | — | HEAD | 否 | $LOCAL |
| pypto-lib | — | 38ebe0a80b29f4156302362fa9ea93066269b7ce | — | HEAD | 否 | $LOCAL |
| pypto | — | 2832ce59addb99f754aedecf0d07b17edb0d4aad | — | HEAD | 是 | $LOCAL |
| simpler | — | 4eba9e4e52fce9879e80dd495c9035e53558d1c8 | — | HEAD | 否 | $LOCAL |
| pypto-serving | — | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | — | main | 否 | $LOCAL |
| PTO ISA | — | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | — | HEAD | 否 | $LOCAL |
| PTOAS | — | — | — | — | — | — |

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
| 报告标识 | v41_dspark_eval_20261220_120536 |
| 数据格式 | v41_dspark_eval_report/v2 |
| Markdown | $LOCAL |
| JSON | $LOCAL |
| CSV | $LOCAL |
| 终端日志 | $LOCAL |

本次执行命令

~~~bash
python3 $LOCAL report --config $LOCAL --perf-dir $LOCAL --output-dir $LOCAL --log-file $LOCAL --lang zh --no-show-sample
~~~

### B8

![B8 Host swimlane](host-b8.svg)

### B16

![B16 Host swimlane](host-b16.svg)

### B32

![B32 Host swimlane](host-b32.svg)

### B64

![B64 Host swimlane](host-b64.svg)

### B128

![B128 Host swimlane](host-b128.svg)

### B256

![B256 Host swimlane](host-b256.svg)
