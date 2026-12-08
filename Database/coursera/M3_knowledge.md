---
source: Coursera – AI Capabilities and Limitations (Anthropic Academy)
module: Module 3 – Knowledge
readings:
  - "Knowledge" – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/kJU1l/knowledge
  - "Try it out" (interactive: "Visualizing 1024D Space") – https://www.coursera.org/learn/ai-capabilities-and-limitations/supplement/MJfsF/try-it-out
type: study notes (paraphrased from the course readings, not verbatim)
---

# Module 3 – Knowledge

> Video content: the embedded lesson video(s) were transcribed locally with Whisper speech recognition and are summarised in the "Lesson video" section near the end of this file (paraphrased).

## Knowledge

### Core idea
A model only "knows" what it was exposed to in its training data; that knowledge is frozen at a knowledge cutoff, with no live browsing (by default) and no lived experience. So the useful question is not whether the AI knows something, but how well-represented that topic was in what it was trained on. Gaps are patched by giving the model access to outside information (search, retrieval, tools).

### Key concepts
- **Training data** – the sole source of the model's built-in knowledge.
- **Knowledge cutoff** – the date training ended; without tools the model has nothing after it.
- **Capability zone** – topics that were frequent, recent (within training) and consistent in the training data: mainstream topics, popular (programming) languages.
- **Limitation zone** – rare, post-cutoff, niche, local or contested topics.
- **Staleness** – something true at training time may no longer be true now.
- **Uneven coverage** – niche domains and local knowledge are thinly represented.
- **Inherited bias** – what the model treats as "default" or "normal" reflects blind spots in the training data.
- **Source amnesia** – the model can't reliably say where its knowledge came from; vague recall is not a citation.
- **Embeddings** – mentioned in the widget as what lets related concepts cluster together, enabling connections across fields (expanded in the Try it out).
- **Mitigating product features** – web search; retrieval (RAG) and MCPs; tool use (real calculators, databases, APIs); explicit cutoff disclosure.
- **4D connection (Delegation)** – knowing where the model is well-stocked vs. thin is central to Delegation: when to hand a task off, when to supply context yourself, when to go elsewhere.

### Key points
- Learning objectives: explain how knowledge is formed in training and why there's a fixed cutoff; predict capability-zone vs. edge topics; identify staleness, uneven coverage, inherited bias and source amnesia; recognise web search, retrieval/RAG and tool use as fixes.
- Everything the model knows comes from training and is frozen at the cutoff.
- What it enables (widget): extremely broad general knowledge; deep competence in well-represented domains; cross-field connections (related concepts cluster via embeddings).
- Characteristic failures (widget): knowledge cutoff, staleness, uneven coverage, inherited bias, source amnesia.
- Web search, RAG/MCPs and tool use exist precisely to give the model information it was never trained on; explicit cutoff disclosure tells you what to double-check.
- Next lesson: Working Memory – what the model is paying attention to right now (prompt, documents, conversation); described as the property with the hardest edge of the four.

### Examples used
- **Widget pre-question:** "You ask AI to explain a news event from last week – how closely do you check?" Typical placement: *leaning limitation* ("Verify carefully"), because last week is after the cutoff, so the model is guessing unless it has web search.
- **Exercise – "The Outsider Test":** pick one task from your task list; write down two mainstream/stable topics, two niche/local/recent/fast-changing topics (e.g. jargon, regional regulation, recent changes), and one "default assumption" outsiders get wrong (e.g. who the typical customer is, what a standard case looks like, which tool is really used). Then:
  - *Probe 1 – Coverage:* ask about one mainstream and one niche topic; compare depth/accuracy and whether uncertainty is signalled differently or both sound equally confident.
  - *Probe 2 – Staleness:* ask about something that recently changed (regulation, tool release, leadership change, revised standard); see whether the AI mentions its cutoff, presents stale info as current, or declines.
  - *Probe 3 – Default assumptions:* without naming your assumption, ask a question that reveals whether the AI takes the outsider's view (e.g. "describe the typical customer").
  - Then annotate each task: can you rely on the model's knowledge, or must you bring knowledge via context, documents or search?
  - *Stretch:* rerun the staleness probe with web search on – retrieval in action.
- Reflection: where must you supply context rather than assume the model has it? Did the default-assumption probe surprise you?

### Practical implications / how to respond
- Ask "how well-represented was this in training?" before trusting an answer.
- Lean on the model for mainstream, stable, well-documented topics; supply context/documents or use search for niche, local, recent, contested topics.
- Treat anything time-sensitive as potentially stale; enable web search for it.
- Watch for default assumptions reflecting training-data bias.
- Don't treat the model's recollection as a source; get real citations via retrieval/search.
- Use tools (calculators, databases, APIs) instead of relying on stored knowledge.

