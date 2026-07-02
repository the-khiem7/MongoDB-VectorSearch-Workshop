---
title: "Create a Vector Search Index"
date: 2026-07-02
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Now that the sample data is in place, create a Vector Search index on the `plot_embedding` field.

## Open the Search & Vector Search Page

1. In the left navigation pane, click **Search & Vector Search**.

![Search & Vector Search landing page](/images/search-vector-search-landing.webp)

2. Click **Create Search Index**.

## Choose the Index Type

1. Select **Vector Search** as the search type.
2. Choose **Bring your own embeddings** because the `embedded_movies` collection already contains `plot_embedding` vectors.

![Vector Search index type selection](_assest/create-vector-search-index-type.webp)

## Name the Index and Select the Data Source

1. Enter an index name, for example `vector_index`.
2. Select the database `sample_mflix` and the collection `embedded_movies`.
3. Choose **JSON Editor** as the configuration method.

![Index name and data source](_assest/vector-index-name-source.webp)

## Enter the Index Definition

Paste the following JSON into the editor:

{{< jsonfile path="data/vector-index.json" >}}

![JSON editor with vector index definition](_assest/vector-index-json-editor.webp)

{{% notice info %}}
If your `plot_embedding` field has a different number of dimensions, change `numDimensions` to match. The value must be the same for every document in the collection.
{{% /notice %}}

## Review and Create

1. Click **Next** to review the definition.

![Review vector search index](_assest/vector-index-review.webp)

2. Click **Create Vector Search Index**.

Atlas builds the index. Initial indexing time depends on collection size; for `embedded_movies` it usually completes within a minute or two.

## Verify the Index

When the index status is **Ready** and **Queryable**, you can run vector search queries.

![Vector search index list showing Ready status](_assest/vector-index-list-ready.webp)

You can also open **Status Details** to confirm that 100% of documents are indexed.

![Vector search index status details](_assest/vector-index-status-details.webp)
