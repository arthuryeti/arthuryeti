# Arthur Itey

**Staff AI Systems & Full-Stack Engineer** · Paris, FR (Remote / Relocation OK) · Bilingual FR/EN

[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-arthuryeti-18181B?style=flat-square&labelColor=09090B)](https://huggingface.co/arthuryeti)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-iteyarthur-18181B?style=flat-square&logo=linkedin&logoColor=fafafa&labelColor=09090B)](https://www.linkedin.com/in/iteyarthur/)
[![X](https://img.shields.io/badge/X-%40arthuryeti-18181B?style=flat-square&logo=x&logoColor=fafafa&labelColor=09090B)](https://x.com/arthuryeti)
[![Email](https://img.shields.io/badge/Email-itey.arthur%40gmail.com-1D4ED8?style=flat-square&labelColor=09090B)](mailto:itey.arthur@gmail.com)

15 years shipping 0→1 production software inside venture-backed startups (Seed to Series A scale — **Aria Protocol**, **Astroport / Delphi Labs**, **Iktos**), and former founder/CEO (**Nomad House**, #4 Product Hunt, *Fast Company*).

Over the last two years, I've focused on **production AI engineering that holds up under real traffic**: multi-agent workflows, Hybrid RAG (`pgvector` + BM25 + reranking), zero-leakage eval harnesses, teacher→student SFT distillation (`Claude → Qwen`), CPU-fast vision models, MCP servers, and crash-safe agentic runtimes.

---

### Flagship Open-Source AI Systems

| Project | What It Does | Verified Benchmarks & Guarantees |
| :--- | :--- | :--- |
| **[`advnt-screen-parser`](https://github.com/arthuryeti/advnt-screen-parser)** | CPU-only iOS screen parser fusing a 99-class portrait YOLOv11m ONNX detector, parallel RapidOCR (`PP-OCRv6-tiny`), and a deterministic geometric UI tree | **95.3% weighted / 92.7% macro mAP@50**, **94.9% recall** on 7,357 audited iPhone frames (53,983 boxes) · **+9.4pp** local Qwen grounding lift · [HF weights](https://huggingface.co/arthuryeti/advnt-screen-parser) |
| **[`hybrid-rag-eval`](https://github.com/arthuryeti/hybrid-rag-eval)** | Multi-tenant Hybrid RAG (Okapi BM25 + ONNX `bge-small` + RRF + `ms-marco` cross-encoder + Postgres `pgvector`/`tsvector` SQL) & two-stage CI eval gate | **100.0% Recall@1 & MRR@5** · **0.0% tenant ACL leakage** (pre-filtered) · **85.7%** grounded abstention across a 60-query ablation suite |
| **[`advnt-clone-tool`](https://github.com/arthuryeti/advnt-clone-tool)** | Single-container, BYOK AI video workflow studio (Next.js 16, tRPC, Drizzle/Postgres, S3, `ffmpeg`) with 9 pluggable AI provider adapters | **87/87** provider contract tests · **6/6** `SIGKILL` crash-recovery & webhook-replay tests · Postgres `SELECT ... FOR UPDATE` row locks · SSRF & secret-redaction hardening |
| **[`bonte-agent`](https://github.com/arthuryeti/bonte-agent)** | Production multi-agent CRM & document platform on LangGraph / DeepAgents across WhatsApp, Telegram, and Web with an authenticated WebSocket/JSON-RPC gateway | **30 test suites** · multi-provider LLM router (Anthropic, OpenAI, OpenRouter, DeepSeek) · typed AI SDK UI parts · HITL approval gates · PDF/DOCX generation |
| **[`yetiswarm`](https://github.com/arthuryeti/yetiswarm)** | TypeScript coding-agent orchestration runtime running parallel Claude Code & Codex agents in isolated git worktrees | Durable SQLite task state · crash-safe recovery · automated PR, CI-failure, and code-review fix loops |

---

### Startup & Engineering Track Record

- **Aria Protocol** (*$15M VC-backed startup, 20-person team*) — Lead AI & Product Engineer. Built real-device iOS vision automation, zero-leakage eval harnesses, Claude→Qwen SFT distillation, fine-tuned brand-voice marketing models, and core web product scaling to $20M TVL.
- **Astroport (Delphi Labs)** (*Venture-incubated startup*) — Senior Full-Stack Engineer. Shipped high-throughput trading, routing, and analytics interfaces across $32B+ lifetime volume.
- **Nomad House** — Founder & CEO. Built a coliving booking marketplace from 0→1 (#4 Product Hunt, *Fast Company*).
- **Iktos** (*Paris AI drug-discovery startup, €15.5M Series A*), **Cartier** (14-locale global e-commerce), **MK2.com**.

---

### Core Stack

- **AI, RAG & Evals:** Multi-agent orchestration (LangGraph / DeepAgents, Claude Code, Codex), Hybrid RAG (`pgvector`, BM25, RRF, cross-encoder reranking, tenant ACL pre-filtering), held-out eval harnesses (`Recall@k`, `MRR`, `nDCG`, zero-leakage splits, CI gates), SFT & LoRA distillation, YOLOv11/ONNX + RapidOCR, MCP servers, Vercel AI SDK, OpenTelemetry
- **Full-Stack & Infra:** TypeScript, Python, React, Next.js, Node.js, tRPC, WebSocket/JSON-RPC, PostgreSQL, Drizzle ORM, SQLite, Docker, S3, Playwright, Vitest
