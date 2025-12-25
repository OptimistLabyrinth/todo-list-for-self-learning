# Project 07: Search Engine for Documents - Conversation Summary

## What You'll Build

A **full-text search system** that indexes documents and retrieves them based on relevance. Think of it as building a mini-Google for a document collection.

---

## Core Learning Focus: "How to Build Reliably"

This project teaches you the fundamentals that power search engines like Google, Elasticsearch, and Algolia.

---

## Key Concepts You'll Learn

### 1. Text Processing Pipeline

```
Raw Text → Tokenization → Normalization → Indexing
```

| Step | What It Does | Example |
|------|--------------|---------|
| **Tokenization** | Break text into words | "The quick fox" → ["The", "quick", "fox"] |
| **Stop words** | Remove common words | ["quick", "fox"] (removes "The") |
| **Stemming** | Reduce to root form | "running", "runs", "ran" → "run" |
| **Lowercasing** | Normalize case | "Database" → "database" |

### 2. Inverted Index (The Heart of Search)

Instead of "document → words", you build "word → documents":

```
Forward:  doc1 → [quick, brown, fox]
          doc2 → [lazy, brown, dog]

Inverted: brown → [doc1, doc2]
          fox   → [doc1]
          quick → [doc1]
```

This makes searching extremely fast - you directly look up which documents contain your search term.

### 3. Relevance Scoring (TF-IDF & BM25)

Not all matches are equal. Scoring determines which results appear first:

- **TF (Term Frequency)**: How often the word appears in a document
- **IDF (Inverse Document Frequency)**: How rare the word is across all documents
- **BM25**: Modern improvement that handles document length and term saturation

Example: "database" appearing in 5% of docs is more valuable than "the" appearing in 95%.

### 4. Query Parsing

Translating user input into search operations:

| Query | Meaning |
|-------|---------|
| `database performance` | Both terms required (AND) |
| `"exact phrase"` | Words must appear together |
| `mysql OR postgresql` | Either term |
| `database -mysql` | Has "database", excludes "mysql" |
| `optim*` | Prefix match (optimize, optimization, etc.) |

### 5. Result Highlighting

Showing users **why** a document matched:

```
"...optimizing <mark>database</mark> <mark>performance</mark> in production..."
```

### 6. Faceted Search

Allowing users to filter results by categories:

```
Results: 150 documents
├── Category: [Guides (38), Tutorials (45), Reference (67)]
├── Author: [Alice (23), Bob (31)]
└── Date: [Last week (12), Last month (45)]
```

---

## Technology Choice: PostgreSQL Full-Text Search

The project wisely starts with **PostgreSQL's built-in FTS** rather than jumping to Elasticsearch/Meilisearch because:

1. No additional infrastructure needed
2. Teaches you the fundamentals directly
3. Surprisingly powerful for up to ~1M documents
4. Uses `tsvector` (indexed tokens) and `tsquery` (search queries)

```sql
-- PostgreSQL creates an efficient searchable representation
SELECT to_tsvector('english', 'The quick brown foxes jumped');
-- Result: 'brown':3 'fox':4 'jump':5 'quick':2
```

---

## Implementation Phases

| Phase | Focus | Key Deliverable |
|-------|-------|-----------------|
| **1** | Basic Search | tsvector indexing + simple queries |
| **2** | Ranking | Field weighting (title > body) |
| **3** | Advanced Queries | Phrase search, AND/OR/NOT |
| **4** | Highlighting | ts_headline for snippets |
| **5** | Faceted Search | Category/author/date filters with counts |
| **6** | (Optional) Migration | Compare with Meilisearch |
| **7** | Production Ready | Docker, tests, metrics |

---

## Success Criteria

| Criteria | Target |
|----------|--------|
| Search latency | < 200ms for 100K documents |
| Unit test coverage | ≥ 70% on search logic |
| Query types | Terms, phrases, boolean, prefix |
| Facets | Category, author, date, tags |

---

## Real-World Applications

Once you understand these concepts, you can:
- Add search to any application
- Understand how Elasticsearch/Algolia work under the hood
- Optimize existing search systems
- Make informed decisions about when to use dedicated search engines

---

## Key Challenge Areas

1. **Large Document Indexing** - Solution: Chunking and async processing
2. **Multi-Field Search** - Solution: Weighted field vectors (title=A, body=D)
3. **Typo Tolerance** - PostgreSQL doesn't have this built-in; use `pg_trgm` extension or consider Meilisearch
