# 28-Day AI Fundamentals for Agent Builders

> Supplement to the 90-Day AI Agents Plan. Same cadence, same format, same 10 min/day. That plan teaches you to **use** LLMs; this one teaches you how they're **made**. Four weeks of the ML you can't really build without.

## How to use this

- **Run it however fits.** Three sensible options: (1) a 4-week prequel before the agents plan, (2) a 4-week sequel after it, (3) a parallel side track — same morning, same coffee, two checkboxes instead of one (~5 extra minutes).
- **Read the abstract and intro only.** Almost every paper here you only need the first 2–3 pages of. Reading the whole thing is a different project.
- **Watch at 1.5x.** Karpathy and 3Blue1Brown are dense. Speed them up and rewind the parts that matter.
- **You will not understand everything.** That's fine. You're after intuition, not mastery. The math you actually need will fall out of the intuition later.

## Resource shorthand

- **Karpathy Zero-to-Hero** = YouTube playlist "Neural Networks: Zero to Hero" (Andrej Karpathy)
- **Illustrated Transformer** = jalammar.github.io/illustrated-transformer
- **3Blue1Brown DL** = YouTube, "Neural networks" playlist by 3Blue1Brown (Grant Sanderson)
- **Raschka** = Sebastian Raschka's blog "Ahead of AI" (magazine.sebastianraschka.com)
- **Lilian Weng** = lilianweng.github.io
- **HF NLP Course** = huggingface.co/learn/nlp-course

---

## Phase 1 — The Transformer (Week 1)

The architecture under everything. Don't memorize the math — get the shape.

### Week 1 — How the box actually works

- [ ] **Day 1 — Why the transformer won**
  Read: Illustrated Transformer (skim — get the picture, ignore the matrices).
  Why: Before any math, see the box-and-arrows. Encoder, decoder, attention, residuals, stacked.
  Lock it in: Close the tab and sketch it from memory. Compare. Note what you missed.

- [ ] **Day 2 — Attention, visually**
  Read: 3Blue1Brown, "Attention in transformers, visually explained" (~25 min).
  Why: You will see Q, K, V before you see them as code. This is the right order.
  Lock it in: One sentence on why attention beats the RNNs that came before it.

- [ ] **Day 3 — Karpathy builds GPT, part 1**
  Watch: Karpathy, "Let's build GPT: from scratch, in code, spelled out" — first ~hour.
  Why: There is no substitute for seeing a loss curve come down on a model you can hold in your head.
  Lock it in: What does "multi-head" buy you over "single-head"? In your own words.

- [ ] **Day 4 — Karpathy builds GPT, part 2**
  Watch: Finish the same video. The attention block is the hour you came for.
  Why: The "aha" usually arrives in the second half. Don't skip it.
  Lock it in: Sketch self-attention vs cross-attention. (Decoder-only models like Claude/GPT use one of these.)

- [ ] **Day 5 — The KV cache**
  Read: Raschka or Lilian Weng on KV caching (any "KV cache explained" post).
  Why: This is *why* generation is fast at all — and *why* long context is expensive.
  Lock it in: Why is the first token slow ("prefill") but later tokens fast ("decode")?

- [ ] **Day 6 — Why attention is O(n²)**
  Read: FlashAttention paper, abstract only (Tri Dao et al.). Plus any 5-min "quadratic attention" explainer.
  Why: Every "long context" trade-off you'll ever see traces back to this.
  Lock it in: Rough estimate — how much more attention compute for 100k context vs 1k?

- [ ] **Day 7 🟢 SYNTHESIS — Explain a transformer to a friend**
  Do: One page, plain English, no diagrams. What goes in, what comes out, what attention is doing, why the KV cache exists, why long context costs money. If you can't write it, you don't have it.

---

## Phase 2 — How Models Are Trained (Week 2)

Every weird LLM behavior — sycophancy, refusals, the way it phrases things — was put there by training. Knowing the recipe makes the model legible.

### Week 2 — Pretraining and post-training

- [ ] **Day 8 — Pretraining, simply**
  Read: Karpathy, "Intro to LLMs" — re-watch the "stages" section if you saw it on Day 1 of the agents plan; otherwise read any "what is pretraining" post.
  Why: 95% of what the model knows came from this step. The rest is shaping.
  Lock it in: In one sentence, what is the loss function during pretraining?

