---
title: "What Is Vector Search?"
date: 2026-07-02
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

Traditional search looks for exact words or patterns. Vector search, by contrast, looks for *meaning*. It is the technique that powers semantic search, recommendation engines, and retrieval-augmented generation (RAG) pipelines.

## Embeddings

An **embedding** is a list of numbers — a vector — that represents the meaning of a piece of data such as a sentence, an image, or a product description. Items with similar meanings have vectors that are close to each other in high-dimensional space.

For example, the sentences:

- "A team of astronauts explores Mars."
- "Space travelers visit the red planet."

will have vectors that are much closer to each other than to a sentence like "I bought a new bicycle."

## Vector Database

A **vector database** stores these vectors alongside the original documents and provides specialized indexes to search them efficiently. MongoDB Atlas Vector Search stores vectors inside your normal MongoDB documents and lets you query them with the same aggregation framework you already use.

## Approximate Nearest Neighbor Search

Comparing a query vector against millions of stored vectors one by one is slow. Atlas uses **Approximate Nearest Neighbor (ANN)** algorithms to find the closest vectors without scanning the entire collection. The trade-off is a small loss of perfect accuracy for a large gain in speed.

## Atlas Vector Search

MongoDB Atlas Vector Search is a native capability that adds vector indexes and a `$vectorSearch` aggregation stage to MongoDB Atlas. You do not need a separate database or search engine — vectors live next to your operational data.

![Vector Search capability in MongoDB Atlas](/images/vector-search-capability.png)

## Key Takeaways

- Vector search finds similar *meaning*, not just matching text.
- Embeddings turn data into numerical vectors.
- ANN indexes make similarity search fast at scale.
- MongoDB Atlas Vector Search combines operational and vector search in one platform.
