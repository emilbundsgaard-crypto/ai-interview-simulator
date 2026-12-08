---
id: 01
concept: How LLMs work
title: How Large Language Models Work
source: https://www.youtube.com/watch?v=5sLYAQS9sWQ
channel: IBM Technology (Martin Keen)
length: 5:33
type: study notes (paraphrased from the video transcript, not verbatim)
---

# How Large Language Models Work

## Core idea
An LLM is a foundation model specialised for text (and text-like data such as code). It is built from three ingredients: **data + architecture + training**. It learns by repeatedly predicting the next word and adjusting its parameters to reduce prediction error, and can then be fine-tuned for specific tasks.

## Key concepts
- **Foundation model**: a model pre-trained on huge amounts of unlabelled data using self-supervision; it learns general patterns that can be adapted to many tasks. An LLM is one instance of a foundation model, applied to language.
- **Parameter**: a value inside the model that it adjusts during learning. More parameters → the model can represent more complex patterns.
- **Architecture**: a neural network; for GPT it is a **transformer**, which handles sequences (sentences, code lines) and interprets each word in relation to every other word in the sequence (context).
- **Training (pre-training)**: the model starts with random guesses for the next word and iteratively updates parameters to shrink the gap between prediction and the actual word, until it produces coherent text.
- **Fine-tuning**: further training on a smaller, task-specific dataset so a general model becomes good at one particular task.
- **GPT** = Generative Pre-trained Transformer.

## Key points with timestamps
- 0:36 – LLM = an instance of a foundation model.
- 0:49 – Foundation models learn from unlabelled, self-supervised data → generalisable output.
- 1:09 – Trained on books, articles, conversations; models can be tens of GB in size and trained on up to petabytes of text.
- 1:59 – LLMs are among the largest models by parameter count.
- 2:30 – "LLM = data + architecture + training".
- 2:53 – Architecture = transformer neural network; context of each word relative to all others.
- 3:29 – Training example: "the sky is …" → early guess wrong ("bug"), later learns "blue".
- 4:02 – Fine-tuning on a smaller dataset makes a general model an expert at a specific task.
- 4:13 – Business applications.

## Numbers mentioned
- 1 GB text file ≈ 178 million words.
- 1 petabyte ≈ 1 million GB.
- GPT-3: pre-trained on ~45 TB of data, 175 billion parameters.

## Business applications mentioned
- Customer service chatbots (frees human agents for complex cases).
- Content creation (articles, emails, social media posts, video scripts).
- Software development (generating and reviewing code).

## Practice questions
1. **What three components make up an LLM according to the video?** → Data, architecture (transformer neural network) and training.
2. **How does an LLM relate to a foundation model?** → An LLM is a foundation model applied specifically to text/text-like data; foundation models are pre-trained on large unlabelled data via self-supervision.
3. **Explain how pre-training works in one sentence.** → The model predicts the next word, compares with the actual word, and adjusts its parameters to reduce the error, iterating until predictions are reliable.
4. **What is the difference between pre-training and fine-tuning?** → Pre-training builds general language ability on massive general data; fine-tuning uses a smaller specific dataset to specialise the model for a task.
5. **What is a parameter, and why does the number matter?** → A value the model adjusts during learning; more parameters allow more complex representations (e.g. GPT-3 has 175B).
6. **Name three business uses of LLMs.** → Customer-service chatbots, content creation, code generation/review.
