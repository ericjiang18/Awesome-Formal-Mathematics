# Awesome-Formal-Mathematics
The official repo for “Toward Research-Level Formal Mathematics with Large Language Models”



## 📖 Table of Contents

- [Awesome-Formal-Mathematics-Survey](#awesome-formal-mathematics-survey)
  - [📖 Table of Contents](#-table-of-contents)
  - [📌 Overview](#-overview)
  - [🗂️ Taxonomy](#️-taxonomy)
  - [📑 Paper List](#-paper-list)
    - [1. Autoformalization](#1-autoformalization)
    - [2. Training Strategies](#2-training-strategies)
      - [2.1 Supervised Fine-Tuning \& Expert Iteration](#21-supervised-fine-tuning--expert-iteration)
      - [2.2 Reinforcement Learning](#22-reinforcement-learning)
      - [2.3 Search-in-the-Loop Training](#23-search-in-the-loop-training)
      - [2.4 Reflective Learning](#24-reflective-learning)
    - [3. Test-time Adaptation](#3-test-time-adaptation)
      - [3.1 Planning \& Theorem Decomposition](#31-planning--theorem-decomposition)
      - [3.2 Theorem Retrieval](#32-theorem-retrieval)
    - [4. Systematic Agent Prover](#4-systematic-agent-prover)
    - [5. Foundation Models for Math](#5-foundation-models-for-math)
    - [6. Datasets \& Benchmarks](#6-datasets--benchmarks)
    - [7. Interactive Theorem Provers \& Tools](#7-interactive-theorem-provers--tools)
  - [🔮 Open Challenges](#-open-challenges)

---

## 📌 Overview

Recent developments in AI for Mathematics (AI4Math) — especially LLM-driven theorem provers — have achieved remarkable milestones in formal proof generation within Interactive Theorem Proving (ITP) environments such as **Lean 4**, **Coq**, and **Isabelle**. However, current systems remain fundamentally limited when tackling **frontier research mathematics**: discovering new theorems, resolving open conjectures, and engaging with problems that are open-ended, under-specified, and deeply abstract.

We argue that the next leap requires a decisive **shift from predefined problem-solvers to research agents** capable of addressing frontier mathematical challenges with rigorous formal reasoning. This repository organizes the literature covered in our position paper across:

- **Autoformalization** — translating natural language mathematics into ITP-verifiable formal statements
- **Training Strategies** — SFT, RL, expert iteration, and reflective learning for proof generation
- **Test-time Adaptation** — planning, decomposition, and retrieval augmentation at inference time
- **Agentic Proving** — multi-agent, tool-augmented proving systems
- **Datasets & Benchmarks** — evaluation infrastructure for neural theorem proving

---

## 🗂️ Taxonomy

We organize recent approaches along three complementary axes:

| Axis | Categories |
|:-----|:-----------|
| **Training Strategies** (§3.1) | Supervised Fine-Tuning · Reinforcement Learning · Search-in-the-Loop · Reflective Learning |
| **Test-time Adaptation** (§3.2) | Planning & Decomposition · Theorem Retrieval · Search Algorithms |
| **System Architecture** (§3.3) | Generative Policy · Structural Search · Systematic Agent Prover |

**Tag Legend:**

| Tag | Meaning |
|-----|---------|
| ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | Supervised Fine-Tuning / Expert Iteration |
| ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Reinforcement Learning |
| ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | Search-in-the-Loop (MCTS, BFS, expert iteration cycles) |
| ![Decomposition](https://img.shields.io/badge/Decomp-34A853?style=flat) | Planning / Subgoal Decomposition |
| ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) | Premise / Theorem Retrieval |
| ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | Agentic / Multi-Agent Systems |
| ![Autoformalization](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) | Autoformalization |
| ![Benchmark](https://img.shields.io/badge/Benchmark-607D8B?style=flat) | Dataset / Benchmark |

---

## 📑 Paper List

### 1. Autoformalization

> Autoformalization bridges informal mathematics (natural language proofs, textbook statements) and formal ITP languages, addressing semantic ambiguity, type mismatch, and library alignment.

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [Autoformalization with Large Language Models](https://arxiv.org/abs/2205.12615) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) | NeurIPS | 2022 | — |
| [Thor: Wielding Hammers to Integrate LMs and ATPs](https://arxiv.org/abs/2205.10893) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) | NeurIPS | 2022 | — |
| [Draft, Sketch, and Prove (DSP)](https://arxiv.org/abs/2210.12283) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | ICLR (Oral) | 2023 | [![Stars](https://img.shields.io/github/stars/albertqjiang/draft_sketch_prove?style=social)](https://github.com/albertqjiang/draft_sketch_prove) |
| [ProofNet: Autoformalizing Undergraduate-Level Math](https://arxiv.org/abs/2302.12433) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) ![Benchmark](https://img.shields.io/badge/Benchmark-607D8B?style=flat) | Preprint | 2023 | [![Stars](https://img.shields.io/github/stars/zhangir-azerbayev/ProofNet?style=social)](https://github.com/zhangir-azerbayev/ProofNet) |
| [Herald: A Natural Language Annotated Lean 4 Dataset](https://arxiv.org/abs/2410.10878) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) ![Benchmark](https://img.shields.io/badge/Benchmark-607D8B?style=flat) | ICLR | 2025 | [![Stars](https://img.shields.io/github/stars/frenzymath/herald_translator?style=social)](https://github.com/frenzymath/herald_translator) |
| [ATLAS: Autoformalizing via Lifting, Augmentation & Synthesis](https://arxiv.org/abs/2502.05567) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | NeurIPS | 2025 | [![Stars](https://img.shields.io/github/stars/XiaoyangLiu-sjtu/ATLAS?style=social)](https://github.com/XiaoyangLiu-sjtu/ATLAS) |
| [QDTSynth: Quality-Driven Theorem Synthesis](https://aclanthology.org/2025.acl-long.717/) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) | ACL | 2025 | — |
| [MASA: Multi-Agent Autoformalization](https://arxiv.org/abs/2510.08988) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | EMNLP Demo | 2025 | [![Stars](https://img.shields.io/github/stars/lanzhang128/multi_agent_autoformalization?style=social)](https://github.com/lanzhang128/multi_agent_autoformalization) |
| [LTRAG: Thought-Guided RAG for Autoformalization](https://arxiv.org/abs/2502.17228) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) | ACL Findings | 2025 | [![Stars](https://img.shields.io/github/stars/sysulic/LTRAG?style=social)](https://github.com/sysulic/LTRAG) |
| [ReForm: Reflective Autoformalization with Bounded Seq Opt](https://arxiv.org/abs/2510.24592) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) | ICLR | 2026 | [![Stars](https://img.shields.io/github/stars/Chen-GX/ReForm?style=social)](https://github.com/Chen-GX/ReForm) |
| [Autoformalization Survey (Weng et al.)](https://arxiv.org/abs/2505.23486) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) | Preprint | 2025 | — |
| [A Lean Dataset for IMO: Small Steps for Hard Problems](https://arxiv.org/abs/2411.18872) | ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) ![Benchmark](https://img.shields.io/badge/Benchmark-607D8B?style=flat) | TMLR | 2025 | [![Stars](https://img.shields.io/github/stars/roozbeh-yz/IMO-Steps?style=social)](https://github.com/roozbeh-yz/IMO-Steps) |

### 2. Training Strategies

#### 2.1 Supervised Fine-Tuning & Expert Iteration

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [GPT-f: Generative Language Modeling for ATP](https://arxiv.org/abs/2009.03393) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | Preprint | 2020 | [![Stars](https://img.shields.io/github/stars/jesse-michael-han/lean-gptf?style=social)](https://github.com/jesse-michael-han/lean-gptf) |
| [Proof Artifact Co-training (PACT)](https://arxiv.org/abs/2102.06203) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | ICLR | 2022 | — |
| [TheoremLlama: Transforming LLMs into Lean4 Experts](https://arxiv.org/abs/2407.03203) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | EMNLP | 2024 | [![Stars](https://img.shields.io/github/stars/RickySkywalker/TheoremLlama?style=social)](https://github.com/RickySkywalker/TheoremLlama) |
| [DeepSeek-Prover: Large-Scale Synthetic Data for ATP](https://arxiv.org/abs/2405.14333) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | Preprint | 2024 | — |
| [HunyuanProver: Scalable Data Synthesis & Guided Tree Search](https://arxiv.org/abs/2412.20735) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | Preprint | 2024 | — |
| [Goedel-Prover: Frontier Open-Source ATP](https://arxiv.org/abs/2502.07640) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/Goedel-LM/Goedel-Prover?style=social)](https://github.com/Goedel-LM/Goedel-Prover) |
| [Goedel-Prover-V2: Scaffolded Synthesis & Self-Correction](https://arxiv.org/abs/2508.03613) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/Goedel-LM/Goedel-Prover-V2?style=social)](https://github.com/Goedel-LM/Goedel-Prover-V2) |
| [Kimina-Prover: Large Formal Reasoning Models with RL](https://arxiv.org/abs/2504.11354) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/MoonshotAI/Kimina-Prover-Preview?style=social)](https://github.com/MoonshotAI/Kimina-Prover-Preview) |
| [DeepTheorem: LLM Reasoning via NL and RL](https://arxiv.org/abs/2505.23754) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/Jiahao004/DeepTheorem?style=social)](https://github.com/Jiahao004/DeepTheorem) |
| [SEED-Prover: Deep and Broad Reasoning for ATP](https://arxiv.org/abs/2507.23726) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/ByteDance-Seed/Seed-Prover?style=social)](https://github.com/ByteDance-Seed/Seed-Prover) |

#### 2.2 Reinforcement Learning

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [DeepSeek-Prover-V1.5: RLPAF + MCTS](https://arxiv.org/abs/2408.08152) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | ICLR | 2025 | [![Stars](https://img.shields.io/github/stars/deepseek-ai/DeepSeek-Prover-V1.5?style=social)](https://github.com/deepseek-ai/DeepSeek-Prover-V1.5) |
| [AlphaProof: RL for Formal Math (IMO Silver Medal)](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | Blog | 2024 | — |
| [AlphaProof (Nature): Olympiad-level RL Proving](https://doi.org/10.1038/s41586-025-09833-y) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | Nature | 2025 | — |
| [Abel: Sample Efficient Online RL for ATP](https://arxiv.org/abs/2412.04467) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | NeurIPS-W | 2024 | — |
| [DeepSeek-Prover-V2: RL for Subgoal Decomposition](https://arxiv.org/abs/2504.21801) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/deepseek-ai/DeepSeek-Prover-V2?style=social)](https://github.com/deepseek-ai/DeepSeek-Prover-V2) |
| [Leanabell-Prover: Posttraining Scaling in Formal Reasoning](https://arxiv.org/abs/2504.06122) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/Leanabell-LM/Leanabell-Prover?style=social)](https://github.com/Leanabell-LM/Leanabell-Prover) |
| [Leanabell-Prover-V2: Verifier-Integrated RL](https://arxiv.org/abs/2507.08649) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/Leanabell-LM/Leanabell-Prover-V2?style=social)](https://github.com/Leanabell-LM/Leanabell-Prover-V2) |
| [Scaling Multi-Turn Off-Policy RL & Multi-Agent Tree Search](https://arxiv.org/abs/2509.06493) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | — |
| [Seed-Prover 1.5: Agentic RL for Theorem Proving](https://arxiv.org/abs/2512.17260) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/ByteDance-Seed/Seed-Prover?style=social)](https://github.com/ByteDance-Seed/Seed-Prover) |
| [GAR: Generative Adversarial RL for Formal ATP](https://arxiv.org/abs/2510.11769) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | — |

#### 2.3 Search-in-the-Loop Training

> Expert iteration with proof search (MCTS, BFS, etc.) embedded in the training loop, iteratively bootstrapping stronger provers.

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [Deep Network Guided Proof Search (E-prover)](https://arxiv.org/abs/1701.06972) | ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | LPAR | 2017 | — |
| [HyperTree Proof Search (HTPS)](https://arxiv.org/abs/2205.11491) | ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | NeurIPS | 2022 | — |
| [InternLM2.5-StepProver: Expert Iteration on Large-Scale Lean](https://arxiv.org/abs/2410.15700) | ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | Preprint | 2024 | [![Stars](https://img.shields.io/github/stars/InternLM/InternLM-Math?style=social)](https://github.com/InternLM/InternLM-Math) |
| [BFS-Prover: Best-First Tree Search for LLM ATP](https://arxiv.org/abs/2502.03438) | ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | ACL | 2025 | — |
| [MPS-Prover: Multi-Perspective Search & Data Curation](https://arxiv.org/abs/2505.10962) | ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | Preprint | 2025 | — |
| [STP: Self-play Theorem Proving via Iterative Conjecturing](https://arxiv.org/abs/2502.00212) | ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/kfdong/STP?style=social)](https://github.com/kfdong/STP) |

#### 2.4 Reflective Learning

> Learning from failure: verifier feedback, self-correction, and subgoal decomposition rewards.

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [Baldur: Whole-Proof Generation and Repair](https://arxiv.org/abs/2303.04910) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | ESEC/FSE | 2023 | — |
| [Decomposing the Enigma: Subgoal-Based Demo Learning](https://arxiv.org/abs/2305.16366) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2023 | [![Stars](https://img.shields.io/github/stars/HKUNLP/subgoal-theorem-prover?style=social)](https://github.com/HKUNLP/subgoal-theorem-prover) |
| [POETRY: Proving Theorems Recursively](https://arxiv.org/abs/2405.14414) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | NeurIPS | 2024 | [![Stars](https://img.shields.io/github/stars/wiio12/POETRY?style=social)](https://github.com/wiio12/POETRY) |
| [SubgoalXL: Subgoal-Based Expert Learning](https://arxiv.org/abs/2408.11172) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2024 | [![Stars](https://img.shields.io/github/stars/zhaoxlpku/SubgoalXL?style=social)](https://github.com/zhaoxlpku/SubgoalXL) |
| [Lyra: Orchestrating Dual Correction in ATP](https://arxiv.org/abs/2309.15806) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | TMLR | 2024 | [![Stars](https://img.shields.io/github/stars/chuanyang-Zheng/Lyra-theorem-prover?style=social)](https://github.com/chuanyang-Zheng/Lyra-theorem-prover) |
| [Hierarchical Proof Decomposition via Rewarding LLMs](https://arxiv.org/abs/2411.01829) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2024 | — |
| [HybridProver: LLM-Driven Proof Synthesis & Refinement](https://arxiv.org/abs/2505.15740) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | Preprint | 2025 | — |
| [Decomposition-Based Solving with Iterative Reflection](https://arxiv.org/abs/2507.15225) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2025 | — |

### 3. Test-time Adaptation

#### 3.1 Planning & Theorem Decomposition

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [Draft, Sketch, and Prove (DSP)](https://arxiv.org/abs/2210.12283) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) | ICLR (Oral) | 2023 | [![Stars](https://img.shields.io/github/stars/albertqjiang/draft_sketch_prove?style=social)](https://github.com/albertqjiang/draft_sketch_prove) |
| [DeepSeek-Prover-V2: Subgoal Decomposition](https://arxiv.org/abs/2504.21801) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/deepseek-ai/DeepSeek-Prover-V2?style=social)](https://github.com/deepseek-ai/DeepSeek-Prover-V2) |
| [Reviving DSP for Advanced Theorem Proving](https://arxiv.org/abs/2506.11487) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/microsoft/DSP-Plus?style=social)](https://github.com/microsoft/DSP-Plus) |
| [Hilbert: Recursive Decomposition + RAG (99.2% MiniF2F)](https://arxiv.org/abs/2509.22819) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) | Preprint | 2025 | — |
| [StepFun-Prover: Think and Verify Step by Step](https://arxiv.org/abs/2507.20199) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/stepfun-ai/StepFun-Prover-Preview?style=social)](https://github.com/stepfun-ai/StepFun-Prover-Preview) |
| [ProofCompass: Guiding Formal Proof Search with LLMs](https://arxiv.org/abs/2507.14335) | ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | ICML-W | 2025 | — |
| [DeepTheorem: NL → Formal via Informal Planning](https://arxiv.org/abs/2505.23754) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/Jiahao004/DeepTheorem?style=social)](https://github.com/Jiahao004/DeepTheorem) |
| [PaCoRe: Parallel Coordinated Reasoning](https://arxiv.org/abs/2601.05593) | ![Decomp](https://img.shields.io/badge/Decomp-34A853?style=flat) | Preprint | 2026 | [![Stars](https://img.shields.io/github/stars/stepfun-ai/PaCoRe?style=social)](https://github.com/stepfun-ai/PaCoRe) |

#### 3.2 Theorem Retrieval

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [LeanDojo / ReProver: Retrieval-Augmented LLMs for Lean](https://arxiv.org/abs/2306.15626) | ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) | NeurIPS (Oral) | 2023 | [![Stars](https://img.shields.io/github/stars/lean-dojo/LeanDojo?style=social)](https://github.com/lean-dojo/LeanDojo) |
| [COPRA: In-Context Learning for Theorem Proving](https://arxiv.org/abs/2310.04353) | ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) | COLM | 2024 | [![Stars](https://img.shields.io/github/stars/trishullab/copra?style=social)](https://github.com/trishullab/copra) |
| [LEGO-Prover: Dynamic Growing Proof Library](https://arxiv.org/abs/2310.00656) | ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) | ICLR | 2024 | [![Stars](https://img.shields.io/github/stars/wiio12/LEGO-Prover?style=social)](https://github.com/wiio12/LEGO-Prover) |
| [LeanAgent: Lifelong Learning for Formal Theorem Proving](https://arxiv.org/abs/2410.06209) | ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | ICLR | 2025 | [![Stars](https://img.shields.io/github/stars/lean-dojo/LeanAgent?style=social)](https://github.com/lean-dojo/LeanAgent) |
| [LemmaHead: RAG-Assisted Proof Generation](https://arxiv.org/abs/2501.15797) | ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) | Preprint | 2025 | — |
| [ProofNet++: Neuro-Symbolic Verification with Self-Correction](https://arxiv.org/abs/2505.24230) | ![Retrieval](https://img.shields.io/badge/Retrieval-FF6D01?style=flat) ![Search](https://img.shields.io/badge/Search-FBBC05?style=flat) | Preprint | 2025 | — |

### 4. Systematic Agent Prover

> LLMs as autonomous agents: multi-step planning, tool use (ITP interaction, library retrieval, code execution), reflection, and multi-agent collaboration.

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [Proving Olympiad Algebraic Inequalities without Human Demos](https://arxiv.org/abs/2406.14219) | ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | NeurIPS | 2024 | — |
| [Proving Olympiad Inequalities by LLMs + Symbolic Reasoning](https://arxiv.org/abs/2502.13834) | ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | ICLR | 2025 | [![Stars](https://img.shields.io/github/stars/Lizn-zn/NeqLIPS?style=social)](https://github.com/Lizn-zn/NeqLIPS) |
| [APOLLO: Automated LLM and Lean Collaboration](https://arxiv.org/abs/2505.05758) | ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | Preprint | 2025 | — |
| [Prover Agent: Agent-Based Framework for Formal Proofs](https://arxiv.org/abs/2506.19923) | ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | ICML-W | 2025 | [![Stars](https://img.shields.io/github/stars/kAIto47802/Prover-Agent?style=social)](https://github.com/kAIto47802/Prover-Agent) |
| [Seed-Prover 1.5: Agentic RL + Tool Use](https://arxiv.org/abs/2512.17260) | ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/ByteDance-Seed/Seed-Prover?style=social)](https://github.com/ByteDance-Seed/Seed-Prover) |
| [MASA: Multi-Agent System for Autoformalization](https://arxiv.org/abs/2510.08988) | ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) ![AutoFormal](https://img.shields.io/badge/AutoFormal-00ACC1?style=flat) | EMNLP Demo | 2025 | [![Stars](https://img.shields.io/github/stars/lanzhang128/multi_agent_autoformalization?style=social)](https://github.com/lanzhang128/multi_agent_autoformalization) |
| [Aristotle: IMO-level ATP](https://arxiv.org/abs/2510.01346) | ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | Preprint | 2025 | — |
| [Advancing Mathematical Research via Human-AI Interactive TP](https://arxiv.org/abs/2512.09443) | ![Agent](https://img.shields.io/badge/Agent-8E24AA?style=flat) | Preprint | 2025 | — |

### 5. Foundation Models for Math

| Paper | Tags | Venue | Year | Code |
|:------|:-----|:------|:-----|:-----|
| [GPT-f: Generative Language Modeling for ATP](https://arxiv.org/abs/2009.03393) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | Preprint | 2020 | [![Stars](https://img.shields.io/github/stars/jesse-michael-han/lean-gptf?style=social)](https://github.com/jesse-michael-han/lean-gptf) |
| [LLEMMA: Open Language Model for Mathematics](https://arxiv.org/abs/2310.10631) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | ICLR | 2024 | [![Stars](https://img.shields.io/github/stars/EleutherAI/math-lm?style=social)](https://github.com/EleutherAI/math-lm) |
| [DeepSeekMath: Pushing the Limits of Math Reasoning](https://arxiv.org/abs/2402.03300) | ![SFT](https://img.shields.io/badge/SFT-4285F4?style=flat) | Preprint | 2024 | [![Stars](https://img.shields.io/github/stars/deepseek-ai/DeepSeek-Math?style=social)](https://github.com/deepseek-ai/DeepSeek-Math) |
| [OpenAI o1: Learning to Reason](https://arxiv.org/abs/2412.16720) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2024 | — |
| [DeepSeek-R1: Incentivizing Reasoning via RL](https://arxiv.org/abs/2501.12948) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | — |
| [Gemini 2.5: Advanced Reasoning & Agentic Capabilities](https://arxiv.org/abs/2507.06261) | ![RL](https://img.shields.io/badge/RL-EA4335?style=flat) | Preprint | 2025 | — |

### 6. Datasets & Benchmarks

| Dataset / Benchmark | ITP | Scale | Venue | Year | Code |
|:---------------------|:----|:------|:------|:-----|:-----|
| **CoqGym** | Coq | 71K proofs, 123 projects | ICML | 2019 | [![Stars](https://img.shields.io/github/stars/princeton-vl/CoqGym?style=social)](https://github.com/princeton-vl/CoqGym) |
| **HOList** | HOL Light | 29K theorems | ICML | 2019 | — |
| **MATH** | — | 12.5K problems | NeurIPS D&B | 2021 | [![Stars](https://img.shields.io/github/stars/hendrycks/math?style=social)](https://github.com/hendrycks/math) |
| **miniF2F** | Lean / Isabelle / Coq | 488 Olympiad problems | ICLR | 2022 | [![Stars](https://img.shields.io/github/stars/openai/miniF2F?style=social)](https://github.com/openai/miniF2F) |
| **ProofNet** | Lean | 371 undergrad problems | Preprint | 2023 | [![Stars](https://img.shields.io/github/stars/zhangir-azerbayev/ProofNet?style=social)](https://github.com/zhangir-azerbayev/ProofNet) |
| **LeanDojo (Mathlib)** | Lean 4 | 140M+ tokens | NeurIPS (Oral) | 2023 | [![Stars](https://img.shields.io/github/stars/lean-dojo/LeanDojo?style=social)](https://github.com/lean-dojo/LeanDojo) |
| **Lean Workbook** | Lean 4 | 57K problems | Preprint | 2024 | [![Stars](https://img.shields.io/github/stars/InternLM/InternLM-Math?style=social)](https://github.com/InternLM/InternLM-Math) |
| **PutnamBench** | Lean / Isabelle / Coq | 1697 competition problems | NeurIPS D&B | 2024 | [![Stars](https://img.shields.io/github/stars/trishullab/PutnamBench?style=social)](https://github.com/trishullab/PutnamBench) |
| **Herald** | Lean 4 | NL-annotated Lean | ICLR | 2025 | [![Stars](https://img.shields.io/github/stars/frenzymath/herald_translator?style=social)](https://github.com/frenzymath/herald_translator) |
| **FrontierMath** | — | Research-level | Preprint | 2024 | — |
| **CombiBench** | Lean 4 | Combinatorics | Preprint | 2025 | [![Stars](https://img.shields.io/github/stars/MoonshotAI/CombiBench?style=social)](https://github.com/MoonshotAI/CombiBench) |
| **FATE** | Lean 4 | Algebra | Preprint | 2025 | — |
| **IneqMath** | Lean 4 | Inequalities | NeurIPS Spotlight | 2025 | [![Stars](https://img.shields.io/github/stars/lupantech/ineqmath?style=social)](https://github.com/lupantech/ineqmath) |
| **FormalMath** | Lean 4 | 5.6K problems | Preprint | 2025 | — |
| **IMO Lean Dataset** | Lean 4 | IMO problems | TMLR | 2025 | [![Stars](https://img.shields.io/github/stars/roozbeh-yz/IMO-Steps?style=social)](https://github.com/roozbeh-yz/IMO-Steps) |
| **ProverBench** | Lean 4 | Textbook | Preprint | 2025 | — |
| **Formal Conjectures** | Lean 4 | Open conjectures | — | 2026 | [![Stars](https://img.shields.io/github/stars/google-deepmind/formal-conjectures?style=social)](https://github.com/google-deepmind/formal-conjectures) |

### 7. Interactive Theorem Provers & Tools

| System | Foundation | Key Features | ML Ecosystem | Code |
|:-------|:----------|:-------------|:-------------|:-----|
| **[Lean 4](https://lean-lang.org/)** | CIC (Dependent Type Theory) | Mathlib (1.9M+ LOC), active community | LeanDojo, TheoremLlama, extensive | [![Stars](https://img.shields.io/github/stars/leanprover/lean4?style=social)](https://github.com/leanprover/lean4) |
| **[Mathlib4](https://leanprover-community.github.io/mathlib4_docs/)** | Lean 4 library | 1.9M+ LOC, 140K+ theorems | Core of most Lean provers | [![Stars](https://img.shields.io/github/stars/leanprover-community/mathlib4?style=social)](https://github.com/leanprover-community/mathlib4) |
| **[Coq (Rocq)](https://coq.inria.fr/)** | CIC | 383K+ declarations, CompCert, Four Color Theorem | CoqGym | — |
| **[Isabelle/HOL](https://isabelle.in.tum.de/)** | HOL | Sledgehammer automation, AFP (5M+ LOC) | LISA, IsarStep | — |
| **[HOL Light](https://www.cl.cam.ac.uk/~jrh13/hol-light/)** | HOL | Kepler Conjecture formalization | HOList | — |
| **[Metamath](http://us.metamath.org/)** | ZFC Set Theory | Minimalist, 40K+ theorems | GPT-f origin | — |
| **[AlphaGeometry](https://arxiv.org/abs/2401.04403)** | Geometry-specific | Neural + algebraic, deductive database | Built-in | — |
| **[ProofSpeed](https://github.com/nazeeh111/ProofSpeed)** | Lean 4 tooling | Profile proof costs, rewrite expensive proof bodies, replay with Lean, Lean4Lean, and Nanoda | Kernel-level replay | [![Stars](https://img.shields.io/github/stars/nazeeh111/ProofSpeed?style=social)](https://github.com/nazeeh111/ProofSpeed) |

---

## 🔮 Open Challenges

We identify five critical open challenges for advancing toward research-level formal mathematics:

| # | Challenge | Description |
|:--|:----------|:------------|
| 1 | **Data Scarcity & Evaluation** | Formal math corpora remain orders of magnitude smaller than informal ones; specification fidelity and benchmark contamination are growing concerns |
| 2 | **Relational Structure** | Current provers treat theorems in isolation; mathematical research requires understanding deep structural relationships between concepts |
| 3 | **Discovery vs. Verification** | Existing systems verify known results but cannot discover new theorems, conjecture, or engage in exploratory reasoning |
| 4 | **Tool Ecosystem** | Proof assistants need tighter integration with computational tools (CAS, numerical solvers, visualization) |
| 5 | **Human–AI Collaboration** | Smooth interactive workflows for mathematician–AI collaboration require uncertainty estimation, calibrated confidence, and intuitive interfaces |

