# AI Infrastructure & LLM Inference

I work on LLM serving, GPU microarchitecture, and kernel optimization—writing HIP/Triton kernels, tuning inference under latency SLAs, and publishing reproducible benchmarks. Currently focused on open-source serving systems (**SGLang**, **vLLM**) and **Hygon DCUs**.

[Technical Notes](https://mantuoluozk.github.io/) · [DCU Microarchitecture Guide](https://mantuoluozk.github.io/dcu-microarch-guide/) · [Public Pull Requests](https://github.com/search?q=author%3Amantuoluozk+is%3Apr+is%3Apublic&type=pullrequests)

## Featured Projects

- **[pd-bench](https://github.com/mantuoluozk/pd-bench)** · Single-node Prefill/Decode (PD) disaggregation benchmarking and `xPyD` ratio sizing for **SGLang** and **vLLM**. Automates TTFT/TPOT SLA sweeps, prefix-cache checks, and reproducible throughput curves from one YAML config. (`Python` · `MIT`)
- **[dcu-microarch-guide](https://github.com/mantuoluozk/dcu-microarch-guide)** ([Online Docs](https://mantuoluozk.github.io/dcu-microarch-guide/)) · Empirical GPU microarchitecture and kernel optimization handbook for Hygon DCUs (`gfx936` / `gfx938`), covering dual-generation baselines, E01–E10 microbenchmarks, `hipprof` PMC & AMDGCN ISA analysis, LLM operator playbooks, and machine-readable hardware profiles (`dcu-arch-profile.yaml`) for AI coding agents.

## Open-source Contributions

- **HYGON-AI / deepgemm-das** · Added tuned `w4a8_masked_hipc` configs on `gfx938` for DeepSeek-V4.1-Flash decode routing, achieving up to **+47.8%** (`w13`) and **+44.7%** (`w2`) operator speedup vs. default configs (`em = 12–64`). ([Merged #41](https://github.com/HYGON-AI/deepgemm-das/pull/41))
- **vLLM-Ascend** *(under review)* · Performance optimizations across Triton ops, MoE quantization, and SpecDecode: fused `AscendVocabParallelEmbedding` Triton kernel ([#29398](https://github.com/vllm-project/vllm-ascend/pull/29398)), shared-expert W8A8 quantization reuse in MoE AllGather ([#29420](https://github.com/vllm-project/vllm-ascend/pull/29420)), 64-dim Cube alignment for GLM5Next KDA ([#29488](https://github.com/vllm-project/vllm-ascend/pull/29488)), and dead MTP MoE compute pruning ([#29535](https://github.com/vllm-project/vllm-ascend/pull/29535)).
- **HYGON-AI / Megatron-bridge-das** · Added and tuned Qwen3.8-27B SFT recipes; improved 8-GPU throughput by **33.4%** on MedPix-VQA at seqlen 4096. ([8-GPU #56](https://github.com/HYGON-AI/Megatron-bridge-das/pull/56) · [8/16-GPU #63](https://github.com/HYGON-AI/Megatron-bridge-das/pull/63))
- **HYGON-AI / one-click-quant** · Fixed FP8 scaling for partial weight blocks in GLM-5.3 INT4 conversion. ([Patch #2](https://github.com/zhengyq-git/one-click-quant/pull/2) · [Upstream #38](https://github.com/HYGON-AI/one-click-quant/pull/38))
- **AISBench & LiveCodeBench** · Corrected five LiveCodeBench v6 judges and fixed binary I/O handling. ([AISBench #578](https://github.com/AISBench/benchmark/pull/578) · [#581](https://github.com/AISBench/benchmark/pull/581) · [LiveCodeBench #161](https://github.com/LiveCodeBench/LiveCodeBench/pull/161))
- **TensorRTX** · Added TensorRT 8 support for YOLOP. ([Merged #1202](https://github.com/wang-xinyu/tensorrtx/pull/1202))
