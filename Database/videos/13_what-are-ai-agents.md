---
id: 13
concept: AI agents
title: What are AI Agents?
source: https://www.youtube.com/watch?v=F8NKVhkZZWI
channel: IBM Technology (presenter not formally introduced; uses the name "Maya" for herself in an example)
length: 12:25 (approx)
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What are AI Agents?

## Core idea
Generative AI is shifting from standalone (monolithic) models to compound AI systems, where a model is combined with other modular components (databases, tools, verifiers). Most compound systems use control logic programmed by a human; an AI agent is a compound system where an LLM is put in charge of the control logic. LLM agents have three capabilities – reason, act (via tools) and access memory – and a popular configuration is ReAct. How much autonomy to give is a trade-off: programmatic systems suit narrow problems, agentic ones suit complex, varied tasks.

## Key concepts
- **Monolithic model** – a model used on its own; limited by its training data (what it knows / tasks it can solve) and hard to adapt (tuning needs data and resources).
- **Compound AI system** – a modular system combining models (tuned models, LLMs, image models) with programmatic components (output verifiers, query decomposition, database search, tools); applies system-design principles; faster to adapt than tuning a model.
- **RAG** – named as one of the most popular compound AI systems.
- **Control logic** – the path a program follows to answer a query; in most compound systems it is programmatic (defined by a human).
- **Agentic approach** – putting an LLM in charge of the control logic, enabled by improved LLM reasoning.
- **Think fast vs think slow** – fast = act as programmed without deviating; slow = plan, tackle each part, see where stuck, readjust the plan.
- **Three capabilities of LLM agents**:
  - **Reason** – model at the core, prompted to plan and reason about each step.
  - **Act** – via **tools**: external programs the model decides when/how to call (web/database search, calculator, code manipulating a database, another LLM e.g. for translation, APIs).
  - **Access memory** – (a) the model's stored inner logs/"thinking out loud", and (b) conversation history with the human, enabling personalisation.
- **ReAct** – agent configuration combining reasoning and acting: prompt the model to think slowly and plan, act (optionally with tools), observe the result (incl. wrong answers/errors), and iterate on the plan until reaching a final answer.
- **Sliding scale of AI autonomy** – system designer chooses how much autonomy to give depending on the trade-offs for the problem.

## Key points with timestamps
- 0:00 – Claim: 2024 will be the year of AI agents; explained through shifts in generative AI.
- 0:10 – Shift 1: from monolithic models to compound AI systems.
- 0:26 – Model limits: bounded by training data; hard/costly to adapt via tuning.
- 0:55 – Example: asking a model how many vacation days are left → incorrect, since the model lacks the personal, sensitive data.
- 1:30 – Models alone are still useful (summarising, first drafts of emails/reports); value unlocks when integrated into systems/processes.
- 1:52 – System solution: model generates a search query for the vacation database, gets result, generates answer ("ten days left") → correct.
- 2:33 – This is a compound AI system; systems are modular (models + programmatic components such as output verifiers, query decomposition, database search, tools).
- 3:30 – Systems are easier and quicker to adapt than tuning a model.
- 4:00 – RAG is among the most popular compound AI systems.
- 4:11 – A weather query fails in the vacation system because its fixed path always searches the vacation policy database → introduces control logic.
- 4:43 – Most compound systems have programmatic (human-defined) control logic.
- 5:00 – Agents: LLM put in charge of control logic, possible due to improved reasoning; can break down problems and plan.
- 5:23 – Spectrum: think fast (follow programme) vs think slow (plan, iterate).
- 6:05 – LLM controlling logic = agentic approach.
- 6:13 – Capability 1: reason.
- 6:35 – Capability 2: act via tools (search, calculator, DB code, other LLMs, APIs).
- 7:25 – Capability 3: memory (inner reasoning logs; conversation history for personalisation).
- 8:01 – ReAct: reasoning + acting; plan → act (tools) → observe → iterate → final answer.
- 9:17 – Complex example: how many 2-ounce sunscreen bottles for a Florida trip next month.
- 9:43 – Sub-steps: vacation days (from memory), sun hours (weather forecast), recommended sunscreen dosage per hour (public health website), math to convert into 2-oz bottles; many possible paths → modular.
- 10:29 – Compound AI systems are here to stay and will become more agentic.
- 10:49 – Sliding scale of autonomy; narrow, well-defined problems → programmatic route more efficient (agent may loop unnecessarily).
- 11:36 – Complex, varied tasks (e.g., solving GitHub issues independently) → agentic route, since configuring every path is too much effort.
- 11:59 – Early days of agent systems; rapid progress combining system design with agentic behaviour; human in the loop in most cases while accuracy improves.

## Numbers / facts mentioned
- "2024 will be the year of AI agents" (presenter's claim).
- Example answer: 10 vacation days left.
- 2-ounce sunscreen bottles; trip to Florida next month.
- Three agent capabilities: reason, act, memory.
- ReAct named as a popular agent configuration.

## Examples and analogies used
- Vacation-days question: fails with a model alone, works with a database-connected compound system.
- Weather question failing in the fixed-path vacation system (illustrates control logic).
- Thinking fast vs slow: answering the first thought vs taking an afternoon to break down a complex problem.
- Sunscreen-bottle planning problem for Florida (illustrates ReAct, memory, tools).
- Solving GitHub issues independently as a suitable agentic task.

## Business / practical implications
- Value comes from integrating models into existing processes and data (e.g., HR/vacation databases), not from the model alone.
- Choose autonomy level by problem: narrow, repetitive queries → programmatic control logic (efficient, consistent); broad, complex tasks → agents.
- Keep a human in the loop for most agentic deployments for now.

## Practice questions
1. What are the limitations of monolithic models? → Limited by training data (knowledge and tasks) and hard to adapt, as tuning requires data and resources.
2. What is a compound AI system? Give an example. → A modular system combining models with programmatic components (search, verifiers, tools); e.g., RAG or the vacation-days database system.
3. What is control logic, and how does it differ between a typical compound system and an agent? → The path a program takes to answer a query; human-programmed in most compound systems, LLM-controlled in agents.
4. Name and explain the three capabilities of LLM agents. → Reason (plan and reason about steps), act (call tools such as search, calculator, APIs, other models), memory (inner logs and conversation history).
5. Describe the ReAct loop. → Model plans (thinks slowly), acts with tools, observes the result/errors, and iterates the plan until a final answer.
6. When is a programmatic approach preferable to an agentic one? → For narrow, well-defined problems where every query is answered the same way; agents might loop unnecessarily.
7. Which sub-tasks did the sunscreen example require? → Vacation days (memory), expected sun hours (weather forecast), sunscreen dosage per hour (health website), math to convert to 2-oz bottles.
