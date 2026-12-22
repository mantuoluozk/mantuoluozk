# LLM inference on Hygon DCUs

I write HIP and Triton kernels, tune LLM serving under latency constraints, and publish the benchmarks behind my results.

[推理工程笔记 · Technical notes](https://mantuoluozk.github.io/) · [DCU microarchitecture guide](https://mantuoluozk.github.io/dcu-microarch-guide/) · [Public pull requests](https://github.com/search?q=author%3Amantuoluozk+is%3Apr+is%3Apublic&type=pullrequests)

## Benchmarks and tools

| Project | Result |
| --- | --- |
| [Qwen3.8-27B inference](https://github.com/mantuoluozk/qwen38-27b-BW100) | **348.89 output tokens/s per DCU** on 2 × BW100 with INT8 and SGLang TP2. At 27 concurrent requests (4K input, 1K output), all three runs met both latency targets (mean TTFT < 5 s and mean TPOT < 50 ms). |
| [pd-bench](https://github.com/mantuoluozk/pd-bench) | Measure single-node prefill and decode limits in SGLang or vLLM, then generate throughput curves and candidate P:D ratios from one YAML file. |
| [KernelSwift](https://github.com/mantuoluozk/kernelswift-2026-triton-kernels) | Implemented and tested **10 Triton tasks across 4 accelerators** (BW1000, C500, Ascend 910B and S60). |
| [Persistent LSTM in HIP](https://github.com/mantuoluozk/persistent_lstm_hip) | Cut runtime from **8.21 s to 3.08 s** versus PyTorch FP16 on a fixed workload (hidden size 128, batch size 512). |

## Open-source contributions

- **Megatron-bridge-das** · Added and tuned Qwen3.8-27B SFT recipes. On 8 GPUs, throughput rose **33.4%** on MedPix-VQA at sequence length 4096. [8-GPU recipe #56](https://github.com/HYGON-AI/Megatron-bridge-das/pull/56) · [8/16-GPU tuning #63](https://github.com/HYGON-AI/Megatron-bridge-das/pull/63)
- **one-click-quant** · Fixed FP8 scaling for partial weight blocks in GLM-5.3 INT4 conversion. [My patch #2](https://github.com/zhengyq-git/one-click-quant/pull/2) · [Merged upstream #38](https://github.com/HYGON-AI/one-click-quant/pull/38)
- **AISBench and LiveCodeBench** · Corrected five LiveCodeBench v6 judges and fixed binary I/O handling. [AISBench #578](https://github.com/AISBench/benchmark/pull/578) · [#581](https://github.com/AISBench/benchmark/pull/581) · [LiveCodeBench #161](https://github.com/LiveCodeBench/LiveCodeBench/pull/161)
- **TensorRTX** · Added TensorRT 8 support for YOLOP. [Merged #1202](https://github.com/wang-xinyu/tensorrtx/pull/1202)

## Technical writing · 中文技术笔记

- [海光 DCU 微架构指南](https://mantuoluozk.github.io/dcu-microarch-guide/) · 同一段加法，换个线程分组，耗时为什么相差 3.45 倍？[实验源码](https://github.com/mantuoluozk/dcu-microarch-guide)
- [模型量化与选层策略](https://mantuoluozk.github.io/quantization/one-click-quant.html) · 对照 7 个模型家族的[交互式架构图](https://mantuoluozk.github.io/quantization/architecture/index.html)，查看各层精度如何变化。
- [GLM-5.3 W4A8 推理优化手册](https://mantuoluozk.github.io/inference/glm53-w4a8-handbook.html) · 从算子融合到 PD 分离，逐项拆解 20 个优化案例。
