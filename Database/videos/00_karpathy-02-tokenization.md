---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Tokenization
concept: Converting text into a sequence of tokens (BPE)
time_range: 0:07:47–0:14:27
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Tokenization

## Core idea
Neural nets need a one-dimensional sequence drawn from a finite set of symbols. Sequence length is a scarce, expensive resource, so we trade a larger vocabulary for shorter sequences. Byte pair encoding (BPE) does this by repeatedly merging frequent symbol pairs into new symbols ("tokens").

## Key concepts (definitions)
- **Symbol/vocabulary**: the finite set of possible symbols the network sees; vocabulary size = number of symbols.
- **UTF-8 encoding**: text as raw bits (2 symbols, very long sequence).
- **Byte**: 8 bits grouped → 256 possible symbols, sequence 8x shorter.
- **Byte pair encoding (BPE)**: find a very common consecutive pair (e.g. 116 followed by 32), mint a new symbol (ID 256), replace all occurrences; iterate. Each merge shortens the sequence and grows the vocabulary.
- **Token**: one symbol in this vocabulary; **tokenization** = converting raw text to tokens (and back).
- Token IDs should be thought of as arbitrary unique IDs (like emojis), not as numbers with meaning.

## Key points with timestamps (h:mm:ss – point)
- 0:07:51 – Nets expect a 1-D sequence of symbols from a finite set.
- 0:08:29 – UTF-8 gives bits; only two symbols and very long sequences – not desirable.
- 0:09:42 – Grouping into bytes: 256 symbols, 8x shorter.
- 0:11:00 – BPE merges common pairs; a good vocabulary is ~100,000 symbols.
- 0:11:52 – GPT-4 uses 100,277 symbols.
- 0:12:15 – Tiktokenizer website with cl100k_base (GPT-4 base tokenizer) to explore tokens.
- 0:12:40 – "hello world" = 2 tokens ("hello" = 15339, " world" = 11917); changing spacing or case changes the tokens (case sensitive).
- 0:13:57 – One example line becomes a sequence of 62 tokens.
- 0:14:28 – FineWeb is about 15 trillion tokens.

## Numbers / facts / named models, datasets, papers mentioned
- Byte: 256 possible values (0–255).
- First BPE minted symbol: ID 256 (example pair 116, 32).
- GPT-4 vocabulary: 100,277 tokens; tokenizer cl100k_base.
- FineWeb: ~15 trillion tokens.
- Tool: Tiktokenizer website.

## Examples and analogies used
- Replace each byte value with a unique emoji to remember IDs are just symbols.
- "hello world" experiments: two spaces add token 220; capital H or no space gives different tokens; some variants become 3 tokens.

## Practice questions
1. Why not feed raw bits into the model? → Only 2 symbols would give extremely long sequences; sequence length is a precious, finite resource.
2. Explain BPE in two sentences. → Find the most frequent pair of consecutive symbols and replace it everywhere with a newly minted symbol; repeat until the desired vocabulary size.
3. What is the trade-off BPE manages? → Larger vocabulary vs shorter sequence length.
4. How many tokens does GPT-4's vocabulary have? → 100,277 (roughly 100k is a good setting).
5. Is tokenization case/space sensitive? → Yes; "hello world" with different capitalisation or spacing gives different token sequences.
