---
id: 10
concept: Prompt versus context engineering
title: Context Engineering vs. Prompt Engineering
source: https://www.youtube.com/watch?v=vD0E3EUb8-8
channel: IBM Technology (presenter not named in transcript)
length: 7:35 (approx)
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Context Engineering vs. Prompt Engineering

## Core idea
Prompt engineering is the craft of wording the input text (instructions, examples, formatting cues) that steers an LLM. Context engineering is the broader, system-level discipline of programmatically assembling everything the model sees at inference time – prompts plus retrieved documents, memory, state and tools – so it can plausibly complete the task. Prompt engineering is one component inside context engineering: it gives "better questions", context engineering gives better systems.

## Key concepts
- **Prompt engineering** – designing the input text to an LLM (instructions, examples, format cues) to steer its behaviour and output.
- **Context engineering** – programmatically building the full set of inputs the LLM sees during inference (prompt, retrieved docs, memory, tools) to deliver accurate responses.
- **Role assignment** – telling the model who it is (a persona); it then adopts that persona's expertise, vocabulary and concerns.
- **Few-shot examples** – giving 2–3 input/output pairs ("show, don't just tell") so the model copies the exact format/style (e.g., JSON field names).
- **Chain-of-thought (CoT) prompting** – asking the model to reason step by step / explain its reasoning, so it does not jump to conclusions; strong for complex reasoning. Described as popular *before* RL-trained reasoning models.
- **Constraint setting** – explicitly defining boundaries (length limits, "only use the provided context") to stop tangents.
- **Short-term memory** – e.g., summarising long conversations to stay within the context window so earlier turns are not lost.
- **Long-term memory** – uses vector databases to retrieve user preferences, past trips, learned patterns.
- **State management** – tracking where the agent is in a multi-step process so it does not lose context mid-task.
- **RAG (retrieval augmented generation)** – connects the agent to dynamic knowledge sources; uses hybrid search (semantic + keyword) and returns only the relevant sections, not whole documents.
- **Tools** – bridge the gap between the LLM and the outside world (query databases, call APIs, run code). Context engineering defines the tool interfaces/descriptions: what the tool does, when to use it, what constraints apply.
- **Dynamic prompt injection** – a static base prompt whose variables are filled at runtime from state, memory and RAG results.

## Key points with timestamps
- 0:00 – Definition of prompt engineering (input text incl. instructions, examples, formatting).
- 0:19 – Definition of context engineering: assembling everything the LLM sees, incl. retrieved docs, memory, tools.
- 0:34 – Example agent "Agent Graeme", a travel-booking agent.
- 0:44 – Prompt "book me a hotel in Paris for the DevOps conference" → books a hotel in Paris, Kentucky instead of Paris, France.
- 1:09 – Can be seen as a prompt failure (not specific) or a context failure (agent could have used a tool to check calendar / look up conference).
- 1:30 – Follow-up prompt → books the Ritz at €900/night; failure due to missing context: company travel policy (e.g., a JSON file with max hotel rates) was not provided.
- 2:03 – Summary distinction: prompt engineering = wording the instruction; context engineering = system-level provision of what the model needs.
- 2:19 – Prompt engineering is "part art, part science"; widely adopted techniques follow.
- 2:28 – Role assignment (e.g., senior Python developer reviewing for security vulnerabilities).
- 3:00 – Few-shot examples (2–3 input/output pairs; show desired JSON).
- 3:23 – Chain-of-thought prompting ("think step by step"), popular before RL-trained reasoning models.
- 3:50 – Constraint setting (e.g., limit to 100 words; only use provided context).
- 4:08 – Context engineering builds dynamic agentic systems; components follow.
- 4:16 – Memory: short-term (summarising) vs long-term (vector DB).
- 4:48 – State management across multi-step trip booking (flight, hotel, ground transport; did the flight succeed? arrival time for transfer?).
- 5:18 – RAG with hybrid search; returns only relevant parts/exceptions of the travel policy.
- 5:58 – Tools: LLMs alone cannot check databases, call APIs, run code; tool descriptions guide correct use.
- 6:30 – Prompt engineering is itself part of context engineering: base prompt (e.g., "analyze security logs for anomalies") injected at runtime with recent alerts and known false positives.
- 7:04 – Final prompt may be ~80% dynamic content, ~20% static instructions.
- 7:15 – Combined properly → hotel in Paris, France, under budget, near venue; joke ending: approval takes 6–8 weeks, conference in 2 weeks.

## Numbers / facts mentioned
- Few-shot: 2 or 3 examples.
- Constraint example: limit to 100 words.
- Ritz hotel at €900 per night.
- Final prompt ≈ 80% dynamic content / 20% static instructions.
- Approval time joke: 6–8 weeks vs conference in two weeks; conference originally "next month".
- Hotel names: Best Western Paris Inn (Paris, Kentucky), Ritz (Paris, France).

## Examples and analogies used
- "Secret Agent Graeme" travel-booking agent; Paris, Kentucky vs Paris, France confusion.
- Overspending at the Ritz because the company travel policy was not in context (could be a JSON file with max rates).
- Persona: senior Python developer doing security code review.
- Few-shot for JSON output with specific field names.
- Multi-step trip booking for state management.
- Security-log anomaly prompt injected with recent alerts and known false positives.

## Business / practical implications
- Agent failures are often context failures, not just prompt wording: give agents access to calendars, policies (e.g., expense/travel policy) and lookup tools.
- Company policies should be retrievable (via RAG) in relevant fragments so agents respect budgets/rules.
- Even a well-performing agent still hits organisational processes (manager/HR/finance approval).

## Practice questions
1. Distinguish prompt engineering from context engineering. → Prompt engineering = crafting the input text (instructions, examples, format); context engineering = programmatically assembling everything the model sees at inference (prompt, memory, state, RAG docs, tools). Prompt engineering is part of context engineering.
2. Why did Agent Graeme book a hotel in Paris, Kentucky, and how could each discipline fix it? → Prompt was vague (prompt fix: specify France); agent lacked context (context fix: tool to check calendar or look up the conference location).
3. Name and explain four prompt engineering techniques. → Role assignment (persona), few-shot examples (2–3 I/O pairs), chain-of-thought (reason step by step), constraint setting (explicit limits, e.g., 100 words / only provided context).
4. Contrast short-term and long-term memory in agents. → Short-term: summarising long conversations to fit the context window; long-term: vector databases storing preferences, past trips, learned patterns.
5. What is state management and why is it needed? → Tracking progress in a multi-step task (e.g., was the flight booked, arrival time) so the agent does not lose context mid-task.
6. How does RAG contribute to context engineering? → Connects to dynamic knowledge; hybrid (semantic + keyword) search returns only the relevant sections (e.g., of a travel policy), not the whole document.
7. What role do tool descriptions play, and what share of a final prompt may be dynamic? → They tell the LLM what a tool does, when to use it and its constraints; the final prompt might be ~80% dynamic content and ~20% static instructions.
