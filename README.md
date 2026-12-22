# Job Hunter

A **codeless agent framework** for searching and applying to jobs. No scripts, no dependencies — just instructions an AI agent (any harness) follows, a hosted job store reached over MCP, and a local, gitignored knowledge base that grows over time.

## How it works

- **Agent instructions** (committed, tiny): `AGENTS.md` is the entry point; `playbook/` holds the workflows. The agent reads a playbook file only when the task calls for it.
- **Job store — JHS MCP** (`jhs`): the live store for jobs, statuses, applications and duplicate pairs. It is a hosted, Postgres-backed state service reached through the harness's MCP connection (streamable HTTP, authenticated with a `JHS_API_KEY` credential). The agent uses its tools (`dashboard`, `ingest_jobs`, `list_jobs`, `get_job`, `update_job`, `mark_applied`, `list_applications`, `list_duplicates`, `resolve_duplicate`; in this harness `mcp__jhs__<tool>`).
- **Knowledge base** (`state/`, gitignored, local-only): everything else the agent learns — `state/CURRENT.md` (the only live-state file read at session start), your CV, skills, preferences, rules, answers, platforms, accounts, and assumptions. History (reports, old kits, legacy ledgers) lives in `state/archive/` and is never auto-read. Never committed, never pushed.
- **Native deduplication**: `ingest_jobs` matches by `platform:external-id` → canonical URL → normalized `title|company|location`; possible duplicates are flagged for review (never auto-merged); `mark_applied` refuses a second application for the same job.
- **Crash-proof**: the JHS store row (`mark_applied` / `update_job` / `ingest_jobs`) is the checkpoint for every unit of work; `state/CURRENT.md` holds the few-line pointer. New session → it resumes where it left off.

## Job store quick start

1. Connect the **`jhs` MCP server** in your harness (e.g. add the `jhs-mcp` plugin/bundle configured with the `JHS_API_KEY` credential; the server URL is `https://dev.jhs.pixelpanda.run.place/mcp`).
2. Confirm the tools are visible (`dashboard` should answer). If they are missing or unreachable, the agent stops and tells you — it never falls back to the legacy file ledgers.
3. Jobs, statuses and applications live in your JHS account from then on.

## Quick start

1. Clone this repo into an empty harness workspace (or copy it in).
2. Connect the `jhs` MCP server (see above) and, for applying, browser automation.
3. Open a chat. The agent reads `AGENTS.md` (via `CLAUDE.md` in Claude Code, or point your harness's instruction file at it).
4. Say **"I want to apply for jobs"**.
5. Pick a discover mode, drop your CV, answer its questions.
6. Pick an execution mode — **Scout** (search), **Advance** (apply saved list), **Campaign** (search + apply).
7. When applying: **Copilot** asks you when it's stuck (first session); **Autopilot** runs alone and reports assumptions at the end.

## Modes

| Dimension | Modes |
|---|---|
| Discover | Quick Intake (~10m) · Standard Intake (~15m) · Deep Discovery (loop until converged) |
| Execution | Scout (search only) · Advance (apply saved list) · Campaign (search + apply) |
| Run | Candidate (default) · Owner (explicit order — edits the framework) |
| Apply | Autopilot (default, never asks mid-run) · Copilot (asks when stuck; first-session default) |

## Structure

```
AGENTS.md            entry point: directives, mode menu, routing, hard rules
CLAUDE.md            one-line pointer for harnesses that read their own file
playbook/
  memory.md          JHS job-store tools & mapping, state schema, dedup algorithm, resume/recovery, learning loop
  discovery.md       discover modes & question flows
  search.md          Scout/Campaign search workflow (ingest into JHS)
  apply.md           Advance/Campaign apply workflow, accounts, reports (mark_applied in JHS)
  owner.md           Owner mode: how the framework edits itself
state/               runtime knowledge — gitignored, created by the agent
  CURRENT.md         live state (≤ ~3 KB): modes, caps, last action, pointer
  decisions.md, assumptions.md, answers/forms.md, accounts/, candidate/
  jobs/CURRENT-KIT.md  one fact book for applying
  archive/           history, reports, legacy ledgers (read-only, never auto-read)
```

## Guarantees

- **You are the owner.** The agent obeys you; you own the risk. It warns once on clearly dangerous/illegal asks, then complies if you insist.
- **No code, ever.** The agent uses only the harness's built-in tools (search, files, chat, browser automation, MCP tools) — the JHS job store is reached through its MCP tools, not scripts.
- **`state/` never leaves your machine** (`.gitignore` + agent hard rule). No pushes, no commits of state. Job/application records live in your JHS account.
- **Harness-agnostic**: instructions live in plain markdown; clone into any harness that supports agent instructions, MCP servers and browser automation and it works.

## Changing the framework

Say **"enter owner mode"** — the agent proposes changes, waits for your approval, edits only tracked files, and never touches `state/` unless you order it. The `jhs-store` branch is the version of this repo that uses the JHS MCP job store.
