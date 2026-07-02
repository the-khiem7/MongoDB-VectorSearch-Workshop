---
title: "Filtering and Scoring"
date: 2026-07-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

Vector search rarely runs alone. In production you usually combine it with metadata filters, projections, and score thresholds to shape the result set.

## Filtering with `$match`

After the `$vectorSearch` stage, use `$match` to keep only documents that satisfy additional conditions. This is useful for faceted search, access control, or genre filtering.

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* ... */ ],
      "numCandidates": 100,
      "limit": 50
    }
  },
  {
    "$match": {
      "genres": "Sci-Fi"
    }
  },
  {
    "$project": {
      "title": 1,
      "plot": 1,
      "genres": 1,
      "score": { "$meta": "vectorSearchScore" }
    }
  }
]
```

{{% notice tip %}}
Place `$match` **after** `$vectorSearch`, not before it. Atlas filters the approximate search results, which is the correct execution order for vector search.
{{% /notice %}}

## Pre-Filter Inside `$vectorSearch`

You can also add a `filter` inside the `$vectorSearch` stage itself. This reduces the candidate set before vector comparison and can improve performance.

```javascript
{
  "$vectorSearch": {
    "index": "vector_index",
    "path": "plot_embedding",
    "queryVector": [ /* ... */ ],
    "numCandidates": 100,
    "limit": 10,
    "filter": {
      "genres": "Sci-Fi"
    }
  }
}
```

## Understanding the Score

The `vectorSearchScore` field returned by `$meta` indicates how similar each document is to the query vector. Higher scores mean higher relevance.

- Scores are not probabilities; they are relative rankings.
- The top result usually has the highest score, but the absolute value depends on the similarity function and the data.
- Use score thresholds only after examining the distribution on your dataset.

## Projection and Formatting

Use `$project` to control which fields are returned and to rename the score field:

```javascript
{
  "$project": {
    "_id": 0,
    "title": 1,
    "plot": 1,
    "relevance": { "$meta": "vectorSearchScore" }
  }
}
```

## Complete Example

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* ... */ ],
      "numCandidates": 150,
      "limit": 20,
      "filter": { "year": { "$gte": 2000 } }
    }
  },
  {
    "$match": { "genres": "Sci-Fi" }
  },
  {
    "$project": {
      "title": 1,
      "year": 1,
      "plot": 1,
      "score": { "$meta": "vectorSearchScore" }
    }
  },
  {
    "$sort": { "score": -1 }
  }
]
```

This pipeline finds the most semantically similar science-fiction movies released in 2000 or later.
