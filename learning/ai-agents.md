# 90-Day AI Agents Micro Learning Plan

> *"1% better every day."* A small, daily, reading-first curriculum that takes you from LLM mental model to shipping production agents. Roughly 10 minutes per weekday, 20–30 minutes on Sundays for synthesis.

## How to use this

- **Open it daily.** Tick the box. That's the whole habit.
- **Don't skip ahead.** Each week builds on the last. The order matters more than the speed.
- **Sundays are different.** You write something — even one paragraph — in your own words. This is where the learning actually sticks.
- **Build days override reading.** Roughly every 3rd week you'll see a `🔨 BUILD` day. Skip the article that day; ship the thing instead.
- **Falling behind is fine.** If you miss 3 days, don't try to catch up. Just resume. The streak isn't the point — the compounding is.

## Resource shorthand

Throughout the plan I reference:
- **Anthropic Cookbook** = github.com/anthropics/anthropic-cookbook
- **Anthropic Prompt Eng Tutorial** = github.com/anthropics/courses/tree/master/prompt_engineering_interactive_tutorial
- **HF Agents Course** = huggingface.co/learn/agents-course
- **Lilian Weng — Agents post** = lilianweng.github.io/posts/2023-06-23-agent
- **Anthropic — Building Effective Agents** = anthropic.com/research/building-effective-agents
- **MCP spec** = modelcontextprotocol.io
- **AGENTS.md spec** = agents.md

---

## Phase 1 — Substrate (Weeks 1–2)

You can't build on what you don't understand. Two weeks getting LLM intuition unshakably right.

### Week 1 — How LLMs actually work

- [ ] **Day 1 — What is an LLM, mechanically?**
  Read: Karpathy, *Intro to Large Language Models* (YouTube, 1hr — skim the transcript if pressed).
  Why: The mental model of "very good next-token predictor with vibes" beats 90% of takes.
  Lock it in: Write one sentence: "An LLM is fundamentally a ____."

- [ ] **Day 2 — Tokens**
  Read: OpenAI tokenizer playground (platform.openai.com/tokenizer) — paste 5 things, watch them split.
  Why: Tokens are the unit cost, the unit of context, and the source of half the weird bugs.
  Lock it in: Tokenize your name and the word "strawberry." Note the surprises.

- [ ] **Day 3 — The context window**
  Read: Anthropic docs page on context windows + long-context use.
  Why: Every prompt failure is a context-shape failure in disguise.
  Lock it in: Write down what's in *your* context window right now in a Claude conversation.

- [ ] **Day 4 — Sampling: temperature, top-p, top-k**
  Read: Any 5-min "decoding strategies" explainer (HF blog post on text generation works).
  Why: The same model, same prompt, different sampling = different product.
  Lock it in: Set temp to 0 and to 1 for the same prompt. Note the spread.

- [ ] **Day 5 — Why LLMs hallucinate**
  Read: Simon Willison, "Hallucinations in code are the least dangerous form of LLM mistakes" (March 2025).
  Why: Distinguish "wrong" from "confidently wrong" — most agent failure modes hide here.
  Lock it in: Catalog one hallucination you've personally seen and what triggered it.

- [ ] **Day 6 — System vs. user prompts; the role hierarchy**
  Read: Anthropic docs — "System prompts" page.
  Why: Where you put an instruction changes whether it's followed.
  Lock it in: Move one instruction from user → system in something you use. Note the difference.

- [ ] **Day 7 🟢 SYNTHESIS — Your one-page LLM mental model**
  Do: Write 1 page (no more) covering: what an LLM is, what a token is, what a context window is, why temperature matters, why they hallucinate. No looking things up.
  Why: If you can't write it, you don't know it.

### Week 2 — Prompting as a craft

- [ ] **Day 8 — Zero-shot vs few-shot**
  Read: Anthropic Prompt Eng Tutorial, Chapter 1.
  Why: The cheapest performance gain in LLM work is two good examples.
  Lock it in: Add 2 examples to a prompt you already use. Compare.

