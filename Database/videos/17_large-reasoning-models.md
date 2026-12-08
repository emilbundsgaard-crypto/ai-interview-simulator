---
id: 17
concept: Reasoning models
title: What Are Large Reasoning Models?
source: https://www.youtube.com/watch?v=enLbj0igyx4
channel: IBM Technology (presenter not named in transcript)
length: 8:16
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What Are Large Reasoning Models?

## Core idea
Large reasoning models (LRMs) still generate tokens like LLMs, but first "think": they plan, weigh options and check their work before answering. They are built on a pre-trained LLM, then tuned on chain-of-thought data and refined with reinforcement learning (and sometimes distillation). Extra thinking at inference time raises accuracy on hard multi-step problems but costs compute, money and latency, so whether an LRM is worth it depends on the task.

## Key concepts
- **LLM (large language model)** – predicts the next token via statistical pattern matching, producing human-like text token by token ("reflex").
- **LRM (large reasoning model)** – also outputs tokens, but first plans, evaluates options and double-checks (e.g. calculations in a sandbox) before responding.
- **Internal chain of thought** – the LRM's step-by-step reasoning that lets it test hypotheses, drop dead ends and reach a reasoned answer.
- **Pre-training** – stage where the base model learns about the world from billions of web pages, books, code repos etc.; gives language skills and broad knowledge.
- **Reasoning-focused tuning** – fine-tuning on curated logic puzzles, multi-step maths and tricky coding tasks, each with a full chain-of-thought answer key; the model learns to "show its work" (problem → plan → execute steps → solution).
- **Reinforcement learning (RL)** – model tries fresh problems and is rewarded for good reasoning steps.
- **RLHF (reinforcement learning from human feedback)** – humans give thumbs up/down on each reasoning step.
- **Process reward models (PRMs)** – smaller judge models that rate each step of a reasoning chain as good or bad.
- **Distillation** – a larger teacher model generates reasoning traces that are used to train a smaller or newer model.
- **Inference-time / test-time compute** – how much thinking the model is allowed when answering; can vary per question.

## Key points with timestamps
- 0:00 – LLMs predict the next token statistically; LRMs "think before they talk".
- 0:40 – LRMs plan, weigh options and verify calculations in a sandbox before producing tokens.
- 1:06 – For simple tasks (fun social post) LLM reflex suffices; for hard ones (debugging a stack trace, tracing cash flow through shell companies) reasoning is needed.
- 1:39 – Cost: every extra pass, self-check and search branch adds inference time, GPU cost and latency.
- 1:59 – Building an LRM step 1: start from an LLM with massive pre-training.
- 2:33 – Step 2: reasoning-focused fine-tuning on curated problems with chain-of-thought answer keys.
- 3:33 – Step 3: reinforcement learning on fresh problems, via RLHF or process reward models; model learns to maximise rewards, improving logical coherence.
- 4:33 – Other method: distillation from a teacher model's reasoning traces.
- 5:05 – Result: a model that can plan, verify and explain.
- 5:19 – Inference-time compute: harder questions can be given more thinking budget; easy ones a single quick pass.
- 5:44 – During extended inference: run multiple chains of thought and vote, backtrack via tree search, call external tools (calculator, database, code sandbox) for spot checks.
- 6:06 – Trade-off: more compute and higher latency, hopefully higher accuracy; worth it depends on the problem.
- 6:40 – Pros: complex multi-step/planning/abstract reasoning; better decisions via internal verification and deliberation; less prompt engineering needed (no "let's think step by step").
- 7:20 – Cons: higher compute cost (more VRAM, energy, cloud bill) and latency; a regular or smaller LLM can be better in some cases.
- 8:04 – Today's top-scoring models on AI benchmarks tend to be LRMs.

## Numbers / facts mentioned
- Pre-training on "billions" of web pages, books, code repos.
- Example: tracing cash flow through four shell companies.
- Techniques named: RLHF, process reward models, distillation, tree search, voting over multiple chains of thought.
- No specific models, papers or years named.

## Examples and analogies used
- LLM as "reflex" vs. LRM thinking first.
- Fun social-media post / caption (cheap, quick pass) vs. debugging a gnarly stack trace or tracing cash flow through shell companies (needs reasoning).
- Thumbs up/down rewards for reasoning steps.
- Teacher model solving a puzzle whose solution path becomes training data for a student model.

## Business / practical implications
- Match model to task: use LRMs for multi-step logic (e.g. forensic tracing of cash flows through shell companies, debugging); use a regular or smaller LLM for simple content to save cost and time.
- Costs of reasoning are tangible: GPU/VRAM, energy, cloud invoice, slower responses.
- Less need for prompt "hackery" when using reasoning models.

## Practice questions
1. How does an LRM differ from an LLM? → Both generate tokens, but an LRM first plans, weighs options and verifies (internal chain of thought) instead of only emitting the statistically likely next token.
2. Describe the training pipeline of an LRM. → Pre-trained LLM → reasoning-focused fine-tuning on curated problems with chain-of-thought answer keys → reinforcement learning (RLHF or process reward models); optionally distillation from a teacher model's traces.
3. What is a process reward model? → A smaller judge model that scores each step of a reasoning chain as good or bad, providing the RL reward signal.
4. What is distillation in this context? → A larger teacher model produces reasoning traces used to train a smaller/newer model.
5. What is inference-time (test-time) compute and what can a model do with more of it? → The thinking budget at answer time; it can run multiple chains of thought and vote, backtrack with tree search, call calculators/databases/code sandboxes.
6. List advantages and disadvantages of LRMs. → Pros: complex reasoning, better nuanced decisions via self-verification, less prompt engineering. Cons: higher compute cost (VRAM, energy, cloud bills) and higher latency.
7. When would you choose an LLM over an LRM? → For simple tasks like a social-media caption where a quick single pass is enough and the extra cost/latency isn't justified.
