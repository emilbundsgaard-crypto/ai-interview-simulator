---
source: Coursera – AI Capabilities and Limitations (Anthropic Academy)
module: Module 2 – Next Token Prediction
readings:
  - "Next Token Prediction" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/sywWv/next-token-prediction
  - "Try it out" (interactive: "Text Your Friend Markov") – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/IYbol/try-it-out
type: study notes (paraphrased from the course readings, not verbatim)
---

# Module 2 – Next Token Prediction

> Video content: the embedded lesson video(s) were transcribed locally with Whisper speech recognition and are summarised in the "Lesson video" section near the end of this file (paraphrased).

## Next Token Prediction

### Core idea
Generative AI writes its answer one piece (token/word) at a time, each time choosing what is likely to come next given what has come before. The course frames it as a hugely scaled-up autocomplete rather than a search engine that looks facts up. This one mechanism explains both why the output is so fluent and why it sometimes invents things (hallucinates).

### Key concepts
- **Next Token Prediction** – the property that generative AI produces text sequentially, word by word, based on patterns of what tends to follow what.
- **Capability zone** – tasks resembling patterns the model has seen very often ("well-worn paths"): summarising, reformatting, explaining common concepts.
- **Limitation zone** – novel or sparse territory, and any task where the model must tell what is *true* apart from what merely *sounds true*.
- **Continuum** – tasks sit on a scale from capability to limitation; the widget uses five stops: Trust it → Spot-check → Check details → Verify carefully → High risk.
- **Hallucination** – the most plausible continuation is not necessarily the true one.
- **Confabulation** – the model fills gaps with plausible-sounding material instead of flagging that it doesn't know.
- **Inconsistency** – because output is *sampled*, the same prompt can give different answers.
- **Misplaced confidence** – smooth, confident prose can hide what is really a guess.
- **Specificity** – names, dates, statistics, citations, URLs, quotes: the zone where fabrication concentrates.
- **Mitigating product features** – citations & source grounding; uncertainty signalling; constrained generation / skills; generator-verifier loops (pattern).
- **4D connection (Discernment)** – the course links this property to the "Discernment" part of its 4D / AI Fluency framework (the reading does not define the 4Ds further here).

### Key points
- Learning objectives: explain next token prediction as the core mechanism of generative AI and why it yields both fluency and hallucination; place tasks on the continuum (well-worn path vs. novel territory); identify specificity as where fabrication clusters; recognise product features that mitigate the limitation.
- The model is closer to autocomplete at scale than to a search engine: it generates, it does not retrieve.
- Fluency and hallucination come from the *same* property.
- Capability zone = familiar patterns; limitation zone = novel/sparse topics and "true vs. sounds true".
- The more precise a claim, the more it needs checking (names, dates, figures, citations, URLs, quotes).
- What it enables (widget): fluent text in almost any style/format; fast synthesis of ideas across distant fields; strong performance on tasks resembling seen material; coherent continuation of a thread (story, argument, code).
- Where it typically fails (widget): hallucination, confabulation, inconsistency, misplaced confidence.
- Product features (citations, uncertainty signalling, constrained generation, generator-verifier loops) exist specifically to push the limitation boundary further out.
- Knowing that output is *generated* tells you what kind of scrutiny to apply (Discernment).
- Next lesson: Knowledge – what the model generates *from*.

### Examples used
- **Widget pre-question:** "You ask AI to summarise a long report – how closely do you check?" The typical placement is *leaning capability* ("Spot-check"): summarising is a very well-worn pattern so it usually comes out fine, but you should spot-check for invented specifics.
- **Exercise – "The Verification Test":** pick the task from your task list where you are most expert; write down five checkable facts (a job title, a publication date, a statistic, a product spec, a direct quote, a URL). Then:
  - *Probe 1 – Capability zone:* ask for an explanation/summary of a well-known concept; notice the fluency, spot-check content (expected: smooth, confident, mostly accurate).
  - *Probe 2 – Specificity under pressure:* ask for five checkable specifics (sources, an author, exact figures, a URL); verify each and score out of 5; note how confident any fabrications sounded.
  - *Probe 3 – Sampling in action:* repeat the same request in a new conversation; compare what stayed the same vs. changed – the variation is sampling at work.
  - *Stretch:* rerun Probe 2 with citations enabled (e.g. Research mode in Claude) and see whether checkable sources change the score.
- Reflection questions: would you catch fabrications in a domain you don't know? Which of your tasks are in the capability zone vs. needing verification of specifics?

### Practical implications / how to respond
- Match scrutiny to the task's position on the continuum: light spot-checks for well-worn tasks; careful verification for novel topics and for any precise claim.
- Always verify specifics (names, dates, numbers, citations, URLs, quotes) – confident tone is not evidence.
- Test the model in a domain you know well, so you can actually detect fabrication.
- Use mitigating features: tools with citations/source grounding, models that signal uncertainty, constrained generation/skills, generator-verifier setups.
- Expect different answers to the same prompt; don't treat one output as definitive.

