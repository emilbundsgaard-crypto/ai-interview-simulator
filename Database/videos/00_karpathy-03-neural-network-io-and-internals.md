---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Neural network I/O and internals
concept: Next-token prediction training; the Transformer as a parameterised function
time_range: 0:14:27–0:26:01
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Neural network I/O and internals

## Core idea
Training means modelling the statistics of which token follows which. The network takes a window of tokens (the context) and outputs a probability for every token in the vocabulary as the next one. Parameters start random and are nudged, in parallel over huge batches, so that the correct next token gets a slightly higher probability. Inside, the network (a Transformer) is just a large fixed, stateless mathematical expression mixing inputs with parameters.

## Key concepts (definitions)
- **Context window**: the tokens fed in as input; variable length from 0 up to a chosen maximum (e.g. 4k/8k/16k) because longer windows are computationally expensive. The cap = **maximum context length**.
- **Output**: one number per vocabulary entry (100,277 for GPT-4's vocabulary) = probability of that token coming next.
- **Label**: the actual next token in the data, known because the window was sampled from the dataset.
- **Update/training step**: mathematically adjusting the network so the correct token's probability rises and others fall; done simultaneously for all positions in large batches.
- **Parameters/weights**: billions of numbers, randomly initialised; like knobs on a DJ set. Training = finding a setting consistent with training-set statistics.
- **Neural network architecture**: research on designing expressions that are expressive, optimisable and parallelisable; built from simple operations (multiply, add, exponentiate, divide).
- **Transformer**: the production architecture. Tokens are first **embedded** (each token has a vector), then flow through attention blocks and multi-layer perceptron (MLP) blocks (layer norms, matrix multiplications, softmaxes) to the output logits/softmax.

## Key points with timestamps (h:mm:ss – point)
- 0:15:17 – Neural net training is where the heavy computation happens.
- 0:15:40 – Windows of tokens are sampled fairly randomly; e.g. up to ~8,000 tokens.
- 0:16:28 – Toy example with 4 context tokens predicting token 3962 ("post").
- 0:17:42 – At initialisation probabilities are random (e.g. correct token at 3%).
- 0:18:53 – After an update the correct token might be 4%; this nudging repeats over the whole dataset.
- 0:19:54 – Training = making predictions match the statistical patterns of the training set.
- 0:20:39 – Inputs mixed with parameters in a giant expression; modern nets have billions of parameters (expressions with possibly trillions of terms).
- 0:23:06 – Visualisation website of a production-style Transformer with ~85,000 parameters.
- 0:24:42 – Intermediate values are like firing rates of synthetic neurons, but much simpler than biological neurons: no memory, stateless input→output.
- 0:25:31 – What matters: it is a parameterised function from inputs to outputs; training searches for good parameters.

## Numbers / facts / named models, datasets, papers mentioned
- Typical max window examples: 4,000 / 8,000 / 16,000 tokens.
- Output size = vocabulary size (100,277).
- Toy probabilities: "Direction" 4%, token 11799 2%, "post" (3962) 3% → after update "post" ~4%.
- Visualised Transformer: ~85,000 parameters.

## Examples and analogies used
- Parameters as knobs on a DJ set.
- Network internals as a loose "synthetic piece of brain tissue", with the caveat that real neurons are complex dynamical processes with memory.

## Practice questions
1. What are the input and output of the network during pretraining? → Input: a sequence of tokens (0 to max context length); output: a probability for each of the ~100k possible next tokens.
2. How does a single training update work? → Compare predictions to the known next token (label) and adjust parameters so the correct token's probability goes up and others go down; done in parallel over many tokens.
3. Why is there a maximum context length? → Processing very long windows is too computationally expensive, so windows are cropped.
4. Name the main building blocks of a Transformer mentioned. → Token embeddings, attention blocks, MLP blocks, layer norms, matrix multiplications, softmax output.
5. How do artificial "neurons" differ from biological ones per Karpathy? → They are extremely simple, stateless, with no memory; a fixed function from input to output.
6. What does "training" mean in one sentence? → Finding a setting of the parameters whose predictions are consistent with the token statistics of the training data.
