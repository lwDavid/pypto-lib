# ② Host 掩盖 · 无插入间隔 · 等效 EP64

| B/卡 | GB | PyPTO Host 端到端 ms/步 | DeepInfer Host 端到端 ms/步 | 耗时变化 | 步间隔 P50 / 最大 ms | Host 端到端 ms/token | Host 端到端 tok/s/卡 | 原始 Host 泳道图 |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 8 | 64 | 8.4294 | 18.0070 | -53.19% | 0.0918 / 0.1077 | 2.4084 | 3,322 | [JSON](host-HostTrace-B8.json) |
| 16 | 128 | 9.4667 | 21.1563 | -55.25% | 0.0879 / 0.1000 | 2.7048 | 5,915 | [JSON](host-HostTrace-B16.json) |
| 32 | 256 | 13.0464 | 27.9927 | -53.39% | 0.0875 / 0.0990 | 3.7275 | 8,585 | [JSON](host-HostTrace-B32.json) |
| 64 | 512 | 22.0188 | 44.8724 | -50.93% | 0.0890 / 0.0975 | 6.2911 | 10,173 | [JSON](host-HostTrace-B64.json) |
| 128 | 1024 | 42.3536 | 75.9473 | -44.23% | 0.0893 / 0.0940 | 12.1010 | 10,578 | [JSON](host-HostTrace-B128.json) |
| 256 | 2048 | 80.7629 | 112.4371 | -28.17% | 0.0884 / 0.0927 | 23.0751 | 11,094 | [JSON](host-HostTrace-B256.json) |

[终端打屏](host-display.log) · [DeepInfer 对照数据](deepinfer.md) · [全部组件](versions.json)

九次步间切换各取同卡间隔的八卡最大值。原始回放报告保留八卡中最慢的中位数，本页对照表与 DeepInfer 均取最快卡的中位数。

端到端耗时取最后一次预热返回至第十次正式返回的时间差除以十。下表保留逐步间隔的中位数供对照。


# DeepSeek V4.1 Flash · DSpark 评测报告

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| B8 | 0.0918 | 9/9 | 297.696 | [SVG](host-host-b8.svg) · [Perfetto JSON](host-host-b8.json) |
| B16 | 0.0879 | 9/9 | 266.553 | [SVG](host-host-b16.svg) · [Perfetto JSON](host-host-b16.json) |
| B32 | 0.0875 | 9/9 | 275.329 | [SVG](host-host-b32.svg) · [Perfetto JSON](host-host-b32.json) |
| B64 | 0.0890 | 9/9 | 257.291 | [SVG](host-host-b64.svg) · [Perfetto JSON](host-host-b64.json) |
| B128 | 0.0893 | 9/9 | 255.164 | [SVG](host-host-b128.svg) · [Perfetto JSON](host-host-b128.json) |
| B256 | 0.0884 | 9/9 | 414.061 | [SVG](host-host-b256.svg) · [Perfetto JSON](host-host-b256.json) |


2026-12-25T01:08:09+08:00 · 2026-12-24T17:08:09+00:00 UTC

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
| 等效 EP64 | 8 | 3.5 | 8.3460 | 2.3846 | 419.36 | 3,354.90 | 26,839.20 |
| 等效 EP64 | 16 | 3.5 | 9.4142 | 2.6898 | 371.78 | 5,948.46 | 47,587.69 |
| 等效 EP64 | 32 | 3.5 | 12.9872 | 3.7106 | 269.50 | 8,623.88 | 68,991.01 |
| 等效 EP64 | 64 | 3.5 | 21.6060 | 6.1731 | 161.99 | 10,367.49 | 82,939.92 |
| 等效 EP64 | 128 | 3.5 | 43.3544 | 12.3870 | 80.73 | 10,333.44 | 82,667.50 |
| 等效 EP64 | 256 | 3.5 | 81.0984 | 23.1710 | 43.16 | 11,048.31 | 88,386.45 |

### 单步时延、TPOT 与吞吐

