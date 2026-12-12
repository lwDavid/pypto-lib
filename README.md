# DeepSeek V4.1 Flash · DSpark · PR #2198

[Source code](https://github.com/lwDavid/pypto-lib/tree/762a144da1c2eca0599a6ef63b8520ec2c308fef/scripts/v41_dspark_eval) · [PR #2198](https://github.com/hw-native-sys/pypto-lib/pull/2198) · [中文报告](zh/report.md) · [English report](en/report.md)

## 128K · 历史缩表记录 · Archived reduced-table measurements

**此前每层只用了 1,600 万行，改变了所有哈希列的寻址。** 旧精度结果仅反映缩表实现之间的回放一致性。旧性能数据不能代表完整模型。完整表需要重新运行预填充。

**The former suite used only 16 million rows per layer with a different hash mapping.** The replay verdict measures agreement between two reduced-table runs. The timings apply only to that configuration. Full-table runs require new prefill.

原始测量来自 9e19a72fa4 的真实八卡运行，包含 128K 原生 EP8 精度和等效 EP64 的 GB8、GB64 两组性能记录。旧快照没有逐步循环状态和 MTP 池数据。提交 762a144da1 用同一份历史记录生成了中英文报告，并在 CPU 上验证了完整表的寻址和编译缓存。

The 128K inputs come from revision 9e19a72fa4 on eight physical cards. They cover native EP8 accuracy and equivalent EP64 performance at global batches 8 and 64. The old snapshot did not include per-step recurrent state or MTP pool contents. The reports, CPU checks and offline program checks use revision 762a144da1.

| 文件 / File | 内容 / Contents |
|---|---|
| [zh](zh) · [en](en) | 128K 历史记录 / Archived reports, JSON and CSV |
| [zh/report.log](zh/report.log) · [en/report.log](en/report.log) | 历史数据回放打屏 / Report transcripts for the archive |
| [zh/doctor.log](zh/doctor.log) · [en/doctor.log](en/doctor.log) | 完整表 CPU 自检 / Full-table CPU checks |
| [zh/prepare.log](zh/prepare.log) · [en/prepare.log](en/prepare.log) | 完整表编译缓存核验 / Offline verification of full-table binaries |
| [measurements/accuracy](measurements/accuracy) · [measurements/perf](measurements/perf) | 原始缩表数据与打屏摘录 / Saved reduced-table inputs and excerpts from the original device logs |

Host names and machine paths are replaced by placeholders. Numerical measurements are unchanged. To replay the archived reports, set BUNDLE to this unpacked directory and OUTPUT to a new directory. Use the command in either report from the corresponding suite checkout.

## 完整表核验 · Full-table checks

- [哈希核验 / Hash comparison](checks/hash.log). 用旧 4K 和 128K 快照的 token 和前三个历史 token 重新计算查表位置。每个快照和每种模式分别核对 384 个 ID，覆盖全部 8 个分片。未复用旧 KV。The CPU comparison uses the checkpoint's own NgramHashState and 384 addresses per snapshot per placement. Only token IDs and their three-token history are taken from the old snapshots.
- [离线编译 / Offline builds](checks/matrix.log). 28 组配置使用 24 个独立程序。每种 EP 下 GB8 和 GB16 共享编译容量。原生 EP8，等效 EP16、EP32、EP64。仅核验离线编译结果。The offline checks verify the program metadata and sizes of the payload and scale windows. EP8 is native and EP16, EP32 and EP64 are equivalent configurations on physical EP8. GB8 and GB16 reuse the same program in each EP mode. L2 indicates whether the device binaries were prebuilt. No performance numbers are inferred from compilation.
- [完整表预热 / CPU cache warmup](checks/warm-cache-zh.log). 其中 2 个原始权重文件不能可靠探测缓存，均已完整读取。日志中的读取量包含命中页缓存的数据。Both Engram checkpoint files were read in full. Transfer totals include bytes served from page cache.
