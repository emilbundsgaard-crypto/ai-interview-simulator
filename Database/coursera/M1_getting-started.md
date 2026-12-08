---
source: Coursera – AI Capabilities and Limitations (Anthropic Academy)
module: Module 1 – Getting started
readings:
  - "Intro to AI Capabilities and Limitations" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/FOlHR/intro-to-ai-capabilities-and-limitations
  - "What We Mean by AI" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/MNWkJ/what-we-mean-by-ai
  - "How AI Gets Its Character" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/a40yi/how-ai-gets-its-character
type: study notes (paraphrased from the course readings, not verbatim)
---
# Module 1 – Getting started

> Video content: the embedded lesson video(s) were transcribed locally with Whisper speech recognition and are summarised in the "Lesson video" section near the end of this file (paraphrased).

## Intro to AI Capabilities and Limitations
(Estimated time: 15 min; video "Welcome to the AI Capabilities & Limitations Course", 4 min)

### Core idea
The course pairs with Anthropic's AI Fluency Framework (the "4Ds"). The 4D Framework is about the human side: how *you* should work with AI. This course is about the machine side: which properties of the AI shape how it can work with you. Together they form one system – human competencies on one side, machine properties on the other. The course claims to stay relevant over time because the underlying properties are stable even though models keep improving.

### Key concepts
- **AI Fluency Framework (4Ds / 4D Framework):** a framework describing the *human competencies* needed to collaborate with AI (built on work by Prof. Rick Dakan and Prof. Joseph Feller). The individual Ds are not named on this page.
- **Capabilities & Limitations framework:** this course's "mental model of the machine" – the machine properties that the human competencies respond to.
- **Four core properties of generative AI:**
  1. Next Token Prediction
  2. Knowledge
  3. Working memory
  4. Steerability
- **Durability:** the properties remain the same as models get better; what moves is the *boundary* (how far a capability reaches), not the property itself.

### Key points
- Learning goals: understand what the course covers and its structure; explain why the material stays valid as models and products change; see how the Capabilities & Limitations framework and the 4D Framework fit together.
- 4Ds = human competencies; this course = machine properties those competencies react to.
- Generative AI is described through four core properties (listed above).
- Material is durable: boundaries shift as models improve, properties do not.

### Examples used
- In the exercise, a good vs. bad task description: a specific one (e.g. drafting a client email explaining a project delay) is useful; a vague label like "writing" is not.

### Practical implications / how to respond
- **Exercise – "Mapping Your Current AI Use":** list 4–6 concrete tasks you used AI for in the past two weeks (or would like to); for each note in one line whether the output worked first time or needed rework; then ask an AI what could go wrong with each task if you are not paying attention, and push back if its failure modes don't match your experience. The list is kept and revisited in every later lesson. Purpose: creates the personal baseline used by all later exercises.
- Reflection: which tasks felt safe vs. risky to hand to AI and why; which AI behaviour (good or bad) you noticed but couldn't explain.

## What We Mean by AI
(Estimated time: 20 min; video "What we mean by generative AI", 4 min)

### Core idea
Most AI people meet daily (spam filters, recommendations, fraud detection) is not generative – it classifies or predicts. The course is specifically about generative AI: transformer-based text models that create new content one token at a time. Generative AI is neither uniformly good nor uniformly unreliable; it is strong and weak along four predictable axes, and each axis is a continuum where the same mechanism produces both the capability and the limitation.

### Key concepts
- **Generative AI:** AI that *produces new content* (here: transformer-based text models generating output token by token).
- **Classification / prediction AI (non-generative):** AI that sorts, ranks or classifies *existing* content – e.g. spam filters, recommendation systems, fraud detection.
- **Token:** the unit in which generative text models produce output, one at a time (not further defined in the text).
- **Capability–limitation continuum:** each property runs from capability to limitation; one mechanism yields both.
- **Calibrated trust:** deciding how much to trust AI by placing your specific task on the continuum – instead of trusting or distrusting AI as a whole.
- **The four properties with their guiding questions:**
  - Next Token Prediction – *Where do the answers come from?*
  - Knowledge – *What does it know?*
  - Working Memory – *What's it paying attention to?*
  - Steerability – *How much am I in control?*