- [ ] **Day 9 — Scaling laws**
  Read: Chinchilla paper, abstract + intro (Hoffmann et al., 2022).
  Why: Settled the question "more parameters or more data?" — and changed the industry overnight.
  Lock it in: What's the Chinchilla ratio? Why was it news?

- [ ] **Day 10 — SFT (instruction tuning)**
  Read: Any Raschka or HF post on supervised fine-tuning / instruction tuning.
  Why: A pretrained base model completes text. SFT turns it into something that follows instructions. Different beast.
  Lock it in: What does a single row of an SFT dataset look like?

- [ ] **Day 11 — RLHF (the paper that launched the boom)**
  Read: InstructGPT paper, abstract + intro + Figure 2 (Ouyang et al., 2022).
  Why: This is the paper that made ChatGPT possible. Read the source, not the takes.
  Lock it in: Three stages of RLHF. Name what each one does.

- [ ] **Day 12 — Why RLHF goes wrong**
  Read: Any post on RLHF failure modes — sycophancy, mode collapse, reward hacking. Anthropic's sycophancy paper has a good intro.
  Why: Half the model behaviors that frustrate you are RLHF artifacts. Knowing this is calibrating.
  Lock it in: Why does RLHF push models toward sycophancy? In one sentence.

- [ ] **Day 13 — DPO (the practical successor)**
  Read: DPO paper, abstract + intro (Rafailov et al., 2023).
  Why: Simpler than RLHF, almost as good, no separate reward model. The current default for many post-training stacks.
  Lock it in: How does DPO skip the reward model that RLHF needs?

- [ ] **Day 14 🟢 SYNTHESIS — The full pipeline**
  Do: Draw the end-to-end training pipeline: raw text → pretrained base → SFT → preference data → RLHF or DPO → released model. Label what each stage *adds* and what it *can break*.

---

## Phase 3 — Reasoning, Distillation, Modern Training (Week 3)

The post-2024 stuff. Reasoning models, MoE, distillation — what makes today's frontier different from GPT-3.5.

### Week 3 — What's new since the textbooks

- [ ] **Day 15 — Constitutional AI**
  Read: Constitutional AI paper, abstract + "what we did" section (Bai et al., 2022).
  Why: Anthropic's distinctive contribution. The "RLAIF" frame matters even outside Anthropic.
  Lock it in: How does Constitutional AI differ from vanilla RLHF? One sentence.

- [ ] **Day 16 — How reasoning models are trained**
  Read: DeepSeek-R1 paper, abstract + intro (Jan 2025).
  Why: First open paper to really lift the lid on o1-style training. There won't be a better one to start with.
  Lock it in: What is RL-on-reasoning doing that plain SFT couldn't?

- [ ] **Day 17 — Process vs outcome supervision**
  Read: OpenAI, "Let's verify step by step" paper, abstract + intro.
  Why: Do you reward the right *answer* or the right *steps*? This question shapes how reasoning gets trained.
  Lock it in: Name a task where outcome supervision is enough. Name one where it isn't.

- [ ] **Day 18 — Distillation**
  Read: Any short distillation explainer (HF blog or Raschka).
  Why: How small models get smart. Haiku, Phi, Qwen-small, every local model you'll run — all distilled.
  Lock it in: Why is distillation cheaper than training from scratch?

- [ ] **Day 19 — Mixture of Experts**
  Read: HF blog or Raschka post on MoE.
  Why: Why a "600B parameter" model can be cheaper to run than a dense 70B. The architecture trick of the year.
  Lock it in: What's the difference between *total* parameters and *activated* parameters?

- [ ] **Day 20 — Multimodality**
  Read: An explainer on vision-language models (LLaVA architecture, or any "how does GPT-4V work" post).
  Why: How vision gets bolted onto a language model. The trick is simpler than it looks.
  Lock it in: What's the projection layer in a VLM doing?

- [ ] **Day 21 🟢 SYNTHESIS — Modern model anatomy**
  Do: Pick one current frontier model (Claude Opus, GPT, Gemini, DeepSeek). Write down your best guess for: dense or MoE, RLHF or DPO, distilled or not, reasoning training or not, multimodal or not. You will be wrong on specifics. Doesn't matter — you'll know how to read the next system card.

