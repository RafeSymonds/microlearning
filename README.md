# 90-Day AI Agents Learning System

A personal micro-learning system that an AI coding agent guides me through, one day at a time. ~10 minutes per weekday, longer on Sundays. The curriculum is in `plan/agents-90-day-plan.md`. The coach reads the rest of this directory to know how to work with me.

## Quickstart

```bash
# 1. Drop this directory somewhere persistent
mv learning ~/learning
cd ~/learning

# 2. Set up env
cp .env.example .env
# edit .env to match your paths

# 3. Initialize state (only first time)
cp state/progress.example.json state/progress.json

# 4. Start a session — open this directory in Claude Code (or your agent of choice)
cd ~/learning
claude
# then: "let's do today"
```

The agent reads `AGENTS.md` (universal) and `CLAUDE.md` (Claude-specific overrides), figures out the current day from `state/progress.json`, pulls the day's lesson from `plan/agents-90-day-plan.md`, runs the session, and writes my response to `journal/day-NNN.md`.

## What's in this directory

| File | Purpose |
|---|---|
| `README.md` | This file. Project orientation. |
| `AGENTS.md` | How any agent should run a learning session with me. |
| `CLAUDE.md` | Claude-specific overrides to AGENTS.md. |
| `DESIGN.md` | The *why* behind the curriculum and the coach design. |
| `SPEC.md` | File formats, session protocol, state schema. |
| `ROADMAP.md` | The six phases with exit criteria. |
| `CONTRIBUTING.md` | How I (the human) modify the curriculum over time. |
| `.env.example` | Configuration template. |
| `plan/agents-90-day-plan.md` | The actual day-by-day curriculum. |
| `state/progress.json` | Current day, completion log. |
| `journal/day-NNN.md` | My writing for each session. One per day. |

## How a session works

1. I open the directory in an agent (Claude Code, Cursor, etc.).
2. I say "let's go" or "today" or similar.
3. Agent reads state, finds today's day, reads that day's entry from the plan.
4. Agent tells me the topic and resource in 2-3 lines. Then waits.
5. I go read the resource (or do the build, or write the synthesis).
6. I come back. Agent runs the lock-in exercise. If my answer is shallow, it pushes back.
7. Agent writes the result to `journal/day-NNN.md` and updates `state/progress.json`.
8. Session ends.

Total time most days: 5-15 minutes. Sundays: 20-30 minutes. Build days: ~90 minutes (and the agent steps out unless I ask for help).

## Conventions

- **Days are numbered, not dated.** `day-001`, `day-007`, `day-090`. The plan doesn't care what calendar day it is — only what learning day.
- **Streak doesn't matter.** Missing days is fine. The coach won't moralize. Just resume.
- **Completion ≠ comprehension.** Box-ticking is showing up. The lock-in response is the real signal.
- **The plan is mine.** I edit it freely via `CONTRIBUTING.md`. The agent doesn't.

## When this is "done"

Day 90 is not the end. It's a checkpoint. The README at the end of the plan describes post-90 practice.

If I want to restart with a different focus (e.g., "60 days deep on evals") I fork this directory and edit the plan.