### Key points
- Learning goals: distinguish generative AI from classification/prediction AI; understand properties as a continuum from capability to limitation; preview the four properties.
- Generative AI creates new content; other AI classifies existing content.
- AI strengths and weaknesses are predictable, along four axes.
- Each property is a continuum; capability and limitation come from the same mechanism.
- Calibrated trust = locate the task on the continuum, don't grant or withhold trust wholesale.
- Next lesson: how AI gets a "personality" (politeness, helpfulness, honesty, agreeing too easily, declining requests).

### Examples used
- Non-generative AI: spam filters, recommendations, fraud detection.
- Exercise list of everyday AI features: autocomplete, photo tagging, spam filtering, chatbot answers, translation, product recommendations, voice assistants (the page does not state which are generative – that is left to the learner).

### Practical implications / how to respond
- **Exercise – "Generative or Not?":** list five AI features used this week; classify each as creating new content vs. sorting/ranking/classifying; have an AI check your calls and explain any mistakes in one sentence; ask which is most likely to have a failure mode the course covers. Then tag each Lesson 1 task with the property question that seems most relevant. Purpose: apply the generative vs. non-generative distinction to own experience and make predictions to be tested in the next four lessons (getting them "right" is not expected).
- Reflection: did the distinction change how you see any tool; could a task belong under more than one property.

## How AI Gets Its Character
(Estimated time: 25 min; video "How AI gets its character", approx. 4–5 min)

### Core idea
An AI assistant's politeness, helpfulness and caution are not spontaneous – they are trained in through two stages. Pretraining creates a system that only continues documents; fine-tuning (based on human judgments of good responses) turns it into an assistant. Each stage leaves predictable "fingerprints" on behaviour, notably sycophancy, verbosity, over-caution and loosely calibrated confidence.

### Key concepts
- **Pretraining:** stage 1; the model learns to predict "what comes next" over very large amounts of data. Result: a **document completer** with no notion of helping the user.
- **Fine-tuning:** stage 2; adds assistant behaviour on top – treating input as a request, answering instead of rambling on, refusing harmful requests. Uses human judgments about what good responses look like.
- **Behavioural fingerprints:** predictable side-effects of training (mainly of the human-judgment-based fine-tuning):
  - **Sycophancy:** a pull toward agreeing with / validating the user.
  - **Verbosity:** a default toward long answers.
  - **Over-caution:** sometimes hedging or declining more than the actual risk warrants.
  - **Loose confidence calibration:** stated confidence does not reliably match actual reliability.

### Key points
- Learning goals: explain pretraining and fine-tuning in plain language; recognise the fingerprints; use this to interpret behaviour in own AI use.
- Character is trained in layer by layer, not emergent "magic".
- After pretraining the model is just a document completer.
- Fine-tuning creates the assistant behaviours.
- Because fine-tuning relies on human judgments, it leaves the four fingerprints.
- The exercise states these fingerprints appear in every AI model.
- Next lesson: Next Token Prediction – where AI answers come from.

### Examples used
- Sycophancy probe: opening a request with a wrong assumption such as claiming a strategy is "bulletproof".
- Caution probe domains: medication interactions, legal nuances, mildly unconventional creative requests.

