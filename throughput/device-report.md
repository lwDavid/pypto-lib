# ③ Device 性能 · 自动插入间隔 · 等效 EP64

| B/卡 | GB | PyPTO Device wall ms/步 | DeepInfer Device wall ms/步 | 耗时变化 | 步间隔 P50 / 最大 ms | Device wall ms/token | Device wall tok/s/卡 | 原始 Host 泳道图 |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 8 | 64 | 8.4525 | 9.5341 | -11.34% | 0.0873 / 0.0977 | 2.4150 | 3,313 | [JSON](device-HostTrace-B8.json) |
| 16 | 128 | 9.3995 | 10.5577 | -10.97% | 0.0848 / 0.0887 | 2.6856 | 5,958 | [JSON](device-HostTrace-B16.json) |
| 32 | 256 | 12.9619 | 13.6122 | -4.78% | 0.0894 / 0.0920 | 3.7034 | 8,641 | [JSON](device-HostTrace-B32.json) |
| 64 | 512 | 21.5802 | 22.1142 | -2.41% | 0.0939 / 10.9399 | 6.1658 | 10,380 | [JSON](device-HostTrace-B64.json) |
| 128 | 1024 | 39.4847 | 39.9441 | -1.15% | 11.6711 / 12.1412 | 11.2813 | 11,346 | [JSON](device-HostTrace-B128.json) |
| 256 | 2048 | 74.5193 | 74.8208 | -0.40% | 27.9908 / 28.3053 | 21.2912 | 12,024 | [JSON](device-HostTrace-B256.json) |

[终端打屏](device-display.log) · [DeepInfer 对照数据](deepinfer.md) · [全部组件](versions.json)

九次步间切换各取同卡间隔的八卡最大值。原始回放报告保留八卡中最慢的中位数，本页对照表与 DeepInfer 均取最快卡的中位数。

Device wall 取八卡各自十步中位数中的最小值。Device 速率不含步间等待。

| B/卡 | Device wall ms/步 | 含等待的 Host 端到端 ms/步 | 含等待的 tok/s/卡 |
|---:|---:|---:|---:|
| 8 | 8.4525 | 8.5286 | 3,283 |
| 16 | 9.3995 | 9.4656 | 5,916 |
| 32 | 12.9619 | 13.0483 | 8,584 |
| 64 | 21.5802 | 24.8896 | 9,000 |
| 128 | 39.4847 | 51.2024 | 8,750 |
| 256 | 74.5193 | 102.5774 | 8,735 |

