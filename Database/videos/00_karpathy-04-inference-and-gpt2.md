---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Inference and GPT-2 training/inference
concept: Sampling tokens from a trained model; a concrete training run (GPT-2) and compute
time_range: 0:26:01–0:42:52
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Inference and GPT-2: training and inference

## Core idea
Inference = generating new text by repeatedly sampling a next token from the model's probability distribution and appending it. Because sampling is random, output is a statistical "remix" of training data, not a copy. GPT-2 is used as a concrete example of training: watch the loss fall over many update steps on rented GPUs. The GPU gold rush exists because all this compute is spent on predicting the next token.

## Key concepts (definitions)
- **Inference**: generating data from a trained model with fixed parameters; start from a prefix, get probabilities, sample, append, repeat.
- **Sampling ("biased coin flip")**: higher-probability tokens are more likely to be drawn; makes the system **stochastic**.
- **ChatGPT usage = inference only**: weights were trained months earlier and are held fixed; no training happens while you chat.
- **GPT**: Generatively Pre-trained Transformer. GPT-2 (2019) was the first recognisably modern stack; GPT-4 underlies ChatGPT at the time of recording.
- **Loss**: single number measuring how well the network predicts the next token; lower is better; the main thing a researcher watches.
- **GPU (e.g. Nvidia H100)**: hardware suited to the highly parallel matrix multiplications of training. 8 GPUs = one node; many nodes = data centre.

## Key points with timestamps (h:mm:ss – point)
- 0:26:10 – Inference shows what patterns the model has internalised.
- 0:27:08 – Example: starting from token 91, sample 860, 287, ...; final token "article" (13659) differs from training data "post".
- 0:28:25 – Sometimes small chunks of training text are reproduced; often new sequences with similar statistics appear.
- 0:29:55 – Workflow: download+tokenize once; train many networks of different settings/sizes; then pick parameters and run inference.
- 0:30:28 – ChatGPT conversation = completing token sequences with fixed weights.
- 0:31:10 – GPT-2 details: Transformer, 1.6 B parameters, max context 1,024 tokens, trained on ~100 B tokens.
- 0:33:18 – llm.c reproduction: original 2019 cost estimated ~$40,000; reproduction ~1 day and ~$600, could be ~$100.
- 0:33:57 – Why cheaper: better/higher-quality datasets, much faster hardware, better software.
- 0:35:00 – Each log line = one update improving prediction on 1 million tokens; ~7 seconds per update; 32,000 steps ≈ 33 B tokens.
- 0:37:09 – Inference every 20 steps: at step ~20 random text; at ~1% some local coherence; finished run gives fairly coherent English (needs a day or two more).
- 0:39:30 – Running on a rented 8×H100 node (from Lambda), ~$3 per GPU per hour.
- 0:41:28 – Big tech demand for GPUs drove Nvidia to ~$3.4 trillion; "gold rush". Example: Elon Musk getting 100,000 GPUs in one data centre.

## Numbers / facts / named models, datasets, papers mentioned
- GPT-2 (OpenAI, 2019 paper): 1.6 B parameters (released version 1.5 B), context 1,024, ~100 B training tokens.
- Modern comparison: parameters near a trillion or several hundred billion; context a few hundred thousand up to ~1 million tokens; FineWeb 15 T tokens.
- llm.c GPT-2 reproduction: ~$600, ~1 day (2019 estimate ~$40,000; possible ~$100 today).
- Training run: 1 M tokens per step, ~7 s per step, 32,000 steps, ~33 B tokens; screen showed ~step 420 (~1%).
- 8×H100 node, Lambda, ~$3/GPU/hour. Nvidia ~$3.4 T valuation. 100,000 GPUs (Elon Musk data centre).

## Examples and analogies used
- Biased coin flip for sampling.
- Researcher "drinking coffee" while watching the loss go down.
- "Gold rush" for GPUs.
- Generated samples improving from random gibberish to locally coherent text as training progresses.

## Practice questions
1. Describe inference step by step. → Feed prefix tokens, get next-token distribution, sample one token, append it, feed back in, repeat.
2. Why does a model rarely reproduce its training data exactly? → Sampling is stochastic; one different token sends the sequence into new territory, producing statistically similar remixes.
3. Does ChatGPT learn while you chat with it? → No; it only does inference with fixed weights trained earlier.
4. Give GPT-2's key specs. → 1.6 B params, 1,024-token context, ~100 B training tokens (2019).
5. What is loss and which direction is good? → A single number for how well next tokens are predicted; lower is better.
6. Why did training GPT-2 become ~$40k → ~$600? → Better-quality data, faster hardware (GPUs) and better software.
