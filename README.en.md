# Token-Efficient Agent Workflow: Orchestrator + Local Executor + Web AI

English | [中文](README.md)

> All content is anonymized: no accounts, credentials, or private data. Case numbers come from real run logs.

A personal AI collaboration workflow proven on real projects: an **orchestrator agent** that decides and verifies, a **self-hosted executor agent** (e.g. Hermes) running on your own server/NAS that touches local files and services, and **web AI products** (subscription-based ChatGPT/Gemini etc.) that absorb bulk judgment work. The three exchange structured files through Google Drive (or any file-sync channel).

The goal is not to pile up agents. It is: **every kind of work consumes the cheapest quota that can do it, and every step is verifiable and reversible.**

## Why this division of labor

- **Orchestrator agent** (cloud, token-metered or quota-limited): good at planning, adjudication, and communication, but its quota is expensive — wrong tool for reasoning over thousands of items one by one.
- **Executor agent** (self-hosted on a VPS/NAS): can read/write local files, run scripts, and call internal services; its model quota is also finite, and long tasks tend to interrupt.
- **Web AI** (subscription): comparatively generous quota and large context, ideal for swallowing a big list and doing batch classification/judgment in one conversation; but it cannot see your local files, and its output must not be trusted directly.

Combined by "whoever is cheapest does the work, whoever can verify does the adjudicating," a real case: repairing an audiobook library of 2,456 works and ~8,000 short pieces, where nearly all judgment was done by web AI, and orchestrator/executor effort went only to scripts, verification, and writing results to disk.

## Four roles (split by capability, not persona)

| Role | Does | Does not |
|---|---|---|
| Human (owner) | Sets goals and rules, draws authorization boundaries, adjudicates disagreements, accepts results, decides how quota is spent and when to stop | Item-by-item operation; accompanying agents through trial and error |
| Orchestrator | Turns intent into briefs, dispatches work, verifies results, summarizes options, reports to the human | Processing bulk items one by one; executing on hearsay; deciding for the human |
| Executor (self-hosted agent) | Runs deterministic scripts, reads/writes local files, resumes from checkpoints, keeps accounts | Changing rules on its own; final adjudication |
| Web AI | Batch classification/matching/judgment over large lists, outputs structured feedback files | Executing directly; being treated as a source of truth |

### The human's responsibilities (most often omitted, actually most critical)

In this workflow the human is not a bystander and not an operator, but the **decision-maker**:

- **Goals and rules**: what to do, to what standard, what counts as correct. Vague rules get filled in by the model generating "plausible-sounding text."
- **Authorization boundaries**: what agents may do directly (read files, run scripts, edit branch code) vs. what needs asking first (delete data, message other people, spend money, publish publicly, change credentials). Boundaries go in the brief, not left to agent discretion.
- **Adjudicating disagreements**: when two AIs conflict, feedback doesn't match data, or a trade-off must be made, the human decides. The biggest weakness of models is that they don't decide — they list options, weigh pros and cons, and conclude "it depends." Without human adjudication, the process spins at every disagreement, burning tokens.
- **Acceptance**: results are judged by actual use (does the client work, is the dashboard usable), not by agent self-reports. An agent saying "done" is a pending-acceptance state.
- **Quota decisions**: which quota funds which work, whether a long task starts, how far it runs. Only the human sees the full picture of quota windows (5-hour window, weekly window, reset times).
- **Stopping and redirecting**: when the direction is wrong, stop early. Agents will not volunteer that the task itself is pointless.

Correspondingly, the orchestrator's job is to minimize the human's decision cost: options prepared, evidence assembled, one question at a time, one-tap answers where possible. Every human intervention should be a decision, not information supply or accompaniment.

Experience: giving one model a fleet of role names ("scout / research / build / test") taking turns speaking is mostly fake division of labor — no new information, no verification relationship, just arguing with itself and burning tokens. Real division requires genuinely different capability boundaries: different machines, different tool permissions, different context. Adjudication always stays with the human; agents prepare evidence and finish work.

## Standard process (batch tasks)

1. **Script-generated inventory**: deterministic scripts scan the current state into a structured list (CSV/JSON/Markdown table), each item with a unique ID. Whatever rules can decide, scripts decide; only genuinely ambiguous items go to an LLM.
2. **Write the brief**: one file stating background, rules, judgment criteria, output format, and prohibitions. The brief is the single source of truth shared by all parties. See `templates/brief-template.md`.
3. **Deliver via file channel**: inventory + brief go up to Google Drive (or a sync folder); web AI processes them in one conversation. Require a **downloadable feedback file** (structured format in `templates/feedback-format.md`), not just a chat reply.
4. **Download feedback, verify locally**: orchestrator/executor cross-check feedback against real data with scripts (IDs exist, counts align, spot-check against source). Browser-relayed summaries of web AI conclusions are unreliable — in practice they have repeatedly flipped "keep/delete." **Execution follows only the feedback file downloaded locally.**
5. **Surface disagreements for adjudication**: items where two AIs conflict or feedback doesn't match data are not executed automatically; they go on a list for the human.
6. **Executor writes results**: backup first, batch execution, checkpoint files recording progress, post-execution script verification of actual effect (never blindly resend — a request may time out after the server already completed it).
7. **Keep accounts**: per batch, record which model, how many calls, what result. Quota management runs on ledgers, not vibes.

