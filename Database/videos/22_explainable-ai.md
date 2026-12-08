---
id: 22
concept: Explainability
title: What is Explainable AI?
source: https://www.youtube.com/watch?v=jFHPEQi55Ko
channel: IBM Technology (presenter not named in transcript)
length: ~7:20
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What is Explainable AI?

## Core idea
Many AI models (e.g. neural networks) are "black boxes": neither users nor even the engineers who built them can fully explain why a specific result was produced. Explainable AI (XAI) lets humans understand how a model reaches its results, which builds trust. XAI rests on three methods – prediction accuracy and traceability (technology requirements) and decision understanding (human needs) – and is also used for troubleshooting, monitoring drift and meeting regulation.

## Key concepts
- **Black box** – a model whose internal calculations cannot be interpreted; even its creators can't fully explain a specific outcome.
- **Explainable AI (XAI)** – methods that let humans understand how an AI model arrives at its results, and so trust them.
- **Prediction accuracy** (technology requirement) – checked by running simulations and comparing XAI output with results in the training dataset.
- **LIME (Local Interpretable Model-agnostic Explanations)** – most popular technique for prediction accuracy; explains the predictions of classifiers made by the ML algorithm.
- **Traceability** (technology requirement) – constrains how decisions can be made, giving a narrower scope for ML rules and features.
- **DeepLIFT (Deep Learning Important FeaTures)** – traceability technique that compares each neuron's activation with its reference neuron, revealing traceability links and dependencies.
- **Decision understanding** (human need) – the human factor; educating/informing teams to overcome distrust and understand how decisions were made; no technical measurement.
- **Model drift** – performance degrading over time because production data differs from training data.

## Key points with timestamps
- 0:00 – Scenario: a "Fraud Detection" neural network (input, hidden, output layers) flags a $100 coffee-shop purchase as possibly fraudulent.
- 0:48 – Can you trust it? Without knowing anything about the model you can't decide – it's a black box.
- 1:14 – Even the model's creator can't explain it; engineers/data scientists often can't explain specific results.
- 1:56 – Solution: Explainable AI (XAI) – humans understand how results arise → trust.
- 2:19 – Three methods: prediction accuracy and traceability (technology requirements); decision understanding (human needs).
- 2:48 – Prediction accuracy: key to AI success in daily operations; measured via simulations vs training data; LIME is the most popular technique.
- 3:26 – Traceability: narrower scope for rules/features; DeepLIFT compares neuron activations to reference neurons.
- 3:55 – Decision understanding: educate teams to overcome distrust.
- 4:09 – Presented via a dashboard: main factors behind the fraud flag and how much each mattered (amount, location, etc.).
- 4:34 – Dashboard can show minimum changes needed for a different outcome (e.g. how much lower than $100 to be non-fraudulent).
- 4:54 – XAI also serves troubleshooting and improving performance: track deployment status, fairness, quality and drift.
- 5:21 – Drift = degradation as production data differs from training data; XAI can raise alerts when models deviate (e.g. many false-positive fraud alerts) so analysts can investigate.
- 5:48 – Use cases beyond financial services: healthcare, criminal justice.
- 6:33 – Explainability helps developers verify the system works, meet regulatory standards, and lets affected people challenge decisions.
- 6:46 – Back to the $100 transaction: the customer can understand why it was approved/denied.

## Numbers / facts mentioned
- $100 coffee-shop transaction (running example).
- 3 XAI methods: prediction accuracy, traceability, decision understanding.
- Techniques: LIME (Local Interpretable Model-agnostic Explanations); DeepLIFT (Deep Learning Important FeaTures).
- Model-insight dimensions tracked: deployment status, fairness, quality, drift.

## Examples and analogies used
- **Fraud detection model** flagging a $100 coffee purchase – illustrates black-box trust problem.
- **Explainability dashboard** – shows top factors (amount, location) and their influence, plus the minimum change that would flip the decision (counterfactual-style explanation).
- **Healthcare** – faster diagnostics and image processing; streamlined pharmaceutical approval.
- **Criminal justice** – faster resolution of DNA analysis, prison population analysis, crime forecasting.
- Joke ending: suggesting a cheaper coffee shop.

## Business / practical implications
- Business users get dashboards explaining model decisions → overcomes distrust and supports adoption.
- Monitoring with XAI catches drift and excess false positives early.
- Supports regulatory compliance and gives affected customers a basis to understand and contest decisions (relevant to finance/fraud).

## Practice questions
1. What is the "black box" problem? → The model's internal calculations can't be interpreted, so neither users nor its developers can fully explain why a specific result was produced.
2. Define XAI and its main purpose. → Methods that let humans understand how an AI model produces its results, thereby building trust (and enabling troubleshooting).
3. Name the three XAI methods and what each addresses. → Prediction accuracy and traceability (technology requirements); decision understanding (human needs).
4. What do LIME and DeepLIFT do? → LIME (for prediction accuracy) explains classifier predictions; DeepLIFT (for traceability) compares each neuron's activation to a reference neuron to show links/dependencies.
5. How could an XAI dashboard help in the fraud example? → Shows which factors (amount, location…) drove the flag and how strongly, and the minimum change (e.g. lower amount) that would change the outcome.
6. What is model drift and how does XAI help? → Performance degrading because production data differs from training data; XAI tracks insights and raises alerts when the model deviates (e.g. many false positives).
7. Give two reasons beyond trust for explainability. → Troubleshooting/improving performance; meeting regulatory standards and letting affected people challenge decisions.
