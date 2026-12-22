# DeepSeek V4.1 Flash · DSpark 评测报告

Natural-language cutover baseline from the initial B arm of the paired trial. The components were selected on 2026-12-21. The final measured results were recorded at 2026-12-22T09:38:02+08:00. The daily refresh did not produce these data.

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| B8 | 14.7248 | 0/9 | 240.964 | [SVG](host-b8.svg) · [Perfetto JSON](host-b8.json) |
| B16 | 14.8824 | 0/9 | 227.895 | [SVG](host-b16.svg) · [Perfetto JSON](host-b16.json) |
| B32 | 14.6594 | 0/9 | 216.211 | [SVG](host-b32.svg) · [Perfetto JSON](host-b32.json) |
| B64 | 15.2518 | 0/9 | 230.850 | [SVG](host-b64.svg) · [Perfetto JSON](host-b64.json) |
| B128 | 15.2724 | 0/9 | 235.427 | [SVG](host-b128.svg) · [Perfetto JSON](host-b128.json) |
| B256 | 16.8067 | 0/9 | 231.601 | [SVG](host-b256.svg) · [Perfetto JSON](host-b256.json) |


2026-12-22T09:48:57+08:00 · 2026-12-22T01:48:57+00:00 UTC

## 结果概览

- **性能测量已完成**
- **性能**覆盖 6 组配置，包含等效 EP64。

表格中的破折号表示未记录或不适用。

## 解码性能

| EP | 路由 | EPLB | 最大副本数 | 每卡原始请求数 | 快照标识 | KV 来源 |
|---|---|---|---|---|---|---|
| 等效 EP64 | 强制均衡 | 开启 | 8 | 1 | 4493c1a4bed24a6cade404c864f075af | $LOCAL |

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
| 等效 EP64 | 8 | 3.5 | 8.3807 | 2.3945 | 417.63 | 3,341.01 | 26,728.08 |
| 等效 EP64 | 16 | 3.5 | 9.4753 | 2.7072 | 369.38 | 5,910.10 | 47,280.82 |
| 等效 EP64 | 32 | 3.5 | 13.0060 | 3.7160 | 269.11 | 8,611.41 | 68,891.28 |
| 等效 EP64 | 64 | 3.5 | 21.6026 | 6.1722 | 162.02 | 10,369.12 | 82,952.98 |
| 等效 EP64 | 128 | 3.5 | 39.4279 | 11.2651 | 88.77 | 11,362.51 | 90,900.10 |
| 等效 EP64 | 256 | 3.5 | 75.3031 | 21.5152 | 46.48 | 11,898.58 | 95,188.64 |

### 单步时延、TPOT 与吞吐

| EP | 每卡 B | 全局 GB | 路由 | EPLB | 实测接受数 | AICore wall (ms) | Device wall (ms) | 主 TPOT (ms) | 最快卡 TPOT (ms) | 每卡 DPS (tok/s) |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 强制均衡 | 开启 | 3.50000 | 8.3278 | 8.3807 | 2.3794 | 2.3636 | 3,362.23 |
| 等效 EP64 | 16 | 128 | 强制均衡 | 开启 | 3.50000 | 9.4242 | 9.4753 | 2.6926 | 2.6727 | 5,942.15 |
| 等效 EP64 | 32 | 256 | 强制均衡 | 开启 | 3.50000 | 12.9555 | 13.0060 | 3.7016 | 3.6852 | 8,644.98 |
| 等效 EP64 | 64 | 512 | 强制均衡 | 开启 | 3.50000 | 21.5501 | 21.6026 | 6.1572 | 6.1334 | 10,394.38 |
| 等效 EP64 | 128 | 1024 | 强制均衡 | 开启 | 3.50000 | 39.3769 | 39.4279 | 11.2505 | 11.2329 | 11,377.23 |
| 等效 EP64 | 256 | 2048 | 强制均衡 | 开启 | 3.50000 | 75.2474 | 75.3031 | 21.4993 | 21.4109 | 11,907.39 |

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
| 等效 EP64 | 8 | 64 | aicore_wall_us | 8.273 | 8.328 | 8.333 | 0.180 |
| 等效 EP64 | 16 | 128 | aicore_wall_us | 9.354 | 9.424 | 9.424 | 0.129 |
| 等效 EP64 | 32 | 256 | aicore_wall_us | 12.898 | 12.956 | 12.956 | 0.158 |
| 等效 EP64 | 64 | 512 | aicore_wall_us | 21.467 | 21.550 | 21.551 | 0.147 |
| 等效 EP64 | 128 | 1024 | aicore_wall_us | 39.315 | 39.377 | 39.391 | 0.143 |
| 等效 EP64 | 256 | 2048 | aicore_wall_us | 74.938 | 75.247 | 75.280 | 0.174 |

### 各卡单步时延中位数（ms）

| EP | 每卡 B | 全局 GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | 极差 | 集体完成最小 / 均值 / 最大 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 8.328 | 8.320 | 8.315 | 8.324 | 8.323 | 8.273 | 8.286 | 8.273 | 0.055 | 8.316 / 8.332 / 8.350 |
| 等效 EP64 | 16 | 128 | 9.393 | 9.424 | 9.409 | 9.408 | 9.396 | 9.389 | 9.363 | 9.354 | 0.070 | 9.400 / 9.423 / 9.436 |
| 等效 EP64 | 32 | 256 | 12.956 | 12.946 | 12.935 | 12.935 | 12.929 | 12.916 | 12.898 | 12.903 | 0.057 | 12.925 / 12.955 / 12.982 |
| 等效 EP64 | 64 | 512 | 21.517 | 21.548 | 21.550 | 21.525 | 21.535 | 21.476 | 21.504 | 21.467 | 0.083 | 21.504 / 21.546 / 21.576 |
| 等效 EP64 | 128 | 1024 | 39.373 | 39.377 | 39.374 | 39.328 | 39.331 | 39.315 | 39.341 | 39.328 | 0.062 | 39.282 / 39.375 / 39.424 |
| 等效 EP64 | 256 | 2048 | 75.010 | 75.013 | 75.247 | 74.938 | 74.969 | 74.992 | 74.964 | 75.035 | 0.309 | 74.157 / 75.256 / 75.903 |

