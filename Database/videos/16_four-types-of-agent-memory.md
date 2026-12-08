---
id: 16
concept: Memory
title: The Four Types of Memory Every AI Agent Needs
source: https://www.youtube.com/watch?v=BacJ6sEhqMo
channel: IBM Technology (presenter not named in transcript)
length: 10:40
type: study notes (paraphrased from the video transcript, not verbatim)
---
# The Four Types of Memory Every AI Agent Needs

## Core idea
Mirroring human memory, the CoALA framework (Princeton) splits agent memory into four types: working, semantic, procedural and episodic. Each serves a different purpose and is implemented differently (context window, knowledge files, skills, distilled notes from past sessions). Not every agent needs all four; memory is what distinguishes an agent from a mere chatbot.

## Key concepts
- **Human memory analogy** – short-term memory (what's active now), factual knowledge (e.g. company security policies, "Python is interpreted"), learned skills, personal experience.
- **CoALA** – *Cognitive Architectures for Language Agents*, a framework from a Princeton research team that defines four memory types for agents.
- **Working memory** – the agent's context window: current conversation, system instructions, loaded files/data; a scratch pad. Like RAM: fast and immediately accessible, but volatile (gone when the session ends) and size-limited.
- **Semantic memory** – the agent's knowledge base: facts, rules, conventions, documentation. Academically described as vector databases or knowledge graphs, but in many production systems it is simply markdown files (e.g. CLAUDE.md) loaded into context at every session start. Always present in context.
- **Procedural memory** – how the agent knows how to do things; implemented via the open Agent Skills standard (SKILL.md files in folders) with progressive disclosure.
- **Progressive disclosure** – agent sees only a lightweight index (name + description per skill), loads full instructions when a task matches, and pulls in referenced files/templates/scripts only when needed during execution.
- **Episodic memory** – the agent's record of past interactions, decisions and lessons learned. Naive version: store and search all transcripts (often not useful). Production version: distilled/compressed notes the agent chooses to keep because they'd help in future sessions.
- **Forgetting** – deciding what to delete and when information becomes obsolete; for agents this is an engineering problem.

## Key points with timestamps
- 0:00 – Agents have several memory types, each with a different purpose; video covers four, from foundational to emerging.
- 0:17 – Human memory: short-term, factual knowledge, learned skills, personal experience.
- 1:34 – Well-designed agents need the same four; the CoALA framework from Princeton formalises them.
- 2:09 – Type 1, working memory = context window; RAM analogy (fast, volatile, limited).
- 2:47 – Even very large context windows (~1M+ tokens) have a ceiling; overfilling degrades performance as the model loses track of content buried in the middle.
- 3:13 – Every chatbot has working memory too, so agents need more.
- 3:25 – Type 2, semantic memory = knowledge base; often just markdown files in practice.
- 3:59 – Claude Code example: CLAUDE.md in project root holds architecture, coding conventions, build commands, frameworks and things to avoid; loaded every session.
- 4:31 – Without semantic memory the agent repeats the same mistakes, lacking persistent knowledge.
- 4:47 – Type 3, procedural memory = agent skills (SKILL.md open standard); examples: making a PowerPoint, running a structured code review.
- 5:29 – Progressive disclosure keeps skills from exhausting working memory; contrast: semantic memory is always in context, skills load on demand.
- 6:36 – Type 4, episodic memory = record of past interactions/decisions and lessons.
- 6:48 – Saving every transcript is naive and rarely useful; production systems distil what is worth remembering.
- 7:45 – Episodic memory makes agents look like they learn and improve over time.
- 7:52 – It is the hardest to get right: what to delete, when info becomes obsolete (e.g. user changes jobs); forgetting is an engineering problem.
- 8:22 – Not every agent needs all four: reflex agent → working only; narrow support agent → working + procedural; coding agent → all four.
- 9:49 – Memory separates chatbot from agent: responses shaped by persistent knowledge and accumulated experience (project, preferences, past mistakes).

## Numbers / facts mentioned
- Four memory types (CoALA, Princeton research team).
- Largest context windows: about one million tokens or more.
- Skill index cost: roughly a hundred tokens per skill.
- Presenter anecdote: three hours debugging a Kubernetes cluster that was the wrong cluster.
- Example of distilled memory vs. a 45-minute debugging transcript.
- Tools/formats named: Claude Code, CLAUDE.md, SKILL.md / Agent Skills, vector databases, knowledge graphs.

## Examples and analogies used
- Working memory as RAM; scratch pad.
- Writing backwards on glass as a learned skill (joke about the lightboard).
- Kubernetes wrong-cluster story as personal (episodic) experience and as the mistake a good memory would prevent.
- Distilled episodic note: "last time we debugged the auth module, the issue was in the middleware layer".
- User changing jobs – should old project memories be kept?
- Agent types: thermostat / basic routing bot (reflex), password-reset support agent, coding agent.

## Business / practical implications
- Design memory architecture to the agent's job: simple agents need little; complex agents (e.g. coding) need all four.
- Cheap, practical semantic memory: project markdown files loaded every session to avoid repeated mistakes.
- Episodic memory needs retention/deletion policies – deciding what is obsolete is a design responsibility.
- Context windows are finite and performance degrades when overloaded, so not everything should be stuffed into context.

## Practice questions
1. Name the CoALA framework and its four memory types. → Cognitive Architectures for Language Agents (Princeton): working, semantic, procedural, episodic.
2. Why is working memory compared to RAM, and what are its limits? → Fast and immediately accessible but volatile (lost at session end) and limited; overloading degrades performance as the model loses track of mid-context content, even with ~1M-token windows.
3. How is semantic memory often implemented in production, with an example? → Plain markdown files loaded each session, e.g. Claude Code's CLAUDE.md with architecture, conventions, build commands, frameworks, and don'ts (rather than vector DBs/knowledge graphs).
4. How does procedural memory differ from semantic memory in loading? → Semantic knowledge is always in context; procedural skills use progressive disclosure (index of name+description, full instructions on match, resources only when needed).
5. What distinguishes naive from production episodic memory, and why is it hard? → Naive: store/search all transcripts; production: distilled notes judged useful for future sessions. Hard because of forgetting – what to delete and when info becomes obsolete.
6. Which memory types would a thermostat, a password-reset bot and a coding agent need? → Thermostat/routing bot: working only; password-reset bot: working + procedural; coding agent: all four.
7. According to the video, what separates an agent from a chatbot? → Memory: an agent's responses are shaped by persistent knowledge and accumulated experience (project, preferences, past mistakes), not just the current prompt.
