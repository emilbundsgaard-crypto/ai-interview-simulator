---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Models need tokens to think; spelling; jagged intelligence
concept: Fixed compute per token, distributing reasoning, counting/spelling failures and "jagged" weaknesses
time_range: 1:46:56–2:07:28
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Models need tokens to think; tokenization revisited; jagged intelligence

## Core idea
Each generated token gets only a roughly fixed, small amount of computation (one forward pass through a limited number of layers). So reasoning must be spread over many tokens with intermediate results; forcing the answer into one token makes the model guess. For arithmetic, counting and character-level tasks, rely on tools (code interpreter). Because models see tokens, not characters, spelling tasks are weak. Models are "jagged": brilliant at hard problems, yet can fail simple ones – treat them as stochastic tools, not something to trust blindly.

## Key concepts (definitions)
- **Fixed compute per token**: forward pass through a finite number of attention/MLP layers (toy demo: 3; modern ~100); cost grows only slightly with more input tokens.
- **Distributing computation**: training answers (and prompts) should build up intermediate results step by step, so each token needs little computation; earlier results then sit in working memory (context).
- **Post-hoc justification**: if the answer comes first, any explanation after it is not computing the answer – it's already in context.
- **Code interpreter tool**: model writes Python, it is executed elsewhere, result returned into context – more trustworthy than "mental arithmetic".
- **Tokens vs characters**: the model sees token chunks (e.g. "ubiquitous" = 3 tokens), not letters, so character indexing/counting is hard.
- **Jagged intelligence**: uneven capability – solves Olympiad-level problems but fails trivial ones (9.11 vs 9.9).

## Key points with timestamps (h:mm:ss – point)
- 1:47:25 – Labeling example: "Emily buys 3 apples and 2 oranges, oranges $2 each, total $13 – cost of an apple?" Two correct answers ($3); one gives the answer immediately (bad label), the other derives intermediate steps (good label).
- 1:48:34 – Picture: token sequence growing left to right; each token computed by a fixed-size network.
- 1:51:06 – Immediate answer forces all computation into a single token; the rest is post-hoc.
- 1:52:19 – Good answer: oranges cost 4, 13−4=9, 9/3=3 – small steps.
- 1:53:31 – Labelers at OpenAI already take care of this; ChatGPT sets up variables/equations – the intermediate steps are for the model, not for you.
- 1:54:04 – "Answer in a single token": works for small numbers (the "$" is its own token, so 2 tokens); with 23 apples and 177 oranges it outputs 5 (wrong); allowed to reason, it gets 7 (correct).
- 1:55:46 – In practice ask it to "use code" rather than trust mental arithmetic.
- 1:58:26 – Counting dots: model said 161, correct 177; groups of dots are single tokens; with "use code" the model copy-pastes the dots into a Python string and calls .count → 177. Copy-pasting is easy for the model; counting is not.
- 2:01:11 – Spelling: "print every third character of ubiquitous" fails; with code it succeeds (every third letter = u, q, t, s; the transcript is garbled at this point). Many want character/byte-level models, but sequences would be too long – unsolved.
- 2:03:44 – "How many r's in strawberry": famously answered 2 for a long time; combination of not seeing characters + poor counting. Now works (Karpathy is unsure if OpenAI hardcoded it).
- 2:05:14 – "Is 9.11 bigger than 9.9?" – model sometimes says yes; a team told him that neurons associated with Bible verses activate (in verse numbering 9.11 comes after 9.9). Not fully understood.
- 2:07:08 – Treat the model as a magical but stochastic tool you can't fully trust; don't just copy-paste its results.

## Numbers / facts / named models, datasets, papers mentioned
- Toy network: 3 layers; modern: ~100 layers (rough).
- Apples problem: answer $3; harder version (23 apples, 177 oranges): correct 7, single-token guess 5.
- Dots: correct 177, model guessed 161.
- "ubiquitous" = 3 tokens.
- Strawberry: 3 r's (models long said 2).
- 9.11 vs 9.9 – Bible-verse neuron explanation (Karpathy hasn't read the paper himself).

## Examples and analogies used
- Doing arithmetic "in its head" like a human doing mental arithmetic – impressive but error-prone.
- Humans can index letters visually; models only see token IDs.

## Practice questions
1. Why is "The answer is $3. Because..." a bad SFT label? → It forces the full computation into one token; everything after is post-hoc justification, so the model learns to guess.
2. What does "models need tokens to think" mean? → Compute per token is limited and roughly fixed, so reasoning must be spread over many tokens with intermediate results.
3. Why does "use code" fix counting? → The model only has to copy the input into a Python string (easy); the interpreter does the actual counting reliably.
4. Why do LLMs struggle with spelling tasks like every-third-letter? → They see tokens (chunks), not individual characters.
5. Why did models say "strawberry" has 2 r's? → Combination of not seeing characters and weak counting.
6. What is "jagged intelligence"? → Uneven capability: excellent at hard problems but occasionally failing trivial ones (e.g. 9.11 > 9.9), so outputs must be checked.
