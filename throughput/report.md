# DeepSeek V4.1 Flash · DSpark 评测报告

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| B8 | 14.4168 | 0/9 | 231.527 | [SVG](host-b8.svg) · [Perfetto JSON](host-b8.json) |
| B16 | 15.2371 | 0/9 | 239.043 | [SVG](host-b16.svg) · [Perfetto JSON](host-b16.json) |
| B32 | 14.5201 | 0/9 | 236.162 | [SVG](host-b32.svg) · [Perfetto JSON](host-b32.json) |
| B64 | 15.0005 | 0/9 | 225.704 | [SVG](host-b64.svg) · [Perfetto JSON](host-b64.json) |
| B128 | 15.8735 | 0/9 | 242.495 | [SVG](host-b128.svg) · [Perfetto JSON](host-b128.json) |
| B256 | 16.4309 | 0/9 | 255.959 | [SVG](host-b256.svg) · [Perfetto JSON](host-b256.json) |


2026-12-21T15:07:20+08:00 · 2026-12-21T07:07:20+00:00 UTC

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
| 等效 EP64 | 8 | 3.5 | 8.4510 | 2.4146 | 414.15 | 3,313.22 | 26,505.74 |
| 等效 EP64 | 16 | 3.5 | 9.4876 | 2.7107 | 368.90 | 5,902.44 | 47,219.53 |
| 等效 EP64 | 32 | 3.5 | 13.0363 | 3.7247 | 268.48 | 8,591.39 | 68,731.16 |
| 等效 EP64 | 64 | 3.5 | 21.6108 | 6.1745 | 161.96 | 10,365.19 | 82,921.50 |
| 等效 EP64 | 128 | 3.5 | 39.5389 | 11.2968 | 88.52 | 11,330.61 | 90,644.91 |
| 等效 EP64 | 256 | 3.5 | 75.8775 | 21.6793 | 46.13 | 11,808.51 | 94,468.06 |

### 单步时延、TPOT 与吞吐

| EP | 每卡 B | 全局 GB | 路由 | EPLB | 实测接受数 | AICore wall (ms) | Device wall (ms) | 主 TPOT (ms) | 最快卡 TPOT (ms) | 每卡 DPS (tok/s) |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 强制均衡 | 开启 | 3.50000 | 8.3961 | 8.4510 | 2.3989 | 2.3793 | 3,334.88 |
| 等效 EP64 | 16 | 128 | 强制均衡 | 开启 | 3.50000 | 9.4376 | 9.4876 | 2.6965 | 2.6752 | 5,933.71 |
| 等效 EP64 | 32 | 256 | 强制均衡 | 开启 | 3.50000 | 12.9853 | 13.0363 | 3.7101 | 3.6945 | 8,625.14 |
| 等效 EP64 | 64 | 512 | 强制均衡 | 开启 | 3.50000 | 21.5584 | 21.6108 | 6.1595 | 6.1442 | 10,390.38 |
| 等效 EP64 | 128 | 1024 | 强制均衡 | 开启 | 3.50000 | 39.4873 | 39.5389 | 11.2821 | 11.2579 | 11,345.42 |
| 等效 EP64 | 256 | 2048 | 强制均衡 | 开启 | 3.50000 | 75.8222 | 75.8775 | 21.6635 | 21.5137 | 11,817.12 |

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
| 等效 EP64 | 8 | 64 | aicore_wall_us | 8.328 | 8.396 | 8.396 | 0.164 |
| 等效 EP64 | 16 | 128 | aicore_wall_us | 9.363 | 9.438 | 9.441 | 0.167 |
| 等效 EP64 | 32 | 256 | aicore_wall_us | 12.931 | 12.985 | 12.988 | 0.136 |
| 等效 EP64 | 64 | 512 | aicore_wall_us | 21.505 | 21.558 | 21.558 | 0.208 |
| 等效 EP64 | 128 | 1024 | aicore_wall_us | 39.403 | 39.487 | 39.487 | 0.192 |
| 等效 EP64 | 256 | 2048 | aicore_wall_us | 75.298 | 75.822 | 75.835 | 0.130 |

