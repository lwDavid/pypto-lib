# 高吞吐 · 128K · 8 × A5

#### ① 精度 · 真实 EP8 · 完整专家

| 请求通过 | 匹配 token（含 EOS） | 逐卡吐词（0–7） | 主干专家 | 草稿专家 | 解码步数 |
|---:|---:|:---:|---:|---:|---:|
| 8/8 | 16/16 | 3 · 1 · 4 · 8 · 2 · 7 · 5 · 9 | 384 | 128 | 40 |

#### ② Host 掩盖 · 无插入间隔 · 等效 EP64

| B/卡 | GB | PyPTO Host 端到端 ms/步 | DeepInfer Host 端到端 ms/步 | 耗时变化 | 步间隔 P50 / 最大 ms | Host 端到端 ms/token | Host 端到端 tok/s/卡 | 原始 Host 泳道图 |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 8 | 64 | 8.4294 | 18.0070 | -53.19% | 0.0918 / 0.1077 | 2.4084 | 3,322 | [JSON](host-HostTrace-B8.json) |
| 16 | 128 | 9.4667 | 21.1563 | -55.25% | 0.0879 / 0.1000 | 2.7048 | 5,915 | [JSON](host-HostTrace-B16.json) |
| 32 | 256 | 13.0464 | 27.9927 | -53.39% | 0.0875 / 0.0990 | 3.7275 | 8,585 | [JSON](host-HostTrace-B32.json) |
| 64 | 512 | 22.0188 | 44.8724 | -50.93% | 0.0890 / 0.0975 | 6.2911 | 10,173 | [JSON](host-HostTrace-B64.json) |
| 128 | 1024 | 42.3536 | 75.9473 | -44.23% | 0.0893 / 0.0940 | 12.1010 | 10,578 | [JSON](host-HostTrace-B128.json) |
| 256 | 2048 | 80.7629 | 112.4371 | -28.17% | 0.0884 / 0.0927 | 23.0751 | 11,094 | [JSON](host-HostTrace-B256.json) |

#### ③ Device 性能 · 自动插入间隔 · 等效 EP64

| B/卡 | GB | PyPTO Device wall ms/步 | DeepInfer Device wall ms/步 | 耗时变化 | 步间隔 P50 / 最大 ms | Device wall ms/token | Device wall tok/s/卡 | 原始 Host 泳道图 |
|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| 8 | 64 | 8.4525 | 9.5341 | -11.34% | 0.0873 / 0.0977 | 2.4150 | 3,313 | [JSON](device-HostTrace-B8.json) |
| 16 | 128 | 9.3995 | 10.5577 | -10.97% | 0.0848 / 0.0887 | 2.6856 | 5,958 | [JSON](device-HostTrace-B16.json) |
| 32 | 256 | 12.9619 | 13.6122 | -4.78% | 0.0894 / 0.0920 | 3.7034 | 8,641 | [JSON](device-HostTrace-B32.json) |
| 64 | 512 | 21.5802 | 22.1142 | -2.41% | 0.0939 / 10.9399 | 6.1658 | 10,380 | [JSON](device-HostTrace-B64.json) |
| 128 | 1024 | 39.4847 | 39.9441 | -1.15% | 11.6711 / 12.1412 | 11.2813 | 11,346 | [JSON](device-HostTrace-B128.json) |
| 256 | 2048 | 74.5193 | 74.8208 | -0.40% | 27.9908 / 28.3053 | 21.2912 | 12,024 | [JSON](device-HostTrace-B256.json) |

Host 端到端耗时从最后一次预热返回到第十次正式返回，除以十，包含准备、反馈和同步。Device wall 取八卡各自十步中位数中的最小值，不含步间等待。两组各自按对应时钟换算速率。精度组以每条输入的最后一个 token 为 Decode 起点，逐卡核对实际生成的答案和 EOS。

[DeepInfer 对照协议与数据](deepinfer.md) · [组件版本](versions.json)

## 精度

[报告](accuracy-report.md) · [打屏](accuracy-display.log) · [JSON](accuracy-HostTrace-EP8.json)

## Host 掩盖

[报告](host-report.md) · [打屏](host-display.log)

## Device 性能

[报告](device-report.md) · [打屏](device-display.log)
