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

## Zero-Day Discoveries & Responsible Disclosure

I use this account to report bugs uncovered by our formal-specification and differential-testing research at UCSB. Every report is verified against upstream `main` with a minimal standalone reproducer; security-sensitive findings are disclosed privately via each project's `SECURITY.md` / CVD process (PGP key linked above).

- **zkVMs & ZK Circuits**: **14 zero-day vulnerabilities** across 8 zkVMs (*Ceno, Jolt, Nexus, OpenVM, Pico, Powdr, RISC Zero, SP1*) via *BEAK*, plus critical vulnerabilities in widely used Circom libraries (*0xPARC, Polygon-ZK, Axiom, iden3, privacy-ethereum*) via *ZKAP* (e.g., [circom-pairing](https://github.com/0xPARC/zk-bug-tracker#3-circom-pairing-missing-output-check-constraint), [iden3/circom#176](https://github.com/iden3/circom/issues/176), [BitVM/BitVM#107](https://github.com/BitVM/BitVM/issues/107)).
- **AI Agent Ecosystem**: **50+ zero-day** security advisories on [openclaw/clawhub](https://github.com/openclaw/clawhub/issues?q=is%3Aissue+author%3Aarchidoge0) covering credential leakage, RCE, PII exfiltration, and indirect prompt injection (e.g., [#1911](https://github.com/openclaw/clawhub/issues/1911), [#2256](https://github.com/openclaw/clawhub/issues/2256), [#2257](https://github.com/openclaw/clawhub/issues/2257), [#2259](https://github.com/openclaw/clawhub/issues/2259), [#2264](https://github.com/openclaw/clawhub/issues/2264)).
- **DeFi Protocols**: **10 zero-day** logical vulnerabilities on BNB Chain DeFi protocols via *FORAY*.
- **ML Inference Kernels & Core Protocols**: Upstream fixes in [ml-explore/mlx](https://github.com/ml-explore/mlx) ([#4974](https://github.com/ml-explore/mlx/issues/4974), [#4984](https://github.com/ml-explore/mlx/issues/4984)); active correctness reports across LLM inference frameworks and coordinated disclosures across DNSSEC, OpenPGP, SSH, RPKI, and TLS stacks.
