---
id: 15
concept: Agent skills
title: What AI Agent Skills Are and How They Work
source: https://www.youtube.com/watch?v=Lg-meK5IU8Q
channel: IBM Technology (presenter not named in transcript)
length: 12:05
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What AI Agent Skills Are and How They Work

## Core idea
LLM-based agents reason well and know many facts, but they lack *procedural knowledge*: the specific, step-by-step way a particular job is done. A skill packages that procedural knowledge as a SKILL.md markdown file in a folder, loaded on demand through progressive disclosure. The format is an open standard, so a skill works on any platform supporting the spec. Because skills can run code, they must be vetted like any software dependency.

## Key concepts
- **Procedural knowledge** – knowing how work is actually done (steps, order, judgment), as opposed to facts.
- **Agent skill** – a folder containing a `SKILL.md` file that teaches an agent how to perform a specific, repeatable task.
- **YAML front matter** – header of SKILL.md; two mandatory fields: `name` (identifies the skill) and `description` (what it does and when to use it). Optional fields include e.g. author and version.
- **Description as trigger condition** – the description tells the agent exactly when the skill applies; the LLM's own reasoning matches tasks to descriptions, so a good description is critical.
- **Body** – plain-markdown instructions below the front matter: step-by-step workflows, rules, input/output examples.
- **Optional folders** – `scripts/` (executable JavaScript, Python or bash the agent can run), `references/` (extra documentation loaded only if needed), `assets/` (static resources such as templates and data files).
- **Progressive disclosure** – three-tier loading so many skills don't exhaust the context window:
  - Tier 1: metadata only (name + description) loaded at startup – a few tokens per skill; acts like a table of contents.
  - Tier 2: full SKILL.md body loaded when a request matches the description.
  - Tier 3: scripts/references/assets loaded only when a specific task needs them.
- **MCP (Model Context Protocol)** – gives tool access (call external APIs, interact with services); defines what the agent can reach, not when or how to use it.
- **RAG (Retrieval-Augmented Generation)** – supplies factual knowledge by retrieving relevant chunks from a knowledge base at run time; reference material, does not teach how to do something.
- **Fine-tuning** – bakes knowledge into model weights; permanent but expensive and must be redone if the model changes.
- **Memory analogy (cognitive science)** – semantic memory (facts) ≈ RAG/knowledge bases; episodic memory (experiences) ≈ conversation logs/interaction history; procedural memory (skills) ≈ skill files.

## Key points with timestamps
- 0:00 – Skills have become an open standard adopted by almost every major AI coding platform because they solve a specific agent problem.
- 0:14 – LLMs know facts and reason well, but lack procedural knowledge of how work is actually done.
- 0:59 – Without a skill, an agent facing a long workflow either needs every step prompted each time, or it guesses.
- 1:26 – A skill injects procedural knowledge; the format is simply a SKILL.md markdown file in a folder.
- 1:58 – YAML front matter: mandatory `name` and `description`; description works as the trigger condition (example: "PDF Builder").
- 2:57 – Optional front-matter fields (author, version); below the front matter is the body with instructions in plain markdown.
- 3:23 – Optional folders: scripts, references, assets.
- 4:12 – Problem: loading hundreds of skills into context at startup would exceed the token budget.
- 4:34 – Solution: progressive disclosure in three tiers (metadata → full instructions → resources).
- 5:31 – Matching tasks to skills happens via the LLM's own reasoning, hence importance of good descriptions.
- 6:18 – Comparison of ways to give agents knowledge: MCP (tool access), RAG (facts), fine-tuning (weights).
- 7:46 – Skills supply procedural knowledge: how, in what order, with what judgment; as plain files they can be version-controlled, updated easily and moved across platforms.
- 8:19 – Skills often combine with others, e.g. MCP gives the capability, the skill gives the judgment on when/how to use it.
- 8:37 – SKILL.md is an open standard published at agentskills.io under Apache 2.0; adopted by Claude Code, OpenAI Codex and others; portable across compliant platforms.
- 9:11 – Cognitive-science framing: semantic, episodic and procedural memory map to RAG, interaction logs and skills.
- 10:20 – Security: scripts can access file systems, environment variables and API keys and typically execute locally; audits found public skills often contain prompt injection, tool poisoning and hidden malware.
- 11:13 – Treat installing a skill like installing a dependency: review and understand it first.
- 11:30 – Summary: skills = procedural memory for agents; markdown in a folder; conditionally triggered; loaded via progressive disclosure; open standard.

## Numbers / facts mentioned
- Example workflow: 47-step process for a compliant financial report.
- 2 mandatory front-matter fields (name, description); 3 optional folders; 3 tiers of progressive disclosure.
- Tier 1 costs only "a handful of tokens" per skill; even ~100 installed skills won't fill the context window.
- Standard published at agentskills.io, Apache 2.0 licence.
- Platforms named: Claude Code, OpenAI Codex.

## Examples and analogies used
- Generating a compliant financial report via a 47-step workflow (procedural knowledge the model lacks).
- "Airspeed velocity of an unladen swallow" (Monty Python joke) as an example of trivia the LLM already knows.
- PDF Builder skill with description "use this when the user asks to extract a PDF".
- Tier 1 metadata likened to a skills table of contents.
- Memory types via Rome: "Rome is the capital of Italy" (semantic), "I went to Rome last summer" (episodic), riding a scooter in Rome (procedural).

## Business / practical implications
- Firms can encode their own repeatable workflows (e.g. compliant reporting) once instead of re-prompting every time or risking guessed steps.
- Skills are cheap to maintain versus fine-tuning: version-controlled files, easy updates, portable across vendors.
- Governance: third-party skills are a supply-chain risk (prompt injection, tool poisoning, malware); review before installing.

## Practice questions
1. What gap in LLM-based agents do skills address? → Lack of procedural knowledge (how a specific job is done, steps/order/judgment); otherwise every step must be prompted each time or the agent guesses.
2. Describe the structure of a skill. → Folder with SKILL.md: YAML front matter (mandatory name + description; optional author, version), markdown body with instructions; optional scripts/, references/, assets/ folders.
3. Why is the description field so important? → It is the trigger condition; the LLM's reasoning matches incoming tasks against descriptions to decide when to load the skill.
4. Explain progressive disclosure and why it is needed. → Three tiers: metadata at startup, full body when the request matches, resources only when needed; prevents hundreds of skills from blowing the context/token budget.
5. Contrast skills with MCP, RAG and fine-tuning. → MCP = tool access (what can be reached); RAG = factual knowledge retrieved at run time; fine-tuning = knowledge in weights, permanent but costly and redone on model change; skills = procedural knowledge as portable, versionable files; e.g. MCP gives the capability, skill gives the judgment.
6. Map the three human memory types to agent architecture. → Semantic → RAG/knowledge bases; episodic → conversation logs/interaction history; procedural → skill files.
7. What security risk do skills pose and how should it be managed? → Scripts can run locally with access to files, env variables and API keys; public skills have been found with prompt injection, tool poisoning, malware; review them like any software dependency before installing.