| EP | 每卡 B | 全局 GB | 路由 | EPLB | 实测接受数 | AICore wall (ms) | Device wall (ms) | 主 TPOT (ms) | 最快卡 TPOT (ms) | 每卡 DPS (tok/s) |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 强制均衡 | 开启 | 3.50000 | 8.2915 | 8.3460 | 2.3690 | 2.3657 | 3,376.95 |
| 等效 EP64 | 16 | 128 | 强制均衡 | 开启 | 3.50000 | 9.3603 | 9.4142 | 2.6744 | 2.6713 | 5,982.71 |
| 等效 EP64 | 32 | 256 | 强制均衡 | 开启 | 3.50000 | 12.9319 | 12.9872 | 3.6948 | 3.6909 | 8,660.75 |
| 等效 EP64 | 64 | 512 | 强制均衡 | 开启 | 3.50000 | 21.5516 | 21.6060 | 6.1576 | 6.1537 | 10,393.66 |
| 等效 EP64 | 128 | 1024 | 强制均衡 | 开启 | 3.50000 | 43.2973 | 43.3544 | 12.3707 | 12.3219 | 10,347.07 |
| 等效 EP64 | 256 | 2048 | 强制均衡 | 开启 | 3.50000 | 81.0412 | 81.0984 | 23.1546 | 23.0295 | 11,056.10 |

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
| 等效 EP64 | 8 | 64 | aicore_wall_us | 8.280 | 8.291 | 8.295 | 0.056 |
| 等效 EP64 | 16 | 128 | aicore_wall_us | 9.349 | 9.360 | 9.362 | 0.186 |
| 等效 EP64 | 32 | 256 | aicore_wall_us | 12.918 | 12.932 | 12.939 | 0.152 |
| 等效 EP64 | 64 | 512 | aicore_wall_us | 21.538 | 21.552 | 21.552 | 0.121 |
| 等效 EP64 | 128 | 1024 | aicore_wall_us | 43.127 | 43.297 | 43.331 | 0.181 |
| 等效 EP64 | 256 | 2048 | aicore_wall_us | 80.603 | 81.041 | 81.103 | 0.136 |

### 各卡单步时延中位数（ms）

| EP | 每卡 B | 全局 GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | 极差 | 集体完成最小 / 均值 / 最大 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 8.288 | 8.280 | 8.290 | 8.291 | 8.287 | 8.283 | 8.284 | 8.284 | 0.012 | 8.290 / 8.537 / 10.698 |
| 等效 EP64 | 16 | 128 | 9.351 | 9.349 | 9.350 | 9.357 | 9.351 | 9.350 | 9.360 | 9.352 | 0.011 | 9.353 / 9.641 / 12.130 |
| 等效 EP64 | 32 | 256 | 12.925 | 12.918 | 12.932 | 12.928 | 12.929 | 12.932 | 12.921 | 12.926 | 0.014 | 12.904 / 13.140 / 14.972 |
| 等效 EP64 | 64 | 512 | 21.541 | 21.538 | 21.552 | 21.541 | 21.539 | 21.546 | 21.539 | 21.544 | 0.014 | 21.520 / 21.955 / 23.366 |
| 等效 EP64 | 128 | 1024 | 43.234 | 43.173 | 43.127 | 43.210 | 43.228 | 43.297 | 43.162 | 43.297 | 0.171 | 39.438 / 42.397 / 43.680 |
| 等效 EP64 | 256 | 2048 | 80.930 | 80.603 | 80.763 | 81.041 | 80.970 | 80.899 | 80.840 | 80.952 | 0.438 | 78.644 / 80.970 / 83.441 |

## 数据加载与单卡 HBM

| 测试 | 传输方式 | 权重/耗时 | 总带宽 GiB/s | Engram/耗时 | KV/耗时 | KV 模式 | CRC32 | 常驻张量 | 环形堆 |
|---|---|---|---|---|---|---|---|---|---|
| 等效 EP64 · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 7.79s | 15.39 | 23.60 GiB / 12.45s | 0.94 GiB / 0.74s | real_snapshot_expanded | 已校验 | 39.63 GiB | 2.00 GiB |
| 等效 EP64 · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 7.56s | 15.86 | 23.60 GiB / 15.48s | 1.88 GiB / 1.12s | real_snapshot_expanded | 已校验 | 40.57 GiB | 2.00 GiB |
| 等效 EP64 · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 7.77s | 15.42 | 23.60 GiB / 15.18s | 3.76 GiB / 2.05s | real_snapshot_expanded | 已校验 | 42.45 GiB | 4.00 GiB |
| 等效 EP64 · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 7.49s | 16.00 | 23.60 GiB / 14.95s | 7.51 GiB / 4.03s | real_snapshot_expanded | 已校验 | 46.21 GiB | 8.00 GiB |
| 等效 EP64 · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 7.22s | 16.59 | 23.60 GiB / 15.29s | 15.01 GiB / 7.27s | real_snapshot_expanded | 已校验 | 53.74 GiB | 16.00 GiB |
| 等效 EP64 · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 7.00s | 17.13 | 23.60 GiB / 15.95s | 30.03 GiB / 14.21s | real_snapshot_expanded | 已校验 | 68.79 GiB | 16.00 GiB |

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
| 报告标识 | v41_dspark_eval_20261225_010809 |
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

![B8 Host swimlane](host-host-b8.svg)

### B16

![B16 Host swimlane](host-host-b16.svg)

### B32

![B32 Host swimlane](host-host-b32.svg)

### B64

![B64 Host swimlane](host-host-b64.svg)

### B128

![B128 Host swimlane](host-host-b128.svg)

### B256

![B256 Host swimlane](host-host-b256.svg)
