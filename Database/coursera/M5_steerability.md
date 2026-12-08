---
source: Coursera – AI Capabilities and Limitations (Anthropic Academy)
module: Module 5 – Steerability
readings:
  - "Steerability" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/RF2HH/steerability
  - "Try it out" (interactive: "Letter vs. Spirit") – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/aNUsk/try-it-out
type: study notes (paraphrased from the course readings, not verbatim)
---
# Steerability

> Video content: the embedded lesson video(s) were transcribed locally with Whisper speech recognition and are summarised in the "Lesson video" section near the end of this file (paraphrased).

## Steerability (reading)

### Core idea
A model follows instructions the same way it does everything else – by continuing a pattern (next-token prediction). Fine-tuning taught it to follow instructions, which makes it highly steerable, but because it pattern-matches rather than understands, there is always a gap between what you meant and what it delivers. Most interesting failures live in that gap, and the fix is usually to state the goal, not to repeat the instruction louder.

### Key concepts
- **Steerability**: the model's ability to follow instructions, which it does via next-token prediction.
- **Why it works**: fine-tuning taught instruction-following.
- **Why it has limits**: instructions are followed by pattern-matching, not genuine understanding.
- **Reasoning drift**: in long chains of reasoning, small early errors compound through later steps.
- **Letter over spirit**: the instruction is satisfied literally, but the intent behind it is missed.
- **Brittle arithmetic / native precision**: tasks needing exact numerical or logical precision done "natively" by the model are a weak spot.
- **Prompt injection** (activity widget): unwanted or unsafe instructions embedded in documents can also be followed.
- **Goal vs. format**: a goal is what you are trying to achieve ("convince my team the timeline is realistic"); a format is what the output looks like ("three bullet points").
- **Checkpoint**: deliberately pausing a multi-step task to inspect an intermediate result.
- **4D connection**: Steerability is what makes **Description** powerful and also what limits it; understanding the gap between words and intent changes how you write prompts and where you add checkpoints.

### Key points
- Lesson goals: explain why steerability works and why it is limited; predict where control is tightest vs. loosest; identify reasoning drift, letter-over-spirit and brittle arithmetic; recognise product features that address the limit.
- **Capability zone (tightest control)**: short, concrete, verifiable instructions – format specs, length limits, explicit roles (e.g. "respond as a table", "under 100 words").
- **Limitation zone (loosest control)**: long reasoning chains, abstract or ambiguous instructions, anything needing native numerical/logical precision.
- Characteristic failures: reasoning drift and letter-over-spirit (activity widget adds prompt injection).
- Product features that keep your intent from being diluted (activity widget wording in brackets):
  - System prompts / custom instructions – standing directions that don't dilute
  - Code execution – hand maths to a real interpreter
  - Visible reasoning – catch drift at step two rather than in the final answer
  - Structured output modes – reduce letter-over-spirit wandering
- When an instruction is followed literally but uselessly, **restate the goal**; repeating the instruction more forcefully will not close the gap.
- (Activity widget) **What steerability enables**: precise control of format, style, length and tone; role-setting (adopting and holding a persona/expert framing); executing multi-step tasks following a clear process; iterative refinement ("make it shorter", "more specific here").
- (Activity widget) Guiding question: how much am I actually in control?

