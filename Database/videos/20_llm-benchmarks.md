---
id: 20
concept: Benchmarks
title: What are Large Language Model Benchmarks?
source: https://www.youtube.com/watch?v=kDY4TodQwbg
channel: IBM Technology (presenter not named in transcript)
length: ~6:10
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What are Large Language Model Benchmarks?

## Core idea
An LLM benchmark is a standardized framework for measuring how well a model performs: it gives the model a task, judges the output with a chosen metric and turns that into a score. Benchmarks let you compare models to pick the best one for a given task and help guide fine-tuning. They are useful and quick, but have limits (edge cases, overfitting, finite lifespan).

## Key concepts
- **LLM benchmark** – standardized framework that supplies a task, evaluates the model's performance on a specific metric and outputs a score.
- **Capabilities evaluated** – e.g. coding, translation, text summarization.
- **Sample data** – the test material the model is evaluated on (text documents, coding problems, math problems, depending on use case).
- **Zero-shot / few-shot / fine-tuned testing** – approaches that differ in how much data / how many labeled examples the model gets before it is tested.
- **Scoring** – comparing the model's output with the expected solution using a metric; described as arguably the most important step.
- **Accuracy** – share of predictions/answers that are correct.
- **Recall** – described in the video as measuring the number of true positives.
- **Perplexity** – measures how well a model predicts.
- **Overfitting** – model tuned too closely to a benchmark, so its score does not reflect performance on new/unseen data.

## Key points with timestamps
- 0:00 – Motivation: choosing among several LLMs for a specific task → benchmarks are one option.
- 0:10 – Definition: standardized framework → task + metric-based evaluation + score.
- 0:25 – Can test capabilities such as coding, translation, summarization.
- 0:33 – Two uses: compare models to find the best for a task; support fine-tuning to improve performance.
- 0:43 – Three main steps of running a benchmark.
- 0:53 – Step 1: set up and prepare sample data (text, code problems, math problems).
- 1:17 – Step 2: test the LLM on that data using zero-shot, few-shot or fine-tuned approach.
- 1:43 – Step 3 (most important): scoring – metric measures how close output is to the expected solution.
- 1:56 – Common metrics: accuracy, recall, perplexity; usually several quantitative metrics are combined for a more thorough evaluation (list not exhaustive).
- 2:34 – Metrics are combined into a final score from 0 to 100.
- 2:48 – Analogy: track-team tryout (see examples).
- 3:53 – LLM example: three LLMs compared on a science test using accuracy.
- 4:58 – Conclusion from accuracy alone: LLM 1 theoretically best for that specific test.
- 5:13 – Limitation 1: may not capture edge cases / unusual scenarios (not specific enough).
- 5:32 – Limitation 2: can be too specific → overfitting; score not representative of unseen data.
- 5:44 – Limitation 3: finite lifespan – once models hit the top score the benchmark must be changed; new benchmarks emerge as LLMs advance.
- 6:00 – Despite limits, benchmarks are good for quickly comparing models across tasks and for fine-tuning.

## Numbers / facts mentioned
- 3 main steps: data preparation, testing, scoring.
- Final score scale: 0–100.
- Track analogy: 200 m, 400 m, 800 m races; Joe 100, Susie 66, Mark 33.
- Science test: LLM 1 = 90% accuracy (score 90), LLM 2 = 70% (70), LLM 3 = 30% (30).
- 3 limitations listed.

## Examples and analogies used
- **Track team tryout**: Joe, Susie and Mark must finish 200 m, 400 m and 800 m within a time limit; results aggregated. Joe passes all three (100), Susie passes two (66), Mark passes one (33) → Joe is best under this benchmark. Illustrates aggregating sub-tests into one score.
- **Science test**: three LLMs benchmarked with accuracy only (chosen because it is easy to understand); score = accuracy %.

## Business / practical implications
- Use benchmarks to shortlist the best model for a specific task quickly and to track improvement when fine-tuning.
- Don't rely on a benchmark score alone for unusual/edge-case use cases or new data – the benchmark may be too generic or the model may be overfitted to it.
- Expect benchmarks to be replaced as models saturate them.

## Practice questions
1. Define an LLM benchmark. → A standardized framework that gives an LLM a task, evaluates its performance using a specific metric and produces a score.
2. What are the three steps of executing a benchmark? → (1) Prepare sample data, (2) test the LLM on it (zero-/few-shot or fine-tuned), (3) score the output against expected solutions with metrics.
3. What distinguishes zero-shot, few-shot and fine-tuned testing? → How much data / how many labeled examples the model receives before being tested.
4. Name three metrics mentioned and what they measure. → Accuracy (correct predictions), recall (true positives), perplexity (how well the model predicts); usually combined into a 0–100 score.
5. Three LLMs score 90%, 70% and 30% accuracy on a science test. What can you conclude? → Based on accuracy alone, LLM 1 is theoretically best for that specific test – the conclusion is limited to that task and metric.
6. List the three limitations of LLM benchmarks. → Can miss edge cases; can be too specific and cause overfitting (poor reflection of unseen data); finite lifespan once models reach the top score.
7. Why does the video call scoring "arguably the most important" step? → Because the metric determines how the model's output is judged against the expected solution, producing the final evaluation.
