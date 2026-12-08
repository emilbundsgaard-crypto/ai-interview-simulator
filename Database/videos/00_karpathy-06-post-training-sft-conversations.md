---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Pretraining to post-training; post-training data (conversations / SFT)
concept: Supervised finetuning on conversation datasets to turn a base model into an assistant
time_range: 0:59:23–1:20:32
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Pretraining to post-training: conversation data (SFT)

## Core idea
To turn the base model into an assistant, we keep training it with the same algorithm but swap the internet dataset for a dataset of multi-turn conversations. The assistant is "programmed by example": human labelers (now heavily helped by LLMs) write ideal responses following company labeling instructions (helpful, truthful, harmless). Conversations are encoded as token sequences using special tokens. What you talk to in ChatGPT is best seen as a statistical simulation of a (skilled) human labeler.

## Key concepts (definitions)
- **Post-training**: second stage; computationally much cheaper than pretraining (e.g. ~3 hours vs ~3 months on thousands of computers) because the dataset is much smaller.
- **Supervised finetuning (SFT)** dataset: conversations (human ↔ assistant, multi-turn) incl. personality and **refusals** for requests the company doesn't want to help with.
- **Programming by example**: behaviour is set implicitly through training data, not explicit code.
- **Human labelers**: contractors (e.g. via Upwork or Scale AI in InstructGPT) who write prompts and ideal assistant responses.
- **Labeling instructions**: company-written guidelines (often hundreds of pages): be helpful, truthful, harmless.
- **Conversation tokenization / chat protocol**: special tokens mark turns. GPT-4o example: `<|im_start|>` (Karpathy reads it as "imaginary monologue", unsure why), role (user/assistant), `<|im_sep|>`, the message, `<|im_end|>`. These special tokens are new, created in post-training. A 2-turn example = 49 tokens.
- **Inference in ChatGPT**: server appends `<|im_start|>assistant<|im_sep|>` and samples the response from there.
- **Synthetic SFT data**: modern datasets (e.g. UltraChat) are largely LLM-generated and then human-edited; "SFT mixtures" from many sources, millions of conversations.

## Key points with timestamps (h:mm:ss – point)
- 0:59:34 – Pretraining output = base model; we need an assistant → post-training.
- 1:00:38 – Post-training is cheaper but still extremely important.
- 1:01:10 – Example conversations: 2+2, follow-up with "*", friendly personality, refusal.
- 1:02:01 – Assistant programmed implicitly through datasets (hundreds of thousands of conversations).
- 1:03:20 – Throw away internet data, continue training on conversations; model rapidly adapts to the assistant's statistics.
- 1:04:07 – Pretraining ~3 months on thousands of computers vs post-training ~3 hours.
- 1:05:02 – Conversations must become token sequences; analogy to TCP/IP protocols; formats differ between LLMs ("wild west").
- 1:10:13 – InstructGPT paper (OpenAI, 2022): first time OpenAI described finetuning LMs on conversations; human contractors; example prompts (regain career enthusiasm, top 10 sci-fi books, translate to Spanish).
- 1:11:33 – Labeling instructions: helpful, truthful, harmless; usually hundreds of pages.
- 1:12:30 – InstructGPT data not released; open reproductions such as OpenAssistant (example: "monopsony" in economics, then "explain it to a dog").
- 1:13:45 – Can't cover all future prompts; with enough examples (~100,000) the model adopts the helpful/truthful/harmless persona; answers have a "similar vibe" rather than exact recitation.
- 1:15:06 – Field advanced: LLMs now help create these datasets; humans edit rather than write from scratch.
- 1:15:46 – UltraChat: mostly synthetic, millions of conversations, broad diversity.
- 1:16:55 – Dispelling magic: answers are a statistical simulation of labelers following instructions; labelers are often educated experts (e.g. for code).
- 1:18:32 – "Top 5 Paris landmarks": if in the SFT data, you get close to the labeler's ~20-minute researched list; if not, a more emergent answer combining pretraining knowledge with SFT style.

## Numbers / facts / named models, datasets, papers mentioned
- Pretraining ~3 months, thousands of computers; post-training ~3 hours (example).
- SFT datasets: hundreds of thousands of conversations; ~100,000 examples mentioned; modern ones millions.
- InstructGPT (OpenAI, 2022), section 3.4 on contractors (Upwork, Scale AI).
- OpenAssistant; UltraChat.
- GPT-4o chat format with `im_start`, `im_sep`, `im_end`; "user" token ID 428 (as read); 49-token example conversation.

## Examples and analogies used
- TCP/IP packet protocol analogy for chat formats.
- ChatGPT as an "instantaneous simulation" of an average, fairly skilled labeler.
- Paris landmarks: labeler doing ~20 minutes of internet research.

## Practice questions
1. What changes between pretraining and SFT, and what stays the same? → The dataset changes (internet text → conversations); the algorithm and everything else stay the same.
2. Why is post-training so much cheaper? → The conversation dataset is far smaller than internet text, so training takes hours not months.
3. How is a conversation fed to the model? → Encoded into a 1-D token sequence with special tokens marking turn starts/ends and roles (e.g. im_start, user/assistant, im_sep, im_end).
4. Where do SFT conversations come from? → Human labelers following company labeling instructions (helpful, truthful, harmless); today largely LLM-generated and human-edited (e.g. UltraChat).
5. What are you "really" talking to in ChatGPT, per Karpathy? → A statistical simulation of a human labeler following the company's instructions, combined with pretraining knowledge.
6. What happens if your exact question was not in the SFT data? → The model produces an emergent answer in the same style, drawing on pretraining knowledge.
