---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Base models (Llama 3.1 base model inference)
concept: What a base model is, model releases, and how base models behave
time_range: 0:42:52–0:59:23
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Base models: Llama 3.1 base model inference

## Core idea
The output of pretraining is a **base model**: an internet-document simulator at the token level, a "glorified" (very expensive) autocomplete – not yet an assistant. Its parameters are a lossy compression of the internet, so knowledge can be elicited with clever prompting, but it is vague, probabilistic and can be memorised (regurgitation) or invented (hallucination). Few-shot prompts and in-context learning make base models usable, even as a makeshift assistant.

## Key concepts (definitions)
- **Base model**: the model at the end of pretraining; generates remixes of internet text ("dreams internet pages"). Rarely released because it is only step one.
- **Model release** = (1) code describing the forward pass (usually a few hundred lines of Python, fairly standard) + (2) the parameters (e.g. ~1.5 B numbers for GPT-2) – the parameters are where the value is.
- **Instruct model**: the assistant version (released alongside the base model for Llama 3.1).
- **Lossy compression**: the parameters as a kind of "zip file" of the internet, but lossy – a "gestalt" of the internet.
- **Regurgitation**: reciting training text verbatim from memory; usually undesirable. Happens for high-quality sources (e.g. Wikipedia) that are sampled preferentially and seen for several epochs (~10 times).
- **Knowledge cutoff**: data ends at a date (Llama 3: end of 2023); prompts about later events lead the model to guess.
- **Hallucination**: the model taking its best probabilistic guess, producing plausible but made-up continuations.
- **Few-shot prompt / in-context learning**: giving several examples in the prompt; the model picks up the pattern while reading the context and continues it.

## Key points with timestamps (h:mm:ss – point)
- 0:42:57 – Big tech companies train models and some release base models.
- 0:44:15 – Release = code (forward pass) + parameters.
- 0:45:41 – Llama 3 (Meta): 405 B parameters, 15 T tokens; largest released base model Llama 3.1 405B; Instruct version also released.
- 0:46:59 – Hyperbolic serves the Llama 3.1 405B base model; set max tokens e.g. 128.
- 0:47:47 – "What is 2+2" is just a prefix; the base model may answer and then drift into philosophy; each run differs (stochastic).
- 0:49:46 – Next-token prediction forces the model to learn a lot about the world, stored in parameters.
- 0:50:41 – Prompt "top 10 landmarks in Paris" list to elicit knowledge; frequent facts are remembered better; can't fully trust it.
- 0:52:05 – Pasting the first sentence of Wikipedia's zebra article → near-verbatim recitation (regurgitation), eventually deviating.
- 0:54:24 – Knowledge cutoff end of 2023; prompted about the 2024 election, model invents running mates/opponents (Pence vs Clinton/Kaine in one sample; DeSantis vs Biden/Harris in another) – "parallel universes" = hallucination.
- 0:56:02 – Few-shot English→Korean translation (10 pairs) – model translates "teacher" correctly via in-context learning.
- 0:57:14 – Making an assistant from a base model: prompt written like a web page with a conversation between a helpful AI and a human (prompt drafted by ChatGPT), a few example turns, then the real question ("why is the sky blue") – works, but the model then continues by inventing the human's next question.
- 0:59:26 – Recap: pretraining → base model (token-level internet document simulator); next comes post-training.

## Numbers / facts / named models, datasets, papers mentioned
- GPT-2 release: 1.5 B parameter base model (2019), GitHub repo with code + weights.
- Llama 3 (Meta, paper): 405 B parameters, 15 T training tokens; Llama 3.1 405B base + Instruct.
- Hyperbolic: provider used to run the base model.
- Llama 3 knowledge cutoff: end of 2023.
- Wikipedia likely seen ~10 epochs.

## Examples and analogies used
- Base model as an expensive autocomplete / token simulator.
- 405 B parameters as a lossy zip file of the internet.
- Re-reading a text 100 times lets you recite it – models do the same, but more sample-efficiently (~10 times).
- 2024 election "parallel universe" continuations.
- Few-shot Korean translation; fake web-page conversation to make a base model act as an assistant.

## Practice questions
1. What two things make up a model release? → The code for the network's forward pass and the trained parameters (weights).
2. Why is a base model not an assistant? → It only continues token sequences like internet documents; it doesn't answer questions as a helpful assistant would.
3. Why does a base model recite Wikipedia almost verbatim? → High-quality sources are sampled more often (several epochs), so they are memorised – regurgitation.
4. What happens when you prompt a base model about events after its knowledge cutoff? → It guesses plausible continuations – hallucination – different on each sample.
5. What is in-context learning? → The model infers a pattern from examples in the prompt (few-shot) and continues it, e.g. translation.
6. How can you get assistant-like behaviour from a base model? → Format the prompt as a conversation between a helpful AI and a human with a few example turns, then add your question.