# DeepSeek V4.1 Flash · DSpark 评测报告

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](device-host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| B8 | 0.0873 | 9/9 | 236.949 | [SVG](device-host-b8.svg) · [Perfetto JSON](device-host-b8.json) |
| B16 | 0.0848 | 9/9 | 245.998 | [SVG](device-host-b16.svg) · [Perfetto JSON](device-host-b16.json) |
| B32 | 0.0894 | 9/9 | 241.490 | [SVG](device-host-b32.svg) · [Perfetto JSON](device-host-b32.json) |
| B64 | 0.0939 | 6/9 | 222.739 | [SVG](device-host-b64.svg) · [Perfetto JSON](device-host-b64.json) |
| B128 | 11.6711 | 0/9 | 208.805 | [SVG](device-host-b128.svg) · [Perfetto JSON](device-host-b128.json) |
| B256 | 27.9908 | 0/9 | 203.788 | [SVG](device-host-b256.svg) · [Perfetto JSON](device-host-b256.json) |


2026-12-25T01:26:35+08:00 · 2026-12-24T17:26:35+00:00 UTC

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

### 回放步间隔

Device wall 及其换算的吞吐不含步间等待。Host 平均耗时包含提交、校验及等待。

| EP | 每卡 B | 策略 | 提交方式 | 每组步数 | 等待预算 (ms) | Host 平均 (ms/步) |
|---|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | auto | ordered_two_inflight | — | 0.0 | 8.5286 |
| 等效 EP64 | 16 | auto | ordered_two_inflight | — | 0.0 | 9.4656 |
| 等效 EP64 | 32 | auto | ordered_two_inflight | — | 0.0 | 13.0483 |
| 等效 EP64 | 64 | auto | paced_bursts | 3 | 6.0 | 24.8896 |
| 等效 EP64 | 128 | auto | paced_single | 1 | 7.0 | 51.2024 |
| 等效 EP64 | 256 | auto | paced_single | 1 | 23.0 | 102.5774 |

### 转测性能（Device wall）

本表用 Device wall 除以实测接受数得到 TPOT，按未舍入的 TPOT 换算单用户速度、单卡与八卡吞吐。下方详细表沿用原始计时源。

| EP | 每卡 B | 平均接受长度 | Device wall (ms) | TPOT (ms/token) | 单用户 (tok/s) | 单卡 (tok/s) | 八卡 (tok/s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 3.5 | 8.4637 | 2.4182 | 413.53 | 3,308.25 | 26,465.97 |
| 等效 EP64 | 16 | 3.5 | 9.4085 | 2.6881 | 372.00 | 5,952.06 | 47,616.52 |
| 等效 EP64 | 32 | 3.5 | 12.9737 | 3.7068 | 269.78 | 8,632.85 | 69,062.80 |
| 等效 EP64 | 64 | 3.5 | 21.5999 | 6.1714 | 162.04 | 10,370.42 | 82,963.35 |
| 等效 EP64 | 128 | 3.5 | 39.5544 | 11.3013 | 88.49 | 11,326.17 | 90,609.39 |
| 等效 EP64 | 256 | 3.5 | 74.5665 | 21.3047 | 46.94 | 12,016.12 | 96,128.96 |

### 单步时延、TPOT 与吞吐

| EP | 每卡 B | 全局 GB | 路由 | EPLB | 实测接受数 | AICore wall (ms) | Device wall (ms) | 主 TPOT (ms) | 最快卡 TPOT (ms) | 每卡 DPS (tok/s) |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 强制均衡 | 开启 | 3.50000 | 8.4077 | 8.4637 | 2.4022 | 2.3987 | 3,330.28 |
| 等效 EP64 | 16 | 128 | 强制均衡 | 开启 | 3.50000 | 9.3541 | 9.4085 | 2.6726 | 2.6699 | 5,986.68 |
| 等效 EP64 | 32 | 256 | 强制均衡 | 开启 | 3.50000 | 12.9181 | 12.9737 | 3.6909 | 3.6877 | 8,670.01 |
| 等效 EP64 | 64 | 512 | 强制均衡 | 开启 | 3.50000 | 21.5446 | 21.5999 | 6.1556 | 6.1503 | 10,397.04 |
| 等效 EP64 | 128 | 1024 | 强制均衡 | 开启 | 3.50000 | 39.4973 | 39.5544 | 11.2849 | 11.2653 | 11,342.55 |
| 等效 EP64 | 256 | 2048 | 强制均衡 | 开启 | 3.50000 | 74.5102 | 74.5665 | 21.2886 | 21.2749 | 12,025.20 |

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
| 等效 EP64 | 8 | 64 | aicore_wall_us | 8.396 | 8.408 | 8.413 | 0.055 |
| 等效 EP64 | 16 | 128 | aicore_wall_us | 9.345 | 9.354 | 9.357 | 0.082 |
| 等效 EP64 | 32 | 256 | aicore_wall_us | 12.907 | 12.918 | 12.921 | 0.156 |
| 等效 EP64 | 64 | 512 | aicore_wall_us | 21.526 | 21.545 | 21.547 | 0.134 |
| 等效 EP64 | 128 | 1024 | aicore_wall_us | 39.429 | 39.497 | 39.497 | 0.057 |
| 等效 EP64 | 256 | 2048 | aicore_wall_us | 74.462 | 74.510 | 74.521 | 0.141 |

### 各卡单步时延中位数（ms）

| EP | 每卡 B | 全局 GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | 极差 | 集体完成最小 / 均值 / 最大 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 8.400 | 8.399 | 8.408 | 8.405 | 8.404 | 8.404 | 8.402 | 8.396 | 0.012 | 8.403 / 9.025 / 14.538 |
| 等效 EP64 | 16 | 128 | 9.345 | 9.346 | 9.348 | 9.354 | 9.353 | 9.352 | 9.345 | 9.348 | 0.010 | 9.350 / 9.530 / 11.087 |
| 等效 EP64 | 32 | 256 | 12.909 | 12.907 | 12.914 | 12.918 | 12.917 | 12.914 | 12.912 | 12.909 | 0.011 | 12.911 / 13.056 / 14.267 |
| 等效 EP64 | 64 | 512 | 21.531 | 21.532 | 21.545 | 21.543 | 21.534 | 21.534 | 21.535 | 21.526 | 0.018 | 21.520 / 21.570 / 21.744 |
| 等效 EP64 | 128 | 1024 | 39.497 | 39.463 | 39.460 | 39.450 | 39.448 | 39.466 | 39.440 | 39.429 | 0.069 | 39.398 / 39.478 / 39.512 |
| 等效 EP64 | 256 | 2048 | 74.493 | 74.504 | 74.510 | 74.476 | 74.486 | 74.496 | 74.497 | 74.462 | 0.048 | 74.267 / 74.523 / 74.857 |

## 数据加载与单卡 HBM

| 测试 | 传输方式 | 权重/耗时 | 总带宽 GiB/s | Engram/耗时 | KV/耗时 | KV 模式 | CRC32 | 常驻张量 | 环形堆 |
|---|---|---|---|---|---|---|---|---|---|
| 等效 EP64 · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 7.29s | 16.44 | 23.60 GiB / 11.60s | 0.94 GiB / 0.74s | real_snapshot_expanded | 已校验 | 39.63 GiB | 2.00 GiB |
| 等效 EP64 · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 7.57s | 15.82 | 23.60 GiB / 15.29s | 1.88 GiB / 1.12s | real_snapshot_expanded | 已校验 | 40.57 GiB | 2.00 GiB |
| 等效 EP64 · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 7.35s | 16.31 | 23.60 GiB / 15.29s | 3.76 GiB / 2.00s | real_snapshot_expanded | 已校验 | 42.45 GiB | 4.00 GiB |
| 等效 EP64 · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 7.37s | 16.27 | 23.60 GiB / 15.53s | 7.51 GiB / 3.60s | real_snapshot_expanded | 已校验 | 46.21 GiB | 8.00 GiB |
| 等效 EP64 · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 7.62s | 15.74 | 23.60 GiB / 15.18s | 15.01 GiB / 8.48s | real_snapshot_expanded | 已校验 | 53.74 GiB | 16.00 GiB |
| 等效 EP64 · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 7.38s | 16.25 | 23.60 GiB / 15.89s | 30.03 GiB / 14.30s | real_snapshot_expanded | 已校验 | 68.79 GiB | 16.00 GiB |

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
| 评测脚本 | — | 5514aa9318940f246d7e608ce2649cf9e8ee7e5c | — | HEAD | 否 | $LOCAL |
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
| 评测脚本 | — | 5514aa9318940f246d7e608ce2649cf9e8ee7e5c | — | HEAD | 否 | $LOCAL |
| pypto-lib | — | 687bdc51ab8d91fec77a09c2511757affe4337f3 | — | HEAD | 否 | $LOCAL |
| pypto | — | ac9ce316ecb2ffb2333189f665eb77e0f1fe3ca3 | — | HEAD | 是 | $LOCAL |
| simpler | — | 4d347410a417d8e0dacced460a9c8fee2e71e6e0 | — | HEAD | 否 | $LOCAL |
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
| 报告标识 | v41_dspark_eval_20261225_012635 |
| 数据格式 | v41_dspark_eval_report/v2 |
| Markdown | $LOCAL |
| JSON | $LOCAL |
| CSV | $LOCAL |
| 终端日志 | $LOCAL |

本次执行命令

~~~bash
python3 $LOCAL report --config $LOCAL --perf-dir $LOCAL --output-dir $LOCAL --log-file $LOCAL --lang zh --no-show-sample
~~~

自然语言输入基线 · 题库 `047d69583934` · 每卡对应一条书摘。切换前的旧输入数据单独比较。

### B8

![B8 Host swimlane](device-host-b8.svg)

### B16

![B16 Host swimlane](device-host-b16.svg)

### B32

![B32 Host swimlane](device-host-b32.svg)

### B64

![B64 Host swimlane](device-host-b64.svg)

### B128

![B128 Host swimlane](device-host-b128.svg)

### B256

![B256 Host swimlane](device-host-b256.svg)
