# mantuoluozk

**AI Infrastructure · LLM Inference · GPU/DCU Performance**

I optimize LLM inference on DCUs and document what I learn from kernels, microbenchmarks, quantization, and serving experiments.

**[个人技术门户与全栈推理笔记总站 · mantuoluozk.github.io ↗](https://mantuoluozk.github.io/)**

## Featured work

- **GLM-5.3 W4A8 Full-Stack Inference Optimization** · 20-card optimization handbook covering operator fusion, sparse index sharing, PD disaggregation, memory budgeting, BLAS tuning, and W4A8 grouped GEMM. [Read online ↗](https://mantuoluozk.github.io/inference/glm53-w4a8-handbook.html)
- **Qwen3.8-27B on BW100** · **348.89 output tokens/s per DCU** on two BW100 accelerators (INT8, SGLang IFB / TP2, 4K input / 1K output, concurrency 27, all latency SLAs met). [Project & benchmarks](https://github.com/mantuoluozk/qwen38-27b-BW100)
- **Model Quantization Notes** · Quantization principles, layer selection across 7 LLM families (`one-click-quant`), and an interactive model architecture diagram. [Read online ↗](https://mantuoluozk.github.io/quantization/one-click-quant.html) · [Interactive diagram ↗](https://mantuoluozk.github.io/quantization/architecture/index.html)
- **DCU Microarchitecture** · Hardware analysis and HIP microbenchmarks. [Online Guide ↗](https://mantuoluozk.github.io/dcu-microarch-guide/) · [Repo](https://github.com/mantuoluozk/dcu-microarch-guide)
- **GPU Kernels** · Triton competition implementations and a persistent LSTM kernel in HIP. [KernelSwift](https://github.com/mantuoluozk/kernelswift-2026-triton-kernels) · [Persistent LSTM](https://github.com/mantuoluozk/persistent_lstm_hip)

## Open-source contributions

- **one-click-quant** · Fixed FP8 tail-block scaling in GLM-5.3 INT4 quantization. [Merged #38](https://github.com/HYGON-AI/one-click-quant/pull/38)
- **AISBench** · Corrected five LiveCodeBench v6 judges and added binary stdout capture. [#578](https://github.com/AISBench/benchmark/pull/578) · [#581](https://github.com/AISBench/benchmark/pull/581)
- **LiveCodeBench** · Fixed binary stdin and stdout handling in the code-generation judge. [#161](https://github.com/LiveCodeBench/LiveCodeBench/pull/161)
- **TensorRTX** · Added TensorRT 8 support for YOLOP. [Merged #1202](https://github.com/wang-xinyu/tensorrtx/pull/1202)

[More public PRs](https://github.com/pulls?q=is%3Apr+author%3Amantuoluozk+is%3Apublic)
