---
title: "Index Concepts"
date: 2026-07-02
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Vector Search in MongoDB Atlas requires a special kind of index called a **Vector Search index**. It is different from a normal MongoDB index and from a full-text Atlas Search index.

## Why a Dedicated Index?

A regular MongoDB index is optimized for equality, range, and sort queries on scalar values. A Vector Search index is optimized for **similarity search** in high-dimensional space. Without it, Atlas would have to compare the query vector against every document, which is too slow for large collections.

## Vector Search Index Fields

A vector field definition has four key properties:

| Property | Description |
|----------|-------------|
| `type` | Must be `"vector"`. |
| `path` | The document field that contains the vector, for example `"plot_embedding"`. |
| `numDimensions` | The number of elements in each vector, for example `1536`. |
| `similarity` | The distance function: `"euclidean"`, `"cosine"`, or `"dotProduct"`. |

### Similarity Functions

- **cosine** — measures the cosine of the angle between two vectors. Use this when only the direction of the vector matters, not its magnitude. This is the most common choice for text embeddings.
- **euclidean** — measures straight-line distance. Use this when absolute positions matter.
- **dotProduct** — measures the dot product. Use this when vectors are normalized and you want a fast alternative to cosine.

## Vector Compression

High-dimensional vectors consume significant storage and memory. MongoDB Atlas uses **scalar quantization** to compress vectors by default, reducing storage while preserving search accuracy.

### How Scalar Quantization Works

Scalar quantization maps each floating-point value in a vector to a smaller numeric range (typically from 32-bit float to 8-bit or 4-bit integer). This reduces the vector size by approximately **4×** while retaining 95–98% of the original search accuracy.

### Compression vs Accuracy Trade-off

| Compression | Storage Saved | Accuracy |
|-------------|---------------|----------|
| Minimal | Low | Near-perfect |
| ~4× (default) | High | 95–98% |
| Aggressive | Very high | Degraded |

MongoDB's default quantization strikes a practical balance: significant storage savings with minimal impact on result quality.

### Configuration

When you define a Vector Search index, you can optionally specify the compression type in the index definition. If omitted, Atlas applies scalar quantization automatically.

{{% notice info %}}
The default scalar quantization in MongoDB Atlas applies automatically. You only need to override it when you have specific accuracy or performance requirements.
{{% /notice %}}

## Atlas Search vs Vector Search

| Feature | Atlas Search | Vector Search |
|---------|-------------|---------------|
| Use case | Full-text search, faceting | Semantic similarity search |
| Query stage | `$search` | `$vectorSearch` |
| Index type | Lucene search index | Vector search index |
| Input | Text queries, filters | Vector queries, filters |

Both can coexist on the same cluster, so you can mix full-text and semantic search in the same application.

![Vector Search capability in Atlas](/images/vector-search-capability.png)

## Example Index Definition

{{< jsonfile path="data/vector-index.json" >}}

In the next page you will create this index through the Atlas UI.
