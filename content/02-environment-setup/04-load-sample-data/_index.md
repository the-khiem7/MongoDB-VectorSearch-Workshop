---
title: "Load Sample Data"
date: 2026-07-02
weight: 4
chapter: false
pre: " <b> 2.4. </b> "
---

If you selected **Preload sample dataset** during cluster creation, Atlas already loaded several sample databases for you. The collection you need is `sample_mflix.embedded_movies`.

## Verify the Sample Data

1. Wait until the cluster status is **Active**.
2. On the **Clusters** page, click **Browse Collections**.
3. Look for the `sample_mflix` database and the `embedded_movies` collection.

![Cluster page with sample dataset banner](_assest/cluster-load-sample-data.webp)

4. Open `embedded_movies` and inspect a document. You should see fields such as `title`, `plot`, `genres`, and most importantly `plot_embedding` — an array of 1536 numbers.

## If the Sample Data Is Missing

If you did not preload the dataset, load it manually:

1. On the **Clusters** page, click the **...** menu next to your cluster.
2. Choose **Load Sample Dataset**.
3. Wait for the import to complete. This may take a few minutes.

## Document Shape Example

A typical `embedded_movies` document looks like this:

```json
{
  "_id": { "$oid": "..." },
  "title": "The Matrix",
  "plot": "A computer hacker learns about the true nature of his reality...",
  "genres": ["Action", "Sci-Fi"],
  "plot_embedding": [
    0.0123, -0.0456, 0.0789, "... 1536 dimensions total"
  ]
}
```

The `plot_embedding` field is what the Vector Search index will target in the next section.

{{% notice tip %}}
You can also use your own data. Just make sure each document has a vector field with a consistent number of dimensions.
{{% /notice %}}
