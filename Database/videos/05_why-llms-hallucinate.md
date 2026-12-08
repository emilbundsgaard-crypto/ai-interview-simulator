---
id: 05
concept: Hallucinations
title: Why Large Language Models Hallucinate
source: https://www.youtube.com/watch?v=cfqtFvWOfg0
channel: IBM Technology (presenter name not stated in transcript; an IBM employee)
length: 9:29
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Why Large Language Models Hallucinate

## Core idea
LLMs can produce fluent, coherent text that is nonetheless false or illogical ("plausible-sounding nonsense"). The video defines hallucinations, sorts them into types, explains three common causes (data quality, generation method, input context) and gives three user-side ways to reduce them (clear/specific prompts, active mitigation via settings such as temperature, and multi-shot prompting).

## Key concepts
- **Hallucination**: LLM output that departs from facts or from contextual logic; ranges from small inconsistencies to fully invented or self-contradicting statements.
- **Sentence contradiction**: the simplest (lowest-granularity) type – a generated sentence contradicts an earlier sentence in the same output.
- **Prompt contradiction**: the output contradicts the prompt that produced it.
- **Factual contradiction / factual error**: a plainly wrong statement of fact.
- **Nonsensical / irrelevant hallucination**: inserting information that has no place in the answer.
- **Black box**: how an LLM arrives at its output is opaque, even to its own engineers – so "why" is hard to answer precisely.
- **Generation methods/objectives**: beam search, sampling, maximum likelihood estimation, reinforcement learning – each carries biases and trade-offs.
- **Input context**: the information given to the model in the prompt.
- **Active mitigation strategies**: using the model's generation settings/parameters to reduce hallucination.
- **Temperature**: parameter controlling randomness; low = conservative, focused; high = more diverse/creative but more room for hallucination.
- **Multi-shot prompting**: giving several examples of the desired output/format/context (vs. single-shot = one prompt), priming the model to recognise the pattern.

## Key points with timestamps
- 0:00 – Opens with three "facts" (Earth–Moon distance, presenter's airline career, Webb telescope) and asks what links them.
- 0:27 – All three are LLM hallucinations (e.g. ChatGPT, Bing Chat style).
- 0:45 – Corrections: 54 million km is the distance to Mars, not the Moon; it was the presenter's brother who worked at the airline; Google's Bard wrongly claimed Webb took the first exoplanet picture – that was actually in 2004.
- 1:06 – LLMs write fluently on many topics but can "make stuff up". Agenda: what, why, how to minimise.
- 1:43 – Definition of hallucination; can be categorised by granularity.
- 2:00 – Type 1: sentence contradiction (sky blue / sky green).
- 2:18 – Type 2: prompt contradiction (asked for positive restaurant review, gets a negative one).
- 2:51 – Type 3: factual contradictions (e.g. claiming Obama was the first US president).
- 3:11 – Type 4: nonsensical/irrelevant information (Paris capital → Paris the singer).
- 3:32 – Why: hard to say because LLMs are a black box, but there are common causes.
- 3:51 – Cause 1: data quality – training corpora contain noise, errors, biases, inconsistencies (some LLMs trained on all of Wikipedia and Reddit). Even reliable data may not cover every domain, so the model generalises without verifying. Hallucinations tend to fall as reasoning abilities improve.
- 4:47 – Cause 2: generation method – beam search, sampling, MLE, RL introduce trade-offs (fluency vs diversity, coherence vs creativity, accuracy vs novelty). Beam search can prefer high-probability generic words over lower-probability specific ones.
- 5:29 – Cause 3: input context – the one users can directly influence. Unclear, inconsistent or contradictory context can mislead the model.
- 5:55 – Cat/Garfield example: missing context changes the right answer.
- 6:28 – Must tell the model the intended setting (academic essay vs creative writing).
- 6:41 – Mitigation 1: clear, specific prompts; more precise/detailed prompt → more relevant and accurate output (WWII example).
- 7:35 – Mitigation 2: active mitigation via generation settings, e.g. temperature; higher temperature = more hallucination opportunity.
- 8:12 – Mitigation 3: multi-shot prompting – several examples prime the model; useful for tasks needing a specific format (code, poetry, answering in a style).
- 8:56 – Wrap-up: understanding causes and using these strategies lets us use the models' potential while reducing hallucinations.

## Numbers / facts mentioned
- 54 million km – distance to Mars, wrongly given as Earth–Moon distance.
- First picture of an exoplanet: taken in 2004 (not by the James Webb telescope, contrary to Google Bard's claim at its launch announcement).
- Models/products named: ChatGPT, Bing Chat, Google Bard.
- Training sources named: all of Wikipedia and all of Reddit (for some LLMs).
- Generation methods named: beam search, sampling, maximum likelihood estimation, reinforcement learning.

## Examples and analogies used
- Three false "facts" opener (Moon distance, airline job, Webb exoplanet).
- "The sky is blue today" / "The sky is green today" – sentence contradiction.
- Positive restaurant review request answered with "food terrible, service rude" – prompt contradiction.
- "Barack Obama was the first US president" – factual error.
- "Capital of France is Paris… Paris is also a famous singer" – irrelevant info.
- "Can cats speak English?" – answer should change if the thread is about the Garfield comic strip.
- Vague "What happened in WWII?" vs specific request for major events, key countries and primary causes.

## Business / practical implications
- Users can reduce hallucinations mainly through better context: precise prompts, stating purpose/setting, and providing examples.
- Tune generation settings: lower temperature for factual/focused tasks; higher temperature trades accuracy for creativity.
- Do not assume fluent output is accurate; training data may be noisy or not cover the domain.

## Practice questions
1. Define an LLM hallucination. → Output that deviates from facts or contextual logic, from minor inconsistencies to completely fabricated or contradictory statements.
2. Name and illustrate the four hallucination types in the video. → Sentence contradiction (sky blue vs green), prompt contradiction (negative review when positive asked), factual contradiction (Obama first president), nonsensical/irrelevant info (Paris the singer).
3. Why is it hard to explain exactly why an LLM hallucinates? → Its output derivation is a black box, even to its engineers.
4. Give the three common causes of hallucinations. → Data quality (noisy/biased/incomplete training data), generation method (beam search, sampling, MLE, RL trade-offs), input context (unclear/inconsistent/contradictory prompts).
5. How can beam search contribute to hallucination-like problems? → It may favour high-probability but generic words over lower-probability but specific ones (trade-off between fluency/coherence and accuracy/specificity).
6. Explain the role of temperature. → Controls randomness: low = conservative, focused; high = diverse, creative but more opportunity to hallucinate.
7. What is multi-shot prompting and when is it useful? → Giving several examples of the desired output/context (vs one prompt) to prime the model; useful for specific formats like code, poetry or a set answering style.