## 数据加载与单卡 HBM

| 测试 | 传输方式 | 权重/耗时 | 总带宽 GiB/s | Engram/耗时 | KV/耗时 | KV 模式 | CRC32 | 常驻张量 | 环形堆 |
|---|---|---|---|---|---|---|---|---|---|
| 等效 EP64 · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 7.72s | 15.52 | 23.60 GiB / 12.88s | 0.94 GiB / 0.80s | real_snapshot_expanded | 已校验 | 39.63 GiB | 2.00 GiB |
| 等效 EP64 · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 7.32s | 16.38 | 23.60 GiB / 10.77s | 1.88 GiB / 1.34s | real_snapshot_expanded | 已校验 | 40.57 GiB | 2.00 GiB |
| 等效 EP64 · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 7.29s | 16.43 | 23.60 GiB / 12.17s | 3.76 GiB / 2.03s | real_snapshot_expanded | 已校验 | 42.45 GiB | 4.00 GiB |
| 等效 EP64 · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 6.74s | 17.78 | 23.60 GiB / 12.27s | 7.51 GiB / 3.92s | real_snapshot_expanded | 已校验 | 46.21 GiB | 8.00 GiB |
| 等效 EP64 · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 5.89s | 20.35 | 23.60 GiB / 12.97s | 15.01 GiB / 7.02s | real_snapshot_expanded | 已校验 | 53.74 GiB | 16.00 GiB |
| 等效 EP64 · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 6.53s | 18.35 | 23.60 GiB / 12.37s | 30.03 GiB / 15.25s | real_snapshot_expanded | 已校验 | 68.79 GiB | 16.00 GiB |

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
| 评测脚本 | — | fa638c46132e0d510ff86982eb0e8fc9d9ebc3d3 | — | HEAD | 否 | $LOCAL |
| pypto-lib | 5623019e86f8e30ba98c342c24a0e45cc9ee9773 | 5623019e86f8e30ba98c342c24a0e45cc9ee9773 | 匹配 | HEAD | 否 | $LOCAL |
| pypto | b480386c961bfcade77c71a7c79bb28e13beef57 | b480386c961bfcade77c71a7c79bb28e13beef57 | 匹配 | HEAD | 否 | $LOCAL |
| simpler | 804099e82379dac9bcb1c9f9bbcbc58bc933a08e | 804099e82379dac9bcb1c9f9bbcbc58bc933a08e | 匹配 | HEAD | 否 | $LOCAL |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | 匹配 | main | 否 | $LOCAL |
| PTO ISA | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 匹配 | HEAD | 否 | $LOCAL |
| PTOAS | 0.80 | 0.80 | 匹配 | — | — | $LOCAL |

PyPTO 的 runtime 子模块记录为 `3ec777422b2d1c2b920b474c07c8804936ff1c9f`，本次独立锁定的 simpler 为 `804099e82379dac9bcb1c9f9bbcbc58bc933a08e`。

已核验加载的 simpler 原生扩展版本 `804099e82379dac9bcb1c9f9bbcbc58bc933a08e`。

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
| 评测脚本 | — | fa638c46132e0d510ff86982eb0e8fc9d9ebc3d3 | — | HEAD | 否 | $LOCAL |
| pypto-lib | 5623019e86f8e30ba98c342c24a0e45cc9ee9773 | 5623019e86f8e30ba98c342c24a0e45cc9ee9773 | 匹配 | HEAD | 否 | $LOCAL |
| pypto | b480386c961bfcade77c71a7c79bb28e13beef57 | b480386c961bfcade77c71a7c79bb28e13beef57 | 匹配 | HEAD | 否 | $LOCAL |
| simpler | 804099e82379dac9bcb1c9f9bbcbc58bc933a08e | 804099e82379dac9bcb1c9f9bbcbc58bc933a08e | 匹配 | HEAD | 否 | $LOCAL |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | 匹配 | main | 否 | $LOCAL |
| PTO ISA | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 匹配 | HEAD | 否 | $LOCAL |
| PTOAS | 0.80 | 0.80 | 匹配 | — | — | $LOCAL |

PyPTO 的 runtime 子模块记录为 `3ec777422b2d1c2b920b474c07c8804936ff1c9f`，本次独立锁定的 simpler 为 `804099e82379dac9bcb1c9f9bbcbc58bc933a08e`。

已核验加载的 simpler 原生扩展版本 `804099e82379dac9bcb1c9f9bbcbc58bc933a08e`。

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
| 报告标识 | v41_dspark_eval_20261222_094857 |
| 数据格式 | v41_dspark_eval_report/v2 |
| Markdown | $LOCAL |
| JSON | $LOCAL |
| CSV | $LOCAL |

自然语言输入基线 · 题库 `047d69583934` · 每卡对应一条书摘。切换前的旧输入数据单独比较。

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
