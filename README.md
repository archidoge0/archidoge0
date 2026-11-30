# Hongbo Wen

**Ph.D. Candidate in Computer Science**, [UC Santa Barbara](https://www.ucsb.edu/) ([PLSE Lab](https://ucsbplse.github.io/)). Previously B.Arch., [Tsinghua University](https://www.tsinghua.edu.cn/en/).

[Homepage](https://whbjzzwjxq.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=T3_w464AAAAJ) · [CV](https://whbjzzwjxq.github.io/pdfs/Hongbo_Wen_CV.pdf) · [PGP Key](https://whbjzzwjxq.github.io/pgp.asc) · `hongbowen@ucsb.edu`

## Research

My research brings **programming languages and formal methods** into LLM systems and critical software infrastructure—developing formal verification, synthesis, static analysis, and differential fuzzing techniques across:

- **LLM & ML Systems**: Specification-grounded analysis (*SEMIA*), semantic fuzzing (*SEFZ*), runtime enforcement (*VIGIL*), and formal-oracle differential testing for GPU/CPU inference kernels.
- **Compilers, Virtual Machines & Proof Systems**: Synthesis-aided compilation (*Tabby*), obligation-targeted zkVM fuzzing (*BEAK*), and constraint static analysis (*ZKAP*).
- **Financial & Distributed Protocols**: Attack synthesis over nonlinear arithmetic (*FORAY*), verification-guided asynchronous protocol design (*Thunderbolt*), and RFC protocol conformance testing.

Supported by **Google Security**, **a16z crypto**, and **Ethereum Foundation** (2× Academic Grants). Served on the **USENIX Security '25** Artifact Evaluation Committee; previously R&D Engineer at [Veridise](https://veridise.com/) and Co-founder & Principal Architect at [Riema Labs](https://riema.xyz/).

## Selected Publications

| Venue | Paper | Links |
|---|---|---|
| **ICSE'27** | **Interpretable Security Analysis of Agent Skills** (*SEMIA*) | [arXiv](https://arxiv.org/abs/2605.00314) · [code](https://github.com/berabuddies/Semia) |
| **ICSE'27** | **Automated Safety Analysis for Agentic Workflows** | — |
| **NDSS'27** | **Revealing Semantic Gaps in Zero-Knowledge Virtual Machines via Obligation-Targeted Semantic Fuzzing** (*BEAK*) | [arXiv](https://arxiv.org/abs/2611.29260) · [code](https://github.com/whbjzzwjxq/beak-fuzz) |
| **ACM CCS'26** | **Thunderbolt: Fast Asynchronous Off-Chain Bitcoin Transfers** | [ePrint](https://eprint.iacr.org/2025/709) · [code](https://github.com/RiemaLabs/thunderbolt/) |
| **OOPSLA'25** | **Tabby: A Synthesis-Aided Compiler for High-Performance Zero-Knowledge Proof Circuits** | [DOI](https://dl.acm.org/doi/10.1145/3763110) · [code](https://github.com/sjxer723/Tabby) |
| **ACM CCS'24** | **FORAY: Towards Effective Attack Synthesis against Deep Logical Vulnerabilities in DeFi Protocols** | [DOI](https://dl.acm.org/doi/10.1145/3658644.3690293) · [code](https://github.com/whbjzzwjxq/Foray) |
| **USENIX Security'24** | **Practical Security Analysis of Zero-Knowledge Proof Circuits** (*ZKAP*) | [USENIX](https://www.usenix.org/conference/usenixsecurity24/presentation/wen) · [code](https://github.com/whbjzzwjxq/ZKAP) |

## Upstream Contributions & Vulnerability Disclosures

I use this account to report bugs and contribute fixes uncovered by our formal-specification and differential-testing research at UCSB PLSE. Every report and patch is hardware-verified against upstream `main` with a minimal standalone reproducer; security-sensitive findings are disclosed privately via each project's `SECURITY.md` / CVD process (PGP key linked above).

### ML Inference Kernels, Compilers & Systems Infrastructure

| Project | Focus | Selected Upstream Fixes & Reports |
|---|---|---|
| **[ml-explore/mlx](https://github.com/ml-explore/mlx)** | Metal / CUDA / CPU Kernels & Compiler | **4 merged, 1 approved, 1 in review** — CUDA `layer_norm_vjp` tail OOB ([PR #5014](https://github.com/ml-explore/mlx/pull/5014)), `Compiled::output_shapes` `SIGSEGV`/OOB ([PR #5016](https://github.com/ml-explore/mlx/pull/5016)), CPU singleton-axis `Reduce` crash ([PR #5020](https://github.com/ml-explore/mlx/pull/5020) (approved)), Metal/CPU masked SDPA ([#4974](https://github.com/ml-explore/mlx/issues/4974) / [PR #4982](https://github.com/ml-explore/mlx/pull/4982), [#4984](https://github.com/ml-explore/mlx/issues/4984) / [PR #4989](https://github.com/ml-explore/mlx/pull/4989)), shapeless norm VJP ([PR #5010](https://github.com/ml-explore/mlx/pull/5010)) |
| **[vllm-project/vllm](https://github.com/vllm-project/vllm)** | Quantization, KV Cache & MoE CUDA Kernels | ExLlama/GPTQ ragged-`K` OOB & barrier order ([PR #70777](https://github.com/vllm-project/vllm/pull/70777)), strided KV cache & FP8 conversion ([PR #70692](https://github.com/vllm-project/vllm/pull/70692)), MoE routing & permutation ([PR #70693](https://github.com/vllm-project/vllm/pull/70693)), `rms_norm` & `top_k` ([PR #70695](https://github.com/vllm-project/vllm/pull/70695)), AWQ & HadaCore ([PR #70696](https://github.com/vllm-project/vllm/pull/70696)), `merge_attn_states` ([#69130](https://github.com/vllm-project/vllm/issues/69130)) |
| **[flashinfer-ai/flashinfer](https://github.com/flashinfer-ai/flashinfer)** | CUDA / JIT Attention, Norm & Quant Kernels | Gated-activation strided/offset views ([PR #10138](https://github.com/flashinfer-ai/flashinfer/pull/10138)), CUDA JIT norm alignment ([PR #10140](https://github.com/flashinfer-ai/flashinfer/pull/10140)), SM90 `log_softmax` fallback ([PR #10137](https://github.com/flashinfer-ai/flashinfer/pull/10137)), empty-batch guards ([PR #10139](https://github.com/flashinfer-ai/flashinfer/pull/10139)), FP4 & residual Trace specs ([#9827](https://github.com/flashinfer-ai/flashinfer/issues/9827), [PR #10135](https://github.com/flashinfer-ai/flashinfer/pull/10135), [PR #10136](https://github.com/flashinfer-ai/flashinfer/pull/10136)) |
| **[sgl-project/sglang](https://github.com/sgl-project/sglang)** | `sgl-kernel` CUDA Quantization & MoE | GGUF `mul_mat_a8` strided activations ([PR #53944](https://github.com/sgl-project/sglang/pull/53944)), MoE `moe_sum` & `shuffle_rows` OOB ([PR #53945](https://github.com/sgl-project/sglang/pull/53945)), FP8 per-token quant alignment ([PR #53946](https://github.com/sgl-project/sglang/pull/53946)), empty-batch `SIGFPE` ([#53577](https://github.com/sgl-project/sglang/issues/53577), [#53578](https://github.com/sgl-project/sglang/issues/53578)) |
| **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** | GGML CUDA & Apple Metal Backends | CUDA strided `ggml_unary_inplace` OOB across 21 ops ([#33199](https://github.com/ggml-org/llama.cpp/issues/33199) / [PR #33322](https://github.com/ggml-org/llama.cpp/pull/33322)), `supports_op` `GGML_ASSERT` abort ([#33200](https://github.com/ggml-org/llama.cpp/issues/33200)), Metal `argmax` `-1` token ID ([#32637](https://github.com/ggml-org/llama.cpp/issues/32637)) |
| **[jax-ml/jax](https://github.com/jax-ml/jax)** & **[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** | XLA / cuDNN Attention & Custom Ops | JAX H100 FP16 `dot_product_attention` crash ([#42927](https://github.com/jax-ml/jax/issues/42927)) & XLA vs. cuDNN mask divergence ([#42929](https://github.com/jax-ml/jax/issues/42929)); TensorRT-LLM strided gated-act & empty-batch ops ([#22992](https://github.com/NVIDIA/TensorRT-LLM/issues/22992), [#22993](https://github.com/NVIDIA/TensorRT-LLM/issues/22993)) |
| **Protocols, Crypto & Databases** | QUIC, TLS/X.509, SSH, SQL & Runtime | **Merged / confirmed** in [quinn-rs/quinn](https://github.com/quinn-rs/quinn) ([PR #3038](https://github.com/quinn-rs/quinn/pull/3038), RFC 9000) & [crate/crate](https://github.com/crate/crate) ([#20717](https://github.com/crate/crate/issues/20717), fixed in `6.5.3`); active fixes/reports in [openssl/openssl](https://github.com/openssl/openssl/issues/34071), [nodejs/node](https://github.com/nodejs/node/pull/67696), [RustCrypto](https://github.com/RustCrypto/SSH/issues/651), [c-ares](https://github.com/c-ares/c-ares/issues/1426), [smoltcp](https://github.com/smoltcp-rs/smoltcp/issues/1256), and [doltgresql](https://github.com/dolthub/doltgresql/issues/3983) |

### Security Advisories & Zero-Day Audits

- **zkVMs & ZK Circuits**: **14 zero-day vulnerabilities** across 8 zkVMs (*Ceno, Jolt, Nexus, OpenVM, Pico, Powdr, RISC Zero, SP1*) via *BEAK*, plus critical vulnerabilities in widely used Circom libraries (*0xPARC, Polygon-ZK, Axiom, iden3, privacy-ethereum*) via *ZKAP* (e.g., [circom-pairing](https://github.com/0xPARC/zk-bug-tracker#3-circom-pairing-missing-output-check-constraint), [iden3/circom#176](https://github.com/iden3/circom/issues/176), [BitVM/BitVM#107](https://github.com/BitVM/BitVM/issues/107)).
- **AI Agent Ecosystem**: **50+ zero-day** security advisories on [openclaw/clawhub](https://github.com/openclaw/clawhub/issues?q=is%3Aissue+author%3Aarchidoge0) covering credential leakage, RCE, PII exfiltration, and indirect prompt injection (e.g., [#1911](https://github.com/openclaw/clawhub/issues/1911), [#2256](https://github.com/openclaw/clawhub/issues/2256), [#2257](https://github.com/openclaw/clawhub/issues/2257), [#2259](https://github.com/openclaw/clawhub/issues/2259), [#2264](https://github.com/openclaw/clawhub/issues/2264)).
- **DeFi Protocols**: **10 zero-day** logical vulnerabilities on BNB Chain DeFi protocols via *FORAY*.
