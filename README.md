# AI Infrastructure & GPU Performance

I work on LLM inference, DCU microarchitecture, and GPU kernel optimization.

## Selected work

**Qwen3.8-27B on BW100** · Optimized SGLang IFB serving with tensor parallelism across two BW100 accelerators. At 4K input / 1K output and concurrency 27, the INT8 configuration averaged **348.89 output tokens/s per DCU** and met the project's latency limits in all three runs. [Experiments and reproducibility notes](https://github.com/mantuoluozk/qwen38-27b-BW100#最终候选关键档位三轮复测)

## Open-source contributions

- **HYGON-AI / one-click-quant** · Fixed incorrect FP8 scale application for partial weight blocks in GLM-5.3 INT4 quantization. I contributed the fix, and the upstream PR was submitted via `zhengyq-git`. [Merged PR #38](https://github.com/HYGON-AI/one-click-quant/pull/38)
- **AISBench** · Corrected judging logic for five LiveCodeBench v6 tasks and added support for capturing `sys.stdout.buffer`. [PR #578](https://github.com/AISBench/benchmark/pull/578) · [PR #581](https://github.com/AISBench/benchmark/pull/581)
- **LiveCodeBench** · Fixed binary stdin and stdout handling in the code-generation judge. [PR #161](https://github.com/LiveCodeBench/LiveCodeBench/pull/161)
- **TensorRTX** · Added TensorRT 8 support for YOLOP. [Merged PR #1202](https://github.com/wang-xinyu/tensorrtx/pull/1202)

[Public PRs opened by mantuoluozk](https://github.com/pulls?q=is%3Apr+author%3Amantuoluozk+is%3Apublic)

## Technical notes

- **DCU Microarchitecture Guide** · Wavefronts, memory hierarchy, and HIP microbenchmarks. [Read the guide](https://github.com/mantuoluozk/dcu-microarch-guide)
- **Model Quantization Notes** · Quantization, layer selection, model adaptation, and interactive architecture diagrams. [Read the notes](https://github.com/mantuoluozk/hygon-quantization-notes)
