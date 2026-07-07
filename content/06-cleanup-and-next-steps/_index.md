---
title: "Cleanup and Next Steps"
date: 2026-07-02
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

When you are finished experimenting, clean up your Atlas resources to avoid unexpected charges.

## Cleanup Options

### Option 1: Delete the Cluster

Deleting the cluster removes all data, indexes, and associated costs.

1. Go to the **Clusters** page.
2. Click the **...** menu next to your cluster.
3. Choose **Terminate**.
4. Confirm the termination.

### Option 2: Remove the IP Allow-All Entry

If you want to keep the cluster but close public access:

1. Go to **Database & Network Access**.
2. Open the **IP Access List** tab.
3. Find the `0.0.0.0/0` entry and click **Delete**.

## What to Learn Next

- **MongoDB Atlas Vector Search documentation**: [https://www.mongodb.com/docs/atlas/atlas-vector-search/](https://www.mongodb.com/docs/atlas/atlas-vector-search/)
- **Build RAG applications** with Atlas Vector Search and your favorite LLM framework.
- **Explore Atlas Search** for hybrid full-text and vector search experiences.
- **Try the MongoDB drivers** to integrate `$vectorSearch` into Node.js, Python, Java, Go, or .NET applications.

## Workshop Summary

You have learned how to:

- Explain vector search and embeddings.
- Create a free MongoDB Atlas cluster.
- Load and inspect sample vector data.
- Create a Vector Search index.
- Run `$vectorSearch` queries with filtering and scoring.
- Build recommendation pipelines with business logic and custom scoring.
- Understand hybrid recommendation strategies.
- Clean up Atlas resources responsibly.

Keep experimenting with your own datasets and embedding models to build semantic search into your applications.