- [ ] **Day 9 — Chain-of-thought**
  Read: The original CoT paper abstract + intro (Wei et al., 2022) — just the first 2 pages.
  Why: "Think step by step" is unreasonably effective and underused on hard tasks.
  Lock it in: Add CoT to a prompt that's been giving you wrong answers.

- [ ] **Day 10 — Role and persona prompting**
  Read: Anthropic Prompt Eng Tutorial, Chapter 3.
  Why: Roles aren't theater — they activate latent patterns in the model.
  Lock it in: Rewrite a prompt with a sharper, more specific role.

- [ ] **Day 11 — Structured outputs (JSON)**
  Read: Anthropic / OpenAI docs page on structured outputs / JSON mode.
  Why: Regex-parsing LLM responses is how production breaks at 3am.
  Lock it in: Pick a prompt that returns prose; redesign it to return JSON with a schema.

- [ ] **Day 12 — XML tags and delimiters**
  Read: Anthropic docs — "Use XML tags to structure your prompts."
  Why: Claude was post-trained on XML-shaped prompts. Other models like delimiters too.
  Lock it in: Convert one prompt to use `<context>...</context>` style tags.

- [ ] **Day 13 — Anti-patterns: when prompting won't save you**
  Read: Eugene Yan, "Prompting fundamentals and how to apply them effectively."
  Why: Some failures are RAG problems, some are eval problems. Knowing which is half the battle.
  Lock it in: Identify one prompt in your life that's *actually* a retrieval problem.

- [ ] **Day 14 🟢 SYNTHESIS — Rewrite your most-used prompt**
  Do: Take one prompt you use weekly. Apply everything from this week — CoT, examples, role, structured output, XML tags. Compare to the old version side by side.

---

## Phase 2 — Tools and the agent loop (Weeks 3–4)

The moment an LLM can call a tool, it's an agent. This is the foundation.

### Week 3 — Tool use / function calling

