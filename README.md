### Jack Field — Founder-Engineer

Charleston, WV. Twenty years building software end to end — network security → mesh-ISP deputy CTO → startup CTO / CEO → a decade consulting → and for the last three years, **agentic-AI infrastructure and on-chain systems**, full time.

I design, ship, and *operate* production systems solo: LLM routing and failover, local GPU inference, MCP tool hubs, multi-agent orchestration, RAG pipelines, and autonomous agents that run 24/7 with real monitoring and real cost discipline.

**Selected work**

- **[BloodRoute](https://github.com/jdot-dev/bloodroute)** — Rust LLM router with priority, cost, health, latency and weighted routing, bounded failover, durable spend limits and checked zero-cost OpenRouter receipts. Every attempt is written to disk before the request leaves.
- **[HK](https://github.com/jdot-dev/hk)** — Rust terminal supervisor for agent swarms: task dependency graphs, bounded concurrency, local model usage tracking and inspectable per-task receipts.
- **[Hermes Blood Browser](https://github.com/jdot-dev/hermes-blood-browser)** — Hermes Agent browser-provider plugin that runs headless Blood Browser over loopback CDP and cleans up each session's process group.
- **[Awesome Basalt](https://github.com/jdot-dev/awesome-basalt)** — community catalog of tools, tuning guides and coding-agent integrations for the Basalt local inference engine.
- **[Vesper Personal AI](https://github.com/jdot-dev/vesper-personal-ai)** — memory-grounded assistant with Recall, Plan and Explain skills, backed by Nebius Token Factory and NVIDIA Nemotron.

**Open-source contributions**

- **[Basalt](https://github.com/jesdga95/basalt)** — co-authored [two fixes for Qwen4 KV cache sizing and GPU memory planning](https://github.com/jesdga95/basalt/commit/e22bb8f1f5397415f106f065f3c9ef9ed68e17e1). In an [independent Windows retest](https://github.com/jesdga95/basalt/issues/2820#issuecomment-7767594840), the planner predicted the exact number of GPU-resident experts for one slot (10,240); four-slot prediction error fell **54.2%** (801 → 367 experts).
- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** — [fixed a session picker regression](https://github.com/NousResearch/hermes-agent/commit/f1428d83a1dabcbdb21f901fd4cfef173564aaa0) that hid drafts users had named or pinned before their first prompt. The [author of PR #160178](https://github.com/NousResearch/hermes-agent/pull/160178#issuecomment-7889391301) cherry-picked the patch and confirmed all 71 focused tests passed. Also implemented and tested proposals for [local action receipts](https://github.com/NousResearch/hermes-agent/pull/102082), [durable authority persistence](https://github.com/NousResearch/hermes-agent/pull/102085), and [delegation routes with credential isolation](https://github.com/NousResearch/hermes-agent/pull/102086).

**Earlier work**

- **[nopipe](https://github.com/jdot-dev/nopipe)** — ~10k-LOC Rust non-custodial swap infrastructure for AI agents on Base; also [hoot-contracts](https://github.com/jdot-dev/hoot-contracts) and [human-oracle](https://github.com/jdot-dev/human-oracle).
- **APBench** — FAA / aviation forecasting SaaS with per-metric provenance and SSO.
- **Vesper** — dual-hub AI agent control plane (TypeScript, MCP tool hub, model routing, Qdrant vector cache).

**Stack** — Rust · TypeScript · Go · Python · Solidity / EVM · React / Next.js · Docker · local LLM inference · MCP & multi-agent orchestration

Open to senior/staff AI-infrastructure and platform engineering roles.

🌐 [jdot.dev](https://jdot.dev) &nbsp;·&nbsp; [fieldkraft.com](https://fieldkraft.com) &nbsp;·&nbsp; 📍 Charleston, WV &nbsp;·&nbsp; ✉️ jdotfield@gmail.com
