### Jack Field — Founder-Engineer

Charleston, WV. Twenty years building software end to end — network security → mesh-ISP deputy CTO → startup CTO / CEO → a decade consulting → and for the last three years, **agentic-AI infrastructure and on-chain systems**, full time.

I design, ship, and *operate* production systems solo: MCP tool hubs, multi-provider model routing with failover, local GPU inference, RAG pipelines, and autonomous agents that run 24/7 with real monitoring and real cost discipline.

**Flagship work**
- **[Basalt](https://github.com/jesdga95/basalt)** — co-authored [two fixes for Qwen4 KV cache sizing and GPU memory planning](https://github.com/jesdga95/basalt/commit/e22bb8f1f5397415f106f065f3c9ef9ed68e17e1). In an [independent Windows retest](https://github.com/jesdga95/basalt/issues/2820#issuecomment-7767594840), the planner predicted the exact number of GPU-resident experts for one slot (10,240). Four-slot prediction error fell **54.2%** (801 → 367 experts).
- **[Hermes Agent contributions](https://github.com/NousResearch/hermes-agent)** — [fixed a session picker regression](https://github.com/NousResearch/hermes-agent/commit/f1428d83a1dabcbdb21f901fd4cfef173564aaa0) that hid drafts users had named or pinned before their first prompt. The [author of PR #160178](https://github.com/NousResearch/hermes-agent/pull/160178#issuecomment-7889391301) cherry-picked the patch and confirmed all 71 focused tests passed.
  - Also implemented and tested proposals for [local action receipts](https://github.com/NousResearch/hermes-agent/pull/102082), [durable authority persistence](https://github.com/NousResearch/hermes-agent/pull/102085), and [delegation routes with credential isolation](https://github.com/NousResearch/hermes-agent/pull/102086).
- **[nopipe](https://github.com/jdot-dev/nopipe)** — ~10k-LOC Rust trustless, non-custodial on-chain swap infrastructure for AI agents on Base
- **[hoot-contracts](https://github.com/jdot-dev/hoot-contracts)** · **[human-oracle](https://github.com/jdot-dev/human-oracle)** — on-chain utility contracts + an oracle for verified human knowledge
- **Vesper** — dual-hub AI agent control plane (TypeScript, MCP tool hub, model routing, Qdrant vector cache)
- **APBench** — FAA / aviation forecasting SaaS with per-metric provenance and SSO

**Stack** — TypeScript · Rust · Go · Solidity / EVM · React / Next.js · Docker · local LLM inference · MCP & multi-agent orchestration

🌐 [fieldkraft.com](https://fieldkraft.com) &nbsp;·&nbsp; 📍 Charleston, WV &nbsp;·&nbsp; ✉️ jdotfield@gmail.com
