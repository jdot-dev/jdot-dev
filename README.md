# Jack Field

I build and run AI infrastructure in Charleston, WV, and I'm open to senior or staff roles in AI infrastructure and platform engineering.

I came up on dial-up and BBSes, and I've been building software for about twenty years. I've worked in network security, been deputy CTO at a mesh ISP, and been CTO and CEO at a startup, then consulted for a decade. For the last three years I've been full time on AI agents and on-chain systems. I design, ship and operate them solo, so the monitoring and the bill are mine too. My own models run on a two-GPU workstation at home.

## Open source

I've had [fourteen pull requests](https://github.com/jesdga95/basalt/pulls?q=is%3Apr+is%3Amerged+author%3Ajdot-dev) merged into [Basalt](https://github.com/jesdga95/basalt), an open-source engine for running AI models on NVIDIA cards, between December 19 and 27, 2026. I co-authored [two fixes](https://github.com/jesdga95/basalt/commit/e22bb8f1f5397415f106f065f3c9ef9ed68e17e1) to its Qwen4 KV cache sizing and GPU memory planning. In an [independent Windows retest](https://github.com/jesdga95/basalt/issues/2820#issuecomment-7767594840), the planner predicted the exact number of experts on the GPU for one slot (10,240), and its four-slot error fell 54.2%, from 801 experts to 367.

On [Hermes Agent](https://github.com/NousResearch/hermes-agent) I [fixed a session picker regression](https://github.com/NousResearch/hermes-agent/commit/f1428d83a1dabcbdb21f901fd4cfef173564aaa0) that hid drafts that had been named or pinned before the first prompt. The [author of PR #160178](https://github.com/NousResearch/hermes-agent/pull/160178#issuecomment-7889391301) cherry-picked my patch and confirmed all 71 focused tests passed. I've also built and tested proposals for [local action receipts](https://github.com/NousResearch/hermes-agent/pull/102082), [durable authority persistence](https://github.com/NousResearch/hermes-agent/pull/102085), and [delegation routes with credential isolation](https://github.com/NousResearch/hermes-agent/pull/102086).

## Projects

- [BloodRoute](https://github.com/jdot-dev/bloodroute) is my LLM router. It picks a route by priority, cost, health, latency or weight, with bounded failover and durable spend limits, and it checks the receipts on zero-cost OpenRouter calls. Every attempt gets written to disk before the request leaves.
- [HK](https://github.com/jdot-dev/hk) supervises agent swarms from the terminal. It handles which tasks depend on which, caps how many run at once, tracks local model usage, and leaves a receipt for each task that you can inspect.
- [Hermes Blood Browser](https://github.com/jdot-dev/hermes-blood-browser) is a Hermes Agent plugin that runs headless Blood Browser over loopback CDP and cleans up each session's process group.
- [Vesper Personal AI](https://github.com/jdot-dev/vesper-personal-ai) is a memory-grounded assistant with Recall, Plan and Explain skills, backed by Nebius Token Factory and NVIDIA Nemotron.
- [Awesome Basalt](https://github.com/jdot-dev/awesome-basalt) is a community catalog of tools, tuning guides and coding-agent integrations.
- [nopipe](https://github.com/jdot-dev/nopipe) is earlier work, about 10k lines of non-custodial swap infrastructure for AI agents on Base. [hoot-contracts](https://github.com/jdot-dev/hoot-contracts) and [human-oracle](https://github.com/jdot-dev/human-oracle) are earlier too.
- APBench, also earlier, is FAA and aviation forecasting SaaS with SSO and provenance on every metric.

## Stack

You'll see a lot of Rust here, as BloodRoute, HK and nopipe are all written in it. I also use TypeScript, Go, Python and Solidity, plus React, Next.js, Docker, RAG pipelines and MCP.

## Contact

If you're hiring for any of that, email me at [jdotfield@gmail.com](mailto:jdotfield@gmail.com). There's more at [jdot.dev](https://jdot.dev) and [fieldkraft.com](https://fieldkraft.com).