## Concrete token-saving techniques

- **Deterministic scripts first**: scanning, comparing, deduping, formatting, executing — all scripted; LLMs only make ambiguous judgments.
- **Cache and reuse inventories**: directory listings and API results persist to disk; never re-fetch or make the model re-read.
- **Send once, in full**: inventories go to executor/web AI as one batch, not item-by-item chat; one fresh session per batch to avoid context bloat.
- **Briefs instead of conversation**: rules live in a file referenced repeatedly, not re-explained across turns.
- **Cheap quota does rough work**: subscription web AI and quota about to reset (e.g. before a weekly Codex reset) run bulk/long tasks; expensive quota only adjudicates and verifies.
- **Local compute as backstop**: heavy computation (backtests, transcoding, bulk analysis) runs on self-hosted machines or bundled cloud compute (e.g. Colab), not LLM tokens.

## Measured long-task performance (real data, anonymized)

Token counts come from executor usage logs (including cache reads; actual billing follows each provider).

### Case 1: Bulk directory repair (web AI carries judgment)

- Scale: 2,456 works + 7,947 short pieces across 17 categories, each needing version/归类/completeness judgment.
- Division: scripts generated inventories and candidate sets → web AI judged in one conversation and output a feedback file → orchestrator cross-verified against actual filenames → executor copied/deleted on disk.
- Result: judgment consumed almost no orchestrator/executor quota; disagreements (two web AIs opposed) were a small minority, adjudicated by the human in one pass.
- Contrast: orchestrator reasoning item-by-item over ~10,000 entries would cost orders of magnitude more, with higher error rates in long context.

### Case 2: Self-hosted dashboard optimization (overnight task compressed to minutes)

- Task: research 9 comparable open-source projects, land worthwhile improvements in code, run the full test suite, write a report.
- Cost: executor 21 API calls, ~556k tokens (~506k cache reads), ~4.5 minutes actual runtime.
- Output: 2 commits on an isolated branch (data guardrails, disclosure query tool), 198 tests passing, report on disk pending acceptance; next day the orchestrator independently re-ran tests, then the human approved merging.
- Quota impact: the 5-hour window still had 29% remaining afterward; other services sharing the quota were unaffected.

### Case 3: New feature development (dispatch–verify–accept loop)

- Task: add a data-analysis panel to a dashboard (read-only backend API + computation module + frontend dual chart + tests).
- Cost: executor 13 calls, ~310k tokens, ~10 minutes.
- Output: 205 tests passing; orchestrator independently verified API and diff; human acceptance on the real screen led to layout changes (vertical structure, linked zoom), merged after two iterations.
- Point: the human intervened exactly three times — choose approach, accept, adjust layout — each time deciding, never accompanying.

### Case 4: Heavy compute offload (compute doesn't burn tokens)

- Task: full-market 5,153 stocks, 10 years of daily bars, parameter grid + group statistics + matched controls + block-bootstrap confidence intervals.
- Cost: ~0.31 units of bundled cloud compute; the LLM only wrote scripts and interpreted results.
- Point: whatever a script can compute, never make a model "think" it; large-sample validation mostly costs compute, and compute is often idle anyway.

### Common patterns

- The bulk of long-task tokens is context re-reading; with cache hits, real cost is far below the headline number. Brief files + fresh sessions per batch are the key cost controls.
- Task duration is mostly tool execution and waiting; model call count (dozens) is the true quota meter.
- Checkpoint design (branches, per-change commits, reports on disk) makes quota interruption a pause, not a restart.

## Pitfalls

- Web AI conclusions relayed through a browser get distorted; always verify against the feedback file itself.
- Executor agents interrupt on long tasks: split batches, checkpoint to disk, fresh session per batch. For bulk deletion, prepare a reversible route first; don't assume the agent's safety approval will allow it.
- Request timeout ≠ not executed: verify actual effect before retrying.
- An agent refusing "relayed authorization" for rule changes/credential operations is a feature: the human orders those in the agent's own channel; the orchestrator only guides and verifies.
- Temporary system-setting changes (anti-sleep, disabling lock screen) must ship with their restore commands and a pending-restore note, or temporary measures become permanent settings.
- Local reproduction passing ≠ usable on the user's client: before delivering config/link results, verify the artifact itself (fields complete, conversion preserves them); the real client test is the verdict.

## Repository structure

```
.
├── README.md                  # Chinese version
├── README.en.md               # This file
├── templates/
│   ├── brief-template.md      # Task brief template for executor / web AI
│   └── feedback-format.md     # Web AI feedback file format
└── examples/
    └── case-study.md          # Anonymized case: bulk directory repair end to end
```

## Fit and non-fit

Fits: personal self-hosting, single decision-maker, bulk file/data processing, research tasks, quota-sensitive long-term projects.
Does not fit: real-time/high-concurrency production systems, multi-person collaboration processes, sensitive-data handling that cannot persist intermediate files.