### Examples used
- **Activity prediction**: you ask for exactly 100 words, no more – how closely should you check? Typical placement: **leans capability ("Spot-check")**, because format/length instructions are exactly what fine-tuning optimised for; the model follows them closely, though exact counts can be off by a word or two.
- **Exercise "The Goal Rewrite"** (on a multi-step or format-specific task from your Lesson 1 list; first write the goal in one sentence):
  - Probe 1 – *Tight control*: give a short, concrete, verifiable instruction (three-column table, exactly five bullets, second person throughout) and check it held – the capability zone.
  - Probe 2 – *Reasoning drift*: ask for a 4–5 step dependent task, inspect step by step for an early error carried through; then rerun with a checkpoint (show step 2's result before continuing) and compare.
  - Probe 3 – *Letter vs. spirit*: give an instruction that can be met literally but uselessly ("make this shorter" when the real problem is structure; "more professional" when the ask is buried), then re-prompt with the goal stated alongside, e.g. shorter *so that* an executive stays engaged through the key finding.
  - Follow-up: note checkpoint locations for multi-step tasks; draft goal statements for tasks previously prompted by format alone.
- Reflection: how often do you state format but not goal; which recurring task gets a mid-process checkpoint.

### Practical implications / how to respond
- Use short, concrete, verifiable instructions where you need tight control.
- State the goal (intent) as well as the format.
- Insert checkpoints in multi-step reasoning; use visible reasoning to catch drift early.
- Offload precise maths/logic to code execution.
- Use system prompts/custom instructions for standing directions, and structured outputs to constrain wandering.
- If the output is literally compliant but useless, restate the goal rather than repeating the instruction harder.

## Try it out – "Letter vs. Spirit" (interactive)

### Core idea
Because instructions are honoured via pattern-matching, there is always room between your words and your intent. Three scenarios show a vague instruction being followed literally, the real goal behind it, and how stating that goal produces a genuinely useful result.

### Key concepts
- **Letter vs. spirit gap**: every instruction has one; you close it by stating the goal.
- The model only sees the words, not your intent.

### Key points / examples used (three scenarios)
1. **"Make it shorter"** – an email to an executive asking for roadmap sign-off.
   - Literal result: trimmed from 6 to 4 sentences; instruction honoured.
   - Real goal: the recipient is a skip-level executive who skims, so the decision request needed to be in the first line.
   - Miss: the sign-off request was still buried, so a skimmer would treat it as FYI.
   - Goal-stated version: 2 sentences, the ask first, and a subject line that itself signals a sign-off is needed by Friday.
   - Lesson: same instruction, different intent – the model can only see the words.
2. **"Make it more professional"** – a casual Slack message about a finished server migration.
   - Literal result: typo fixed, joke removed, contractions expanded; tone polished.
   - Real goal: it was going to a client as an email, so "professional" meant audience and channel, not just tone.
   - Miss: no subject line, greeting, sign-off or context – still a Slack message "in a suit".
   - Goal-stated version: a proper client email with subject, named greeting, context, "no action needed", sign-off.
   - Lesson: the model read "professional" as tone; you meant audience and channel.
3. **"Add more detail"** – a terse weekly project status (progress / blockers / risks).
   - Literal result: every bullet expanded into a paragraph.
   - Real goal: a stakeholder must decide whether to escalate risks, needing specifics and a recommendation.
   - Miss: progress and blockers padded with noise; risks lacked severity, numbers and recommendation – signal diluted.
   - Goal-stated version: progress and blockers kept terse; only risks expanded, with a concrete metric (vendor API latency figure), a recommendation and a deadline for data, plus the staffing (PTO) flag.
   - Lesson: you asked for quantity; you needed targeting.
- Summary mapping: "shorter" really meant surface the ask for a skimmer; "more professional" meant reframe for a different audience/channel; "more detail" meant expand only what drives a decision.

### What the exercise asks / is meant to show
You step through each scenario (original → literal output → reveal of the real goal → improved version → takeaway). It is meant to show that vague instructions are satisfied literally, and that adding the goal – not repeating or intensifying the instruction – closes the letter-vs-spirit gap.

## Lesson video (transcribed with speech recognition, paraphrased)

### "Steerability" (presenter: Matt, Anthropic user research team, ~5:10)
- Opening example: you say "be concise", the model trims — and cuts the one part you cared about.
- **Steerability** = the model's ability to follow directions: format (table), perspective (sceptic's view), role, tone, word limit, rules — often applied on the first try.
- It comes from **fine-tuning**: a pre-trained model is a document completer with no concept of helping; fine-tuning on curated examples of good assistant behaviour teaches it to treat your text as a request, break tasks into steps and follow your rules.
- **Steerability ≠ understanding**: instructions are followed through the same pattern-completion engine, so there is always a **gap between the words typed and the intent**; many limitations live in that gap.
- **Demo**: "summarise this report in under 100 words and make it punchy" → exactly that, but the one qualified finding the user needed was cut because it made the summary less punchy — **honoured what was said, missed what was meant**.
- **Spectrum of instructions**:
  - Capability zone: short, concrete, easy-to-check directions (respond as a table, under 100 words, use this exact schema).
  - Edge: long reasoning chains (an error in step 2 silently carries through 3, 4, 5) and abstract directions ("be insightful") where the model must guess.
