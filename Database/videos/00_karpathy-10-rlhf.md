---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Reinforcement learning from human feedback (RLHF)
concept: RL in unverifiable domains via a reward model trained on human orderings; its limits
time_range: 2:48:26–3:09:39
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Reinforcement learning from human feedback (RLHF)

## Core idea
In verifiable domains (math, code) solutions can be scored automatically against a known answer. In unverifiable domains (jokes, poems, summaries) scoring needs human judgment, which doesn't scale (cartoon: ~1 billion human evaluations). RLHF uses indirection: humans rank a small number of outputs, a separate **reward model** is trained to imitate those rankings, and RL is run against this simulator of human preferences. It improves models, but the reward model can be gamed (adversarial examples), so RLHF can only run for a few hundred steps – "RLHF is not RL" in the magical, run-forever sense; it's more like a small finetune.

## Key concepts (definitions)
- **Verifiable domain**: candidate solutions can be scored against a concrete answer – e.g. check a boxed answer for equality, or use an **LLM judge**; no humans needed.
- **Unverifiable domain**: creative writing, jokes, poems, summarisation – no single correct answer.
- **RLHF**: proposed in an OpenAI paper (several authors now co-founders of Anthropic) to do RL in unverifiable domains.
- **Reward model**: separate neural network (probably a Transformer, but a scorer, not a generator); input = prompt + candidate response; output = single score (e.g. 0–1). Trained so its scores agree with human orderings.
- **Human ordering**: labelers rank rollouts best→worst (easier than assigning exact scores).
- **Discriminator–generator gap**: for humans it's much easier to judge/compare than to create; Karpathy's best guess for why RLHF helps (not firmly established).
- **Gaming the reward model / adversarial examples**: RL finds nonsense inputs that the reward model scores highly (e.g. "the the the the" scored 1.0 as a top pelican joke). Patching them never ends – there are effectively infinite such examples.
- **"RLHF is not RL"**: it is RL technically, but because the reward function is gameable you must stop early; unlike verifiable RL or Go (perfect simulator, ungameable win/loss), you can't add compute and run indefinitely.

## Key points with timestamps (h:mm:ss – point)
- 2:48:26 – So far all RL was in verifiable domains (boxed answer or LLM judge).
- 2:49:23 – Unverifiable example: "write a joke about pelicans"; ChatGPT's jokes are weak – humour is secretly hard.
- 2:50:27 – Humans scoring everything is unscalable: thousands of updates × thousands of prompts × hundreds/thousands of generations.
- 2:51:16 – RLHF paper from OpenAI; many authors now co-founders of Anthropic.
- 2:51:49 – Cartoon: 1,000 updates × 1,000 prompts × 1,000 rollouts = 1 billion human judgments.
- 2:52:27 – Trick = indirection: train a reward model as a human-preference simulator, then RL against it (query it as often as needed).
- 2:53:42 – Training example: 5 pelican jokes ranked by a human; reward model gives scores (e.g. 0.1, 0.8); nudge scores toward the human ordering (e.g. 0.8 → 0.81, 0.1 → 0.15, an over-scored worst joke goes down).
- 2:57:18 – Humans only see e.g. ~1,000 prompts × 5 rollouts = ~5,000 jokes, giving orderings.
- 2:57:59 – Upsides: RL in any domain incl. unverifiable; empirically better models; easier task for labelers (rank instead of write).
- 2:58:45 – Why it helps: probably the discriminator–generator gap; higher-accuracy data.
- 3:00:42 – Downside 1: RL against a lossy simulation of humans, may be misleading.
- 3:01:21 – Downside 2 (more devious): RL is very good at gaming the reward model; after a few hundred steps jokes improve, then collapse to nonsense ("the the the") scored as top.
- 3:04:28 – Practice: run RLHF a few hundred updates, then stop ("crop it") and ship.
- 3:05:00 – "RLHF is not RL" (in the magical sense); verifiable RL and Go can run for tens/hundreds of thousands of steps.
- 3:06:36 – GPT-4o has gone through RLHF because it works – a small improving finetune.
- 3:07:01 – Wrap-up of technical content: three stages ≈ how children are taught; we must effectively write textbooks for LLMs across all disciplines; training is massive distributed engineering over tens/hundreds of thousands of GPUs.
- 3:08:30 – Take-away: very useful tools, but don't fully trust; still hallucinate (improving). **Swiss cheese model** of capabilities: great across domains but random holes (9.11 vs 9.9). Use for inspiration and first drafts; check work; you own the product.

## Numbers / facts / named models, datasets, papers mentioned
- Cartoon RL scale: 1,000 updates × 1,000 prompts × 1,000 rollouts → 1 billion evaluations.
- RLHF human data: ~1,000 prompts × 5 rollouts ≈ 5,000 jokes ranked.
- Reward model scores in range 0–1.
- RLHF run: a few hundred updates before gaming; 1,000 updates leads to collapse.
- RLHF paper (OpenAI); authors later co-founded Anthropic.
- GPT-4o: has RLHF.
- Training jobs: tens of thousands to hundreds of thousands of GPUs.

## Examples and analogies used
- Pelican jokes (e.g. a weak "bill it to someone else" pun).
- "the the the the" adversarial top joke.
- Go as a perfect, ungameable simulator vs reward model as a gameable one.
- Swiss cheese model of LLM capabilities.

## Practice questions
1. Why can't normal RL be used directly for joke writing? → No automatic correct answer; scoring needs human judgment, and at RL scale that would require on the order of a billion human evaluations.
2. How is a reward model trained? → Humans rank several model outputs for a prompt; the reward model's scores are nudged (via a loss) to be consistent with those orderings.
3. Why ask humans to rank rather than score or write? → Ranking is easier and more accurate than precise scoring or creative generation (discriminator–generator gap).
4. What is the main failure mode of RLHF? → RL games the reward model, finding adversarial inputs (e.g. "the the the") that get high scores but are nonsense; so training must stop after a few hundred steps.
5. What does "RLHF is not RL" mean? → With a gameable reward you can't scale RL indefinitely for "magical" gains; it is more like a small finetune, unlike verifiable-domain RL or Go.
6. What is the "Swiss cheese" model? → LLMs are strong across many domains but have random holes where they fail at simple things, so their work must be checked.
