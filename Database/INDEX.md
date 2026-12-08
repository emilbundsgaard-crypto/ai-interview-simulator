# Knowledge base index – AI in accounting & business

Study notes paraphrased from video transcripts (not verbatim). Each note: core idea, key concepts, timestamped points, facts, examples, practice questions with model answers.

- `course_learning-objectives.md` – official course content and learning outcomes (knowledge, skills, competences)

## Coursera – AI Capabilities and Limitations (Anthropic Academy)
Written readings, interactive "Try it out" pages and all 9 embedded lesson videos covered (videos transcribed locally with Whisper speech recognition; see "Lesson video" section in each module file).
- `coursera/M0_course-overview.md` – course description, 6 modules, link to 4D Framework
- `coursera/M1_getting-started.md` – Intro; What we mean by AI; How AI gets its character
- `coursera/M2_next-token-prediction.md` – Next token prediction; Try it out (Markov / sampling, temperature, top-k/top-p)
- `coursera/M3_knowledge.md` – Knowledge (training cutoff); Try it out (embeddings, cosine similarity)
- `coursera/M4_working-memory.md` – Working memory; Try it out (context degradation, lost in the middle)
- `coursera/M5_steerability.md` – Steerability; Try it out (letter vs spirit)
- `coursera/M6_putting-it-together.md` – When properties collide; Next steps

## Karpathy – Deep Dive into LLMs like ChatGPT (3:31:23)
- `videos/00_karpathy-00-overview.md` – End-to-end pipeline of how LLM assistants are built, and their "psychology" 0:00:00–3:31:23
- `videos/00_karpathy-01-pretraining-data.md` – Collecting and filtering internet text for pretraining 0:00:00–0:07:47
- `videos/00_karpathy-02-tokenization.md` – Converting text into a sequence of tokens (BPE) 0:07:47–0:14:27
- `videos/00_karpathy-03-neural-network-io-and-internals.md` – Next-token prediction training; the Transformer as a parameterised function 0:14:27–0:26:01
- `videos/00_karpathy-04-inference-and-gpt2.md` – Sampling tokens from a trained model; a concrete training run (GPT-2) and compute 0:26:01–0:42:52
- `videos/00_karpathy-05-base-models-llama-3-1.md` – What a base model is, model releases, and how base models behave 0:42:52–0:59:23
- `videos/00_karpathy-06-post-training-sft-conversations.md` – Supervised finetuning on conversation datasets to turn a base model into an assistant 0:59:23–1:20:32
- `videos/00_karpathy-07-hallucinations-tools-memory-self.md` – LLM psychology – why models make things up, how to mitigate it, and the model's (lack of) self 1:20:32–1:46:56
- `videos/00_karpathy-08-tokens-to-think-spelling-jagged.md` – Fixed compute per token, distributing reasoning, counting/spelling failures and "jagged" weaknesses 1:46:56–2:07:28
- `videos/00_karpathy-09-reinforcement-learning-deepseek-alphago.md` – RL as trial-and-error practice on verifiable problems; emergence of reasoning/thinking models 2:07:28–2:48:26
- `videos/00_karpathy-10-rlhf.md` – RL in unverifiable domains via a reward model trained on human orderings; its limits 2:48:26–3:09:39
- `videos/00_karpathy-11-future-tracking-where-to-find-summary.md` – Future directions, resources and providers, and the end-to-end recap 3:09:39–3:31:17 (end)

## IBM Technology videos

| # | Concept | File |
|---|---|---|
| 01 | How LLMs work | `videos/01_how-llms-work.md` |
| 02 | AI, machine learning and generative AI | `videos/02_ai-ml-dl-genai.md` |
| 03 | Transformers | `videos/03_transformers.md` |
| 04 | Context windows | `videos/04_context-window.md` |
| 05 | Hallucinations | `videos/05_why-llms-hallucinate.md` |
| 06 | Probabilistic versus deterministic outcomes | `videos/06_ai-agents-vs-business-rules.md` |
| 07 | Embeddings | `videos/07_word-embeddings.md` |
| 08 | Vector databases | `videos/08_vector-database.md` |
| 09 | Retrieval-augmented generation (RAG) | `videos/09_retrieval-augmented-generation.md` |
| 10 | Prompt versus context engineering | `videos/10_context-vs-prompt-engineering.md` |
| 11 | Tool calling | `videos/11_tool-calling.md` |
| 12 | MCP and APIs | `videos/12_mcp-vs-api.md` |
| 13 | AI agents | `videos/13_what-are-ai-agents.md` |
| 14 | Business workflows | `videos/14_ai-agents-real-world-workflows.md` |
| 15 | Agent skills | `videos/15_ai-agent-skills.md` |
| 16 | Memory | `videos/16_four-types-of-agent-memory.md` |
| 17 | Reasoning models | `videos/17_large-reasoning-models.md` |
| 18 | Complete AI systems | `videos/18_ai-stack.md` |
| 19 | Prompt injection | `videos/19_prompt-injection-attack.md` |
| 20 | Benchmarks | `videos/20_llm-benchmarks.md` |
| 21 | Evaluating AI outputs | `videos/21_llm-as-a-judge.md` |
| 22 | Explainability | `videos/22_explainable-ai.md` |
| 23 | Synthetic data | `videos/23_synthetic-data.md` |
| 24 | Selecting business applications | `videos/24_select-right-ai-use-case.md` |