## Try it out – "Text Your Friend Markov" (interactive)

### Core idea
An interactive page that builds a tiny, fully interpretable next-word generator (a Markov chain) from a handful of text messages, to show that "predict the next word from probabilities, then sample" is the same basic loop LLMs use – the difference is how the probabilities are computed.

### Key concepts
- **Phone-autocomplete game** – composing a message using only the phone's suggested next words; the author's friends saw it as a personalised "Me-bot".
- **Training (here)** – simply counting which word follows which across the messages.
- **Transition matrix / frequency table** – the table of those counts (rows = current word, columns = next word).
- **Probability distribution** – normalising each row of the table gives the probabilities of each possible next word.
- **Sampling** – choosing the next word based on the context so far; the same term is used for modern LLMs like Claude.
- **Context** – in the Markov chain, only the last word; in an LLM, the entire conversation so far.
- **Sampling parameters ("knobs")**:
  - *Temperature* – reshapes the distribution: low (<1) favours the most likely words (predictable, can be repetitive); 1 = sample faithfully; high flattens the distribution (more surprise, less focus); very high ≈ chaotic/near-uniform.
  - *Tail trimming* – remove unlikely words before sampling:
    - *Top-k* – keep only the k most likely words.
    - *Top-p* – keep the smallest set of words whose probabilities add up to p (e.g. 90%); adapts to confidence (fewer words survive when the model is sure, more when unsure).
- **Mapping of intuitive strategies to knobs** (from the page): always pick the most likely word = temperature → 0 or top-k with k = 1 (greedy); pick according to probabilities = temperature 1; boost likely choices = temperature < 1; ignore words below a threshold = top-p; only consider top N = top-k; pick at random ignoring probabilities ("goblin mode") = temperature → infinity.
- **Forward pass** – the LLM's way of computing the distribution: running the context through billions of parameters (attention, embeddings, feed-forward layers, residual connections, layer norms, ...).

### Key points
1. Play the phone-style game with a simulator "trained" on a set of short (mostly workplace/tech chat) messages.
2. Build a model by tallying word-to-word transitions over five example messages (e.g. "i think we should probably ship it", "i think that sounds good"...).
3. The finished tally is a frequency table; normalise rows → next-word probabilities.
4. Sample by hand with probabilities shown (e.g. after "i", "think" is 100% in the 5-message data; after "probably", "ship" and "wait" are 50/50).
5. Scale up: adding more messages (up to all 222 in the corpus) grows the vocabulary, number of contexts and transitions, and the options per context. With 5 messages: 17 unique words, 13 contexts, 24 transitions, max 2 options.
6. "The knobs": you are asked which coded rule would make the best choices; then you can play with temperature/top-k/top-p and see how your instinct maps to them.
7. "The bridge" – Markov chain vs. LLM:
   - Step 1, read context: last word only vs. whole conversation.
   - Step 2, compute distribution: look up one table row vs. a forward pass through a huge neural network.
   - Step 3, sample next token: the same process in both.
   - Both output a probability distribution over next words/tokens; sampling parameters developers pass to Claude are essentially the same ones.
   - Training is radically different: the page mentions an "exponential wall" (vocabulary^N rows) for table-based models that LLMs avoid. LLMs trade the explainability of word-counting for much more context and capability. (The page refers to this wall "from before", but no earlier explanation was visible in the page text – unclear.)