- [ ] **Day 15 — Function calling, demystified**
  Read: Anthropic docs — "Tool use" overview, or OpenAI's function calling guide.
  Why: It looks magical, but it's just constrained generation + your code.
  Lock it in: Sketch the JSON the model returns when "calling" a tool. (It's just JSON.)

- [ ] **Day 16 — Tool descriptions are prompts**
  Read: Anthropic's "How to write effective tool descriptions."
  Why: A bad description is why your agent doesn't know which tool to use.
  Lock it in: Look at a tool description you've written. Would a junior dev know when to use it?

- [ ] **Day 17 — One-tool agents**
  Read: Anthropic Cookbook — `tool_use/` directory, the simplest example.
  Why: Start here. A single calculator tool. Nothing more.
  Lock it in: Trace, by hand on paper, the loop: user → model → tool call → tool result → model → answer.

- [ ] **Day 18 — Multi-tool routing**
  Read: Same cookbook directory, the multi-tool example.
  Why: With 5 tools, the model must *choose*. This is the first whiff of "reasoning."
  Lock it in: Add a 2nd tool to your one-tool agent (or sketch one).

- [ ] **Day 19 — Errors, retries, and tool failure modes**
  Read: Any LangChain or LlamaIndex doc page on tool error handling.
  Why: Production-grade agents are 80% error handling.
  Lock it in: List 3 ways a tool call can go wrong. Plan a response for each.

- [ ] **Day 20 — Parallel tool calls**
  Read: Anthropic docs — "Parallel tool use."
  Why: Sequential agents are slow and expensive. Parallel where possible is free latency.
  Lock it in: Find a workflow you'd parallelize.

- [ ] **Day 21 🟢 SYNTHESIS — Diagram an agent loop**
  Do: On paper or in Excalidraw: draw the agent loop with labels for every arrow and box. Include the model, the tools, the message history, the termination check.

### Week 4 — ReAct from scratch

- [ ] **Day 22 — The ReAct paper**
  Read: ReAct paper abstract + introduction (Yao et al., 2022) — pages 1–3 only.
  Why: The pattern under most modern agents. Read the source, not the explainers.
  Lock it in: Write the ReAct loop in 5 words: "_____, _____, _____, _____, _____."

- [ ] **Day 23 — Thought → Action → Observation**
  Read: IBM's "What is a ReAct Agent?" (good visual).
  Why: Each step has a different cost and failure mode. Knowing them saves debug time.
  Lock it in: Trace through a 3-step ReAct trajectory for a hypothetical task.

- [ ] **Day 24 — Termination conditions**
  Read: Any post on `max_iterations` and "the agent is stuck" patterns.
  Why: Unbounded loops are the single most expensive bug in agent code.
  Lock it in: Decide your default `max_iterations` and write down why.

- [ ] **Day 25 — Read LangGraph's ReAct source**
  Read: github.com/langchain-ai/langgraph — find the prebuilt ReAct agent and read it (~150 lines).
  Why: It's less magic than you think. Reading working code beats 10 blog posts.
  Lock it in: Note one thing that surprised you.

- [ ] **Day 26 — Read smolagents source**
  Read: github.com/huggingface/smolagents — the core agent file (~1000 LOC total framework).
  Why: HF deliberately built it to be readable end-to-end.
  Lock it in: Compare its loop to LangGraph's. What did each choose differently?

- [ ] **Day 27 🔨 BUILD — A ReAct agent in plain Python**
  Do: ~100 lines. Anthropic or OpenAI SDK, no framework. Two tools: web search and calculator. Get it to answer "What's the population of Detroit divided by the population of Ann Arbor?"
  Why: Until you've done it from scratch, every framework is opaque magic.

- [ ] **Day 28 🟢 SYNTHESIS — Write up your ReAct build**
  Do: 1 page. What surprised you, what was harder than expected, what you'd change. Save this. You'll re-read it in Week 13.

---

## Phase 3 — Knowledge and Memory (Weeks 5–7)

Agents that only know what's in the prompt are toys. Agents that retrieve, remember, and consolidate are products.

### Week 5 — RAG fundamentals

- [ ] **Day 29 — Embeddings**
  Read: OpenAI's "Embeddings" guide intro.
  Why: Embeddings are how an agent *finds* things. Vector math is the core.
  Lock it in: Embed two similar sentences and two different ones; eyeball cosine similarity.

- [ ] **Day 30 — Vector databases**
  Read: Pinecone learning center, "What is a vector database?"
  Why: Most agents end up using one. Knowing the trade-offs (HNSW, IVF) matters.
  Lock it in: Pick one (pgvector, Chroma, Qdrant) you'd start with and why.

- [ ] **Day 31 — Chunking strategies**
  Read: LlamaIndex or LangChain docs on text splitters.
  Why: Bad chunking is the #1 reason RAG retrieves nonsense.
  Lock it in: Chunk a document by sentence, by paragraph, by semantic split. Notice the difference.

- [ ] **Day 32 — The naive RAG pipeline**
  Read: Any "RAG in 50 lines" tutorial.
  Why: Naive RAG is the baseline you must beat — and often, naive is enough.
  Lock it in: Draw the pipeline: docs → chunk → embed → store → query → embed → retrieve → augment → generate.

- [ ] **Day 33 — When RAG fails**
  Read: Eugene Yan, "Patterns for building LLM-based systems" — the RAG sections.
  Why: Retrieval errors, irrelevant chunks, lost-in-the-middle. Real failure modes.
  Lock it in: List 3 failure modes RAG won't catch even when retrieval is perfect.

- [ ] **Day 34 — Re-ranking**
  Read: Cohere's re-ranker docs, or a re-ranking explainer.
  Why: A cheap second pass dramatically improves which chunks the LLM actually sees.
  Lock it in: Sketch where in the pipeline a re-ranker fits.

- [ ] **Day 35 🟢 SYNTHESIS — Design a RAG pipeline for your own docs**
  Do: Pick a real corpus you have (research papers, your notes, internal docs). Design the pipeline end-to-end on paper.

### Week 6 — Agentic RAG

- [ ] **Day 36 — Why agentic RAG?**
  Read: Weaviate, "What is Agentic RAG?"
  Why: One-shot retrieval is brittle. Letting the agent decide *when* and *what* to retrieve is robust.
  Lock it in: What does naive RAG fail at that agentic RAG fixes?

- [ ] **Day 37 — Query routing**
  Read: LangChain or LlamaIndex docs on router queries.
  Why: With multiple data sources, the agent must choose where to look first.
  Lock it in: Sketch a router for 3 data sources you'd actually use.

- [ ] **Day 38 — Multi-hop retrieval**
  Read: Any blog explainer on multi-hop QA (HotpotQA is the canonical benchmark).
  Why: Real questions often need information from 2+ documents combined.
  Lock it in: Find a question in your own work that requires multi-hop.

- [ ] **Day 39 — HyDE (Hypothetical Document Embeddings)**
  Read: A short explainer on HyDE.
  Why: Sometimes you should embed a *hypothetical answer*, not the question.
  Lock it in: Write one query that's so short HyDE would help it.

- [ ] **Day 40 — Self-querying retrievers**
  Read: LangChain self-querying retriever docs.
  Why: Letting the LLM write its own metadata filter is a small superpower.
  Lock it in: Identify a corpus where metadata filters would help retrieval.

- [ ] **Day 41 🔨 BUILD — Chat-with-your-docs**
  Do: Pick a folder of PDFs or markdown you actually use. Build a CLI or small UI to chat over it. Don't ship — just make it work end to end. ~2 hours.

- [ ] **Day 42 🟢 SYNTHESIS — What did your RAG miss?**
  Do: Ask your Day 41 build 5 hard questions about its corpus. Where did it fail? Write down each failure and why.

### Week 7 — Memory

- [ ] **Day 43 — Short-term vs long-term memory**
  Read: Lilian Weng's agents post — the memory section.
  Why: These are different problems with different solutions, often conflated.
  Lock it in: For each, write down what's stored, where, and for how long.

- [ ] **Day 44 — Episodic vs semantic memory**
  Read: Any explainer on the cognitive-science distinction in agent context.
  Why: "What happened in session 14" vs "the user prefers concise replies" — same word, different mechanism.
  Lock it in: For your favorite chat product, guess what's episodic vs semantic.

- [ ] **Day 45 — Memory consolidation**
  Read: Anthropic's blog or any post on memory summarization.
  Why: You can't keep every turn forever. What survives, and how, determines agent feel.
  Lock it in: List 3 consolidation strategies (summarize, score-and-keep, forget after N).

- [ ] **Day 46 — MemGPT / virtual memory**
  Read: MemGPT paper abstract + intro (Packer et al.).
  Why: Treats the context window like RAM and uses a hierarchy. Influential idea.
  Lock it in: Note one design choice you'd borrow.

- [ ] **Day 47 — Knowledge graph memory**
  Read: Zep or mem0 docs on KG-based memory.
  Why: For some agents (long-running, multi-user), entities and relations beat vectors.
  Lock it in: For a hypothetical personal assistant, sketch 3 entities and 5 relations.

- [ ] **Day 48 — Memory leaks (the agent kind)**
  Read: Any postmortem about an agent that "remembered" the wrong thing.
  Why: Memory bugs are user-facing trust bugs.
  Lock it in: Name one thing your agent should *never* remember.

- [ ] **Day 49 🟢 SYNTHESIS — Memory design for one agent**
  Do: Pick a real agent idea. Write 1 page: what's short-term, what's long-term, what consolidates, what's forgotten, where it all lives.

---

## Phase 4 — Architecture (Weeks 8–9)

You know the loop, you know retrieval, you know memory. Now: how to combine them.

### Week 8 — Agent architectures

- [ ] **Day 50 — Workflows vs agents**
  Read: Anthropic, "Building Effective Agents" — the workflow vs agent section.
  Why: Most "agent" projects should be workflows. Knowing when is the senior move.
  Lock it in: Pick a current task. Workflow or agent? Defend the choice.

- [ ] **Day 51 — Plan-and-Execute**
  Read: LangGraph docs on Plan-and-Execute agents.
  Why: ReAct decides one step at a time. P&E plans ahead. Different cost/reliability trade-off.
  Lock it in: For what kind of task is planning ahead worth it?

- [ ] **Day 52 — Reflection**
  Read: Any explainer on reflection / self-critique loops.
  Why: Have the agent grade its own output before returning it. Huge quality lift on writing tasks.
  Lock it in: Where in your last LLM workflow would reflection have caught an error?

- [ ] **Day 53 — Reflexion**
  Read: Reflexion paper abstract + intro (Shinn et al.).
  Why: Reflection across attempts, with verbal feedback. The agent gets better within a session.
  Lock it in: Note the difference between Reflection and Reflexion in one line.

- [ ] **Day 54 — Tree of Thoughts**
  Read: Tree of Thoughts paper abstract.
  Why: Search over reasoning paths, not just one. Expensive but powerful on hard problems.
  Lock it in: List one problem where you'd pay 10x compute for ToT.

- [ ] **Day 55 — The "autonomy slider"**
  Read: Anthropic — Building Effective Agents (re-read, with new eyes).
  Why: All these patterns sit on a continuum from "scripted" to "fully autonomous."
  Lock it in: Place each pattern you've learned on the slider.

- [ ] **Day 56 🟢 SYNTHESIS — Architecture sketch**
  Do: Pick your favorite agent idea. Sketch its architecture using *only* the patterns from this week. Defend each choice in one sentence.

### Week 9 — Multi-agent systems

- [ ] **Day 57 — Should this be multi-agent?**
  Read: Anthropic, "Building Multi-agent Research System" post-mortem / lessons.
  Why: Multi-agent is fashionable and usually unnecessary. Know when it's actually right.
  Lock it in: Write the 3 questions you'd ask before going multi-agent.

- [ ] **Day 58 — Supervisor pattern**
  Read: LangGraph supervisor tutorial.
  Why: A coordinator + specialists is the most common useful multi-agent shape.
  Lock it in: Name 3 specialists and a coordinator for a problem you care about.

- [ ] **Day 59 — Hierarchical agents**
  Read: Any post on hierarchical / nested agent systems.
  Why: When supervisors need supervisors. Rare but real.
  Lock it in: When would 2 layers be worth the complexity?

- [ ] **Day 60 — Agent-to-agent protocols (A2A)**
  Read: Google's A2A protocol intro (or any explainer).
  Why: How agents from different systems talk to each other is becoming standardized.
  Lock it in: One-line summary: A2A is to agents as ___ is to ___.

- [ ] **Day 61 — Communication overhead**
  Read: Any honest critique of multi-agent (search "multi-agent is overrated").
  Why: Each handoff is tokens, latency, and a failure point. Costs compound.
  Lock it in: Estimate the token cost of a 4-agent system vs. 1 well-prompted agent.

- [ ] **Day 62 🔨 BUILD — Two-agent system**
  Do: Researcher + writer. The researcher gathers, the writer drafts. CrewAI is fastest here. ~90 min.

- [ ] **Day 63 🟢 SYNTHESIS — Critique your build**
  Do: Could your Day 62 build have been one agent with two tools? Argue both sides honestly.

---

## Phase 5 — The 2026 standards layer (Weeks 10–11)

The boring stuff that determines whether your work scales beyond your laptop.

### Week 10 — MCP, AGENTS.md, SKILL.md

- [ ] **Day 64 — What MCP is and why it exists**
  Read: modelcontextprotocol.io — the homepage and "Introduction" page.
  Why: The USB-C of AI tools. Becoming the default tool/data plumbing standard.
  Lock it in: In one sentence: MCP separates ____ from ____.

- [ ] **Day 65 — MCP servers, clients, transports**
  Read: MCP spec — the architecture overview.
  Why: Vocabulary matters. Server vs client vs host is easy to confuse.
  Lock it in: Draw the box-and-arrows.

- [ ] **Day 66 — Tools, resources, prompts in MCP**
  Read: MCP spec — primitives section.
  Why: Three different things, often conflated. Each has different semantics.
  Lock it in: For a "search Slack" capability, what's the tool vs resource vs prompt?

- [ ] **Day 67 — AGENTS.md**
  Read: agents.md spec — the whole thing (it's short).
  Why: Cross-tool standard for telling coding agents how your repo works.
  Lock it in: List 5 things you'd put in an AGENTS.md for your own project.

- [ ] **Day 68 — SKILL.md and agent skills**
  Read: Anthropic's "Agent Skills" docs page (platform.claude.com or code.claude.com).
  Why: The packaged-expertise format. Different layer from MCP — instructions, not connections.
  Lock it in: Sketch the YAML frontmatter for a skill you'd write.

- [ ] **Day 69 — Skill vs MCP vs prompt — distinct layers**
  Read: Anthropic's "When to use Skills vs MCP" guidance.
  Why: They compose. Confusing them produces bad designs.
  Lock it in: Three sentences: "MCP is for ___. Skills are for ___. Prompts are for ___."

- [ ] **Day 70 🔨 BUILD — A tiny MCP server**
  Do: Wrap one local function (e.g., reading a folder's TOC) as an MCP server. Connect it to Claude Desktop or Claude Code. ~60–90 min.

### Week 11 — Evals: the unglamorous unlock

- [ ] **Day 71 — Why evals matter more than models**
  Read: Hamel Husain, "Your AI product needs evals."
  Why: The single highest-leverage essay on shipping AI.
  Lock it in: Write one sentence: "Without evals, I cannot tell ___."

- [ ] **Day 72 — Trajectory vs outcome evals**
  Read: Any LangSmith doc on agent evaluations.
  Why: Did it get the right answer (outcome) vs did it call the right tools (trajectory). You want both.
  Lock it in: For your Week 4 ReAct agent, design one of each.

- [ ] **Day 73 — LLM-as-judge**
  Read: A post on LLM-as-judge pitfalls (Eugene Yan or Hamel has one).
  Why: Cheap, scalable, and full of subtle biases. Use carefully.
  Lock it in: List 3 things LLM-judges systematically get wrong.

- [ ] **Day 74 — Building an eval set**
  Read: Hamel Husain, "Creating a LLM-as-a-judge that drives business results."
  Why: Curating 50 good examples beats automating 5000 mediocre ones.
  Lock it in: Pick a real agent task. Write 5 eval examples by hand.

- [ ] **Day 75 — Regression testing for agents**
  Read: Any post on snapshot/regression testing for LLM outputs.
  Why: Models change. Prompts change. You need to know what broke.
  Lock it in: What would you snapshot for your Day 41 RAG build?

- [ ] **Day 76 — Cost and latency observability**
  Read: Langfuse or LangSmith intro docs.
  Why: A 30-second agent that costs $0.40 is a different product from a 3-second one at $0.04.
  Lock it in: For an agent you've built, estimate cost and latency per call.

- [ ] **Day 77 🟢 SYNTHESIS — Build a tiny eval harness**
  Do: For one of your previous builds, write 10 test cases and a script that runs them, reports pass/fail, and prints cost. No framework needed — pure Python.

---

## Phase 6 — Production (Weeks 12–13)

The remaining gap between "demo" and "you'd let your boss use it."

### Week 12 — Reality bites

- [ ] **Day 78 — Token economics**
  Read: Anthropic's pricing page + a "how to reduce LLM cost" blog.
  Why: Your CFO will care. So should you.
  Lock it in: Calculate the per-user-per-month cost of your favorite build at 1k users.

- [ ] **Day 79 — Context window discipline**
  Read: Anthropic's "Long context" guidance + any "lost in the middle" explainer.
  Why: More context isn't more performance. There's a sweet spot.
  Lock it in: For one prompt, trim 30% of context. Does quality drop?

- [ ] **Day 80 — Prompt injection 101**
  Read: Simon Willison's prompt injection posts — pick the most recent.
  Why: The defining security problem of LLM applications. There is no clean fix.
  Lock it in: Identify one attack surface in an agent you've built.

- [ ] **Day 81 — Defenses (such as they are)**
  Read: Anthropic or OpenAI's safety best practices for tool use.
  Why: Defense in depth — sandboxing, allow-lists, human approval gates.
  Lock it in: List 3 actions your agent should *always* require human approval for.

- [ ] **Day 82 — Permissions and sandboxing**
  Read: Any post on running agents in containers / VMs with scoped credentials.
  Why: An agent with your AWS root key is a liability.
  Lock it in: For one agent, write down minimum required permissions.

- [ ] **Day 83 — Read an incident postmortem**
  Read: Find one public agent / LLM incident writeup (Bing/Sydney, an agent-runaway story).
  Why: Other people's pain is the cheapest education.
  Lock it in: One sentence on what they missed in their design phase.

- [ ] **Day 84 🟢 SYNTHESIS — Production readiness audit**
  Do: For one build, score yourself out of 10 on: evals, observability, cost ceiling, injection resilience, permission scoping, human-in-the-loop. Identify the worst one.

### Week 13 — Frontiers, and what's next for you

- [ ] **Day 85 — Browser-controlling agents**
  Read: Anthropic's computer use docs, or Browserbase's intro.
  Why: When there's no API, there's a browser. Increasingly viable.
  Lock it in: List 3 workflows you'd automate if your agent had a real browser.

- [ ] **Day 86 — Computer use**
  Read: Anthropic's computer use cookbook example.
  Why: Same idea, broader scope. The agent uses the desktop.
  Lock it in: One workflow you'd love, one you'd never trust to it.

- [ ] **Day 87 — Voice agents**
  Read: Any explainer on real-time / streaming voice (Vapi, Retell, or OpenAI realtime docs).
  Why: Interrupt handling, latency budgets, and audio costs make this its own discipline.
  Lock it in: Why is sub-500ms latency a different problem than sub-2s?

- [ ] **Day 88 — Coding agents internals**
  Read: Any Claude Code / Cursor / Aider engineering blog on how they work.
  Why: They're the agents you already use. Knowing how they work makes you better at using them.
  Lock it in: What's one design choice you'd change?

- [ ] **Day 89 — Fine-tuning vs. prompting vs. tools**
  Read: A short post on "when to fine-tune."
  Why: 95% of the time, prompting + tools is enough. Knowing the 5% matters.
  Lock it in: Describe a problem where fine-tuning would actually help.

- [ ] **Day 90 🏁 CAPSTONE — What you'd build next**
  Do: Write a 1-page spec for the agent you'd ship now, given everything you've learned. Architecture, tools, memory, evals, deployment plan. Re-read your Day 28 writeup. Notice how much more you know.

---

## After Day 90

The plan was input. Now the practice is:

1. **Ship one agent end-to-end.** Real users, real evals, real cost. Nothing replaces this.
2. **Subscribe to 5 signals.** Anthropic blog, Simon Willison, Lilian Weng, Hamel Husain, Eugene Yan. Skim weekly.
3. **Re-read your Day 90 capstone every quarter.** Update it. The drift tells you what's changed.
4. **Teach it to someone.** Writing this plan for someone else would teach you more than reading it.

---

## Delivery options (so you actually do this)

A plan you never look at is worth nothing. Pick one:

- **Calendar approach.** Block 10 minutes daily, same time. Paste the day's task in the event body. Boring, effective.
- **Habit app.** Streaks, Habitica, or just Apple Reminders. The checkbox per day matches this format.
- **Daily email to yourself.** A cron job or scheduled Shortcut that emails Day N each morning. ~30 min to set up.
- **Notion / Obsidian.** Import this markdown, give each day its own page with a "notes" section for what you actually learned.
- **In your repo.** Drop this in `~/learning/agents-90-day/` and `cd` there each morning. Aligns with how you already work.

The format that works is the one you check tomorrow.
