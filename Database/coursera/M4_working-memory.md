---
source: Coursera – AI Capabilities and Limitations (Anthropic Academy)
module: Module 4 – Working Memory
readings:
  - "Working Memory" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/fA8L2/working-memory
  - "Try it out" (interactive: "Context Degradation – When more context makes things worse") – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/SYbjK/try-it-out
type: study notes (paraphrased from the course readings, not verbatim)
---
# Working Memory

> Video content: the embedded lesson video(s) were transcribed locally with Whisper speech recognition and are summarised in the "Lesson video" section near the end of this file (paraphrased).

## Working Memory (reading)

### Core idea
Everything a model can take into account sits inside one fixed-size workspace, the **context window**; anything outside it simply does not exist for the model. Unlike the other properties in the course, which degrade gradually, this limit behaves like a **cliff**: things work fine until the window is exceeded, and then they fail – often silently. Context is therefore your main lever: what you put in, where you put it, and when you start fresh determine output quality.

### Key concepts
- **Working Memory (property)**: the fact that the model has a fixed context window it can attend to, and only that.
- **Context window**: the fixed-size container holding everything the model currently "sees" (prompt, documents, conversation so far).
- **Cliff vs. gradient**: other properties get gradually worse toward their limitation zone; working memory works until a hard edge and then breaks.
- **Silent truncation**: the failure mode when material exceeds the window – content is dropped and you are not necessarily told.
- **Lost in the middle**: attention across the window is not uniform; material buried in the middle of long input gets less attention than material at the start/end.
- **No persistent memory by default**: each new session starts from zero.
- **No learning from the user**: corrections do not change the model itself, only the current context.
- **Context as leverage**: supplying the right context (style guide, examples, constraints) can turn a mediocre draft into a useful one.
- **4D connection**: Working Memory is what **Description** (from the AI Fluency 4D framework) operates on – knowing how the window works tells you how to structure context, when to front-load, and when to start a new session.

### Key points
- Lesson goals: explain the window as a fixed container and its implications for long documents, long conversations and memory across sessions; recognise its cliff nature; apply context strategies (front-load important material, chunk long work, re-supply critical context); recognise product features that address the limit.
- **Capability zone**: material fits comfortably, the session is current, and you are providing relevant context.
- **Limitation zone**: very long documents or conversations, expecting the model to remember across sessions, and hiding critical information in the middle of long input.
- The failure mode is silent truncation – you may get no warning.
- The model does not learn from your corrections; it only reacts to what is in the window right now.
- Product features that "push the cliff further out": memory features, compaction, projects, larger windows, and multi-agent workflows.
- (Activity widget) **What working memory enables**: fast in-session adaptation (a style guide or sample applies immediately); working with *your* own documents and constraints; precision through specificity.
- (Activity widget) **Characteristic failures**: hard length limits/silent truncation; lost in the middle; no default persistent memory; no learning from the user.
- (Activity widget) **Product features and what each does**:
  - Memory – keeps facts across sessions
  - Compaction / summarisation – condenses older turns to free space
  - Projects / workspaces – keep standing documents reliably in context
  - Skills – keep context use minimal until the material is actually needed
  - Larger context windows – move the cliff further out
- (Activity widget) The four properties sit on a continuum from "Trust it" → "Spot-check" → "Check details" → "Verify carefully" → "High risk". Guiding question for this property: what is the AI attending to right now?

### Examples used
- **Activity prediction**: you ask the AI to review a 50-page contract – how closely should you check? The typical placement is **middle ground ("Check details")**, because such a document strains the window and clauses in the middle may get less attention than those at the start and end.
- **Exercise "The Before-and-After"** (three probes on a task from your Lesson 1 task list, after first writing 2–3 lines defining what "good" output looks like):
  - Probe 1 – *Cold start vs. context*: run the task with zero context, then in a fresh chat with your style guide/example/constraints up front; measure the gap against your "good" definition.
  - Probe 2 – *Lost in the middle*: bury an important instruction in the middle of a long text, ask a question that depends on it, then move it to the top and compare.
  - Probe 3 – *The blank slate*: teach or correct the AI in one chat, then open a new chat and see that it starts from zero.
  - Follow-up: annotate which tasks need standing context (project, saved instructions, uploaded docs) and which work fine cold. Stretch: set up memory/project features with Probe 1's context and compare effort and quality.
