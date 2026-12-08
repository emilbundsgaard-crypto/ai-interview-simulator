---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – From SFT to reinforcement learning; DeepSeek-R1; AlphaGo
concept: RL as trial-and-error practice on verifiable problems; emergence of reasoning/thinking models
time_range: 2:07:28–2:48:26
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Supervised finetuning to reinforcement learning; DeepSeek-R1; AlphaGo

## Core idea
RL is the third major training stage (still counted as post-training). Analogy to a textbook: exposition = pretraining, worked examples = SFT, practice problems with only the final answer = RL. Humans can't know which token sequences are easiest for the model, so the model should discover them itself: sample many solutions per prompt, check against the answer, and train on the ones that worked. Done at scale, this produces "thinking"/reasoning models with long chains of thought (DeepSeek-R1). As with AlphaGo, RL can go beyond imitating humans.

## Key concepts (definitions)
- **Three stages / separate teams**: pretraining data + training, SFT conversation data, RL – model is handed off between teams (e.g. at OpenAI).
- **Textbook analogy**: exposition → pretraining (knowledge base); problems with worked solutions → SFT (imitating experts); practice problems with answer key → RL (discovering solutions yourself).
- **Why humans can't write ideal reasoning tokens**: LLM cognition differs – some steps trivial to humans are too big a leap for the model per token, others waste tokens; humans may inject knowledge the model lacks or ignore knowledge it has.
- **Two purposes of a solution**: reach the right answer vs. present it nicely to a human.
- **RL loop (guess and check)**: for each prompt sample many (thousands, even millions) rollouts; correct ones (green) are reinforced, wrong ones (red) not; e.g. train on the best correct one (maybe shortest/nicest); repeat over tens of thousands of diverse prompts.
- **SFT as initialisation**: SFT puts the model in the vicinity of correct solutions; RL "dials it in".
- **Chain of thought / cognitive strategies**: emergent behaviours from RL – re-evaluating, backtracking, trying other perspectives ("wait, wait... aha moment").
- **Reasoning / thinking models**: models trained with RL (DeepSeek-R1, OpenAI o1/o3-mini, Gemini 2.0 Flash Thinking Experimental). GPT-4o and similar are "mostly SFT" models (with a little RL).
- **Distillation risk**: why OpenAI shows only summaries of chains of thought – others could imitate the full traces to recover reasoning performance.
- **Open weights**: DeepSeek-R1 can be downloaded; full model too big for a MacBook but hosted by providers.
- **AlphaGo**: RL in Go via self-play; SL (imitating experts) tops out below the best humans, RL surpasses them (Lee Sedol). **Move 37**: a move with ~1 in 10,000 human probability, judged brilliant in hindsight.

## Key points with timestamps (h:mm:ss – point)
- 2:07:28 – Recap: pretraining (base model, months, thousands of computers, lossy compression) → SFT (assistant, conversations, human-curated with LLM help) → cognitive implications.
- 2:10:06 – RL = last major stage; separate teams hand off models.
- 2:11:13 – School/textbook analogy.
- 2:15:11 – Apples problem with four candidate solutions all reaching $3; labeler can't know which is best for the LLM.
- 2:19:49 – Humans aren't in a good position to create these token sequences; model must discover them through trial and error.
- 2:20:21 – Demo: Gemma 2 2B in Hugging Face playground solves problem differently each sample.
- 2:22:05 – Cartoon: 15 solutions, 4 correct → reinforce those (maybe the single best).
- 2:25:25 – RL = guess and check; sequences discovered use the model's own knowledge, no mental leaps.
- 2:27:45 – Pretraining and SFT are standard for years; RL is early and not standard – many details (selection, how much to train, prompt distribution).
- 2:28:52 – DeepSeek-R1 paper (DeepSeek, China) publicly described RL finetuning and its importance for reasoning; reinvigorated interest.
- 2:29:41 – Math accuracy (AIME problems) climbs over thousands of steps; average response length grows – the model uses more tokens.
- 2:31:19 – Model learns to re-check and reframe ("wait, wait... aha moment") – cannot be hardcoded by a human; emerges from RL with only correct answers given.
- 2:33:07 – DeepSeek-R1 on chat.deepseek.com ("DeepThink" button): thinks, checks, tries equation approach, then writes clean solution for the human.
- 2:35:29 – Privacy concern about a Chinese company; R1 is open weights; hosted e.g. by together.ai (American company) playground.
- 2:37:12 – ChatGPT o1/o3-mini/o3-mini-high "use advanced reasoning" = RL-trained per OpenAI employees' statements; GPT-4o is mostly SFT. Paid tiers $20 or $200/month.
- 2:38:23 – OpenAI shows only summaries of chains of thought (distillation risk).
- 2:39:12 – Performance roughly on par between DeepSeek and OpenAI thinking models (hard to tell; top $200 models may look better).
- 2:40:21 – Karpathy uses GPT-4o for ~80–90% of use; thinking models for hard math/code.
- 2:41:05 – Google AI Studio: Gemini 2.0 Flash Thinking Experimental 01-21; Anthropic didn't offer a thinking model at the time; all experimental "very early 2025".
- 2:42:07 – AlphaGo (DeepMind): Elo plot – supervised learning tops out; RL surpasses Lee Sedol.
- 2:45:16 – Move 37 – RL can leave the human distribution.
- 2:46:44 – For LLMs this could mean new analogies, thinking strategies, even its own non-English language; requires large, diverse prompt distributions ("game environments" / practice problems across all domains) – frontier research.

## Numbers / facts / named models, datasets, papers mentioned
- Gemma 2 2B (tiny model) in Hugging Face inference playground.
- Cartoon: 15 rollouts, 4 correct; in practice thousands/millions of samples per prompt, tens of thousands of prompts.
- DeepSeek-R1 paper (Figure 2: AIME accuracy rising; response length rising).
- OpenAI o1, o3-mini, o3-mini-high; GPT-4o, GPT-4o mini (mostly SFT); ChatGPT $20/$200 per month.
- together.ai; chat.deepseek.com; Google AI Studio – Gemini 2.0 Flash Thinking Experimental 01-21.
- AlphaGo (DeepMind), Lee Sedol, Move 37 (~1/10,000 human probability).
- Karpathy: ~80–90% of his use is GPT-4o.

## Examples and analogies used
- Going to school: textbook exposition, worked examples, practice problems.
- Student reviewing which of their attempts worked.
- Model "thinking" with wait/aha moments, then presenting a clean boxed answer.
- AlphaGo Move 37 reactions video ("I thought it was a mistake").

## Practice questions
1. Map the textbook analogy to the three training stages. → Exposition = pretraining; worked solutions = SFT; practice problems with answer key = RL.
2. Why can't human labelers simply write the optimal reasoning for the model? → Human and LLM cognition differ: what is an easy step for one can be too big or trivially wasteful for the other; humans don't know the model's knowledge.
3. Describe the RL loop for a math prompt. → Sample many solutions, check final answers against the known answer, reinforce (train on) correct ones, repeat over many diverse prompts.
4. What emerged in DeepSeek-R1 through RL? → Longer responses with chains of thought: re-checking, backtracking, trying different perspectives – leading to higher accuracy.
5. Why does OpenAI hide raw chains of thought? → Distillation risk: others could imitate the reasoning traces to copy performance.
6. What does AlphaGo show about RL vs imitation? → Imitating experts tops out at human level; RL via self-play can exceed the best humans and find novel moves (Move 37).
