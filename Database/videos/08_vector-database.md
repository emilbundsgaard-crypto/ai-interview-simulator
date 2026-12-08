---
id: 08
concept: Vector databases
title: What is a Vector Database?
source: https://www.youtube.com/watch?v=t9IDoenf-lo
channel: IBM Technology (presenter name not stated in transcript)
length: 8:07
type: study notes (paraphrased from the video transcript, not verbatim)
---
# What is a Vector Database?

## Core idea
A vector database stores data of any kind (text, images, documents, audio) as numerical vectors/embeddings so AI applications can compare items by similarity. The presenter places it as the latest step in database history (SQL → NoSQL → graph → vector), explains vectors and embeddings in simplified terms, lists use cases (LLM chatbots/NLP, image/video/voice recognition, similarity search and recommendations) and names three benefits: flexibility, scalability, and speed/performance.

## Key concepts
- **Vector**: (simplified) an array of numbers; any complex object – image, text, document – is represented as numerical values in this array.
- **Embedding**: (as described here) many vectors saved together in a multidimensional format, forming groupings that represent data sets and can grow as data scales while keeping relationships. (Note: the presenter's definition is loose/simplified.)
- **Vector database**: database built to store and query these vectors/embeddings; acts as a store for LLMs' "save points"/data sets for comparison – described as a kind of cache.
- **SQL database**: structured data in tables (around for decades).
- **NoSQL database**: unstructured data as documents; suited to real-time web apps and big data.
- **Graph database**: stores data in nodes and models relationships; arose with mobile and the need to federate APIs.
- **Natural language processing (NLP)**: used by chatbots to understand the semantics/context of conversation.
- **Similarity search**: finding items related to a query (e.g. similar images), basis for recommendation engines.
- **Polyglot architecture**: using several database/technology types in one architecture instead of relying on one.

## Key points with timestamps
- 0:00 – AI applications have captured everyone's imagination; investigating what's behind them leads to vector databases.
- 0:24 – History: SQL (structured tables) → NoSQL (unstructured documents; real-time web, big data) → graph (nodes/relationships; mobile era, federated APIs) → vector databases for AI apps.
- 1:26 – Two concepts to grasp: vector and embedding.
- 1:56 – Vector = array of numbers representing any complex object.
- 2:17 – As data scales, the DB holds not just user data but LLMs' data sets/save points for comparison.
- 2:38 – Embedding = many vectors stored in multidimensional form as groupings for data sets.
- 3:08 – Use case 1: LLM chatbots (e.g. ChatGPT) using NLP; vector DB helps the model understand semantic relationships (car similar to engine).
- 3:56 – Use case 2: image/video recognition (AI art) and voice recognition – audio/sound waves turned into numerical data and compared for speech semantics.
- 4:20 – Use case 3: search – similarity search, image identification, recommendation engines.
- 4:56 – Vectors can be stored in SQL/NoSQL databases too, but dedicated vector DBs bring benefits.
- 5:18 – Benefit 1: flexibility – ingest any data type (docs, images, text, speech) without heavy preparation; easy to insert unstructured data.
- 5:49 – Benefit 2: scalability – millions to billions of vectors for comparison; this is where LLMs shine. Starting a model from scratch would need lots of training data.
- 6:36 – Benefit 3: speed and performance – indexing vectors/embeddings and low-latency queries because everything is numerical; chatbots use the DB as save points/cache to compare conversation content.
- 7:23 – Advocates polyglot architecture (many DB types); encourages exploring open-source vector databases.

## Numbers / facts mentioned
- Scale: millions and billions of vector data points.
- SQL "around for a couple of decades".
- Product named: ChatGPT.
- No specific vector database products are named (only "open source technologies").

## Examples and analogies used
- Database evolution timeline SQL → NoSQL → graph → vector.
- Chatbot learning that "car" is similar to "engine".
- Voice recognition: sound waves → numbers → compare speech semantics.
- AI art / image recognition; recommendation engines.
- Vector DB as "save points" or a cache for an LLM.

## Business / practical implications
- Organisations infusing AI into their architecture should consider a vector database, alongside existing databases (polyglot approach), not as a replacement.
- Useful wherever unstructured data must be searched by similarity: chatbots, recommendations, image/voice recognition.
- Open-source vector DB options exist as a starting point.

## Practice questions
1. What is a vector in the context of a vector database? → An array of numerical values representing a complex object such as text, an image or a document.
2. Place vector databases in the evolution of database technology. → SQL (structured tables) → NoSQL (unstructured documents, web/big data) → graph (nodes/relationships, mobile/federated APIs) → vector (AI applications).
3. Name three use cases covered. → LLM chatbots/NLP (semantic relationships), image/video and voice recognition, similarity search and recommendation engines.
4. Why use a dedicated vector DB instead of storing vectors in SQL/NoSQL? → Benefits: flexibility (any unstructured data, little preparation), scalability (millions–billions of vectors), speed/performance (indexing, low-latency numeric queries).
5. How does a chatbot use a vector database, per the video? → As a store of "save points"/cache of data to compare conversation content against, understanding semantic relationships (car ~ engine).
6. What is a polyglot architecture and why recommend it? → Using multiple database/technology types together so you don't depend on one; a vector DB complements rather than replaces others.
