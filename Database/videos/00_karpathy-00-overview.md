---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs like ChatGPT (Andrej Karpathy) – Overview
concept: End-to-end pipeline of how LLM assistants are built, and their "psychology"
time_range: 0:00:00–3:31:23
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Deep Dive into LLMs like ChatGPT – Overview

**Video title (as shown on YouTube):** "Deep Dive into LLMs like ChatGPT" – Andrej Karpathy, ~3 h 31 min, general-audience introduction.

## Overall summary
Karpathy walks through how a ChatGPT-like assistant is built and what that implies for how it behaves.
1. **Pretraining**: download and filter internet text (FineWeb, ~44 TB, ~15 T tokens), tokenise it with BPE (GPT-4: 100,277 tokens), and train a Transformer to predict the next token. The result is a **base model**: a stochastic internet-document simulator whose parameters are a lossy compression of the internet.
2. **Supervised finetuning (SFT)**: continue training on curated conversations written by labelers following labeling instructions (now heavily LLM-assisted). The assistant is "programmed by example"; its answers are a statistical simulation of a skilled human labeler.
3. **LLM psychology**: hallucinations (mitigated by "I don't know" training data and tools such as web search), parameters = vague recollection vs context window = working memory, no real sense of self, fixed compute per token ("models need tokens to think"), weak spelling/counting due to tokens, and jagged / "Swiss cheese" capabilities.
4. **Reinforcement learning**: practise on problems with verifiable answers; reinforce solutions that work. This produces reasoning/"thinking" models with emergent chains of thought (DeepSeek-R1, OpenAI o-series); AlphaGo shows RL can go beyond human imitation (Move 37).
5. **RLHF**: for unverifiable tasks, train a reward model on human rankings and run RL against it; helpful but gameable, so it is only a light finetune ("RLHF is not RL").
6. **Outlook and practice**: multimodality, agents, computer use, test-time training; track via LM Arena, AI News, X; use models via provider sites, together.ai, Hyperbolic, LM Studio. Use LLMs as tools, check their work, and own the result.

## Section files
| # | File | Section(s) | Time range |
|---|------|-----------|------------|
| 01 | 00_karpathy-01-pretraining-data.md | Introduction; pretraining data (internet) | 0:00:00–0:07:47 |
| 02 | 00_karpathy-02-tokenization.md | Tokenization | 0:07:47–0:14:27 |
| 03 | 00_karpathy-03-neural-network-io-and-internals.md | Neural network I/O; internals | 0:14:27–0:26:01 |
| 04 | 00_karpathy-04-inference-and-gpt2.md | Inference; GPT-2 training and inference | 0:26:01–0:42:52 |
| 05 | 00_karpathy-05-base-models-llama-3-1.md | Llama 3.1 base model inference | 0:42:52–0:59:23 |
| 06 | 00_karpathy-06-post-training-sft-conversations.md | Pretraining to post-training; post-training data (conversations) | 0:59:23–1:20:32 |
| 07 | 00_karpathy-07-hallucinations-tools-memory-self.md | Hallucinations, tool use, knowledge/working memory; knowledge of self | 1:20:32–1:46:56 |
| 08 | 00_karpathy-08-tokens-to-think-spelling-jagged.md | Models need tokens to think; spelling; jagged intelligence | 1:46:56–2:07:28 |
| 09 | 00_karpathy-09-reinforcement-learning-deepseek-alphago.md | SFT to RL; reinforcement learning; DeepSeek-R1; AlphaGo | 2:07:28–2:48:26 |
| 10 | 00_karpathy-10-rlhf.md | RLHF (incl. end-of-technical-content recap) | 2:48:26–3:09:39 |
| 11 | 00_karpathy-11-future-tracking-where-to-find-summary.md | Preview of things to come; keeping track of LLMs; where to find LLMs; grand summary | 3:09:39–3:31:23 |

(Section boundaries follow the video's own chapter markers.)

## Cross-cutting practice questions
1. Name the three main training stages and what each contributes. → Pretraining: knowledge from internet text (base model); SFT: assistant persona/personality from conversation data; RL: discovering problem-solving strategies (reasoning) through practice.
2. Why is everything (text, conversations, tool calls, images) turned into a 1-D token sequence? → The network only models sequences of tokens from a finite vocabulary; conversations use special tokens, tools use special tokens, other modalities are tokenised too.
3. What are you actually talking to in ChatGPT (non-thinking model)? → A neural-network simulation of a skilled human labeler following the company's labeling instructions, built on pretraining knowledge – with fixed compute per token and different cognition.
4. Explain the difference between knowledge in parameters and in the context window, and a practical consequence. → Parameters = vague, lossy recollection; context window = working memory with direct access. So paste relevant documents into the prompt and use tools like web search.
5. Give two causes of hallucination and two mitigations. → Causes: SFT data models confident answers; the model samples plausible tokens without looking things up. Mitigations: train "I don't know" for empirically unknown facts (Meta's probing); tool use (web search) to fill the context.
6. Why do LLMs fail at counting letters in "strawberry" or comparing 9.11 and 9.9, yet solve Olympiad problems? → Tokens hide characters, counting in one forward pass is hard, and capabilities are jagged ("Swiss cheese"); some failures (9.11) aren't fully understood.
7. How do SFT and RL differ in where the training sequences come from? → SFT: human-written (or human-curated) ideal responses to imitate; RL: the model's own sampled solutions that reached the correct answer.
8. Why does RL work "indefinitely" for Go or math but not in RLHF? → Go/math have ungameable scoring (win/loss, exact answer); RLHF's reward model is a neural net that RL can exploit with adversarial outputs, so training must stop early.
9. What does AlphaGo's Move 37 suggest for LLMs? → RL can find strategies outside the human distribution; LLM reasoning might eventually find novel analogies or ways of thinking, given large diverse problem sets.
10. What is Karpathy's overall advice for using LLMs at work? → Use them as tools for inspiration and first drafts, use thinking models or code tools for hard reasoning/maths, always verify output, and take responsibility for your final work.