### 各卡单步时延中位数（ms）

| EP | 每卡 B | 全局 GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | 极差 | 集体完成最小 / 均值 / 最大 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 8.396 | 8.379 | 8.374 | 8.361 | 8.357 | 8.348 | 8.332 | 8.328 | 0.069 | 8.380 / 8.397 / 8.423 |
| 等效 EP64 | 16 | 128 | 9.438 | 9.389 | 9.436 | 9.425 | 9.416 | 9.407 | 9.367 | 9.363 | 0.075 | 9.431 / 9.440 / 9.456 |
| 等效 EP64 | 32 | 256 | 12.975 | 12.935 | 12.982 | 12.985 | 12.982 | 12.966 | 12.938 | 12.931 | 0.055 | 12.963 / 12.989 / 13.007 |
| 等效 EP64 | 64 | 512 | 21.550 | 21.558 | 21.525 | 21.548 | 21.533 | 21.518 | 21.512 | 21.505 | 0.054 | 21.523 / 21.557 / 21.574 |
| 等效 EP64 | 128 | 1024 | 39.487 | 39.451 | 39.452 | 39.455 | 39.436 | 39.454 | 39.403 | 39.424 | 0.085 | 39.412 / 39.483 / 39.554 |
| 等效 EP64 | 256 | 2048 | 75.563 | 75.298 | 75.778 | 75.683 | 75.607 | 75.604 | 75.570 | 75.822 | 0.524 | 74.949 / 75.797 / 76.521 |

## 数据加载与单卡 HBM

| 测试 | 传输方式 | 权重/耗时 | 总带宽 GiB/s | Engram/耗时 | KV/耗时 | KV 模式 | CRC32 | 常驻张量 | 环形堆 |
|---|---|---|---|---|---|---|---|---|---|
| 等效 EP64 · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 5.49s | 21.84 | 23.60 GiB / 11.53s | 0.94 GiB / 4.36s | real_snapshot_expanded | 已校验 | 39.63 GiB | 2.00 GiB |
| 等效 EP64 · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 5.23s | 22.94 | 23.60 GiB / 11.26s | 1.88 GiB / 1.12s | real_snapshot_expanded | 已校验 | 40.57 GiB | 2.00 GiB |
| 等效 EP64 · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 5.75s | 20.85 | 23.60 GiB / 12.53s | 3.76 GiB / 1.82s | real_snapshot_expanded | 已校验 | 42.45 GiB | 4.00 GiB |
| 等效 EP64 · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 5.95s | 20.16 | 23.60 GiB / 11.73s | 7.51 GiB / 3.57s | real_snapshot_expanded | 已校验 | 46.21 GiB | 8.00 GiB |
| 等效 EP64 · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 6.27s | 19.12 | 23.60 GiB / 11.96s | 15.01 GiB / 7.41s | real_snapshot_expanded | 已校验 | 53.74 GiB | 16.00 GiB |
| 等效 EP64 · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 5.38s | 22.26 | 23.60 GiB / 10.93s | 30.03 GiB / 14.36s | real_snapshot_expanded | 已校验 | 68.79 GiB | 16.00 GiB |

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
| 评测脚本 | — | d0b312f9f333d15483c02e7938878b25c903ddf7 | — | HEAD | 否 | $LOCAL |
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
| 评测脚本 | — | d0b312f9f333d15483c02e7938878b25c903ddf7 | — | HEAD | 否 | $LOCAL |
| pypto-lib | — | 5623019e86f8e30ba98c342c24a0e45cc9ee9773 | — | HEAD | 否 | $LOCAL |
| pypto | — | b480386c961bfcade77c71a7c79bb28e13beef57 | — | HEAD | 是 | $LOCAL |
| simpler | — | 804099e82379dac9bcb1c9f9bbcbc58bc933a08e | — | HEAD | 否 | $LOCAL |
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
| 报告标识 | v41_dspark_eval_20261221_150720 |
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
