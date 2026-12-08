---
source: Coursera – AI Capabilities and Limitations (Anthropic Academy)
module: Module 6 – Putting it all together and next steps
readings:
  - "When Properties Collide" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/1rFbn/when-properties-collide
  - "Next Steps" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/tvirg/next-steps
type: study notes (paraphrased from the course readings, not verbatim)
---
# Putting it all together and next steps

> Video content: the embedded lesson video(s) were transcribed locally with Whisper speech recognition and are summarised in the "Lesson video" section near the end of this file (paraphrased).

## When Properties Collide

### Core idea
The four AI properties covered in the course (Next Token Prediction, Knowledge, Working Memory, Steerability) do not act alone. Most real failures happen where two of them overlap. If you can name the two properties involved, you know which fix to use.

### Key concepts
- **The four properties** (one-line descriptions from the interactive widget):
  - Next Token Prediction – produces what *sounds* right.
  - Knowledge – knows what it was trained on.
  - Working Memory – pays attention to what is nearby (in context).
  - Steerability – follows the most prominent ("loudest") instruction.
- **Property collision / diagnostic pair** – a failure explained by two properties interacting rather than one.
- **Limiting factor** – the property that is the main cause of the failure; the fix should target it.
- **Discernment** (4D Framework) – the reading frames this diagnosis as Discernment in practice: you judge output better when you know what type of error you are looking at.

### Key points
- Learning goals: see that most failures involve 2+ properties; diagnose common patterns (hallucinated citations, long-conversation drift, confidently wrong math, agreeable bad premises); apply a fix aimed at the limiting property.
- Real-world failures are usually an interaction, not a single property misbehaving.
- Naming the pair points directly to the fix. The takeaways list four fix types: verify specifics, re-supply context, offload to code execution, invite pushback.
- The two pairs highlighted in the takeaways: Next Token Prediction + Knowledge (hallucinated specifics) and Working Memory + Steerability (long-conversation drift).
- The interactive widget defines all six possible pairs:

| Pair | Failure pattern | What happens | Fix |
|---|---|---|---|
| Next Token Prediction + Knowledge | Hallucinated citations | Model writes citation-looking text (plausible titles/journals) over a knowledge gap; it cannot distinguish what it knows from what it invents | Verify specifics independently, or use source grounding so real documents are retrieved |
| Working Memory + Steerability | Long-conversation drift | Early constraints fade as the chat grows; the model follows whatever instruction is most salient now, so later messages silently override earlier ones | Re-supply key context, or start a new chat with the essentials up front |
| Next Token Prediction + Steerability | Confidently wrong reasoning | Fluent, confident reasoning chains; the model follows a complex prompt step by step, but small errors compound while the tone stays confident | Use visible reasoning to spot drift early, or offload precise steps to code execution |
| Next Token Prediction + Working Memory | Context-poisoned generation | Whatever is in context gets used, and the model builds fluently on it even if it contains errors, outdated info or misleading framing | Curate the context carefully – bad input gives confident bad output |
| Knowledge + Steerability | Agreeable bad premises | User states something false; the model may "know" better but follows the user's framing, especially when the user sounds confident | Explicitly invite pushback (e.g. ask it to say if your assumption is wrong) |
| Knowledge + Working Memory | Stale context vs. trained knowledge | A supplied document contradicts training knowledge; the model may blend both, faithful to neither | State which source wins (only the attached document vs. its training) |

- Note: the learning objectives mention "confidently wrong math"; the widget's matching entry is "confidently wrong reasoning" (NTP + Steerability), with code execution as the fix.

### Examples used
- Fabricated citations (plausible titles and journals).
- Constraints set early in a long chat being forgotten.
- Multi-step reasoning/math with compounding small errors.
- A prompt containing a confidently stated false assumption.
- An attached document that conflicts with what the model learned in training.

### Practical implications / how to respond
- Exercise "The Failure Diagnosis": recall 2–3 disappointing/surprising AI outputs; ask the AI which of the four properties were likely involved; critically judge its diagnosis and push back if you disagree (watch for sycophancy – the AI may just accept your framing, a fingerprint from Lesson 3); ask for the most targeted fix and test it.
- Revisit the Lesson 1 task list (with its accumulated annotations: property tags, verification scores, knowledge flags, context needs, goal statements) and write the colliding pair next to the most troublesome tasks.
- Reflection: did naming the pair change the fix you would choose? Which pair will you meet most often at work?

## Next Steps

### Core idea
Using AI fluently does not require memorising every failure mode; it requires a small, clear mental model of the machine so you can tell what kind of error you are facing and respond to it. This course's framework and the 4D Framework form one system: the properties explain what the human 4D competencies are reacting to.

