# Learning Notes / 学习笔记

[![Website](https://img.shields.io/badge/site-akiromusic.github.io-6D82FF)](https://akiromusic.github.io/Learning-Notes/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Knowledge & study notes distilled from tech videos (Bilibili / YouTube), summarized with AI assistance and manually reviewed for technical accuracy before publishing. Every note is available in Chinese and English.

从 Bilibili / YouTube 技术视频整理的知识性学习笔记：AI 辅助总结 + 人工审校，完全开源。每篇笔记均有中英双语版本。

## Contents / 目录

| Note 笔记 | Topic 主题 | Highlights 要点 |
| :--- | :--- | :--- |
| [计算机网络速通](./计算机网络速通.md) · [EN](./en/computer-networking.md) | Computer Networking | Five-layer model, encapsulation, sliding-window protocols (SW/GBN/SR), CRC & Hamming, CSMA/CD, IP addressing & CIDR, routing, TCP congestion control, application protocols; all worked examples re-verified |
| [操作系统速通](./操作系统速通.md) · [EN](./en/operating-systems.md) | Operating Systems | Process states & scheduling, synchronization & banker's algorithm, memory management & paging, page replacement, file systems (inode, FAT, indexing), disk scheduling; all worked examples re-verified |
| [Git + GitHub](./Git%20+%20GitHub.md) · [EN](./en/git-and-github.md) | Git & GitHub | Working tree / staging / repository model, restore vs reset vs revert, branching, merge & rebase, stash, worktree, SSH authentication, remote workflow |
| [HTTP 状态码](./HTTP%20状态码.md) · [EN](./en/http-status-codes.md) | HTTP Status Codes | Full 1xx–5xx reference with side-by-side comparisons: 301/302/307/308, 400/422, 401/403, 404/410, 502/503/504 |
| [网络协议体系](./网络协议体系.md) · [EN](./en/network-protocols.md) | Network Protocol Landscape | IP, TCP vs UDP, DNS & DoH, HTTP/1.1 → HTTP/3 (QUIC), HTTPS/TLS handshake, MQTT publish-subscribe, WebSocket |
| [CPU架构详解](./CPU架构详解.md) · [EN](./en/cpu-architectures.md) | CPU Architectures | x86 vs ARM vs RISC-V, Apple Silicon SoC & unified memory, GPU/NPU, FPGA, superconducting quantum computing |
| [分区类型详解](./分区类型详解.md) · [EN](./en/disk-partitions.md) | Disk Partition Types | MBR vs GPT, BIOS vs UEFI boot flow, EFI system partition, MSR, Recovery, Swap, primary/extended/logical partitions |
| [数据库系统概论](./数据库系统概论.md) · [EN](./en/database-systems.md) | Database Systems | Three-schema architecture & E-R model, relational algebra, full SQL, functional dependencies & normalization (1NF→BCNF), security (DAC/MAC), integrity & triggers, query optimization, recovery & checkpoints, concurrency control & 2PL; all worked examples re-verified |
| [从 LLM 到 Agent Skill](./从%20LLM%20到%20Agent%20Skill.md) · [EN](./en/from-llm-to-agent-skill.md) | LLM → Agent Skill | Evolution from raw LLM prompting to tool use, agents, MCP, and Agent Skills; where each layer solves a different problem |
| [Agent 的概念、原理与构建模式](./Agent%20的概念、原理与构建模式.md) · [EN](./en/agent-concepts-and-patterns.md) | AI Agents | Why LLMs alone cannot perceive or act, tool calling as the bridge, the agent loop, and common construction patterns |
| [Agent Skill 从使用到原理](./Agent%20Skill%20从使用到原理.md) · [EN](./en/agent-skills.md) | Agent Skills | What a skill package is, SKILL.md structure, progressive disclosure, and how skills extend a model's capabilities on demand |
| [RAG 工作机制详解](./RAG%20工作机制详解.md) · [EN](./en/rag-explained.md) | Retrieval-Augmented Generation | Chunking, embeddings, ANN retrieval, reranking, and context assembly; why RAG reduces but does not eliminate hallucination |
| [Temperature & Top-p](./Temperature%20%26%20Top-p.md) · [EN](./en/temperature-and-top-p.md) | Sampling Parameters | Autoregressive next-token prediction, softmax temperature scaling, top-k vs nucleus (top-p) sampling, and how to tune them |
| [Python 30-Day Review Handbook](./Python%2030-Day%20Review%20Handbook.md) | Python | 30-day bilingual revision handbook: syntax, data structures, functions, OOP, file I/O, exceptions, virtual environments, and a mini project; written bilingual from the start, no separate EN file |
| [Git + GitHub（简要版）](./Git%20+%20GitHub（简要版）.md) · [EN](./en/git-and-github-brief.md) | Git & GitHub (brief) | Condensed quick-reference version of the Git note: setup, core commands, branching, remote workflow |

## How these notes are made

1. Each note starts as an AI-assisted summary of an educational video, organized around the video's structure and worked examples.
2. Before publishing, every technical claim and every worked example (calculations, formulas, command behavior) is re-checked by independent review passes.
3. English translations in the `en/` directory are AI-translated from the Chinese originals with all structure, math, diagrams, and commands preserved, then spot-checked for technical accuracy.
4. Notes aim to be accurate revision material, not full-textbook replacements — keep the original courses as your primary source.

## Sources & attribution

- Most source videos were watched on Bilibili and their links were not recorded at the time; where a source is known, it is credited at the end of the individual note (e.g. [网络协议体系](./网络协议体系.md) credits Techs Explained's *Every Network Protocol Explained in 12 minutes* on YouTube).
- Original video content, course names, and trademarks belong to their respective creators. These notes are independent study summaries and do not reproduce video transcripts.
- If you are a content owner and want a note removed, or a source added/corrected, please [open an issue](https://github.com/AkiroMusic/Learning-Notes/issues).

## License

All notes and documentation in this repository are released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) — free to share and adapt with attribution. See [LICENSE](./LICENSE) for the full text.

---

## 中文说明

这是一份知识性学习笔记合集：基于 Bilibili / YouTube 上的公开技术课程视频，用 AI 辅助总结成文，发布前经人工审校，全部例题与计算逐条重算复核。

- **内容**：计算机网络、操作系统、Git/GitHub（详细版 + 简要版）、HTTP 状态码、网络协议体系、CPU 架构、磁盘分区、数据库系统概论，以及 AI 方向的 LLM→Agent Skill 演进、Agent 原理与构建、Agent Skill、RAG、Temperature & Top-p，另有 Python 30 天双语复习手册，共 15 篇，目录见上表；英文版在 [`en/`](./en) 目录（Python 手册本身即双语，无单独英文文件）。
- **定位**：复习提纲式的速查笔记，帮助你快速回顾视频课的核心结论与经典例题；请以原课程作为主要学习来源。
- **来源与署名**：多数视频为 B 站课程，原始链接未留存；已知出处的视频在对应笔记末尾标注。如你是原作者，需要删除笔记或补充署名，请提 Issue。
- **许可证**：笔记内容以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 开源——可自由转载、修改，需注明出处。
