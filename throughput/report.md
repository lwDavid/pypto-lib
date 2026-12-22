# DeepSeek V4.1 Flash · DSpark 评测报告

## Host swimlanes

Gap is the median of the largest same-device gap across eight ranks at each step boundary. The signed Host delta compares the next first Submit start to the previous last Complete end. Negative values indicate earlier submission. Warmup and transitions between cases are excluded.

[Per-rank gaps and Host deltas](host-gaps.csv)

| Case | Device gap (ms) | Earlier submits | Max placement uncertainty (µs) | Trace |
|---|---:|---:|---:|---|
| B8 | 5.6860 | 0/9 | 226.047 | [SVG](host-b8.svg) · [Perfetto JSON](host-b8.json) |
| B16 | 5.9281 | 0/9 | 224.249 | [SVG](host-b16.svg) · [Perfetto JSON](host-b16.json) |
| B32 | 5.6097 | 0/9 | 221.703 | [SVG](host-b32.svg) · [Perfetto JSON](host-b32.json) |
| B64 | 6.0428 | 0/9 | 244.359 | [SVG](host-b64.svg) · [Perfetto JSON](host-b64.json) |
| B128 | 6.1036 | 0/9 | 221.438 | [SVG](host-b128.svg) · [Perfetto JSON](host-b128.json) |
| B256 | 7.0113 | 0/9 | 244.280 | [SVG](host-b256.svg) · [Perfetto JSON](host-b256.json) |


2026-12-22T13:51:16+08:00 · 2026-12-22T05:51:16+00:00 UTC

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
| 等效 EP64 | 8 | 3.5 | 8.4855 | 2.4244 | 412.47 | 3,299.75 | 26,397.97 |
| 等效 EP64 | 16 | 3.5 | 9.4090 | 2.6883 | 371.98 | 5,951.75 | 47,613.99 |
| 等效 EP64 | 32 | 3.5 | 12.9135 | 3.6896 | 271.03 | 8,673.09 | 69,384.75 |
| 等效 EP64 | 64 | 3.5 | 21.5535 | 6.1581 | 162.39 | 10,392.74 | 83,141.95 |
| 等效 EP64 | 128 | 3.5 | 40.2156 | 11.4902 | 87.03 | 11,139.96 | 89,119.65 |
| 等效 EP64 | 256 | 3.5 | 78.1025 | 22.3150 | 44.81 | 11,472.10 | 91,776.83 |

### 单步时延、TPOT 与吞吐

| EP | 每卡 B | 全局 GB | 路由 | EPLB | 实测接受数 | AICore wall (ms) | Device wall (ms) | 主 TPOT (ms) | 最快卡 TPOT (ms) | 每卡 DPS (tok/s) |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 强制均衡 | 开启 | 3.50000 | 8.4317 | 8.4855 | 2.4091 | 2.3915 | 3,320.80 |
| 等效 EP64 | 16 | 128 | 强制均衡 | 开启 | 3.50000 | 9.3594 | 9.4090 | 2.6741 | 2.6517 | 5,983.29 |
| 等效 EP64 | 32 | 256 | 强制均衡 | 开启 | 3.50000 | 12.8593 | 12.9135 | 3.6741 | 3.6577 | 8,709.65 |
| 等效 EP64 | 64 | 512 | 强制均衡 | 开启 | 3.50000 | 21.5001 | 21.5535 | 6.1429 | 6.1202 | 10,418.56 |
| 等效 EP64 | 128 | 1024 | 强制均衡 | 开启 | 3.50000 | 40.1671 | 40.2156 | 11.4763 | 11.4113 | 11,153.41 |
| 等效 EP64 | 256 | 2048 | 强制均衡 | 开启 | 3.50000 | 78.0514 | 78.1025 | 22.3004 | 22.2266 | 11,479.61 |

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
| 等效 EP64 | 8 | 64 | aicore_wall_us | 8.370 | 8.432 | 8.432 | 0.142 |
| 等效 EP64 | 16 | 128 | aicore_wall_us | 9.281 | 9.359 | 9.359 | 0.143 |
| 等效 EP64 | 32 | 256 | aicore_wall_us | 12.802 | 12.859 | 12.859 | 0.153 |
| 等效 EP64 | 64 | 512 | aicore_wall_us | 21.421 | 21.500 | 21.500 | 0.169 |
| 等效 EP64 | 128 | 1024 | aicore_wall_us | 39.940 | 40.167 | 40.167 | 0.150 |
| 等效 EP64 | 256 | 2048 | aicore_wall_us | 77.793 | 78.051 | 78.103 | 0.133 |

### 各卡单步时延中位数（ms）

