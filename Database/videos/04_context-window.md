---
id: 04
concept: Context windows
title: What is a Context Window? Unlocking LLM Secrets
source: https://www.youtube.com/watch?v=-QVoIxEpFkM
channel: IBM Technology (Martin Keen)
length: ~11:15
type: study notes (paraphrased from the video transcript, not verbatim)
---

# What is a Context Window?

## Core idea
The context window is an LLM's working memory: the maximum number of **tokens** it can attend to at once. Anything outside it is forgotten, which can lead the model to guess and hallucinate. Bigger windows help but cost quadratically more compute, can hurt performance ("lost in the middle") and enlarge the attack surface.

## Key concepts
- **Context window**: the model's working memory; determines how long a conversation can go before earlier details are lost. Measured in tokens.
- **Token**: the smallest unit of language an AI model processes — can be a character, part of a word, a whole word or a short phrase.
- **Tokenizer**: the tool that converts text into tokens; different tokenizers can split the same text differently.
- **Self-attention**: transformer mechanism that computes weight vectors expressing how relevant each token is to every other token; the window size caps how many tokens can be attended to at once.
- **System prompt**: (often hidden) instructions placed in the context window that condition the model's behaviour.
- **RAG content**: supplementary information retrieved from external sources and inserted into the context window at inference.
- **Jailbreaking**: embedding malicious instructions (e.g. deep inside a long input) to get past safety mechanisms.

## Key points with timestamps
- 0:00 – Context window = working memory.
- 0:17 – Illustration with made-up "IBU" (international blah units): short conversation fits fully in the window.
- 1:30 – Longer conversation exceeds the window → earlier messages unavailable.
- 2:23 – Model then infers/guesses earlier content → can cause hallucinations.
- 2:57 – Windows are actually measured in tokens.
- 3:12 – Humans' smallest unit = a character; AI's = a token.
- 3:53 – Letter "a" examples: separate word = own token; prefix in "amoral" = separate token from "moral"; inside "cat" = not its own token.
- 5:14 – Tokenizers; rule of thumb ~1.5 tokens per English word.
- 6:08 – Self-attention computes relevance weights between tokens.
- 6:50 – Window sizes have grown rapidly.
- 7:23 – What fills the window: user input, model responses, system prompt, attached documents, source code, RAG data.
- 8:53 – Challenges of large windows: compute, performance, safety.

## Numbers / facts mentioned
- ~1.5 tokens per regular English word → 100 words ≈ 150 tokens.
- Early LLMs the presenter used: ~2,000-token windows.
- IBM Granite 3: 128,000-token window; other models larger still.
- Compute scales **quadratically** with sequence length: doubling input tokens → ~4× processing power.
- A 2023 paper: models perform best when relevant information is near the **beginning or end** of the context; performance drops for information in the middle.

## Challenges of long context windows
1. **Compute**: quadratic scaling, because each new token's relation to every preceding token is computed.
2. **Performance**: models can be overwhelmed by detail, take shortcuts, and handle mid-context information worse.
3. **Safety**: longer attack surface for adversarial prompts; harmful instructions buried deep in input are harder to detect (jailbreaking).

## Practice questions
1. **What is a context window and what happens when a conversation exceeds it?** → The model's working memory measured in tokens; earlier content falls out, the model must guess and may hallucinate.
2. **What is a token? Give an example of different tokenisation of the same letter.** → Smallest unit an LLM processes; "a" as a word = token, in "amoral" = separate prefix token, in "cat" = not a separate token.
3. **Roughly how many tokens is 100 English words?** → About 150 (≈1.5 tokens/word).
4. **List four things besides the chat itself that consume context window space.** → System prompt, attached documents, source code, RAG-retrieved data.
5. **Why does doubling the input require ~4× compute?** → Self-attention computes relations between each token and all preceding tokens → quadratic scaling.
6. **What did the 2023 paper find about position of information?** → Best performance when relevant info is at the beginning or end; worse in the middle.
7. **Why can a larger context window be a security risk?** → Larger attack surface; malicious instructions can be hidden deep in the input, making jailbreaks harder to filter.
