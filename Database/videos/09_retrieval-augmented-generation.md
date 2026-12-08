---
id: 09
concept: Retrieval-augmented generation (RAG)
title: What is Retrieval-Augmented Generation?
source: https://www.youtube.com/watch?v=T-D1OfcDW1M
channel: IBM Technology (Marina Danilevsky, Senior Research Scientist, IBM Research)
length: 6:21
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What is Retrieval-Augmented Generation?

## Core idea
RAG is a framework that makes LLMs more accurate and up to date. Instead of answering only from what it learned in training (its parameters), the LLM is instructed to first retrieve relevant content from a content store, combine it with the user's question, and only then generate an answer. This tackles two LLM problems – answers with no source and out-of-date answers – and lets the model cite evidence or say "I don't know". Its quality depends on a good retriever as well as a good generator.

## Key concepts
- **Generation**: an LLM producing text in response to a user query (the **prompt**).
- **LLM challenges** (as framed in the video): (1) **no source** – confident answers without supporting evidence; (2) **out of date** – knowledge frozen at training time.
- **Parameters**: where the LLM's training-time knowledge lives; plain LLMs answer from these.
- **Content store**: the retrieval source; can be **open** (e.g. the internet) or **closed** (a collection of documents, policies, etc.).
- **Retrieval-augmented**: the LLM first asks the content store for information relevant to the query.
- **RAG prompt (three parts)**: the instruction to follow + the retrieved content + the user's question.
- **Grounding**: basing the answer on retrieved primary source data rather than memory.
- **Retriever**: the component fetching content; if weak, answerable questions may go unanswered.
- **"I don't know" behaviour**: if the data store can't reliably answer, the model should decline rather than invent a believable answer.

## Key points with timestamps
- 0:00 – LLMs get some things very right and others wrong. Presenter introduces RAG as a way to improve accuracy and currency.
- 0:22 – "Generation" = LLM generating text from a prompt; LLMs can show undesirable behaviour.
- 0:41 – Anecdote: kids ask which planet has the most moons; she answers Jupiter with 88 moons from an old article, from memory.
- 1:06 – Two problems with her answer: no source, and out of date. These mirror common LLM challenges.
- 1:46 – Checking a reputable source (NASA) gives Saturn with 146 moons – and the number keeps changing as more moons are discovered. Answer is now grounded, not hallucinated, and no personal info leaked.
- 2:18 – A plain LLM would confidently answer Jupiter from its training parameters – wrong, yet confident.
- 2:52 – RAG adds a content store (open like the internet, or closed like documents/policies); the LLM first retrieves relevant info → answer becomes Saturn.
- 3:35 – Flow: user prompts LLM → (plain model answers directly) vs RAG: instruction says retrieve relevant content first, combine with question, then generate.
- 4:13 – Prompt now has three parts (instruction, retrieved content, question); the model can also give evidence for its answer.
- 4:30 – Fixing "out of date": no retraining needed – just update/augment the data store; next query retrieves latest info.
- 4:57 – Fixing "no source": model instructed to attend to primary source data and can give evidence → less likely to hallucinate or leak data, since it relies less on training-only knowledge.
- 5:21 – Positive behaviour: saying "I don't know" when the store can't answer reliably, instead of misleading the user.
- 5:41 – Downside: a weak retriever may fail to supply good grounding, so answerable questions go unanswered.
- 5:57 – IBM and others work on both sides: better retrievers (best quality grounding data) and better generators (richest final response).

## Numbers / facts mentioned
- Presenter: Marina Danilevsky, Senior Research Scientist, IBM Research.
- Outdated answer: Jupiter with 88 moons.
- Updated answer (from NASA, per the video): Saturn with 146 moons; count keeps changing.
- "About 30 years ago" – when the presenter loved space as a child.
- Source named: NASA.

## Examples and analogies used
- Mother answering her kids' "planet with the most moons" question from memory (no source, outdated) vs looking it up at NASA (grounded, current).
- Open content store = internet; closed = a collection of documents or policies.
- Future discoveries could make Jupiter the answer again – the store is just updated.

## Business / practical implications
- Companies can point an LLM at a closed store of their own documents/policies to get grounded, sourced answers.
- Keeping answers current means updating the data store, not retraining the model.
- RAG reduces hallucination and data leakage and supports evidence/citations – useful where trust matters.
- Invest in retrieval quality: a poor retriever causes missed answers even when the information exists.

## Practice questions
1. What two LLM challenges does RAG address? → Lack of a source for answers, and out-of-date knowledge.
2. Describe the RAG process. → User asks a question; the LLM is instructed to first retrieve relevant content from a content store, combine it with the question, then generate the answer (with evidence).
3. What are the three parts of a RAG prompt? → The instruction, the retrieved content, and the user's question.
4. How does RAG keep answers current without retraining? → New/updated information is added to the data store; the next query retrieves the latest content.
5. Why does RAG reduce hallucination and data leakage? → The model grounds its answer on primary source data and relies less on knowledge learned only during training; it can also show evidence.
6. What is the risk if the retriever is poor? → The LLM lacks good grounding information, so a question that is answerable may get no (or an "I don't know") answer.
7. Distinguish open and closed content stores. → Open: e.g. the internet; closed: a defined collection of documents or policies.
