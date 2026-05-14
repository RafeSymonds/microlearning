# Micro-Learning

A template for daily learning projects coached by an AI agent. ~10 minutes per weekday. The agent fetches the day's resource, presents the actual prose right in chat, runs a small exercise, and logs everything to a journal. You just read and think.

Drop in any curriculum. The system runs the same.

## What "micro-learning" means here

- **Daily, not weekly.** Ten 10-minute slots beat one 60-minute slot you'll skip.
- **One resource per day.** Not a survey of five things. One canonical source.
- **Inline reading.** The agent fetches the resource and presents the prose in the chat — no tabs, no PDFs, no hunting for URLs.
- **A small exercise per day.** A sentence, a sketch, a list. Reading without active recall is mostly forgetting.
- **Honest pushback.** When your answer is shallow, the coach says so. One pass, no grinding.
- **A journal that compounds.** Every day's reading + your response gets saved to `journal/day-NNN.md`. By the end you have a personal textbook of what you actually learned, not what you scrolled past.

## What this is good for

Anywhere daily consistency + active recall beats sporadic deep dives. Some examples:

- Technical depth (AI agents, distributed systems, a new language)
- Domain onboarding (a new industry, a regulatory landscape, a research area)
- Writing practice (daily prompts, style studies)
- A book, broken into one section per day
- Re-reading classics with structured engagement

Where it's *not* a fit: skills that need real-world practice over content consumption (sports, instruments, public speaking). You can use this for the theory layer of those, but it doesn't replace the practice.

## Directory layout

```
.
├── README.md           ← you are here
├── AGENTS.md           ← instructions for the coach agent
├── CLAUDE.md           ← Claude-specific overrides (very short)
├── plan/
│   └── <topic>-plan.md ← the curriculum (one file)
├── state/
│   └── progress.json   ← your progress (created on first run)
└── journal/
    └── day-NNN.md      ← your writing, one per session
```

Use one directory per topic. For multiple micro-learning projects, fork this structure into separate directories:

```
~/learning/
├── agents/      ← one project
├── writing/     ← another
└── spanish/     ← another
```

Each directory is self-contained. The `AGENTS.md`, `CLAUDE.md`, and `README.md` files are identical across them. Only `plan/` differs.

## Quickstart

```bash
# 1. Fork this template into a directory for your topic
cp -r learning ~/learning/<topic>
cd ~/learning/<topic>

# 2. Put your plan file in plan/
# (replace the existing one or write your own — see the plan format below)

# 3. Open in your AI agent of choice
claude   # or cursor ., or your editor's agent

# 4. Start a session
"let's do today"
```

On first run the agent creates `state/progress.json` and starts at Day 1. After that, "today" picks up where you left off.

If you don't have a coding agent set up, you can run the system manually:

1. Open the plan file, find your day
2. Search for the resource, read it
3. Write your lock-in response in `journal/day-NNN.md`
4. Track progress however you like

The agent removes friction; the system stands alone.

## Writing your own plan

A plan file is a markdown document where each day is a numbered block with three elements: a topic, a resource, and an exercise. The agent looks for these and runs each day in turn.

Minimal day format:

```markdown
- [ ] **Day N — [Theme]**
  Read: [Resource — author/title, no URL needed]
  Why: [One-sentence motivation, optional]
  Lock it in: [The exercise — one sentence to write, one thing to sketch, etc.]
```

The agent will find the resource on the web. The "lock it in" prompt is what gets run as the exercise at the end of the session.

### Special day types (optional)

If your plan uses these, mark them in the header. The agent handles each differently:

- **Synthesis days** (`🟢 SYNTHESIS` or just `SYNTHESIS` in the header) — no resource fetched; you write in your own words; the agent gives targeted feedback. Typically every 7th day.
- **Build days** (`🔨 BUILD` or `BUILD` in the header) — the spec is in the body; the agent steps out and lets you work; runs a 5-min debrief when you return.

If your plan doesn't use these, every day runs as a regular session.

### Plan design principles (recommended, not enforced)

These are what makes the system actually work, based on the original AI agents curriculum. Borrow what fits:

1. **One concept per day.** Don't try to cover three things. If a topic is bigger than ~10 minutes, split it across days.
2. **Theme weeks.** Each day should build on the previous one. Day 47 lands on top of Day 46 while it's fresh.
3. **Phase the plan.** Group weeks into broader phases with a clear arc (foundations → applications → frontier, or whatever fits the topic). This isn't visible to the runtime but helps you when designing.
4. **Sundays are different.** Build a synthesis day into every seventh slot. The act of *writing* about the week is where the learning actually consolidates.
5. **Periodic build/practice days.** Every 2-3 weeks, replace a reading day with a hands-on application of what's accumulated. Calories without exercise produce nothing.
6. **Sequence ruthlessly.** Topic A before B because B requires A. Don't shuffle for variety.
7. **Curate hard.** One canonical source per day. Don't list three alternatives. Decisiveness is the value-add.

## Customization

The plan is yours. Common modifications:

- **Different length.** 30 / 60 / 90 / 180 days. Just edit the plan file.
- **Different cadence.** Five days a week instead of seven, by marking weekend days as rest.
- **Different time budget.** Swap longer resources in or out depending on the daily target.
- **Different focus.** Forking another plan and changing the topic is the fastest way to start.

The agent operates on whatever plan you give it. It doesn't validate the topic, the length, or the design choices.

## Status

Personal project, opinionated, no support. Fork and remix freely. The only thing I won't change on request is the `AGENTS.md` design — it's calibrated to push back on shallow learning, and softening it would defeat the point.

## Credits

The pattern borrows from spaced-repetition pedagogy, the "atomic habits" framing of small daily commitments, and the standard observation that retrieval beats re-reading for memory consolidation. The agent-as-coach setup builds on the now-common practice of using AI coding assistants as structured discipline mechanisms rather than just code generators.
