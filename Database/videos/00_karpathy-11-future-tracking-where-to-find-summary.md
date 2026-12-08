---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Preview of things to come, keeping track of LLMs, where to find LLMs, grand summary
concept: Future directions, resources and providers, and the end-to-end recap
time_range: 3:09:39–3:31:17 (end)
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Preview of things to come; keeping track of and finding LLMs; grand summary

## Core idea
Coming trends: native multimodality (audio/images tokenised like text), long-running agents supervised by humans, models becoming pervasive and able to use computers, and open research questions like test-time training because context windows won't scale indefinitely. To track the field: LM Arena, the AI News newsletter, X. To use models: providers' own sites for proprietary models, inference providers (together.ai) for open weights, Hyperbolic for base models, LM Studio to run small models locally. Grand summary: a ChatGPT answer is a neural-network simulation of a labeler following labeling instructions; thinking models add RL-discovered reasoning that is genuinely new.

## Key concepts (definitions)
- **Multimodality**: audio tokenised via slices of the spectrogram; images via patches; token streams of text, audio and images interleaved in one model – no fundamental change, just more tokens.
- **Agents**: models performing long, multi-step jobs over seconds to hours with error correction, reporting progress; humans supervise. **Human-to-agent ratio** (analogy to human-to-robot ratio in factories).
- **Computer use**: model takes keyboard/mouse actions for you (e.g. ChatGPT's Operator).
- **Test-time training**: today parameters are fixed after training; the only learning at inference is in-context learning. Humans update "parameters" (e.g. during sleep); no equivalent yet. Needed because context windows are finite/precious, especially for long multimodal tasks (video).
- **LM Arena**: leaderboard ranking models by blind human pairwise comparisons.
- **Open weights / MIT licence**: DeepSeek ranked #3 with MIT licence – unprecedented for such a strong model.
- **Distilled models / lower precision**: smaller versions (e.g. of DeepSeek) and reduced precision (vs native FP8 for DeepSeek, BF16 for Llama) let models fit on a laptop.

## Key points with timestamps (h:mm:ss – point)
- 3:09:48 – Models will rapidly become multimodal (hear/speak, see/paint), natively in the LLM.
- 3:10:36 – Audio via spectrogram slices, images via patches → tokens.
- 3:11:14 – Today we hand models single tasks "on a silver platter"; they can't yet coherently string tasks over long periods; agents are coming.
- 3:12:19 – Human-to-agent ratios; humans become supervisors.
- 3:12:35 – More pervasive/invisible integration; computer-using agents (Operator).
- 3:13:16 – Research: test-time training; longer context windows alone won't scale to long multimodal tasks.
- 3:15:09 – Resource 1: LM Arena – Google (Gemini) on top, OpenAI right behind, DeepSeek #3 (MIT licence); xAI, Anthropic Sonnet at #14, Meta Llama (open weights) lower.
- 3:16:57 – Arena has become somewhat gamed in recent months; e.g. Claude Sonnet widely used but ranked #14, Gemini ranked high but used less → use as first pass, then test models on your tasks.
- 3:17:37 – Resource 2: AI News newsletter (by swyx and friends), nearly every other day, very comprehensive, partly LLM-generated with human-overseen summaries.
- 3:18:15 – Resource 3: X/Twitter – follow people you trust.
- 3:18:37 – Proprietary models: provider sites (chatgpt.com, gemini.google.com or AI Studio).
- 3:19:01 – Open-weights models (DeepSeek, Llama): inference providers – together.ai playground.
- 3:19:24 – Base models are rarely hosted; Hyperbolic serves Llama 3.1 base.
- 3:19:54 – Local: LM Studio (ugly, confusing UI with too many models) – ran Llama 3.2 Instruct 1B on a MacBook Pro GPU; eject to free RAM.
- 3:21:46 – Grand summary: query → tokens inserted into the conversation protocol → one token sequence → model autocompletes.
- 3:23:21 – Pretraining = knowledge acquisition; SFT = where personality comes in (e.g. ~1 M curated conversations, labelers with instructions, much synthetic help).
- 3:24:32 – Answer = neural-net simulation of an OpenAI labeler who read instructions and spent ~2 hours writing the ideal response – but a lossy simulation with fixed compute per token and different cognition.
- 3:26:03 – Consequences: hallucinations, Swiss cheese capabilities (tokens to think, counting, 9.11 vs 9.9).
- 3:27:09 – Thinking models (o3-mini) differ: GPT-4o has RLHF (not real RL); thinking models use RL to discover thinking strategies like an inner monologue – something new, not just labeler imitation.
- 3:28:54 – Open question: do thinking strategies learned in verifiable domains transfer to unverifiable ones (creative writing)? Unknown.
- 3:29:26 – RL for LLMs is primordial; in principle capable of a "Move 37" for open-domain thinking (analogies no human had); mostly shines in math/code for now.
- 3:30:12 – Karpathy uses models tens or hundreds of times daily; expects big wealth creation; use as tools, check their work, own your product.

## Numbers / facts / named models, datasets, papers mentioned
- LM Arena: Google #1, OpenAI #2, DeepSeek #3 (MIT licence), Anthropic Sonnet #14, plus xAI, Meta Llama.
- AI News newsletter (swyx), roughly every other day.
- Providers: chatgpt.com, gemini.google.com / AI Studio, together.ai, Hyperbolic (Llama 3.1 base), LM Studio.
- DeepSeek native FP8; Llama BF16; Llama 3.2 Instruct 1B run locally.
- SFT size in summary: e.g. ~1 million conversations; imagined labeler spends ~2 hours per answer.
- ChatGPT Operator (computer use).

## Examples and analogies used
- Human-to-robot ratio in factories → human-to-agent ratio.
- Brain updating parameters during sleep vs fixed model weights.
- Asking an OpenAI labeler who takes 2 hours, but getting an instant neural simulation.
- Move 37 for open-domain reasoning.

## Practice questions
1. How can LLMs become multimodal without a fundamentally new approach? → Tokenise audio (spectrogram slices) and images (patches) and train on interleaved token streams like text.
2. What will change with agents, per Karpathy? → Models do long-running multi-step jobs and report progress; humans become supervisors (human-to-agent ratio).
3. What is test-time training and why might it be needed? → Learning/updating parameters during use; currently only in-context learning exists, and finite context windows won't scale to very long multimodal tasks.
4. Why does Karpathy only partially trust LM Arena? → It seems to have become somewhat gamed; rankings don't match actual usage (e.g. Sonnet at #14), so test models yourself.
5. Where would you run a base model, an open-weights chat model, and a small local model? → Hyperbolic (Llama 3.1 base); together.ai; LM Studio (distilled/low-precision models).
6. How does a thinking model's answer differ conceptually from GPT-4o's? → GPT-4o is mostly a simulation of labelers (SFT + RLHF); thinking models add RL-discovered reasoning strategies that are emergent, not imitations.
