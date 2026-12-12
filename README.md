# DeepSeek V4.1 Flash · 128K DSpark

[PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [中文报告](zh/report.md) · [English report](en/report.md)

报告和终端输出由脚本 b8fd46bae7 生成。设备数据来自提交 9e19a72fa4 的真实八卡测量，本次只重放已有结果。中文与英文使用同一批数据。
主机名、机器目录和系统内部配置已脱敏。精度按旧快照中记录的字段核对，未验证每一步的循环状态或 MTP 池。性能只包含物理八卡上的等效 EP64 两组测量，未做全矩阵上板。

The report generator was [revision b8fd46bae7](https://github.com/lwDavid/pypto-lib/tree/b8fd46bae7eb35a9c0232c92a3827f172e33391f/scripts/v41_dspark_eval).
Both languages use the same saved measurements from 9e19a72fa4. The archived measurements cover native EP8 accuracy on the legacy snapshot and equivalent EP64 performance on physical EP8 at GB 8 and 64. Per-step recurrent state and MTP pool contents were unavailable for comparison. No new inference was run for this publication.

| 文件 / File | 内容 / Contents |
|---|---|
| [zh](zh) · [en](en) | 中英文 Markdown、JSON、CSV / Reports and machine-readable data |
| [zh/report.log](zh/report.log) · [en/report.log](en/report.log) | 终端回放 / Report transcripts, with timestamps for the report command |
| [zh/doctor.log](zh/doctor.log) · [en/doctor.log](en/doctor.log) | CPU 自检 / 15 checks per language |
| [zh/prepare.log](zh/prepare.log) · [en/prepare.log](en/prepare.log) | 离线编译与缓存命中 / Offline A5 code generation and reuse of the same program. GB8 and GB16 share a compiled capacity of 16. L2 binary prebuild was disabled for this example. |
| [measurements/accuracy](measurements/accuracy) · [measurements/perf](measurements/perf) | 原始数据与设备输出摘录 / Saved input rows and original device-run suite output, excluding scheduler and runtime diagnostics |

Machine paths and host details have been replaced by placeholders. The report command uses portable paths. Numerical measurements are unchanged. For a fresh report, set BUNDLE to this unpacked directory and OUTPUT to a new output directory. Run the command in either report from the corresponding suite checkout.
