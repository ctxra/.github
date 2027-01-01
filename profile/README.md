<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ctxra/.github/main/assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ctxra/.github/main/assets/logo-light.svg">
    <img src="https://raw.githubusercontent.com/ctxra/.github/main/assets/logo-light.svg" alt="Ctxra" width="320">
  </picture>
</p>

<p align="center">Token FinOps, idle cache-expiry guard, and session handoff for AI coding agents.</p>

---

A single-binary local proxy that caps Claude Code API spend and stops runaway loops before they burn your bill. Start with `ctxra audit --share` to inspect your last 30 days locally.

**Local-first.** No cloud, no account, no telemetry. Prompts are never stored — the ledger keeps hashes, token counts and cost.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/ctxra/ctxra/main/scripts/install.sh | sh
ctxra audit --share
```

macOS (Apple silicon, Intel) and Linux x64 (glibc 2.35+). Installs the latest release, [`v0.1.4`](https://github.com/ctxra/ctxra/releases/tag/v0.1.4), to `~/.local/bin`.

## Measured

**Single-developer project.** The numbers below were measured on one developer's personal Claude Code sessions on one computer: **175 sessions, 10,147 responses, $1,249.00** at 2026-12-30 API list prices. Costs are API list prices, not an invoice — do not generalize them to teams.

| Metric | Result |
| --- | --- |
| Cost math against Claude Code's own totals | **0.000%** largest difference over 175 session totals |
| Prompt-cache hit ratio | **97.9%** |
| Identical tool results re-sent in the same session | **0.05%** of tool-result text |
| Context written to the cache again after 60+ idle minutes | **$146.99 (11.8%)** across 59 returns |
| Engine overhead, loopback sequential | **85.9 µs** mean · p95 135.4 µs |
| Throughput, concurrency 64 | **19.3k req/s** |
| Release binary (v0.1.4) | **5.8–7.4 MiB**, single stripped Rust file — macOS arm64 5.8 · Intel 6.7 · Linux x64 7.4 MiB |
| Tests on `main` | **152/152** (127 unit · 25 integration), [CI run 52977145739](https://github.com/ctxra/ctxra/actions/runs/52977145739) |
| TypeScript tests | **151/151** |
| Tokens saved | **None yet** — the proxy meters, caps and stops loops; it does not shrink requests |

Conditions, limits and commands to reproduce every number: [`BENCHMARKS.md`](https://github.com/ctxra/ctxra/blob/main/BENCHMARKS.md).

## How it works

```bash
ctxra proxy
ANTHROPIC_BASE_URL=http://127.0.0.1:8787 claude
ctxra metrics
```

Zero-API-call log analyzer — reads existing Claude Code logs and prints totals only:

```bash
node benchmarks/claude-code-logs.mjs ~/.claude/projects/<folder>...
```

## What we're building

- **A — Token FinOps & idle cache-expiry guard.** Per-request token and USD metering, daily/monthly caps that warn then block, a loop guard, and prompt-cache and duplicate-context metrics. Apache-2.0.
- **C — Structured `handoff/v1` session handoff.** A validated ~2,000-token packet (`goal`, `touchedFiles`, `decisions`, `failedAttempts`, `nextSteps`) instead of a wall of chat history.
- **B — Secret / PII guard.** Local detector (`scan` / `redact` / `restore`) is shipped and redacts handoff packets before they reach disk; enforcement on the proxy request path is in progress.

## Repositories

| Repository | What it is |
| --- | --- |
| [`ctxra/ctxra`](https://github.com/ctxra/ctxra) | Rust proxy engine, benchmarks, CLI (`Apache-2.0`) |
| [`ctxra/ctxra-web`](https://github.com/ctxra/ctxra-web) | Nuxt 3 landing, demo console, handoff viewer & docs |

## Links

[`ctxra/ctxra`](https://github.com/ctxra/ctxra) · [`ctxra/ctxra-web`](https://github.com/ctxra/ctxra-web) · [Live demo](https://ctxra.github.io/ctxra-web/) · [Release v0.1.4](https://github.com/ctxra/ctxra/releases/tag/v0.1.4) · [Benchmarks](https://github.com/ctxra/ctxra/blob/main/BENCHMARKS.md) · [Quickstart](https://github.com/ctxra/ctxra/blob/main/docs/quickstart.md)

<sub>Not affiliated with Anthropic or OpenAI.</sub>