- Reflection questions: how much did front-loading change quality; what standing context will you set up to avoid re-explaining yourself.

### Practical implications / how to respond
- Front-load important material; split long work into chunks; re-supply critical context rather than assuming it persists.
- Start fresh when a conversation gets long; do not expect cross-session continuity unless a memory/project feature is set up.
- For long inputs (e.g. a long contract), check details – especially clauses in the middle.
- Use standing context (projects, saved instructions, reference docs) for recurring tasks.

## Try it out – "Context Degradation: when more context makes things worse"

### Core idea
The instinct to give the AI *everything* is not always right. Like a person cramming for an exam, a model has limited capacity, and items in the middle of a long input are the first to drop out. More context therefore does not automatically mean better answers; placement and curation matter.

### Key concepts
- **Context degradation**: quality falls when context is overloaded, because added material pushes other material into the poorly attended middle.
- **Serial position effect** (psychology, studied for over a century): recall of a list is U-shaped.
  - **Primacy**: early items are remembered better (rehearsed more).
  - **Recency**: late items are remembered better (still fresh).
  - The middle gets neither advantage – "lost in the middle".
- **Attention dead zone**: the middle of the context window.
- **Context engineering**: the core tension is not just *what* to include but *where* to put it and what to leave out.

### Key points
- The activity starts with a memory test: 15 words shown one at a time (~1.5 s each); you then recall as many as you can and see your results plotted by position (it also flags words you "recalled" that were never shown).
- LLMs show the same U-shape: the reading cites a 2023 Stanford study in which a key fact placed at different positions in a long context was retrieved best at the very beginning or end, with accuracy falling by **more than 30%** when it was in the middle.
- The reading frames this as structural, not a quirk: transformer attention tends to weight the edges of the window more.
- Implication: in a pasted 20-page document, a detail on page 11 is more likely to be missed than one on page 1 or 20.
- **Dangerous pattern**: a key instruction buried among many chat messages between the system prompt and the latest message.
- **Safer pattern**: put the key instruction right after the system prompt (up front) and repeat it at the end, next to the latest user message.
- Advice: put the most important instructions at the start and end; if a constraint is essential, state it early in the system prompt and restate it near the end; do not rely on equal weighting of the middle.
- This is framed as a starting point – with more fluency you learn more refined ways to structure context (placement, what to include/cut, keeping critical instructions out of the dead zone); the aim is to make it obvious to Claude what you need.
- Key takeaway: more context does not equal better results – attention is finite, so curate hard, place strategically and repeat what matters. The fix is "smarter", not "more".

### Examples used
- The 15-word memory test (words such as bridge, candle, marble …) demonstrating primacy/recency in the learner.
- U-shaped recall curve (position in list vs. recall probability).
- The 20-page document / page 11 example.
- Dangerous vs. safer prompt-structure diagrams.

### What the exercise asks / is meant to show
It asks you to do the memory test yourself and notice which words you lost (typically the middle ones), so that you experience the serial position effect first-hand before transferring it to LLMs. It is meant to show why burying instructions in long contexts is risky and why placement and repetition matter.

## Lesson video (transcribed with speech recognition, paraphrased)