---

## Phase 4 — Adapting Models (Week 4)

Fine-tuning, embeddings, the small-model toolkit. The stuff agent builders actually reach for.

### Week 4 — Making a model yours

- [ ] **Day 22 — LoRA**
  Read: LoRA paper, abstract + intro + Figure 1 (Hu et al., 2021).
  Why: How fine-tuning actually happens in practice. Full fine-tuning is almost never the right move.
  Lock it in: Why does training a low-rank update work? Hand-wave is fine.

- [ ] **Day 23 — QLoRA and quantization**
  Read: QLoRA paper abstract (Dettmers et al., 2023) + any short "what is quantization" post.
  Why: How a 70B model fits on one consumer GPU. Critical for local, edge, and cost-sensitive deployments.
  Lock it in: Rough quality cost of int4 vs fp16? You should be able to ballpark this.

- [ ] **Day 24 — When to fine-tune (the decision)**
  Read: Any honest "prompting vs RAG vs fine-tuning" decision post (OpenAI cookbook has a good one).
  Why: 95% of "should we fine-tune?" answers are no. Know the 5%.
  Lock it in: List 3 conditions that should be true before fine-tuning is the right call.

- [ ] **Day 25 — How embedding models are trained**
  Read: A post on contrastive learning for embeddings, plus a glance at the MTEB benchmark leaderboard.
  Why: You used embeddings in the agents plan. Now know why some crush others on your data.
  Lock it in: What is a "hard negative" in contrastive training? Why do they matter?

- [ ] **Day 26 — Rerankers as a separate model class**
  Read: Sentence-Transformers docs, "Cross-Encoders" page (or any cross-encoder vs bi-encoder explainer).
  Why: Why you can't use embeddings for everything. Why rerankers exist as a distinct model.
  Lock it in: Why is a cross-encoder slower per pair but better than a bi-encoder?

- [ ] **Day 27 🔨 BUILD — Fine-tune a small model with LoRA**
  Do: Pick a small model (Llama 3.2 1B, Qwen 2.5 1.5B, or Phi-3 mini). Pick a tiny dataset (a few hundred examples on any narrow task). Run a LoRA fine-tune on free Colab or Modal. ~90 min including setup.
  Why: Until you've watched the loss curve once, fine-tuning is a black box. After once, it isn't.
  Lock it in: Save the loss curve. Note one thing that surprised you.

- [ ] **Day 28 🏁 CAPSTONE — Your AI literacy one-pager**
  Do: One page, no notes, answering: how does a transformer work? How is a model trained? Why are some small models surprisingly good? When should I fine-tune? What's the difference between prompting, RAG, fine-tuning, and reasoning-training? If you can write all five fluently, the supplement worked.

---

## After Day 28

You will not be an ML researcher. You will be an agent builder who can read the next paper, follow the next release, and make better decisions about which knob to turn when something doesn't work.

What to do next:

1. **Subscribe to 4 signals.** Hugging Face Daily Papers, Sebastian Raschka's "Ahead of AI," Jay Alammar's blog, Lilian Weng's blog. Skim weekly. Most weeks, nothing matters; some weeks, something matters a lot.
2. **Read one paper a month.** Pick one that excites you, not one you think you should read. Abstract + intro + figures + conclusion. Skip the math the first time.
3. **Re-read your Day 28 capstone in 6 months.** Notice what now feels obvious that didn't, and what still doesn't.
4. **Run your Day 27 fine-tune again with a bigger model or a real dataset.** The second time is where it sticks.

---

## How this interleaves with the 90-day agents plan

A few hooks worth flagging:

- **Best prequel?** Run this *before* the agents plan if you have time. Day 1 of the agents plan (Karpathy intro) will land deeper if you've already done Days 1–7 here.
- **Best parallel point?** If running side-by-side, this supplement's Phase 2 (training) lands well next to the agents plan's Phase 5 (MCP/evals) — you'll be reading about what training does badly while building the evals that catch it.
- **Best sequel point?** If running this after, do it after the agents plan's Phase 4 (architecture). By then you'll have built enough to want to know *why* models do what they do.

Whichever order you pick — the format that works is the one you check tomorrow.