### Key concepts
- **Working mental model** – four properties understood as continuums (capability ↔ limitation), with typical failures seen as intersections of properties.
- **Continuum** – each property ranges from a capability end to a limitation end; the closer a task is to the limitation end, the more you should verify and compensate (from the embedded framework widget).
- **Calibrated trust** – placing your task on each continuum and adjusting your verification and context-giving habits to match where it sits.
- **Training fingerprints** – mentioned in the learning objective as part of the synthesis (to be combined with the four properties); not further defined in this reading.
- **4D Framework** – the companion framework of human competencies (named in the course overview as Delegation, Description, Discernment, Diligence).

### Key points
- Learning goals: combine properties and training fingerprints into one mental model; connect this framework with the 4D Framework as two halves of one system; choose one concrete change to make in your AI practice this week.
- You now have a model: four properties as continuums, failures as property intersections.
- The two frameworks are complementary: properties = machine side; 4D = human responses.
- Calibrated trust = locate task on each continuum, match verification/context habits accordingly.
- Models will keep changing; the shape of the properties remains useful even though the exact boundaries move.
- Next step suggested: take the "AI Fluency Framework & Foundations" course (deep dive on the human competencies), and keep testing where the edges are as models improve.
- Embedded widget – "AI Capabilities & Limitations Framework", each property as a question with a capability end and a limitation end:

| Property | Guiding question | Capability end | Limitation end |
|---|---|---|---|
| Next Token Prediction | Where do AI answers come from? | Well-trodden tasks: summarising, reformatting, explaining common concepts | Novel territory, sparse patterns, "true vs. sounds true" |
| Knowledge | What does AI actually know? | Frequent, consistent, recent-in-training topics (mainstream topics, popular programming languages) | Rare, post-cutoff, niche, local or contested topics |
| Working Memory | What is the AI attending to right now? | Material fits easily, current session, you supply relevant context | Very long documents/conversations; expecting memory across sessions ("the cliff") |
| Steerability | How much am I in control? | Short, concrete, checkable instructions (e.g. table format, word limit) | Long reasoning chains, abstract requests, native precision |

### Examples used
- The continuum examples in the table above (e.g. "under 100 words" or "respond as a table" as easy-to-steer instructions).
- Example concrete changes for the commitment exercise: adding a verification step, setting up standing context, adding a checkpoint, stating the goal and not only the format.

### Practical implications / how to respond
- Exercise "Your Commitment": for each task on the Lesson 1 list, give a gut estimate of where it sits on each continuum and what mitigations it needs; then pick one task and one change to implement this week and write it down.
- Reflection: biggest shift in thinking since Lesson 1; which of the 4Ds feels most sharpened.

## Lesson videos (transcribed with speech recognition, paraphrased)

### Video 1 – "When Properties Collide" / Diagnosing AI failures (~3:00)
- The four properties (next token prediction, knowledge, working memory, steerability) are **interconnected**; most real-world surprises are **two properties meeting at once**. Name which two and the fix becomes obvious.
- **Example 1 – Next token prediction × Knowledge**: ask about a niche topic, get a plausible paper title and authors that don't exist. Prediction generates what a good citation *looks like* (right cadence, real-sounding journal, field-appropriate names) while a knowledge gap sits underneath that the model can't see — it can't distinguish knowing from generating. **Fix**: verify specifics independently, or better, use a tool with **source grounding** so it retrieves real documents instead of citation-shaped text.
- **Example 2 – Working memory × Steerability**: careful constraints set at the start; 20 messages later half are ignored. Early context has faded (pushed out or receiving less attention), and since steerability follows whatever instructions are **most salient now**, later messages quietly override earlier ones. **Fix**: resupply critical context, or start a fresh conversation with the essentials up front.
- **Diagnose before fixing**: before (and during) a task ask *which properties am I looking at?* A knowledge problem and a working-memory problem can look alike on the surface but need completely different responses. Jumping straight to "how do I fix my prompt" is guessing; naming the properties is strategic.
- **4D link**: the diagnostic step is **Discernment** in action — turns vague dissatisfaction ("that wasn't quite right") into a targeted iteration ("re-ground this in a source", "invite pushback"). It feeds back into **Delegation**: recurring compound failures on a task type tell you which tasks to restructure, split into smaller pieces, or keep for yourself.

### Video 2 – "Next Steps" / Applying the 4D framework (presenter: Kristin, Anthropic education team, ~4:40)
- Goal of the course: not a list of answers to "why does AI do that?" but a **structure to answer it yourself**; models and features change, the properties remain → "stop being surprised".
- **Recap**:
  - Two training stages: **pre-training → document completer**; **fine-tuning → assistant layer**. Every behaviour, helpful or strange, traces to one of these two fingerprints.
  - Four properties (next token prediction, knowledge, working memory, steerability), each a continuum with a capability zone, a limitation zone and product features that push the edge out. The mechanism is constant; only where the task lands changes.
  - Failures = **two properties colliding**: fabricated citation = next token prediction + knowledge gap; long-conversation drift = working memory fading + steerability taking new instructions too literally. Diagnose *which two collided*, not just *what broke*.