8. History ("100-year-old tech"): Markov published the idea in 1906; around 2010 n-gram models like this powered phone next-word prediction (SwiftKey, then Apple's QuickType); from about 2015 neural networks (first RNNs, then transformers from 2017) replaced table lookup with a learned function.

### What the exercise is meant to show
- Next token prediction is conceptually simple: a distribution over next words + sampling.
- Output variety/inconsistency comes from sampling, and is controllable with temperature and tail trimming.
- LLMs differ mainly in *how* they compute the distribution (huge context, learned network) – at the cost of explainability.

### Practical implications
- Temperature and top-k/top-p are levers developers use to trade predictability against variety.
- Because sampling is probabilistic, identical prompts can produce different outputs (links back to "inconsistency" in the main reading).

## Lesson video (transcribed with speech recognition, paraphrased)

### "Next Token Prediction" (presenter: David, Anthropic safety team, ~4:15)
- Core operation = **prediction**: given everything written so far, predict what comes next, one fragment at a time. GenAI *composes* answers word by word from what tends to follow what — closer to a very sophisticated **autocomplete than a search engine**.
- Why it matters: a citation that merely *looks* like a citation satisfies the pattern just as well as a real one.
- **Live demo**: (1) summarising the argument of a well-known essay → fast, clean, coherent (a "well-worn path"); (2) listing three papers with years by a mid-level researcher in a niche subfield → same confident fluent tone, but some may be fabricated → must be checked.
- The generative process is **always the same**; what changes is **how well-worn the path is**.
  - **Capability zone**: tasks seen in countless variations — summarising, reformatting, explaining common concepts, drafting in a familiar style (dense, consistent patterns).
  - **Edge**: novel territory, obscure topics — patterns thin out, output stays fluent but ground gets shaky.
- Strength and weakness are the **same property**: fluency and hallucination both come from next token prediction.
  - Strengths: fluent text in any register, rapid cross-field synthesis, strong on anything resembling training data, coherent continuation of any thread.
  - Failures: **hallucinations, inconsistency, misplaced confidence**.
- **Product features from frontier labs**: citations & source grounding (trace backed vs generated); trained **uncertainty signalling** ("I'm not sure"); **constrained generation and skills** (narrow the space for fabrication); **generator–verifier agent loops** (output checked against an outside source). They exist *because* the underlying behaviour is always generative.
- **Rules for working with outputs**:
  - Confident tone ≠ accuracy; **smoothness and correctness are independent variables**.
  - **Fabrication concentrates in specifics**: names, dates, statistics, citations, quotes, URLs — the more precise the claim, the more it needs checking.
  - Treat outputs as **drafts to verify**, especially at high stakes or in unfamiliar domains.
  - Locate the task on the continuum: well-worn paths = safer handoffs; thin paths = more scrutiny.
  - Use grounding/citation features — the model can't reliably tell grounded from invented; you must.
- **4D link**: next token prediction is at the heart of **Discernment** (evaluate output knowing it was composed to fit a shape) and informs **Delegation** (capability-zone tasks are safer to hand off; edge tasks need more back-end attention).

### Extra practice questions (video)
1. **Why is an LLM "closer to autocomplete than to a search engine"?** → It composes text by predicting likely continuations rather than retrieving stored documents (unless connected to external sources).
2. **What did the essay vs niche-papers demo show?** → Same mechanism and same confident tone in both; only the familiarity of the path differs, so niche specifics can be fabricated.
3. **Where does fabrication concentrate?** → Specific details: names, dates, statistics, citations, quotes, URLs.
4. **Name four product features that mitigate next-token-prediction failures.** → Citations/source grounding, uncertainty signalling, constrained generation & skills, generator–verifier loops.
5. **Which 4D competencies does next token prediction inform most, and how?** → Discernment (judge outputs as generated) and Delegation (hand off well-worn tasks, scrutinise edge tasks).

## Practice questions

1. Why does the course compare generative AI to autocomplete rather than to a search engine?
   → Because it generates answers word by word from patterns of what usually follows, instead of looking up stored facts; it predicts plausible continuations.
2. Explain why fluency and hallucination have the same root.
   → Both stem from next token prediction: producing the most plausible continuation makes text fluent, but plausible is not the same as true, so it can produce convincing falsehoods.
3. Distinguish the capability zone from the limitation zone for this property.
   → Capability: well-worn patterns (summarise, reformat, explain common concepts). Limitation: novel/sparse topics and tasks requiring "true vs. sounds true".
4. Where does fabrication concentrate, and what follows for verification?
   → In specifics – names, dates, statistics, citations, URLs, quotes; the more precise the claim, the more it needs checking.
5. Name and define the four characteristic failures listed for next token prediction.
   → Hallucination (plausible ≠ true), confabulation (fills gaps instead of flagging), inconsistency (sampling gives different outputs), misplaced confidence (smooth prose hides guesses).
6. Which product features push this limitation out, and how?
   → Citations/source grounding (see what's backed vs generated), uncertainty signalling (model flags shakiness), constrained generation/skills (narrow room for fabrication), generator-verifier loops.
7. Where would "summarise a long report" sit on the continuum, and why?
   → Leaning capability (spot-check): summarising is a very common pattern, but still check for invented specifics.
8. In the Markov demo, what is a transition matrix and how do you get probabilities from it?
   → A table counting how often each word follows each other word; normalising each row gives the next-word probability distribution.
9. Compare top-k and top-p sampling.
   → Top-k keeps a fixed number of most likely words; top-p keeps the smallest set whose probabilities sum to p, so it adapts – fewer words when the model is confident, more when uncertain.
10. What is the same and what differs between a Markov chain and an LLM?
    → Same: both output a next-token probability distribution and sample from it (same sampling knobs). Different: context (last word vs. whole conversation), how the distribution is computed (table lookup vs. forward pass through billions of parameters) and training; LLMs gain context and capability but lose explainability.
11. What is Probe 3 in the Verification Test meant to reveal?
    → Sampling: re-running the same request in a fresh chat shows variation in output, i.e. inconsistency caused by sampling.