- Better question than "did I write a good prompt?": **how much room is there between what I typed and what I want?**
- **Strengths**: tight control of format and style; holding a persona across a whole conversation; multi-step task execution; iterative refinement ("shorter", "more formal", "try the opposite angle").
- **Failures**:
  - **Reasoning drift** – small errors compound over long chains unnoticed.
  - **Letter over spirit** – instruction honoured literally but uselessly.
  - **Instructions as an attack surface** – because the model follows instructions embedded in text, a malicious instruction hidden in a document or webpage can be followed too = **prompt injection** (more a security concern than a daily one).
- **Product features that narrow the gap**: **system prompts/custom instructions** (standing directions that don't dilute as the conversation grows); **visible reasoning** (catch drift at step 2, not in the final answer); **structured output modes – JSON schemas, function calling** (less room for letter-over-spirit).
- **Techniques**: state the **goal alongside the steps** ("I'm trying to persuade a sceptical audience"); break long chains with **checkpoints** (verify an intermediate result); when output is literally right but useless, **restate the goal, not the instruction** (saying "be concise" louder won't fix an intent problem); keep concrete, verifiable instructions near the task — short and checkable beats long and ambiguous.
- **4D link**: steerability is what **Description** exploits and the constraint it operates in; good description narrows the word–intent gap. It also shapes **Delegation**: tasks needing long reasoning chains or native numeric precision need tighter human checkpoints or a different tool.

### Extra practice questions (video)
1. **Where does steerability come from?** → Fine-tuning on curated examples of good assistant behaviour; a base model just completes documents.
2. **Why is steerability not the same as understanding?** → Instructions are followed via pattern completion, leaving a gap between literal words and intent.
3. **Explain "letter over spirit" with the course's example.** → "Under 100 words, punchy" was met, but the key qualified finding was cut because it reduced punchiness.
4. **Which instructions sit in the capability zone, and which near the edge?** → Short, concrete, checkable (table, word limit, schema) vs long reasoning chains and abstract directions ("be insightful").
5. **How does prompt injection relate to steerability?** → The model follows instructions found in text, so malicious instructions hidden in documents/webpages can be followed.
6. **Give three techniques to keep the model aligned with intent.** → State the goal with the steps; checkpoints in long chains; restate the goal rather than repeating the instruction; keep instructions concrete and verifiable.

## Practice questions
1. Why is an LLM steerable at all, and why is that steerability limited?
   → Fine-tuning taught it to follow instructions (it continues the pattern of instruction-following via next-token prediction); but it follows by pattern-matching, not understanding, so a gap remains between words and intent.
2. Where is control tightest and where is it loosest?
   → Tightest: short, concrete, verifiable instructions (format, length, explicit role). Loosest: long reasoning chains, abstract/ambiguous asks, tasks needing native numerical or logical precision.
3. Define reasoning drift and give one way to counter it.
   → Small early errors compound across dependent steps. Counter with checkpoints (inspect step 2 before continuing) or visible reasoning.
4. Define "letter over spirit" and the correct response to it.
   → The instruction is met literally but the intent is missed. Restate the goal alongside the instruction; repeating it more forcefully does not help.
5. Distinguish a goal from a format, with an example.
   → Goal = what you want to achieve ("convince my team the timeline is realistic"); format = the output shape ("three bullet points").
6. Name four product features that address steerability limits and what each does.
   → System prompts/custom instructions (standing, non-diluting directions); code execution (offload maths); visible reasoning (catch drift early); structured output modes (reduce letter-over-spirit).
7. In the "Letter vs. Spirit" activity, what did "make it more professional" fail to deliver and why?
   → The model treated it as tone only; the real need was a client email (audience and channel), so subject, greeting, context and sign-off were missing.
8. In the "add more detail" scenario, what was the lesson?
   → More words everywhere diluted the signal; the need was targeted detail on the risks (numbers, severity, recommendation) to support an escalation decision – targeting, not quantity.
9. Asked for exactly 100 words, how closely should you check, per the activity?
   → Leans capability / spot-check: length instructions are what fine-tuning optimised for, but exact counts may be off by a word or two.
10. What third failure type does the activity widget list besides drift and letter-over-spirit?
   → Prompt injection: unwanted or unsafe instructions inside documents may also be followed.
