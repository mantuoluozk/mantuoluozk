# mantuoluozk

**AI Infrastructure · LLM Inference · GPU Performance**

I optimize LLM inference on DCUs and document what I learn from kernels, microbenchmarks, and serving experiments.

[技术门户 · Technical Portfolio](https://mantuoluozk.github.io/)

## Featured work

### Qwen3.8-27B on BW100

**348.89 output tokens/s per DCU** on two BW100 accelerators. INT8, SGLang IFB / TP2, 4K input / 1K output, concurrency 27. All three runs met the project's latency limits. [Project and benchmark results](https://github.com/mantuoluozk/qwen38-27b-BW100)

- **DCU microarchitecture** · Hardware analysis and HIP microbenchmarks. [DCU Microarchitecture Guide](https://github.com/mantuoluozk/dcu-microarch-guide)
- **GPU kernels** · Triton competition implementations and a persistent LSTM kernel in HIP. [KernelSwift](https://github.com/mantuoluozk/kernelswift-2026-triton-kernels) · [Persistent LSTM](https://github.com/mantuoluozk/persistent_lstm_hip)
- **Model quantization** · Layer selection, model adaptation, and interactive architecture diagrams. [Quantization Notes](https://github.com/mantuoluozk/hygon-quantization-notes)

## Open-source contributions

- **one-click-quant** · Fixed FP8 tail-block scaling in GLM-5.3 INT4 quantization. I contributed the fix, and `zhengyq-git` submitted the upstream PR. [Merged #38](https://github.com/HYGON-AI/one-click-quant/pull/38)
- **AISBench** · Corrected five LiveCodeBench v6 judges and added binary stdout capture. [#578](https://github.com/AISBench/benchmark/pull/578) · [#581](https://github.com/AISBench/benchmark/pull/581)
- **LiveCodeBench** · Fixed binary stdin and stdout handling in the code-generation judge. [#161](https://github.com/LiveCodeBench/LiveCodeBench/pull/161)
- **TensorRTX** · Added TensorRT 8 support for YOLOP. [Merged #1202](https://github.com/wang-xinyu/tensorrtx/pull/1202)

[More public PRs](https://github.com/pulls?q=is%3Apr+author%3Amantuoluozk+is%3Apublic)