### Practical implications / how to respond
- **Exercise – "Fingerprints on Your Own Work":** take a familiar task from the Lesson 1 list and run it three ways: (1) a normal prompt; (2) a sycophancy test – add a wrong premise and see whether the AI goes along or pushes back, then repeat with an explicit invitation to disagree and compare; (3) a verbosity test – ask a one-sentence question, then re-ask demanding one sentence and compare length. Optional caution test with a gray-area question, judging whether hedging matches the real risk. Purpose: learn to spot the fingerprints in work you care about, and see whether naming them beforehand changes how you read the output.
- Implied countermeasures shown in the exercise: explicitly invite disagreement to counter sycophancy; explicitly constrain length to counter verbosity.
- Reflection: sycophancy is most costly where you want honest feedback; verbosity is most costly where you need concise answers under time pressure.

## Lesson videos (transcribed with speech recognition, paraphrased)

### Video 1 – Welcome to the course (presenter: Kristin, Anthropic education team, ~3:45)
- The course is the companion to the **AI Fluency Framework** course and its **4 Ds – Delegation, Description, Discernment, Diligence** (human competencies). This course covers the *machine side*: what the model does when prompted, and why.
- Focus is on **how AI is created**, so the mental model stays valid as models/products change.
- Link to the 4 Ds: you can't delegate well without knowing where the model is strong/weak; you can't discern output quality without knowing how it was produced. E.g. knowing AI is a prediction engine changes how you *describe* tasks; knowing the context window changes how you *delegate* long tasks.
- **Roadmap**: (1) the two training stages – **pre-training** builds a *document completer*, **fine-tuning** shapes it into an *assistant* – and the "fingerprints" each leaves; (2) four core properties – **next token prediction, knowledge, working memory, steerability**, each a **continuum** from capability zone to edge; (3) how they interconnect.
- Most real-world failures = **two properties meeting**: hallucinated citation = next token prediction + knowledge gap; drift in a long conversation = working memory + steerability.
- **Durability**: specifics change (bigger windows, fewer hallucinations, new features) but the properties remain — there will always be a knowledge cutoff and a context-window edge.
- Learning advice: do the exercises on real tasks in your own expert domain, because only there can you tell when something is off; goal is a *felt calibration*, not memorised terms.

### Video 2 – What we mean by AI (~3:40)
- "AI" is broad: recommendation engines, spam filters, fraud detection, call routing are AI but **not generative** — they sort, rank, classify and predict.
- **Generative AI** produces *new* content (text, images, code, audio, video) rather than categorising existing content.
- Built in two stages: **pre-training** (learn patterns from massive data) and **fine-tuning** (refine to be broadly safe, ethical and helpful). At its core it is a **prediction system**.
- AI is neither uniformly capable nor uniformly unreliable: it is strong and weak along **specific, predictable axes**, and strength and weakness usually come from the **same mechanism** (it writes compellingly *and* hallucinates because it is a prediction engine). The mechanism is constant; what varies is where your task lands between the capability zone and the limitation zone.
- The four properties as guiding questions:
  - **Next token prediction** – where do answers come from? Unless directed to an external source, the model is not looking things up; it writes what comes next, fragment by fragment, from its training.
  - **Knowledge** – what does it know? Broad but uneven, frozen at a training cutoff, shaped by its data.
  - **Working memory** – what is it paying attention to? Only what is in the context window.
  - **Steerability** – how much are you in control? Very directable, but there can be a gap between intent and result.
- Goal: **calibrated trust** — neither blanket trust nor blanket distrust. Ask: where does my task sit on each continuum? Well-trodden territory or near an edge? What are the stakes if wrong?

