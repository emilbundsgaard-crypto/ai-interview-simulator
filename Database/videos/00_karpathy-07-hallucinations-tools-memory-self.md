---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Hallucinations, tool use, knowledge vs working memory, knowledge of self
concept: LLM psychology – why models make things up, how to mitigate it, and the model's (lack of) self
time_range: 1:20:32–1:46:56
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Hallucinations, tool use, knowledge/working memory, knowledge of self

## Core idea
"LLM psychology" = emergent cognitive effects of the training pipeline. Hallucinations arise because SFT data answers "who is X?" confidently, so the model imitates that confident style even when it doesn't know. Two mitigations: (1) add training examples where the correct answer is "I don't know" for facts the model empirically doesn't know; (2) give the model tools (e.g. web search) so it can pull facts into its context window. Parameters = vague recollection; context window = working memory. The model also has no persistent self: its claimed identity is either a statistical guess or bolted on via SFT data or a system message.

## Key concepts (definitions)
- **Hallucination**: model fabricating information; the model imitates the confident answer format of its training data rather than looking anything up ("statistical token tumbler").
- **Knowledge-boundary probing (Meta, Llama 3 "factuality")**: take a paragraph from a training document, have an LLM generate factual Q&A, ask the model each question several times, use an LLM judge to compare with the correct answer; if it consistently fails, add a training conversation whose answer is "I'm sorry, I don't know / don't remember".
- **Uncertainty "neuron"**: Karpathy's intuition that something inside the network likely represents uncertainty, but isn't wired to saying "I don't know" until such examples are trained in.
- **Tool use**: model emits special tokens (e.g. `search_start` query `search_end`); the inference program pauses sampling, runs the search (e.g. Bing for OpenAI, or Google), pastes retrieved text into the context window, and generation continues. Taught by a few thousand example conversations.
- **Knowledge in parameters = vague recollection** (like something read a month ago); **knowledge in context window = working memory** (directly accessible).
- **Knowledge of self**: the model has no persistent existence – boots up, processes tokens, shuts down; context is wiped each conversation.
- **Hardcoded identity data**: e.g. OLMo's SFT mixture contains 240 hardcoded conversations about itself (out of ~1 M).
- **System message**: hidden message at the start of the conversation telling the model its name, maker, training date, knowledge cutoff, etc.

## Key points with timestamps (h:mm:ss – point)
- 1:20:33 – Start of "LLM psychology"; hallucinations were worse in older models, improved via mitigations.
- 1:21:13 – Training examples (Tom Cruise, John Barrasso, Genghis Khan) all answered confidently → model imitates that for unknown "Orson Kovacs" (made-up name).
- 1:23:13 – Hugging Face inference playground, Falcon 7B (old model): invents author, fictional TV character, baseball player – different each sample.
- 1:24:48 – Modern ChatGPT says it doesn't know the person (without tools) – hallucination improved.
- 1:26:09 – Meta's Llama 3 paper: interrogate model to find its knowledge boundary.
- 1:27:48 – Worked example with a Wikipedia featured article (Dominik Hašek): Mistral 7B knows the team (Buffalo Sabres) but not the Stanley Cup count (correct: 2; model says 4, or none) → add "I don't know" example.
- 1:32:19 – Mitigation 2: let the model look things up, like humans do.
- 1:33:45 – Special tokens for search; retrieved text enters the context window.
- 1:37:12 – ChatGPT example: search for Orson Kovacs, citing sources; "don't use any tools" makes it rely on memory; Hašek question answered from memory (2), or with search citing Wikipedia.
- 1:39:38 – Key psychology point: parameters = vague recollection; context = working memory (like human memory vs what you just experienced).
- 1:40:10 – Practical: summarise chapter 1 of Pride and Prejudice – works from memory for famous works, but pasting the chapter in gives higher quality.
- 1:41:47 – "What model are you / who built you?" is somewhat nonsensical; Falcon claims it's built by OpenAI on GPT-3 – likely hallucinated label because ChatGPT/OpenAI text is abundant online, not proof it was trained on OpenAI data.
- 1:44:31 – OLMo (Allen AI, fully open source): 240 hardcoded identity conversations in SFT mixture.
- 1:45:51 – System messages can also "remind" the model of identity (e.g. ChatGPT-4o, date, cutoff); hidden tokens in the context window.

## Numbers / facts / named models, datasets, papers mentioned
- Falcon 7B (instruct) – old model, hallucinates.
- Llama 3 paper (Meta), factuality section.
- Mistral 7B used as interrogated model; LLM judge for scoring; ask ~3 (or 5) times.
- Dominik Hašek: Buffalo Sabres, 2 Stanley Cups.
- Web tool: Bing (OpenAI) or Google; few thousand training examples for tool use.
- OLMo (Allen Institute for AI): ~1 M SFT conversations, 240 hardcoded identity ones.

## Examples and analogies used
- "Orson Kovacs" made-up person.
- Looking something up = refreshing working memory.
- Summarising a chapter is better if you've just re-read it – same for the model when the text is pasted in.
- Model as a "token tumbler" that is restarted from scratch every conversation.

## Practice questions
1. Why do LLMs hallucinate, per Karpathy? → SFT data shows "who is X" questions answered confidently, so the model imitates that style and samples a plausible guess even when it doesn't know.
2. Describe Meta's mitigation for hallucinations. → Generate factual Q&A from training documents, quiz the model repeatedly, use an LLM judge; where it fails, add training examples answering "I don't know".
3. How does web-search tool use work mechanically? → The model emits special search tokens with a query; the inference program pauses, runs the search, inserts results into the context window, and the model continues with that text available.
4. Contrast knowledge in parameters and in the context window. → Parameters: vague, lossy recollection; context window: working memory, directly accessible and reliable.
5. Practical tip derived from this? → Paste relevant source text into the prompt rather than relying on the model's memory.
6. Why might a non-OpenAI model claim to be made by OpenAI? → Without explicit identity training, it guesses from internet data where ChatGPT/OpenAI dominate; identity must be set via SFT examples or a system message.