### "Working Memory" (presenter: Matt, Anthropic user research team, ~5:35)
- The **context window** = one fixed-size workspace, like human working memory. Instructions, Claude's earlier replies, uploaded documents and the conversation all live in it; the model can only attend to what's inside.
- **Hard limit**: when exceeded, something falls off — usually the **oldest material**, usually **silently** (no announcement).
- **Resets between sessions** by default: a new chat starts from zero unless a product feature (memory, or a file such as CLAUDE.md) deliberately carries something forward.
- Continuum: material fits comfortably and you stay in-session → capability zone; longer documents, longer conversations, expecting recall from last week → limitation zone.
- **Unlike the other three properties, working memory has a "cliff"**: next token prediction and knowledge degrade gradually, but working memory tends to work fine until it suddenly doesn't — often with no warning.
- Inside the zone, context is **real leverage**: demo — upload a short style guide and the model adapts immediately, no retraining.
- Why the window is fixed: the model processes the **entire context as one block** every time it generates a response; there is a ceiling on what it can hold and still be coherent.
- Attention isn't uniform even within the limit: **"lost in the middle" effect** — material deep in the middle of a long input carries less weight than the beginning or end.
- Capabilities: rapid in-session adaptation (glossary, voice sample, constraints applied on the spot); **precision through specificity** (more relevant context → more tailored output). Failure when full: early material forgotten, middle material fuzzy.
- **Product features that soften the edges**: memory (selected facts across sessions); **compaction/summarisation** (condense history to free room); projects/workspaces (standing documents kept in context); **skills** (keep instructions minimal until needed); **multi-agent workflows** (each agent has its own window → more total context). Larger windows push the cliff further out.
- **Warning signs**: quality slipping in a very long conversation; details from the middle of a long document not appearing; expecting recall from a previous session without memory enabled.
- **Techniques**: lead with what matters (important material at the top, not page 12); chunk long work into passes; use projects/skills to save context; if quality degrades, **start a fresh chat with a short summary** — slippage is often a context limit, not a capability limit.
- **4D link**: working memory is the mechanism that makes **Description** work — everything you describe must be in the window to have effect; knowing size, edges and reset behaviour tells you how to structure prompts, when to restate key context and what is worth uploading.

### Extra practice questions (video)
1. **What happens when a conversation exceeds the context window?** → Usually the oldest material drops out, silently.
2. **How does working memory differ from the other three properties in how it fails?** → It has a cliff — works until it suddenly doesn't — rather than degrading gradually.
3. **Why is the context window a fixed size?** → The model processes the whole context as one block each time it generates; coherence has a ceiling.
4. **What is the "lost in the middle" effect and how do you counter it?** → Middle material in long inputs gets less weight; put key material at the start (or end) and chunk documents.
5. **Name four product features that extend effective working memory.** → Memory, compaction/summarisation, projects/workspaces, skills, multi-agent workflows (any four).
6. **Which 4D competency depends most on working memory?** → Description — instructions only work if they're inside the window.

## Practice questions
1. What is the "context window", and why is Working Memory described as a *cliff* rather than a gradient?
   → The fixed-size workspace containing everything the model can attend to. Unlike other properties that degrade gradually, it works fine until the window is exceeded and then fails abruptly.
2. What is the characteristic failure mode when input exceeds the window, and why is it dangerous?
   → Silent truncation – content is dropped without necessarily any warning, so you may not know the model never saw part of the input.
3. Name the capability zone and the limitation zone of Working Memory.
   → Capability: material fits comfortably, current session, relevant context supplied. Limitation: very long documents/conversations, expecting cross-session continuity, critical info buried mid-input.
4. Does correcting the model in a chat make it learn? Explain.
   → No. Corrections only change the current context, not the model; a new session starts from zero unless a memory/project feature re-supplies it.
5. Explain the serial position effect and how it relates to LLMs.
   → Recall is U-shaped: primacy (beginning) and recency (end) are remembered better, the middle worst. LLMs show the same "lost in the middle" pattern; the cited 2023 Stanford study found accuracy dropped by over 30% for facts placed mid-context.
6. You have a must-follow constraint in a long prompt/conversation. Where should you put it?
   → State it early (e.g. in the system prompt / up front) and restate it near the end, next to the latest message – not buried in the middle.
7. List four product features that address the Working Memory limit and what each does.
   → Memory (persists facts across sessions); compaction/summarisation (condenses old turns); projects/workspaces (standing docs in context); skills (load context only when needed); larger windows (push the cliff out); also multi-agent workflows.
8. Why is "just give it more context" not always the answer?
   → Attention is finite; each added item pushes others toward the poorly attended middle. The task is to curate, place strategically and repeat what matters.
9. How does Working Memory link to the 4D framework?
   → It is what Description acts on: understanding the window tells you how to structure context, when to front-load, and when to start fresh.
10. How closely should you check an AI review of a 50-page contract, per the activity, and why?
   → Middle ground ("check details"): the document strains the window and mid-document clauses may receive less attention.
