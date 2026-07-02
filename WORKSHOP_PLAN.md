# MongoDB Vector Search Workshop — Writing Plan

## 1. Objective

Convert this bilingual Hugo documentation template into a hands-on **MongoDB Atlas Vector Search Workshop** that teaches learners how to build semantic search with MongoDB Atlas, from cluster setup through running `$vectorSearch` aggregation pipelines.

The workshop must be authored in English and Vietnamese, follow the repository's page-bundle and front-matter conventions, and reuse the existing raw screenshots under `raw/`.

## 2. Site Configuration Updates

Before writing content, update the site metadata to reflect the new workshop identity.

| File | Change |
|------|--------|
| `config/_default/hugo.toml` | `title` → "MongoDB Vector Search Workshop" (en) / "Workshop Tìm Kiếm Vector MongoDB" (vi); update `description` and `author` if needed. |
| `content/_index.md` / `content/_index.vi.md` | Replace template welcome text with workshop overview, learning objectives, and a `children` shortcode listing sections. |
| `content/01-getting-started/` | Repurpose or replace with workshop-specific getting-started content. |
| `content/02-authoring-assets/` | Remove or archive; it is template demo content, not part of the final workshop. |

## 3. Proposed Content Architecture

Replace the existing two demo sections with the following section tree. Each section is a folder bundle (`_index.md` + `_index.vi.md`) and contains child pages as folder bundles when screenshots or code samples are needed.

```text
content/
  _index.md
  _index.vi.md
  01-introduction/
    _index.md
    _index.vi.md
    01-what-is-vector-search/
      _index.md
      _index.vi.md
    02-workshop-overview/
      _index.md
      _index.vi.md
  02-environment-setup/
    _index.md
    _index.vi.md
    01-create-atlas-account/
      _index.md
      _index.vi.md
    02-create-cluster/
      _index.md
      _index.vi.md
    03-configure-network-access/
      _index.md
      _index.vi.md
    04-load-sample-data/
      _index.md
      _index.vi.md
  03-vector-search-index/
    _index.md
    _index.vi.md
    01-index-concepts/
      _index.md
      _index.vi.md
    02-create-vector-search-index/
      _index.md
      _index.vi.md
  04-running-vector-search/
    _index.md
    _index.vi.md
    01-vector-search-query/
      _index.md
      _index.vi.md
    02-filtering-and-scoring/
      _index.md
      _index.vi.md
  05-cleanup-and-next-steps/
    _index.md
    _index.vi.md
```

### Sidebar Numbering Plan

| Section | `pre` (en/vi `_index.md`) | Child Pages |
|---------|---------------------------|-------------|
| 1. Introduction | `<b> 1. </b>` | 1.1, 1.2 |
| 2. Environment Setup | `<b> 2. </b>` | 2.1, 2.2, 2.3, 2.4 |
| 3. Vector Search Index | `<b> 3. </b>` | 3.1, 3.2 |
| 4. Running Vector Search | `<b> 4. </b>` | 4.1, 4.2 |
| 5. Cleanup and Next Steps | `<b> 5. </b>` | (leaf section) |

## 4. Raw Asset Inventory

Two raw screenshot folders are available. Treat them as immutable source material per `AGENTS.md`.

- `raw/MongoDB Vector Search/` — 18 numbered screenshots (`1.png` … `18.png`) plus six detail shots (`D1.png` … `D6.png`). Likely cover Atlas UI workflows for cluster creation, sample data, index creation, and query execution.
- `raw/MongoDB AllowAll/` — 4 numbered screenshots. Likely cover the **Network Access** allow-all-IPs configuration.

### Asset Mapping Workflow (to be executed during writing)

1. Inspect each raw image to identify the exact Atlas UI step it captures.
2. Group images by section and page.
3. Crop each image to one focused point (remove browser chrome, Atlas header, and unrelated panels).
4. Export cropped screenshots as WebP into the target page bundle under `_assest/`.
5. Name files descriptively, e.g. `atlas-create-cluster.webp`, `vector-search-index-form.webp`, `network-access-allow-all.webp`, and place them under `_assest/`.
6. Reference images with page-relative Markdown: `![Alt text](_assest/filename.webp)`.
7. Reuse the same cropped asset in both English and Vietnamese pages when the visual evidence is identical.

## 5. Section-by-Section Writing Plan

### Section 1 — Introduction

**Goal:** Explain what vector search is and what the learner will build.

- `01-introduction/_index.md` and `_index.vi.md`
  - Front matter: `title`, `date`, `weight: 1`, `chapter: false`, `pre: " <b> 1. </b> "`
  - Brief intro to semantic/vector search.
  - Use `children` shortcode to list child pages.
- `01-introduction/01-what-is-vector-search/`
  - Define embeddings, vector database, and approximate nearest neighbor (ANN) search.
  - Include a simple conceptual diagram (reuse `D1.png`–`D6.png` if one is suitable, or generate a new diagram).
- `01-introduction/02-workshop-overview/`
  - Learning objectives.
  - High-level architecture: data source → embedding model → MongoDB Atlas → vector search query.

### Section 2 — Environment Setup

