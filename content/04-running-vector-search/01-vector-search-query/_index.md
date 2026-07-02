---
title: "Vector Search Query"
date: 2026-07-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

The `$vectorSearch` stage performs semantic search by comparing a query vector against the indexed vectors. You can run it from the Atlas UI, `mongosh`, or any MongoDB driver.

## Query Vector

A query vector is an embedding of the text you want to search for. For example, the sentence "movies about space exploration" is converted into a 1536-dimensional vector by the same embedding model used for the documents.

For this workshop, replace the placeholder below with a real 1536-dimensional query vector. In a real application you would generate it dynamically by calling an embedding API.

## Basic Pipeline

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* paste your 1536-dimensional query vector here */ ],
      "numCandidates": 100,
      "limit": 10
    }
  },
  {
    "$project": {
      "title": 1,
      "plot": 1,
      "score": { "$meta": "vectorSearchScore" }
    }
  }
]
```

### Key Parameters

| Parameter | Purpose |
|-----------|---------|
| `index` | Name of the Vector Search index. |
| `path` | Document field that holds the vector. |
| `queryVector` | The vector representing the query. |
| `numCandidates` | How many documents to consider during the approximate search. Higher values improve recall at the cost of speed. |
| `limit` | Maximum number of documents to return. |

## Run the Query in Atlas

1. Open the `sample_mflix.embedded_movies` collection.
2. Go to the **Aggregations** tab.
3. Switch to the **Text** view (or add the `$vectorSearch` and `$project` stages one at a time).
4. Paste the full pipeline JSON.

![Aggregation pipeline example](_assest/aggregation-pipeline-example.webp)

5. Click **Run**.

The results show the top movies whose plots are semantically closest to your query, ordered by relevance score.

## Run the Query in mongosh

Connect with `mongosh` using the connection string from Atlas, then run:

```javascript
use("sample_mflix");

db.embedded_movies.aggregate([
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* paste query vector here */ ],
      "numCandidates": 100,
      "limit": 10
    }
  },
  {
    "$project": {
      "title": 1,
      "plot": 1,
      "score": { "$meta": "vectorSearchScore" }
    }
  }
]);
```

## Try Different Queries

Replace the query vector with embeddings for other concepts, such as:

- "romantic comedy set in New York"
- "heist movie with a twist ending"
- "animated film about friendship"

The returned documents should match the meaning of the query even when they do not contain the exact words.