## Try it out – "Visualizing 1024D Space" (interactive)

### Core idea
An interactive explainer of embeddings: text is turned into coordinates so that items with similar meaning sit close together, and "search" becomes finding the nearest points to a question. It shows how retrieval (as used in RAG) finds relevant material by meaning rather than by matching words.

### Key concepts
- **String (keyword) search** – matches literal text; searching "car" misses "automobile", "vehicle" or a sentence about a specific car's brakes.
- **Hand-built fixes** – historically search engines added synonym dictionaries, stemming (running → run) and click-pattern mining to link non-matching strings, largely mapped by hand.
- **Embedding** – a conversion of text into a list of numbers (a vector/coordinates) so that meaning becomes a location; similar concepts end up near each other. The mapping emerges from training data rather than being built manually.
- **Embedding model** – takes any text and outputs a fixed-length vector (1,024 values in the demo, which uses VoyageAI's embedding model), whether the input is three words or three paragraphs. One chunk of text = one point.
- **Similarity search / retrieval** – embed the question the same way as the documents and return the nearest k items (k is adjustable).
- **Dimensions** – each dimension adds one coordinate and one extra squared term in the distance formula; we can't visualise beyond 3D, but the maths still works. Real models use roughly a thousand dimensions.
- **Unlabeled (emergent) axes** – nobody chooses what the dimensions mean; they emerge in training and are a black box (you can't say dimension 847 is "the dinosaur axis"), making it hard to explain why items are near or far.
- **Cosine similarity** – the practical similarity measure: compares the *direction* two vectors point rather than straight-line distance; scale from −1 (opposite) through 0 (unrelated) to 1 (identical).
- The page notes "vector" and "coordinate set" are not strictly the same thing, but the vector can be thought of as the text's address relative to everything else.

### Key points (sequence of the exercise)
1. The problem with strings: keyword search can't find meaning-equivalent wording.
2. Encoding: score documents on two topics (dinosaurs, roller coasters) and place three sources on a 2D plot – a children's dinosaur book, the Velocicoaster web page, an entire encyclopedia.
3. Retrieval: place the question "What's the best dinosaur-themed roller coaster?" on the same axes and retrieve the k nearest sources.
4. More dimensions: add biology as a third axis (dinosaur book scores high, encyclopedia some, Velocicoaster page almost none); e.g. the Velocicoaster page goes from (0.50, 0.90) to (0.50, 0.90, 0.05).
5. Push to ~1,000 dimensions: same idea, longer distance calculation.
6. Unlabeled axes: dimensions are emergent and not human-nameable.
7. Text as coordinates: examples "work from home" and a remote-work policy sentence each map to a 1,024-value vector.
8. Similarity: compare pairs with cosine similarity (demo example: question vs. dinosaur book ≈ 0.2894). The Velocicoaster page and the dinosaur book point in very different directions; the encyclopedia lands in the middle of everything (broad but not specialised).

### What the exercise is meant to show
- How the model can connect related concepts (embeddings cluster meaning) – the "connections across fields" capability.
- How retrieval/RAG works under the hood: relevant material is found by semantic nearness, which is how products give the model information it was never trained on.
- A limitation: the embedding space is a black box, so you can't always explain why something was or wasn't retrieved.

## Lesson video (transcribed with speech recognition, paraphrased)

### "Knowledge" (presenter: David, Anthropic safety team, ~5:10)
- Models have seen more data than any human could read in many lifetimes, which makes them *feel* omniscient — but they have **predictable knowledge gaps**.
- **Where knowledge comes from**: reading huge amounts of text (mostly internet, public datasets, other written sources) through billions of rounds of "what comes next?" → internal representations of concepts, relationships and facts. That is the **only** way it knows things: no experiences, no real-time browsing unless a product gives it a search tool.
- **Knowledge cutoff**: training ends on a specific date; anything after it simply isn't there.
- **Demo**: "explain photosynthesis" → detailed, accurate, confident (appears thousands of times, consistent, unchanged). "Who is the current mayor of Toledo?" → may give a name that is right or the person from two years ago; the model can't tell the difference.
- **Continuum**: capability zone = mainstream science, popular programming languages, well-documented history (frequent, consistent, pre-cutoff). Edge = rare topics, post-cutoff events, niche domains, local knowledge.
- Key question is not "does the AI know this?" but **"how well represented was this in what it read?"**
- **Strengths**: extremely broad general knowledge; deep competence in well-represented domains; **cross-field connections** — concepts that co-occur in text end up close in the model's internal representation (**embeddings**: words/ideas as points in a huge mathematical space where similar meanings cluster), so a biology question can pull in chemistry, history, economics unprompted.
- **Characteristic limitations**:
  - **Knowledge cutoff** – post-training events don't exist for the model.
  - **Staleness** – true at training time but changed since; no mechanism to notice.
  - **Uneven coverage** – rare topics, minority languages, niche domains, recent developments handled poorly.
  - **Inherited bias** – sense of "normal/default" mirrors training-data blind spots (e.g. assumptions about what a doctor, a family or a professional looks like).
  - **Source amnesia** – usually can't say where knowledge came from; "I read this somewhere" isn't a citation.
- **Product features that extend knowledge at runtime**: **web search** (routes around the cutoff), **MCPs** (connect to documents never trained on, e.g. company wiki, specialised database), **tools** (real-time calculators/databases instead of absorbed patterns), **explicit cutoff disclosure**. Without them you rely solely on what was absorbed in training.
- **When gaps are most likely**: time-sensitive topics (current events, recent research, who holds a position, prices); niche/local/less-represented-language domains; questions post-dating the cutoff; relying on the model's sense of "typical"; web search turned off.
- **Protection**: verify anything time-sensitive (assume it may be outdated); **test before you trust in a new domain** — brilliance in one area doesn't transfer to the next; watch for default assumptions; use search/retrieval when available.
- **4D link**: **Delegation** — is this a domain the model knows, or must you bring the knowledge via context, documents or search? **Discernment** — recent, rare or local claims need independent verification.
- Summary line: the model's knowledge is broad, deep, frozen and imperfect all at once (transcript reads "perfect"; "imperfect" is the likely intended word).

### Extra practice questions (video)
1. **What did the photosynthesis vs Toledo-mayor demo illustrate?** → Well-represented, stable topics are reliable; time-sensitive facts may be stale and the model can't tell.
2. **What is the better question than "does the AI know this?"** → How well represented was this topic in its training data?
3. **Explain how embeddings enable cross-field connections.** → Concepts that co-occur are mapped close together in a vector space, so related ideas from other fields are readily drawn in.
4. **Name the five characteristic knowledge limitations.** → Knowledge cutoff, staleness, uneven coverage, inherited bias, source amnesia.
5. **How do web search, MCPs and tools address knowledge limits?** → They supply current or proprietary information at runtime instead of relying on training data.
6. **Why shouldn't you assume competence transfers between domains?** → Coverage is uneven; strength in one well-represented area says nothing about a neighbouring niche one — test first.

## Practice questions

1. Where does a model's knowledge come from, and what is the knowledge cutoff?
   → Entirely from its training data; the cutoff is when training ended – without tools it knows nothing after that date.
2. What question does the course suggest asking instead of "does the AI know this?"
   → How well-represented was this topic in the training data?
3. Characterise the capability zone and the limitation zone for Knowledge.
   → Capability: frequent, recent-in-training, consistent topics (mainstream topics, popular languages). Limitation: rare, post-cutoff, niche, local or contested topics.
4. Define staleness, uneven coverage, inherited bias and source amnesia.
   → Staleness: true at training time but not now. Uneven coverage: niche/local domains are thin. Inherited bias: defaults mirror training-data blind spots. Source amnesia: can't attribute where knowledge came from.
5. Which product features address knowledge limits?
   → Web search (time-sensitive info), retrieval/RAG and MCPs (material never trained on), tool use (calculators, databases, APIs), explicit cutoff disclosure (signals what to double-check).
6. How does Knowledge relate to the 4D framework?
   → It is core to Delegation: knowing where the model is strong vs. thin tells you when to delegate, when to provide context, and when to use another source.
7. How should you treat a request to explain last week's news, and why?
   → Leaning limitation – verify carefully; the event is after the cutoff, so without web search the model is guessing.
8. What is an embedding and why does it beat keyword search?
   → A fixed-length numeric vector representing text so similar meanings sit close together; it finds relevant items by meaning (e.g. "automobile" for "car") without hand-built synonym lists.
9. Explain cosine similarity and its range.
   → It measures how similar two texts are by the direction of their vectors, not distance; −1 opposite, 0 unrelated, 1 identical.
10. Why are embedding dimensions described as a black box?
    → Their meanings emerge from training rather than being chosen, so no axis maps to a nameable concept and you can't easily explain why two texts are near or far.
11. What does the "Outsider Test" ask you to probe?
    → Coverage (mainstream vs. niche), staleness (recently changed facts), and default assumptions (whether the AI takes an outsider's view of "normal"); then flag which tasks need you to bring knowledge.
