---
id: 07
concept: Embeddings
title: What are Word Embeddings?
source: https://www.youtube.com/watch?v=wgfSDrqYMJ4
channel: IBM Technology (presenter name not stated in transcript)
length: 8:20
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What are Word Embeddings?

## Core idea
Word embeddings turn words into numeric vectors so that machine learning models (which cannot handle raw text) can work with them, while preserving meaning: similar words sit close together, and distance/direction between vectors encode similarity. Embeddings are learned by training models on large text corpora. The video covers applications, the training process, frequency-based vs prediction-based embeddings, word2vec and GloVe, and the shift to contextual embeddings in transformers.

## Key concepts
- **Word embedding**: representation of a word as a numeric vector capturing semantic relationships and contextual information; similar meanings → nearby positions; distance and direction encode degree of similarity.
- **NLP (natural language processing)**: field that helps machines understand human language; embeddings are a fundamental tool in it.
- **Text classification**: e.g. spam detection, topic categorisation.
- **NER (named entity recognition)**: identifying and classifying entities (person, place, organisation names) in text.
- **Word similarity / word analogy tasks**: e.g. king : queen :: man : woman.
- **Preprocessing**: tokenization and removal of stopwords and punctuation before training.
- **Sliding context window**: identifies target and context words so the model learns word relationships.
- **Vector space dimensions**: each dimension holds a numeric value; together they place a word in a continuous vector space.
- **Frequency-based embeddings**: derived from how often words occur in a corpus; importance inferred from frequency.
- **TF-IDF (Term Frequency–Inverse Document Frequency)**: emphasises words frequent in one document but rare across the corpus; common words ("the", "and") score low.
- **Prediction-based embeddings**: capture semantic relationships and context by learning to predict words from context; good at separating close meanings and handling multiple senses of a word.
- **word2vec**: popular embedding model; two architectures – **CBOW** (Continuous Bag of Words: predicts target word from surrounding context) and **skip-gram** (predicts context words from a target word). Learns from immediate local context.
- **GloVe (Global Vectors for Word Representation)**: uses co-occurrence statistics across the whole corpus.
- **Contextual embeddings**: used by transformers; a word's vector changes depending on surrounding context (vs traditional embeddings = one fixed vector per word).

## Key points with timestamps
- 0:05 – Definition: words as numeric vectors capturing meaning and context; closeness = similarity.
- 0:29 – Why numbers: most ML algorithms can't process raw text; they need numeric input.
- 0:55 – Embeddings are fundamental in NLP.
- 1:10 – Applications: text classification (spam, topics), NER, word similarity/analogy, Q&A, measuring semantic similarity for clustering articles, finding similar documents, recommending similar items.
- 2:17 – Creation: models trained on a large corpus (e.g. all of Wikipedia); preprocessing (tokenize, drop stopwords/punctuation); sliding context window; model predicts words from context; similar words end up close; parameters adjusted to minimise prediction error.
- 2:50 – Toy example: 6-word corpus, each word as a 3-dimensional vector. Apple and orange close together; happy and sad point in opposite directions. (The full list of six words is shown on screen and not read out in the transcript.)
- 3:38 – Real embeddings: much larger corpora and typically hundreds of dimensions to capture nuance.
- 3:54 – Two fundamental approaches: frequency-based and prediction-based.
- 4:16 – Frequency-based / TF-IDF explained (coffee document example).
- 5:14 – Prediction-based: learn associations from context (dog ↔ bark, wag, tail), producing one fixed representation for "dog" covering dog-related concepts.
- 6:00 – word2vec (Google, 2013): CBOW vs skip-gram.
- 6:34 – GloVe (Stanford, 2014): co-occurrence statistics. word2vec = local context; GloVe = global co-occurrence across corpus.
- 7:13 – Transformers brought contextual embeddings: representation depends on context ("bank" for money vs river bank). Led to improvements across NLP tasks.
- 8:08 – Wrap-up: from simple vectors to complex representations; embeddings changed how machines process language.

## Numbers / facts mentioned
- Toy corpus: 6 words, 3-dimensional vectors.
- Real embeddings: typically hundreds of dimensions.
- word2vec – developed by Google in 2013.
- GloVe – created at Stanford University in 2014.
- Example training corpus: all of Wikipedia.

## Examples and analogies used
- king is to queen as man is to woman (analogy task).
- Apple/orange vectors close; happy/sad opposite directions.
- Coffee document: TF-IDF boosts "espresso", "cappuccino"; "the", "and" get low scores.
- "The dog is barking loudly" / "The dog is wagging its tail" → dog associated with bark, wag, tail.
- "bank" (deposit money) vs "bank of a river" – contextual embeddings differ.

## Business / practical implications
- Embeddings enable practical text tasks: spam filtering, topic categorisation, entity extraction, Q&A, clustering articles, finding similar documents and recommendations.

## Practice questions
1. What is a word embedding and why are they needed? → A numeric vector representing a word so that similar meanings are close in vector space; needed because most ML algorithms can't process raw text and require numeric input.
2. Outline how word embeddings are trained. → Large corpus → preprocessing (tokenization, removing stopwords/punctuation) → sliding context window picks target/context words → model predicts words from context → parameters adjusted to minimise prediction error, placing similar words close together.
3. Contrast frequency-based and prediction-based embeddings. → Frequency-based derive vectors from word occurrence counts (e.g. TF-IDF); prediction-based learn semantic/contextual relationships by predicting words from context, better at separating close meanings and multiple senses.
4. What does TF-IDF reward and penalise? → Rewards words frequent in a given document but rare across the corpus (espresso in a coffee doc); penalises words common everywhere (the, and).
5. Explain CBOW vs skip-gram. → Both word2vec architectures: CBOW predicts the target word from surrounding context; skip-gram predicts context words from the target word.
6. How does GloVe differ from word2vec? → word2vec learns from immediate local context; GloVe uses global co-occurrence statistics across the entire corpus (Stanford, 2014 vs Google, 2013).
7. What are contextual embeddings and why do they matter? → Used in transformers; a word's vector changes with context (bank: money vs river), capturing nuance that fixed per-word vectors cannot.
