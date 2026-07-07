---
title: "Building a Recommendation Pipeline"
date: 2026-07-06
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

The `$vectorSearch` stage returns documents that are semantically similar to a query vector. In a real recommendation system, however, you almost always need more than raw similarity — you need business rules, metadata filters, and custom ranking logic. The aggregation pipeline is exactly the right tool for this.

## Aggregation as the Backbone

Every `$vectorSearch` invocation is already an aggregation pipeline stage. This means you can chain it with any other stage MongoDB offers: `$match`, `$sort`, `$group`, `$lookup`, `$addFields`, and more. The pipeline model lets you transform a simple similarity search into a full recommendation engine without leaving the database.

## From Similarity Search to Recommendation

A basic vector search answers "what items are most similar to this input?" A recommendation system answers "what items should I show this user right now?" The difference lies in additional constraints:

- Filter by metadata (genre, price range, release year)
- Boost certain categories or brands
- Exclude items the user has already seen or purchased
- Apply personalized weights based on user history

All of these constraints are expressible as aggregation stages that follow `$vectorSearch`.

## Multi-Stage Pipeline Design

### Stage 1: Candidate Retrieval (`$vectorSearch`)

Start with a generous `numCandidates` and `limit` to cast a wide net.

```javascript
{
  "$vectorSearch": {
    "index": "vector_index",
    "path": "plot_embedding",
    "queryVector": [ /* query vector */ ],
    "numCandidates": 200,
    "limit": 50
  }
}
```

### Stage 2: Business Filter (`$match`)

Remove results that do not meet business criteria.

```javascript
{
  "$match": {
    "genres": { "$in": ["Action", "Sci-Fi"] },
    "year": { "$gte": 2000 },
    "imdb.rating": { "$gte": 6.0 }
  }
}
```

### Stage 3: Score Enrichment (`$addFields`)

Combine `vectorSearchScore` with other signals such as popularity, freshness, or user affinity.

```javascript
{
  "$addFields": {
    "combinedScore": {
      "$add": [
        { "$meta": "vectorSearchScore" },
        { "$multiply": [ { "$ifNull": [ "$imdb.rating", 0 ] }, 0.1 ] }
      ]
    }
  }
}
```

### Stage 4: Final Ranking (`$sort` + `$limit`)

Sort by the combined score and return the top results.

```javascript
{
  "$sort": { "combinedScore": -1 }
},
{
  "$limit": 10
}
```

## Complete Example

The following pipeline retrieves action or sci-fi movies from 2000 onward with an IMDb rating of at least 6.0, ranks them by a combination of semantic similarity and rating, and returns the top 10:

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* query vector */ ],
      "numCandidates": 200,
      "limit": 50
    }
  },
  {
    "$match": {
      "genres": { "$in": ["Action", "Sci-Fi"] },
      "year": { "$gte": 2000 },
      "imdb.rating": { "$gte": 6.0 }
    }
  },
  {
    "$addFields": {
      "combinedScore": {
        "$add": [
          { "$meta": "vectorSearchScore" },
          { "$multiply": [ { "$ifNull": [ "$imdb.rating", 0 ] }, 0.1 ] }
        ]
      }
    }
  },
  {
    "$sort": { "combinedScore": -1 }
  },
  {
    "$limit": 10
  },
  {
    "$project": {
      "title": 1,
      "year": 1,
      "genres": 1,
      "plot": 1,
      "vectorScore": { "$meta": "vectorSearchScore" },
      "combinedScore": 1
    }
  }
]
```

{{% notice tip %}}
Adjust the weight multiplier for `imdb.rating` based on how much you want popularity to influence the final ranking. A higher weight favours popular titles; a lower weight keeps the ranking closer to pure semantic similarity.
{{% /notice %}}

## Key Takeaways

- The `$vectorSearch` stage integrates seamlessly with the full aggregation framework.
- Metadata filters, business rules, and custom scoring are added as subsequent stages.
- Multi-stage pipelines let you build production-grade recommendation logic without additional infrastructure.
