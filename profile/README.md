## Blivius

Infrastructure for enterprise AI agents. We build open-source runtimes with write-time limits agents cannot rewrite, and human approvals.

[Website](https://blivius.com) · [Dispach](https://dispach.blivius.com) · [Docs](https://dispach.blivius.com/docs) · [Research](https://blivius.com/research) · [Team](https://blivius.com/team) · [Founder letter](https://blivius.com/letter)

### Projects

| Project | What it is | Links |
| --- | --- | --- |
| [**Dispach**](https://github.com/blivius/dispach) | Apache-2.0 self-hosted runtime for persistent AI agents over HTTP, with isolated SQLite FTS5 memory, policy-gated tools, a write-time containment floor, human approval gates, and detached streams. | [Site](https://dispach.blivius.com) · [Docs](https://dispach.blivius.com/docs) · [Benchmarks](https://dispach.blivius.com/docs/runtime/benchmarks) |
| [**Dispach Plugins**](https://github.com/blivius/dispach-plugins) | Official Apache-2.0 Dispach plugin and agent skills to set up, run, and call Dispach agents. | [Source](https://github.com/blivius/dispach-plugins) |
| [**TydBase**](https://github.com/blivius/tydbase) | Safe database access and governed MCP control plane for AI coding agents. Scoped, masked reads; writes pause for row-diff approval; every query is audited. | [Site](https://tydbase.blivius.com) |
| [**Renpet**](https://github.com/blivius/renpet) | Apache-2.0 local, read-only terminal app that turns Claude Code, Codex, and Antigravity session logs into hours. | [Source](https://github.com/blivius/renpet) |

### Install Dispach

```bash
curl -fsSL https://dispach.blivius.com/install.sh | sh
```

Or with Homebrew via [`blivius/homebrew-tap`](https://github.com/blivius/homebrew-tap):

```bash
brew install blivius/tap/dispach
```

### Benchmarks & research

- **13-model harness benchmark (Nov 2026):** Measured against Hermes, OpenClaw, nanobot, and ZeroClaw across 25 multi-turn tool tasks (5 repeats = 125 runs per model, pinned endpoints). Dispach finishes ahead on 5 models, within noise on 8, behind on 0, and costs the least on 9 of 13. ([Full 13-model write-up](https://dispach.blivius.com/docs/runtime/benchmarks) · [Claim register](https://dispach.blivius.com/evals))
- **Write-time containment floor ([arXiv:2610.06274v2](https://arxiv.org/abs/2610.06274v2)):** With the floor enabled, agents attempted protected self-configuration changes in 65 of 167 test requests; 0 were saved to disk. ([All research](https://blivius.com/research))

### Startup programs

Blivius participates in [E2B for Startups](https://e2b.dev/startups), [Kiro for Startups](https://kiro.dev/startups/), and the [Composio Startups Program](https://composio.dev/startups).

[![SPONSORED BY E2B FOR STARTUPS](https://img.shields.io/badge/SPONSORED%20BY-E2B%20FOR%20STARTUPS-ff3001?style=for-the-badge&labelColor=black)](https://e2b.dev/startups)
[![KIRO FOR STARTUPS](https://img.shields.io/badge/STARTUP%20PROGRAM-KIRO-f3f2ef?style=for-the-badge&labelColor=0d0d0d)](https://kiro.dev/startups/)
[![COMPOSIO STARTUPS PROGRAM](https://img.shields.io/badge/STARTUP%20PROGRAM-COMPOSIO-f3f2ef?style=for-the-badge&labelColor=0d0d0d)](https://composio.dev/startups)

### Get in touch

Questions go in each project's Discussions. Security reports go privately to the affected repo's **Security → Report a vulnerability**, or to `security@blivius.com`. For enterprise agent deployments or anything else, write to `hello@blivius.com`.

[blivius.com](https://blivius.com) · [LinkedIn](https://www.linkedin.com/company/blivius/) · [X (@bliviushq)](https://x.com/bliviushq) · [llms.txt](https://blivius.com/llms.txt)