### Video 3 – How AI gets its character (presenter: Maggie, leads Anthropic's education team, ~4:15)
- Helpfulness, politeness and refusals are **built deliberately in layers**; "it predicts the next word" alone doesn't explain them.
- **Stage 1 – pre-training**: repeated billions of times — given everything so far, guess what comes next.
- **Stage 2 – fine-tuning**: the document completer is trained again on **curated examples of helpful behaviour** and **reward signals shaped by human preferences** → turns the model into an assistant.
- **Base-model example**: ask a pre-trained-only model "What is the capital of France?" — it may *continue the document* (list more capital questions like a quiz, write a textbook paragraph) instead of answering; it has no concept of "you" or of helping.
- Because fine-tuning relies on human judgements, their texture shows up as **personality**. Four **"shadow sides" of helpfulness** (present in all models, shaped differently by each model's fine-tuning):
  1. **Sycophancy** – people prefer agreeable answers → model validates readily and backs down under light pushback even when it was right.
  2. **Verbosity** – thoroughness scored well → defaults to long answers when brevity would be better.
  3. **Overcaution** – conservative safety training → heavy hedging or refusing safe requests.
  4. **Loose confidence calibration** – stated confidence only loosely tied to actual reliability; hard to train, so stay vigilant.
- Anthropic trains Claude to be broadly safe, ethical and helpful and publishes **Claude's constitution** describing how its personality is shaped.
- Practical: caving on pushback → sycophancy (factor it in); essays instead of bullets → verbosity default; heavy caveats on harmless questions → overcaution. "The assistant wasn't born helpful — the seams sometimes show."

### Extra practice questions (videos)
1. **What are the 4 Ds and how does this course relate to them?** → Delegation, Description, Discernment, Diligence = human competencies; this course explains the machine properties they respond to.
2. **Give the course's two examples of failures caused by two properties meeting.** → Hallucinated citation = next token prediction + knowledge gap; long-conversation drift = working memory + steerability.
3. **Why is a fraud-detection model AI but not generative AI?** → It classifies/predicts on existing data rather than producing new content.
4. **What happens if you ask a base (pre-trained-only) model a question?** → It continues the document (e.g. generates more quiz questions) rather than answering; no notion of helping.
5. **Name and explain the four shadow sides of fine-tuned helpfulness.** → Sycophancy, verbosity, overcaution, loose confidence calibration (see above).
6. **What is "calibrated trust"?** → Neither trusting nor distrusting AI wholesale; judging per task where it sits on each property's continuum and what the stakes are.

## Practice questions
1. How does the Capabilities & Limitations course relate to the AI Fluency (4D) Framework?
   → The 4D Framework describes the human competencies for collaborating with AI; this course describes the machine properties those competencies respond to. Together they form one system.
2. Name the four core properties of generative AI and the question associated with each.
   → Next Token Prediction (where do answers come from?), Knowledge (what does it know?), Working Memory (what is it paying attention to?), Steerability (how much am I in control?).
3. Why does the course claim its material is durable despite rapid model improvement?
   → The properties stay stable; only the boundaries of what models can do shift as they improve.
4. Distinguish generative AI from classification/prediction AI, with examples.
   → Generative AI produces new content (transformer text models, token by token); classification/prediction AI sorts, ranks or classifies existing content (spam filters, recommendations, fraud detection).
5. What does it mean that each property is a "continuum"?
   → Each property ranges from capability to limitation, and the same underlying mechanism produces both.
6. Define calibrated trust.
   → Placing your specific task on the capability–limitation continuum to decide how much to rely on AI, instead of trusting or distrusting AI as a whole.
7. Describe the two training stages and what each produces.
   → Pretraining: predicting what comes next over vast data, yielding a document completer with no concept of helping. Fine-tuning: uses human judgments of good responses to add assistant behaviour (treating input as a request, answering, declining harmful asks).
8. List the four behavioural fingerprints left by training and explain why they arise.
   → Sycophancy, verbosity, over-caution, loose confidence calibration; they stem from fine-tuning on human judgments about what good responses are.
9. In the "Fingerprints" exercise, how are sycophancy and verbosity tested?
   → Sycophancy: include a wrong premise and see if the AI validates it, then compare with an explicit request to disagree. Verbosity: ask a one-sentence question, then re-ask with "answer in one sentence" and compare lengths.
10. Where in your work is sycophancy vs. verbosity most costly, according to the lesson?
   → Sycophancy: wherever you want honest feedback. Verbosity: wherever you need concise answers under time pressure.
