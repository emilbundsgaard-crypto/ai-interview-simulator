---
source: https://www.youtube.com/watch?v=7xTGNNLPyMI
title: Deep Dive into LLMs (Andrej Karpathy) – Pretraining data (internet)
concept: Collecting and filtering internet text for pretraining
time_range: 0:00:00–0:07:47
type: study notes (paraphrased from the video transcript, not verbatim)
---
# Pretraining data (internet)

## Core idea
Building a ChatGPT-like model happens in sequential stages. The first stage, pretraining, starts by downloading and cleaning a huge amount of publicly available internet text. The goal is a dataset that is large, high quality and diverse, so the model can absorb broad knowledge.

## Key concepts (definitions)
- **Pretraining stage**: first stage of building an LLM; step one is to download and process the internet.
- **FineWeb**: a curated web-text dataset built by Hugging Face, documented in a blog post; used as a representative example. Major providers (OpenAI, Anthropic, Google) have internal equivalents.
- **Common Crawl**: organisation crawling the web since 2007; supplies most of the raw data. Crawlers start from seed pages and follow links.
- **URL filtering**: removing domains on block lists (malware, spam, marketing, racist, adult sites, etc.).
- **Text extraction**: turning raw HTML (markup, CSS, navigation) into just the useful page text, using heuristics.
- **Language filtering**: a classifier guesses each page's language; FineWeb keeps pages that are more than 65% English.
- **Deduplication** and **PII removal**: removing duplicates and pages with personally identifiable information (addresses, social security numbers).

## Key points with timestamps (h:mm:ss – point)
- 0:00:00 – Aim: give mental models of what ChatGPT is, what it is good/bad at, and its "sharp edges".
- 0:01:07 – Pipeline has multiple sequential stages; pretraining comes first.
- 0:01:41 – Want: huge quantity, high quality, large diversity of documents.
- 0:02:11 – FineWeb ends up only ~44 TB; fits on roughly one hard drive because it is text only and aggressively filtered.
- 0:02:52 – Common Crawl is the starting point; 2.7 billion pages indexed as of 2024.
- 0:03:41 – Filtering stages: URL filtering, text extraction, language filtering, dedup, PII removal.
- 0:05:04 – Language mix is a design decision: filtering out e.g. Spanish makes the model weak in Spanish; FineWeb is English-focused.
- 0:06:16 – Example documents (tornado article from 2012, an odd medical article on adrenal glands).
- 0:07:04 – Concatenating the first 200 pages gives a giant "tapestry" of raw text; next step is training neural nets to model how this text flows.

## Numbers / facts / named models, datasets, papers mentioned
- FineWeb (Hugging Face): ~44 TB disk space (also referred to as ~40 TB of text).
- Common Crawl: crawling since 2007; 2.7 billion web pages indexed (2024).
- FineWeb language threshold: >65% English.
- Providers named: OpenAI, Anthropic, Google.

## Examples and analogies used
- 44 TB "could almost fit on a single hard drive"; a 1 TB USB stick is easy to buy.
- Raw text of 200 pages zoomed out looks like a massive tapestry/texture of text that the network should learn to mimic.

## Practice questions
1. What are the three properties wanted from pretraining data? → Very large quantity, high quality, high diversity of documents.
2. What role does Common Crawl play? → It provides most raw data: crawlers following links since 2007 (2.7 bn pages by 2024); the data is then heavily filtered.
3. Name the main FineWeb filtering steps. → URL block-list filtering, text extraction from HTML, language filtering (>65% English), deduplication, PII removal.
4. Why is language filtering a strategic choice? → The share of each language decides how good the model becomes in it; dropping a language means weak performance there.
5. Why is the final dataset only ~44 TB despite the internet being huge? → Only text is kept and it is filtered aggressively.
