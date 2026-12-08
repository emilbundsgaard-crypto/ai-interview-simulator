---
id: 18
concept: Complete AI systems
title: What Is an AI Stack?
source: https://www.youtube.com/watch?v=RRKwmeyIc24
channel: IBM Technology (presenter not named in transcript)
length: 8:49
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What Is an AI Stack?

## Core idea
A useful AI system is more than a model. The AI stack has five layers – infrastructure, models, data, orchestration and application – and choices at every layer, from hardware to user interface, affect the solution's quality, speed, cost and safety. Understanding all layers matters whether you build from scratch or buy services that manage some layers for you.

## Key concepts
- **AI stack** – the set of layers needed to build AI systems that solve real problems, not just generate answers.
- **Infrastructure layer** – the hardware the model runs on; LLMs generally need AI-specific hardware (GPUs). Three deployment options:
  - *On-premise* – buy and run the hardware yourself (if you have the means).
  - *Cloud* – rent capacity and scale up/down as needed.
  - *Local* – usually a laptop; only smaller LLMs fit on standard laptop GPUs.
- **Model layer** – choice along three dimensions: open vs. proprietary; size (large vs. small language models – smaller ones fit lighter hardware but may have less "thinking capacity" and be more specialised); specialisation (reasoning, tool calling, code generation, language strengths).
- **Knowledge cutoff** – models only know data up to a training date, so recent information must be supplied.
- **Data layer** – data sources supplementing the model; pipelines for pre-/post-processing; vector databases; retrieval systems (RAG).
- **Vector database** – stores external data converted into embeddings so the model can retrieve context quickly and augment its knowledge.
- **Orchestration layer** – breaking the user's input into smaller tasks: *thinking* (reasoning/planning), *execution* (tool/function calling), *reviewing* (LLM critiques its own output and runs feedback loops). Fast-evolving, e.g. new protocols like MCP.
- **Application layer** – what makes the system usable: *interfaces* (text, image, audio, numerical datasets, custom formats; plus revision and citation features) and *integrations* (other tools sending inputs to the AI, and automating how outputs flow into users' daily tools).

## Key points with timestamps
- 0:00 – Whether a personal prototype or an organisation-wide app, key stack components must be right to solve meaningful problems.
- 0:12 – Running example: an AI app helping drug-discovery researchers analyse the latest scientific papers.
- 0:28 – The model (e.g. one marketed as PhD-level) is only one piece.
- 0:41 – Infrastructure matters: not all LLMs run on standard enterprise CPU servers or on laptops.
- 1:01 – Data: knowledge cutoff means recent papers (e.g. last three months) must be supplied.
- 1:26 – Orchestration: a complex task needs more than one big prompt – split the query, plan, gather data, summarise, answer, review.
- 1:59 – Application: an interface defining inputs/outputs (not necessarily text-to-text) and integrations into other tools.
- 2:21 – Understand all layers whether building or using managed services; choices affect quality, speed, cost and safety.
- 2:51 – Infrastructure detail: GPUs; on-prem, cloud or local.
- 3:37 – Models: open vs. proprietary, size, specialisation; over 2 million models in catalogs like Hugging Face.
- 4:50 – Data: sources, processing pipelines, vector databases, RAG; base models are trained on public data that may be incomplete for your task.
- 5:53 – Orchestration: thinking, execution (tool/function calling), reviewing with feedback loops; MCP and new architectures emerging.
- 6:56 – Application: most systems are text in/text out, but usability features become critical.
- 7:17 – Interfaces: multiple modalities; revisions and citations so users can edit or probe outputs.
- 7:58 – Integrations: inbound from other tools and outbound automation into users' tools.
- 8:25 – Understanding how the layers fit lets you make practical choices for reliable, effective, needs-aligned systems.

## Numbers / facts mentioned
- 5 layers: infrastructure, models, data, orchestration, application.
- 3 infrastructure deployment options: on-premise, cloud, local.
- Over 2 million models in catalogs such as Hugging Face.
- Example data need: papers from the past three months (beyond knowledge cutoff).
- Named: GPUs, CPUs, RAG, vector databases, embeddings, MCP, Hugging Face.

## Examples and analogies used
- Drug-discovery research assistant summarising and analysing the latest scientific papers – used to walk through every layer.
- A model said to handle tasks at the level of a PhD researcher (still just one layer).

## Business / practical implications
- Stack decisions drive quality, speed, cost and safety; evaluate all layers, not just the model.
- Infrastructure trade-off: on-prem (capital investment, control) vs. cloud (rented, scalable) vs. local (small models only).
- Company-specific or recent information must be added via the data layer because base models train on public data and have cutoffs.
- Adoption depends on the application layer: citations, revision ability and integration with existing workflows.

## Practice questions
1. Name the five layers of the AI stack. → Infrastructure, models, data, orchestration, application.
2. What are the three ways to deploy AI infrastructure and their characteristics? → On-premise (own hardware, needs resources), cloud (rent, scale up/down), local (laptop, only smaller LLMs).
3. Which dimensions matter when choosing a model? → Open vs. proprietary, size (LLM vs. small language model), specialisation (reasoning, tool calling, code, languages).
4. Why is a data layer needed, and what does it contain? → Models have knowledge cutoffs and are trained on public data that may be incomplete; it includes data sources, processing pipelines, vector databases (embeddings) and RAG retrieval.
5. What happens in the orchestration layer? → The user's request is broken into tasks: thinking/planning, execution via tool/function calling, and reviewing/self-critique with feedback loops; protocols like MCP are emerging here.
6. What two factors make up the application layer? → Interfaces (modalities beyond text, plus revisions and citations) and integrations (inputs from and outputs into users' other tools).
7. Using the drug-discovery example, explain why the model alone is insufficient. → It needs suitable hardware, recent papers beyond the cutoff (data), multi-step planning/summarising/reviewing (orchestration), and a usable interface integrated with researchers' tools (application).
