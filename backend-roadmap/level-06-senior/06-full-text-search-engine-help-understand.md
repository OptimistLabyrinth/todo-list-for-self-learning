# Project 06: Full-Text Search Engine - Deep Dive

## What This Project Is About

This project has you build a **search engine from scratch** - the kind of technology that powers systems like Elasticsearch, Solr, and Apache Lucene. You'll learn how Google-like search actually works under the hood.

---

## Core Problem Being Solved

**How do you find documents containing specific words among millions of documents in milliseconds?**

The naive approach (scanning every document) is impossibly slow. A search engine uses clever data structures and algorithms to make this fast.

---

## Key Concepts Explained

### 1. The Inverted Index (The Heart of Search)

This is **the most important concept** in the entire project.

**Normal way (Forward Index):**
```
Document 1 → ["the", "quick", "brown", "fox"]
Document 2 → ["a", "quick", "brown", "dog"]
```

**Inverted Index (reversed):**
```
"brown" → [Document 1, Document 2]
"fox"   → [Document 1]
"quick" → [Document 1, Document 2]
```

**Why this matters:** To find documents containing "fox", you just look up "fox" in the dictionary instead of scanning every document. This is O(log n) instead of O(n × m).

### 2. Text Analysis Pipeline

Before text is indexed, it goes through transformations:

```
"The Quick Brown Foxes jumped!!!"
    ↓ Tokenizer (split into words)
["The", "Quick", "Brown", "Foxes", "jumped"]
    ↓ Lowercase filter
["the", "quick", "brown", "foxes", "jumped"]
    ↓ Stop word filter (remove common words)
["quick", "brown", "foxes", "jumped"]
    ↓ Stemmer (reduce to root form)
["quick", "brown", "fox", "jump"]
```

This lets "running", "ran", and "runs" all match a search for "run".

### 3. Relevance Scoring (TF-IDF and BM25)

Not all matches are equal. The scoring determines **which results appear first**.

**TF-IDF (Term Frequency × Inverse Document Frequency):**
- **TF:** Words appearing more often in a document are more relevant
- **IDF:** Rare words (like "elasticsearch") are more significant than common words (like "the")

**BM25:** An improved version that:
- Prevents a term appearing 100× from being 100× more relevant than appearing once (saturation)
- Accounts for document length (short docs with matches are more relevant than long docs with same matches)

### 4. Segment Architecture

Search engines don't update one giant index file. Instead:
- New documents go to an **in-memory buffer**
- When buffer is full, it **flushes to a new segment** on disk
- Segments are **immutable** (never modified)
- Background process **merges** small segments into larger ones

This allows concurrent reading and writing without locks.

### 5. Query Types

The project implements various query types:

| Query Type | Example | What It Does |
|------------|---------|--------------|
| Term | `fox` | Find documents containing "fox" |
| Boolean | `quick AND brown` | Both terms required |
| Phrase | `"quick brown fox"` | Exact phrase, words adjacent |
| Proximity | `"quick fox"~3` | Words within 3 positions |
| Fuzzy | `quikc~1` | Allow 1 typo (edit distance) |
| Prefix | `search*` | Autocomplete-style |

---

## The 5 Phases

| Phase | What You Build | Key Learning |
|-------|----------------|--------------|
| **Phase 1: Indexer** | In-memory inverted index, tokenizers, analyzers | How text becomes searchable |
| **Phase 2: Persistence** | Disk storage with segments, memory-mapped I/O, merging | How search engines handle durability and scale |
| **Phase 3: Ranking** | TF-IDF and BM25 scoring | Why some results rank higher |
| **Phase 4: Advanced Queries** | Query parser, Boolean/phrase/fuzzy queries | How complex search expressions work |
| **Phase 5: Highlighting** | Show matches in context with snippets | User-facing search experience |

---

## Why This Project Is Valuable

1. **Fundamental CS concepts:** Data structures (tries, skip lists, FSTs), algorithms (binary search, edit distance), file I/O (memory mapping)

2. **Real production systems:** This is exactly how Elasticsearch, Solr, and Lucene work internally

3. **Information Retrieval theory:** Understanding relevance scoring is crucial for any search/recommendation system

4. **Performance engineering:** Meeting targets like <10ms p50 latency requires careful optimization

---

## Key Challenges You'll Face

1. **Efficient posting list intersection:** How do you quickly find documents matching `term1 AND term2 AND term3`?

2. **Phrase matching:** Requires storing and comparing positions, not just document IDs

3. **Segment merging:** Renumbering document IDs while merging posting lists

4. **Fuzzy matching performance:** Edit distance calculation is expensive; you'll need Levenshtein automata or n-gram indexes

5. **Memory management:** Handling 100k+ documents efficiently

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Indexing speed | 10,000+ docs/sec |
| Query latency (p50) | < 10ms |
| Query latency (p99) | < 100ms |
| Index size | < 2× raw data |
| Document capacity | 100k+ documents |

---

## Definition of Done

The project is complete when:

- [ ] Index 100k+ documents
- [ ] Sub-100ms query latency
- [ ] Boolean queries (AND, OR, NOT) working
- [ ] Phrase queries working
- [ ] Relevant documents rank first
- [ ] Index size < 2x raw document size
- [ ] Index persists across restarts
- [ ] Segment merging working correctly
- [ ] Fuzzy matching for typo tolerance
- [ ] Comprehensive test coverage
- [ ] Documentation of design decisions

---

## Extension Ideas (Post-Completion)

After completing the core project, consider these extensions:

1. **Faceted Search**: Aggregate results by category
2. **Suggesters**: Autocomplete and "did you mean?"
3. **Geospatial Search**: Location-based queries
4. **Distributed Search**: Shard index across nodes
5. **Real-time Search**: Near-instant indexing
6. **Synonyms**: Query expansion with synonyms
7. **Language Detection**: Multi-language support
8. **Learning to Rank**: ML-based relevance tuning
9. **Percolator**: Reverse search (query matching)
10. **Vector Search**: Semantic similarity with embeddings

---

## Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/) | Book | Free online, comprehensive theory |
| [Lucene in Action](https://www.manning.com/books/lucene-in-action-second-edition) | Book | Production search engine internals |
| [Build a Search Engine](https://www.alexmolas.com/2024/02/05/a-search-engine-in-80-lines.html) | Article | Minimal implementation |
| [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html) | Book | Distributed search architecture |
| [BM25 Paper](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf) | Paper | Original BM25 algorithm |