**Goal:** Get the learner to a working Atlas cluster with sample data loaded.

- `02-environment-setup/_index.md` and `_index.vi.md`
  - Prerequisites (MongoDB Atlas account, modern browser).
  - `children` shortcode.
- `02-environment-setup/01-create-atlas-account/`
  - Step-by-step Atlas registration.
  - Map appropriate raw screenshots (e.g., `1.png`–`3.png`).
- `02-environment-setup/02-create-cluster/`
  - Create an M0 free cluster, choose region, set cluster name.
  - Map raw screenshots showing cluster creation UI.
- `02-environment-setup/03-configure-network-access/`
  - Add `0.0.0.0/0` to the IP allowlist for the workshop.
  - Use images from `raw/MongoDB AllowAll/`.
- `02-environment-setup/04-load-sample-data/`
  - Load the Atlas sample dataset or a custom vector-ready dataset.
  - Include connection string guidance if needed.

### Section 3 — Vector Search Index

**Goal:** Create and verify a vector search index on the sample collection.

- `03-vector-search-index/_index.md` and `_index.vi.md`
  - Explain why a dedicated vector search index is required.
  - `children` shortcode.
- `03-vector-search-index/01-index-concepts/`
  - Fields: `path` (vector field), `numDimensions`, `similarity` (`euclidean`, `cosine`, `dotProduct`).
  - Atlas Search vs Vector Search index.
- `03-vector-search-index/02-create-vector-search-index/`
  - JSON index definition example.
  - Atlas UI steps to create the index.
  - Map raw screenshots showing the index creation form and status.

### Section 4 — Running Vector Search

**Goal:** Execute semantic search queries and interpret results.

- `04-running-vector-search/_index.md` and `_index.vi.md`
  - Introduce the `$vectorSearch` aggregation stage.
  - `children` shortcode.
- `04-running-vector-search/01-vector-search-query/`
  - Example aggregation pipeline.
  - Query an existing embedding or a query embedding.
  - Map screenshots of the Atlas Aggregation UI or `mongosh` output.
- `04-running-vector-search/02-filtering-and-scoring/`
  - Combine `$vectorSearch` with `$match`, `$project`, and score normalization.
  - Explain `score` field and metadata.

### Section 5 — Cleanup and Next Steps

**Goal:** Teach responsible teardown and point to further resources.

- `05-cleanup-and-next-steps/_index.md` and `_index.vi.md`
  - Delete the cluster or remove the IP allowlist.
  - Links to MongoDB documentation, drivers, and next tutorials.
  - No child pages needed.

## 6. Code Samples to Include

Store code snippets inline in Markdown fenced blocks. Keep them copy-paste ready and language-consistent.

- Vector Search index JSON definition.
- `$vectorSearch` aggregation pipeline (Atlas UI JSON / `mongosh` / Node.js driver).
- Sample document shape showing `plot_embedding` or similar vector field.

Example index definition to embed:

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "plot_embedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    }
  ]
}
```

Example query pipeline:

```javascript
[
  {
    "$vectorSearch": {
      "index": "vector_index",
      "path": "plot_embedding",
      "queryVector": [ /* ... */ ],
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

## 7. Implementation Phases

| Phase | Task | Deliverable |
|-------|------|-------------|
| 1 | Update `hugo.toml` and root `_index` files. | Config + landing page in both languages. |
| 2 | Create section folders and stub `_index.md` / `_index.vi.md` files with correct front matter. | Full page tree without body content. |
| 3 | Inspect raw screenshots and assign them to pages; crop and export WebP assets. | `_assest/` folders populated per page. |
| 4 | Write English body content page by page. | All `*.md` files complete. |
| 5 | Translate/adapt into Vietnamese. | All `*.vi.md` files complete with proper diacritics. |
| 6 | Run `hugo server -D`, verify sidebar order, image rendering, and bilingual navigation. | Working local site. |
| 7 | Run `hugo` production build and fix any warnings. | Clean build. |
| 8 | Remove/archive demo sections `01-getting-started` and `02-authoring-assets` once their content is replaced. | No stale demo pages in final output. |

## 8. Quality Checklist

- [ ] Every content page has a matching `.vi.md` file in the same folder.
- [ ] Front matter shape is consistent across both languages.
- [ ] `weight` values produce correct sidebar ordering.
- [ ] Numbering is in `pre`, not in `title`.
- [ ] Page-specific images live in `_assest/` and use relative Markdown paths.
- [ ] `raw/` images are not referenced directly in content.
- [ ] Vietnamese uses proper diacritics, not ASCII transliteration.
- [ ] `hugo server -D` runs without errors and both languages render.
- [ ] `hugo` production build succeeds.
- [ ] `AGENTS.md` is updated if any new repository conventions are introduced.

## 9. Notes and Risks

- The exact mapping of `raw/MongoDB Vector Search/*.png` to pages depends on inspecting each image; update the asset assignments above once inspection is complete.
- If some raw screenshots are redundant or out of order, split or reorder them, but keep the originals untouched in `raw/`.
- The `hugo-theme-learn` theme supports tabs and notices; use them for optional/supplementary content (e.g., driver-specific tabs) if it improves readability.