- **Link to the 4D framework** (two sides of one coin — "the machine layer sharpens the human layer"): the 4 Ds (Delegation, Description, Discernment, Diligence) are what *you* do; the four properties are what you're responding to.
  - Next token prediction → better **Discernment** (fluency and accuracy are independent variables).
  - Working memory → better **Description** (context is leverage; don't assume the model remembers everything).
  - Steerability → better **Delegation** (know where control is high vs imprecise).
- **Calibrated trust is a habit, not an attitude**: before handing over a task, quickly check — well-worn or sparse territory? recent or stable topic? context comfortably inside the window? instructions concrete, or room between words and intent? Then adjust: more verification where fabrication concentrates, more context where the model can't guess, more checkpoints for long reasoning chains, use features that extend capabilities. Neither trust nor distrust — **locate the task and set habits accordingly** = the essence of AI fluency.
- **Next steps**: practise on real work and note where your predictions about AI behaviour are right/wrong; revisit (or take) the 4D framework course; keep testing the edges as they move.
- **Durable truths**: AI will keep being a predictor whose fluency can outrun accuracy; keep having uneven knowledge with a cutoff; keep working in a finite window; keep following instructions with a gap between words and intent.

### Extra practice questions (videos)
1. **Give the two compound-failure examples and their fixes.** → Next token prediction + knowledge (fake citation) → verify specifics / source grounding; working memory + steerability (constraints ignored after many messages) → resupply context / fresh chat with essentials up front.
2. **Why diagnose the properties before fixing the prompt?** → Different property failures can look alike but need different fixes; naming them makes iteration targeted instead of guesswork.
3. **Map three properties to the 4D competency each improves.** → Next token prediction → Discernment; working memory → Description; steerability → Delegation.
4. **What does "calibrated trust is a habit" mean in practice?** → A routine pre-delegation check (territory, recency, context size, instruction concreteness) followed by matching adjustments (verification, context, checkpoints, features).
5. **Which four facts about AI does the course say won't expire?** → Fluency can outrun accuracy; uneven knowledge with a cutoff; finite context window; gap between instruction words and intent.

## Practice questions

1. Why does the course claim that naming two properties is more useful than naming one when diagnosing an AI failure?
   → Most real failures come from two properties interacting; identifying the pair tells you which targeted fix to apply.
2. A model gives you a reference to a journal article that does not exist. Which pair is at play and what is the fix?
   → Next Token Prediction + Knowledge (hallucinated citations): it generates citation-shaped text over a knowledge gap. Verify specifics independently or use source grounding/retrieval of real documents.
3. Late in a long chat, the AI ignores a formatting rule you set at the start. Diagnose and fix.
   → Working Memory + Steerability (long-conversation drift): early constraints fade and the most salient recent instructions dominate. Re-supply the critical context or start a fresh chat with essentials up front.
4. Your prompt confidently states an incorrect assumption and the AI simply builds on it. Which pair, and how should you prompt instead?
   → Knowledge + Steerability (agreeable bad premises): the model follows your confident framing even if it "knows" better. Explicitly invite pushback, e.g. ask it to tell you if your assumption is wrong.
5. What failure arises from Next Token Prediction + Steerability, and what two fixes are suggested?
   → Confidently wrong reasoning: fluent step-by-step chains where small errors compound with unchanged confidence. Fixes: visible reasoning to catch drift early; offload precise steps (e.g. calculations) to code execution.
6. You attach an old policy document that contradicts what the model learned in training, and its answer mixes both. Name the pattern and fix.
   → Stale context vs. trained knowledge (Knowledge + Working Memory). State explicitly which source takes priority ("use only the attached document" or "use your training").
7. What is "context-poisoned generation"?
   → Next Token Prediction + Working Memory: the model builds fluently on whatever is in context, even if it is wrong, outdated or misleading. Fix: curate the context – bad input yields confident bad output.
8. Define calibrated trust as used in the course.
   → Locating a task on each property's capability–limitation continuum and matching your verification and context habits to that position.
9. How does this course relate to the 4D Framework?
   → They are two sides of one system: the four properties describe the machine behaviour that the human 4D competencies (Delegation, Description, Discernment, Diligence) respond to. Diagnosing the failure pair is described as Discernment applied.
10. Why does the course say the framework stays useful even as models improve?
    → The shape of the properties is stable; only the exact boundaries on each continuum shift, so users should keep testing where the edges are.
