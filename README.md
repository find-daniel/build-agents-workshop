# Build Agents Workshop

[![CI](https://github.com/find-daniel/build-agents-workshop/actions/workflows/ci.yml/badge.svg)](https://github.com/find-daniel/build-agents-workshop/actions/workflows/ci.yml)

A hands-on workshop series where you build AI agents **from scratch** with the Anthropic API — no frameworks, no SDKs, just `fetch` and a loop. The point is to demystify "agents": by the end you'll see that an agent is a small, understandable idea you can write yourself.

Each workshop is a self-contained ~60-minute code-along. Clone this repo once and work through them in order. This repo just gets you to the starting line — the walkthrough lives in the participant guide.

## Workshops

| # | Workshop | What you build |
|---|----------|----------------|
| **1** | [Build your first agent](workshop-1/) | A todo-list agent: one API call → your first tool → the agent loop. |
| **2** | [Multi-agent systems](workshop-2/) | An orchestrator that delegates to specialist sub-agents (implement → test → review). |

Each folder has its own `README.md` with setup and a link to the participant guide.

## Prerequisites

- **Node 20+** (`node -v`) — we use the built-in `fetch`.
- **An Anthropic API key** — your instructor shares one at the start of the workshop; afterward you can generate your own at <https://console.anthropic.com>.

## Quick start

```bash
git clone https://github.com/find-daniel/build-agents-workshop.git
cd build-agents-workshop/workshop-1   # or workshop-2
npm install
cp .env.example .env                  # paste your ANTHROPIC_API_KEY into .env
npm run check                         # should print: ✅ Anthropic API is reachable.
```

If `npm run check` fails, the error message tells you what to fix (key, header, model, rate limit). Get it passing **before** the session starts.

## Design decisions

- **No frameworks, no SDK.** Every call is a plain `fetch` to the Messages API, so you can see exactly what an agent sends and receives. The agent itself is a `while` loop: call the model, run any tool it asks for, feed the result back, stop when it stops asking.
- **Tools run against an in-memory file system** (`workshop-2/src/mockFiles.ts`). Nothing touches your disk, so the workshop runs anywhere and a mistaken tool call can't do damage.
- **Tool schemas come from Zod** in workshop 2 (`toJSONSchema`), so the input an agent is allowed to send is validated by the same definition the model sees.
- **One checkpoint file per step** (`src/checkpoints/`), so you can diff your work against a known-good state or jump back in if you fall behind.
- **CI checks that the starters compile** on Node 20 and 22 without an API key, so a broken starter is caught before a session, not during one.

- **Split work across specialist sub-agents** (implement → test → review). Each specialist starts with a fresh, focused context and only its own instructions, so the orchestrator's context stays small and each agent stays aligned to one job; the `[ctx]` log in workshop 2 shows the token count per agent turn. The same split is what lets independent sub-agents run in parallel for speed.

## Participant guides

- Workshop 1 — <https://agent-workshops.vercel.app/workshop-1>
- Workshop 2 — <https://agent-workshops.vercel.app/workshop-2>