| EP | 每卡 B | 全局 GB | R0 | R1 | R2 | R3 | R4 | R5 | R6 | R7 | 极差 | 集体完成最小 / 均值 / 最大 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 等效 EP64 | 8 | 64 | 8.432 | 8.399 | 8.415 | 8.403 | 8.414 | 8.427 | 8.370 | 8.389 | 0.062 | 8.419 / 8.434 / 8.452 |
| 等效 EP64 | 16 | 128 | 9.335 | 9.359 | 9.329 | 9.303 | 9.344 | 9.323 | 9.300 | 9.281 | 0.079 | 9.346 / 9.366 / 9.402 |
| 等效 EP64 | 32 | 256 | 12.859 | 12.811 | 12.843 | 12.851 | 12.835 | 12.832 | 12.810 | 12.802 | 0.057 | 12.833 / 12.861 / 12.884 |
| 等效 EP64 | 64 | 512 | 21.500 | 21.481 | 21.459 | 21.421 | 21.475 | 21.475 | 21.438 | 21.448 | 0.079 | 21.472 / 21.498 / 21.519 |
| 等效 EP64 | 128 | 1024 | 40.007 | 39.958 | 40.144 | 39.974 | 39.983 | 39.994 | 39.940 | 40.167 | 0.227 | 39.260 / 40.182 / 41.401 |
| 等效 EP64 | 256 | 2048 | 77.880 | 77.793 | 78.051 | 77.880 | 77.847 | 77.945 | 77.879 | 78.032 | 0.258 | 74.611 / 77.764 / 78.918 |

## 数据加载与单卡 HBM

| 测试 | 传输方式 | 权重/耗时 | 总带宽 GiB/s | Engram/耗时 | KV/耗时 | KV 模式 | CRC32 | 常驻张量 | 环形堆 |
|---|---|---|---|---|---|---|---|---|---|
| 等效 EP64 · GB 64 | MAP_SHARED-DMA | 14.98 GiB / 7.45s | 16.09 | 23.60 GiB / 12.81s | 0.94 GiB / 0.93s | real_snapshot_expanded | 已校验 | 39.63 GiB | 2.00 GiB |
| 等效 EP64 · GB 128 | MAP_SHARED-DMA | 14.98 GiB / 7.01s | 17.10 | 23.60 GiB / 12.44s | 1.88 GiB / 1.14s | real_snapshot_expanded | 已校验 | 40.57 GiB | 2.00 GiB |
| 等效 EP64 · GB 256 | MAP_SHARED-DMA | 14.98 GiB / 7.80s | 15.37 | 23.60 GiB / 10.13s | 3.76 GiB / 2.17s | real_snapshot_expanded | 已校验 | 42.45 GiB | 4.00 GiB |
| 等效 EP64 · GB 512 | MAP_SHARED-DMA | 14.98 GiB / 7.98s | 15.02 | 23.60 GiB / 11.01s | 7.51 GiB / 4.01s | real_snapshot_expanded | 已校验 | 46.21 GiB | 8.00 GiB |
| 等效 EP64 · GB 1024 | MAP_SHARED-DMA | 14.98 GiB / 7.54s | 15.91 | 23.60 GiB / 10.25s | 15.01 GiB / 7.34s | real_snapshot_expanded | 已校验 | 53.74 GiB | 16.00 GiB |
| 等效 EP64 · GB 2048 | MAP_SHARED-DMA | 14.98 GiB / 7.07s | 16.95 | 23.60 GiB / 8.75s | 30.03 GiB / 12.56s | real_snapshot_expanded | 已校验 | 68.79 GiB | 16.00 GiB |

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
| 评测脚本 | — | b2c8557f5c0cba7d45bbd5d9755fdce161f5ec7f | — | HEAD | 否 | $LOCAL |
| pypto-lib | d514928ce101ca6f1c819a50eb58916707094aff | d514928ce101ca6f1c819a50eb58916707094aff | 匹配 | HEAD | 否 | $LOCAL |
| pypto | bd242fb22b689291d2333834b7f9922945f8b426 | bd242fb22b689291d2333834b7f9922945f8b426 | 匹配 | HEAD | 否 | $LOCAL |
| simpler | e45fb411cfda992de3ecf3a63bc9a04f65c083c1 | e45fb411cfda992de3ecf3a63bc9a04f65c083c1 | 匹配 | HEAD | 否 | $LOCAL |
| pypto-serving | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | e4173a7bc00de475894555ca1ca7e08a06e91ce3 | 匹配 | main | 否 | $LOCAL |
| PTO ISA | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 0beeffddf404c17dc7ff26e88c3e90bee1e3413a | 匹配 | HEAD | 否 | $LOCAL |
| PTOAS | 0.80 | 0.80 | 匹配 | — | — | $LOCAL |

PyPTO 的 runtime 子模块记录为 `286ec0e5d9c46fa8d084ce85726301425851bcba`，本次独立锁定的 simpler 为 `e45fb411cfda992de3ecf3a63bc9a04f65c083c1`。

已核验加载的 simpler 原生扩展版本 `e45fb411cfda992de3ecf3a63bc9a04f65c083c1`。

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
| 评测脚本 | — | b2c8557f5c0cba7d45bbd5d9755fdce161f5ec7f | — | HEAD | 否 | $LOCAL |
| pypto-lib | — | d514928ce101ca6f1c819a50eb58916707094aff | — | HEAD | 否 | $LOCAL |
| pypto | — | bd242fb22b689291d2333834b7f9922945f8b426 | — | HEAD | 是 | $LOCAL |
| simpler | — | e45fb411cfda992de3ecf3a63bc9a04f65c083c1 | — | HEAD | 否 | $LOCAL |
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
| 报告标识 | v41_dspark_eval_20261222_135116 |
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
