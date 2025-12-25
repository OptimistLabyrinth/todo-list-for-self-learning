# Project 6: Full-Text Search Engine

## Product Requirements Document (PRD)

### Executive Summary

Build a full-text search engine from scratch to deeply understand how systems like Elasticsearch, Solr, and Lucene enable fast and relevant text search across massive document collections. This project teaches the fundamental data structures (inverted indexes), text processing pipelines (tokenization, stemming), relevance algorithms (TF-IDF, BM25), and query languages that power modern search experiences.

---

## Learning Objectives

By completing this project, you will understand:

| Concept | What You'll Learn |
|---------|-------------------|
| **Inverted Index** | The core data structure that maps terms to documents |
| **Text Analysis** | How raw text is transformed into searchable tokens |
| **Relevance Scoring** | Mathematical models that rank search results |
| **Query Processing** | Parsing and executing complex search queries |
| **Index Storage** | Efficient on-disk formats and memory-mapped I/O |
| **Segment Architecture** | How search engines handle concurrent indexing and searching |
| **Information Retrieval Theory** | The science behind finding relevant documents |

---

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      FULL-TEXT SEARCH ENGINE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                        INDEXING PIPELINE                           │ │
│  │                                                                    │ │
│  │  Document  ──▶  Analyzer  ──▶  Indexer  ──▶  Segment Writer       │ │
│  │                    │                              │                │ │
│  │            ┌───────┴───────┐                     ▼                │ │
│  │            │               │              ┌─────────────┐         │ │
│  │       Tokenizer      Token Filters        │   Segment   │         │ │
│  │            │               │              │   Files     │         │ │
│  │            ▼               ▼              └─────────────┘         │ │
│  │       [tokens]      [filtered tokens]                              │ │
│  │                                                                    │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                        SEARCH PIPELINE                             │ │
│  │                                                                    │ │
│  │  Query  ──▶  Query Parser  ──▶  Query Executor  ──▶  Results      │ │
│  │                   │                    │               │           │ │
│  │                   ▼                    ▼               ▼           │ │
│  │              Parse Tree           Match Docs      Ranked List     │ │
│  │                                       │                            │ │
│  │                               ┌───────┴───────┐                   │ │
│  │                               │               │                   │ │
│  │                          Index Lookup    Score & Rank             │ │
│  │                                                                    │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                          INDEX STORAGE                             │ │
│  │                                                                    │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐          │ │
│  │  │ Segment  │  │ Segment  │  │ Segment  │  │ Segment  │          │ │
│  │  │    0     │  │    1     │  │    2     │  │    3     │          │ │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘          │ │
│  │       │              │              │              │               │ │
│  │       └──────────────┴──────────────┴──────────────┘               │ │
│  │                              │                                     │ │
│  │                     Segment Merger (background)                    │ │
│  │                                                                    │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Core Concepts

### The Inverted Index

```
┌────────────────────────────────────────────────────────────────────────┐
│                        INVERTED INDEX                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  DOCUMENTS (Forward Index):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Doc 1: "The quick brown fox jumps over the lazy dog"           │   │
│  │ Doc 2: "A quick brown dog runs in the park"                    │   │
│  │ Doc 3: "The lazy fox sleeps all day"                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INVERTED INDEX:                                                        │
│  ┌─────────────┬───────────────────────────────────────────────────┐   │
│  │    Term     │              Posting List                         │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │   "brown"   │  [Doc 1: pos 3, Doc 2: pos 3]                    │   │
│  │   "dog"     │  [Doc 1: pos 9, Doc 2: pos 4]                    │   │
│  │   "fox"     │  [Doc 1: pos 4, Doc 3: pos 3]                    │   │
│  │   "lazy"    │  [Doc 1: pos 8, Doc 3: pos 2]                    │   │
│  │   "quick"   │  [Doc 1: pos 2, Doc 2: pos 2]                    │   │
│  │   "the"     │  [Doc 1: pos 1,7, Doc 2: pos 6, Doc 3: pos 1]    │   │
│  │   ...       │  ...                                              │   │
│  └─────────────┴───────────────────────────────────────────────────┘   │
│                                                                         │
│  Query: "quick brown" → Terms: [quick, brown]                          │
│  - quick: [Doc 1, Doc 2]                                               │
│  - brown: [Doc 1, Doc 2]                                               │
│  - Intersection: [Doc 1, Doc 2] ← Both documents match                 │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Why Inverted Index?

```
┌────────────────────────────────────────────────────────────────────────┐
│                    FORWARD vs INVERTED INDEX                            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FORWARD INDEX (Document → Terms):                                     │
│  To find documents containing "fox":                                   │
│  - Scan ALL documents                                                  │
│  - Check if each contains "fox"                                        │
│  - O(N × M) where N = documents, M = avg document size                 │
│  - 1 million docs × 1000 words = 1 billion comparisons!               │
│                                                                         │
│  INVERTED INDEX (Term → Documents):                                    │
│  To find documents containing "fox":                                   │
│  - Look up "fox" in dictionary                                         │
│  - Return posting list directly                                        │
│  - O(log V + K) where V = vocabulary, K = matching docs               │
│  - Dictionary lookup + read matching documents                         │
│                                                                         │
│  Speed difference: 1,000,000x faster for typical queries!             │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Phase 1: Indexer

### Objective
Build a text analysis pipeline and in-memory inverted index that can index documents and perform exact term lookups.

### Functional Requirements

#### 1.1 Document Model

```
┌────────────────────────────────────────────────────────────────────────┐
│                        DOCUMENT MODEL                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Document:                                                              │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ id              │ Unique document identifier                    │   │
│  │ fields          │ Map of field name → field value               │   │
│  │ metadata        │ Indexing timestamp, source, etc.              │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  Field:                                                                 │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ name            │ Field identifier (e.g., "title", "body")      │   │
│  │ value           │ Field content (text)                          │   │
│  │ indexed         │ Whether to include in inverted index          │   │
│  │ stored          │ Whether to store original value               │   │
│  │ analyzer        │ Text analyzer to use                          │   │
│  │ boost           │ Field-level relevance boost                   │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  Example Document:                                                      │
│  {                                                                      │
│    "id": "doc-001",                                                    │
│    "fields": {                                                         │
│      "title": "Introduction to Search Engines",                        │
│      "body": "Search engines use inverted indexes...",                 │
│      "author": "Jane Smith",                                           │
│      "date": "2024-01-15"                                              │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 1.2 Text Analysis Pipeline

```
┌────────────────────────────────────────────────────────────────────────┐
│                    TEXT ANALYSIS PIPELINE                               │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Input: "The Quick Brown Foxes jumped over the lazy dogs!!!"           │
│                           │                                             │
│                           ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ CHAR FILTERS (optional)                                         │   │
│  │ - HTML strip: remove <tags>                                     │   │
│  │ - Pattern replace: normalize characters                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                           │                                             │
│                           ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ TOKENIZER                                                       │   │
│  │ Split text into tokens                                          │   │
│  │                                                                  │   │
│  │ Standard: ["The", "Quick", "Brown", "Foxes", "jumped",          │   │
│  │            "over", "the", "lazy", "dogs"]                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                           │                                             │
│                           ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ TOKEN FILTERS (in order)                                        │   │
│  │                                                                  │   │
│  │ 1. Lowercase: ["the", "quick", "brown", "foxes", "jumped",      │   │
│  │                "over", "the", "lazy", "dogs"]                   │   │
│  │                                                                  │   │
│  │ 2. Stop words: ["quick", "brown", "foxes", "jumped",            │   │
│  │                 "lazy", "dogs"]                                 │   │
│  │                                                                  │   │
│  │ 3. Stemming:   ["quick", "brown", "fox", "jump",                │   │
│  │                 "lazi", "dog"]                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                           │                                             │
│                           ▼                                             │
│  Output: ["quick", "brown", "fox", "jump", "lazi", "dog"]              │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 1.3 Tokenizers

```
┌────────────────────────────────────────────────────────────────────────┐
│                          TOKENIZERS                                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. WHITESPACE TOKENIZER                                               │
│     Split on whitespace only                                           │
│     "hello-world" → ["hello-world"]                                    │
│                                                                         │
│  2. STANDARD TOKENIZER                                                 │
│     Split on word boundaries, remove punctuation                       │
│     "hello-world" → ["hello", "world"]                                 │
│     "user@email.com" → ["user", "email.com"]                          │
│                                                                         │
│  3. LETTER TOKENIZER                                                   │
│     Split on non-letter characters                                     │
│     "hello123world" → ["hello", "world"]                              │
│                                                                         │
│  4. N-GRAM TOKENIZER                                                   │
│     Generate overlapping n-grams                                       │
│     "hello" (n=3) → ["hel", "ell", "llo"]                             │
│                                                                         │
│  5. EDGE N-GRAM TOKENIZER                                              │
│     Generate n-grams from start (for autocomplete)                     │
│     "hello" (1-4) → ["h", "he", "hel", "hell"]                        │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 1.4 Token Filters

```
┌────────────────────────────────────────────────────────────────────────┐
│                        TOKEN FILTERS                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. LOWERCASE FILTER                                                   │
│     Convert all tokens to lowercase                                    │
│     ["The", "QUICK"] → ["the", "quick"]                               │
│                                                                         │
│  2. STOP WORD FILTER                                                   │
│     Remove common words with little semantic value                     │
│     Stop words: the, a, an, is, are, was, were, be, been, being...    │
│     ["the", "quick", "fox"] → ["quick", "fox"]                        │
│                                                                         │
│  3. STEMMER                                                             │
│     Reduce words to their root form                                    │
│                                                                         │
│     Porter Stemmer examples:                                           │
│     - "running" → "run"                                                │
│     - "jumps", "jumped", "jumping" → "jump"                           │
│     - "easily" → "easili"                                              │
│     - "organization" → "organ"                                         │
│                                                                         │
│  4. LEMMATIZER (more accurate but slower)                              │
│     Use dictionary to find base form                                   │
│     - "better" → "good"                                                │
│     - "ran" → "run"                                                    │
│     - "mice" → "mouse"                                                 │
│                                                                         │
│  5. SYNONYM FILTER                                                     │
│     Expand or replace with synonyms                                    │
│     "quick" → ["quick", "fast", "rapid"]                              │
│                                                                         │
│  6. ASCII FOLDING                                                      │
│     Convert accented characters to ASCII                               │
│     "café" → "cafe"                                                    │
│     "naïve" → "naive"                                                  │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 1.5 Inverted Index Structure

```
┌────────────────────────────────────────────────────────────────────────┐
│                    INVERTED INDEX STRUCTURE                             │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TERM DICTIONARY:                                                       │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Term      │ Doc Freq │ Posting List Pointer                     │ │
│  ├───────────────────────────────────────────────────────────────────┤ │
│  │  "brown"   │    2     │  → offset 0x1000                         │ │
│  │  "dog"     │    2     │  → offset 0x1050                         │ │
│  │  "fox"     │    2     │  → offset 0x10A0                         │ │
│  │  "jump"    │    1     │  → offset 0x10F0                         │ │
│  │  "lazy"    │    2     │  → offset 0x1120                         │ │
│  │  "quick"   │    2     │  → offset 0x1170                         │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  POSTING LIST (for "quick"):                                           │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │ DocID │ Term Freq │ Positions    │ Field        │ Payload         │ │
│  ├───────────────────────────────────────────────────────────────────┤ │
│  │   1   │     1     │ [2]          │ title        │ (optional)      │ │
│  │   2   │     1     │ [2]          │ title        │                 │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  Posting List Variants:                                                │
│  - Minimal: DocID only                                                 │
│  - With frequency: DocID, TermFreq                                     │
│  - With positions: DocID, TermFreq, Positions[] (for phrase queries)  │
│  - With offsets: DocID, TermFreq, StartOffset, EndOffset (for highlight)│
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Analyzer Configuration
analyzer.default.tokenizer = standard
analyzer.default.filters = [lowercase, stop, porter_stem]

# Stop Words
stopwords.language = english
stopwords.custom = [custom, words, here]

# Stemmer
stemmer.algorithm = porter      # porter, snowball, kstem

# Index Settings
index.store_positions = true    # Required for phrase queries
index.store_offsets = false     # Required for highlighting
index.store_payloads = false    # For custom scoring data
```

### API Design

```
// Indexing
indexDocument(document) → documentId
indexDocuments(documents[]) → results
deleteDocument(documentId) → success
updateDocument(documentId, document) → success

// Search
search(query) → results[]
searchWithOptions(query, options) → results[]

// Index Info
getDocumentCount() → count
getTermCount() → count
getTermStats(term) → {docFreq, totalFreq}
```

### Success Criteria
- [ ] Tokenize documents using configurable analyzers
- [ ] Build inverted index in memory
- [ ] Find documents containing exact term
- [ ] Support multiple fields per document
- [ ] Stop words and stemming working correctly
- [ ] Index 1000+ documents in under 1 second

---

## Phase 2: Persistence

### Objective
Persist the inverted index to disk with efficient storage format and fast loading via memory-mapped files.

### Functional Requirements

#### 2.1 Segment Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SEGMENT ARCHITECTURE                                 │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Why Segments?                                                          │
│  - Immutable segments enable lock-free reads                           │
│  - New documents go to in-memory buffer, then flush to new segment     │
│  - Background merge combines small segments into larger ones           │
│  - Deleted documents marked in separate file, filtered at read time    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     INDEX DIRECTORY                              │   │
│  │                                                                  │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │   │
│  │  │  Segment 0  │  │  Segment 1  │  │  Segment 2  │              │   │
│  │  │  (1000 docs)│  │  (500 docs) │  │  (100 docs) │              │   │
│  │  │  immutable  │  │  immutable  │  │  immutable  │              │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘              │   │
│  │         │                │                │                      │   │
│  │         └────────────────┴────────────────┘                      │   │
│  │                          │                                        │   │
│  │                  Segment Merger (background)                      │   │
│  │                          │                                        │   │
│  │                          ▼                                        │   │
│  │                   ┌─────────────┐                                │   │
│  │                   │  Segment 3  │                                │   │
│  │                   │ (1600 docs) │                                │   │
│  │                   │  merged     │                                │   │
│  │                   └─────────────┘                                │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │  In-Memory Buffer (new documents)                       │    │   │
│  │  │  - Accepts new documents                                │    │   │
│  │  │  - Flushed to disk when threshold reached               │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 2.2 Segment File Format

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SEGMENT FILES                                        │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Each segment consists of multiple files:                              │
│                                                                         │
│  segment_0/                                                             │
│  ├── segment.info        # Segment metadata                            │
│  ├── terms.dict          # Term dictionary (sorted terms)              │
│  ├── terms.idx           # Term index (for binary search)              │
│  ├── postings.dat        # Posting lists                               │
│  ├── positions.dat       # Position data (optional)                    │
│  ├── stored.dat          # Stored field values                         │
│  ├── stored.idx          # Stored field index                          │
│  ├── norms.dat           # Field length norms (for scoring)            │
│  └── delete.set          # Deleted document bitmap                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TERM DICTIONARY FORMAT (terms.dict):                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ Block 0:                                                       │    │
│  │   Term 0: [prefix_len][suffix_len][suffix_bytes][doc_freq]     │    │
│  │   Term 1: [prefix_len][suffix_len][suffix_bytes][doc_freq]     │    │
│  │   ...                                                          │    │
│  │   [posting_list_offset for block]                              │    │
│  │                                                                │    │
│  │ Block 1:                                                       │    │
│  │   ...                                                          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Prefix compression: "apple", "application", "apply"                   │
│  - "apple" → [0][5][apple]                                             │
│  - "application" → [4][7][ication]                                     │
│  - "apply" → [4][1][y]                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POSTING LIST FORMAT (postings.dat):                                   │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ DocID delta encoding:                                          │    │
│  │ [3, 7, 15, 22] → [3, 4, 8, 7] (differences)                   │    │
│  │                                                                │    │
│  │ Variable-byte encoding:                                        │    │
│  │ Small numbers = 1 byte, large numbers = more bytes             │    │
│  │ 127 → [0x7F] (1 byte)                                         │    │
│  │ 128 → [0x80, 0x01] (2 bytes)                                  │    │
│  │                                                                │    │
│  │ Skip pointers (for large lists):                               │    │
│  │ Every N docs, store absolute DocID + file offset               │    │
│  │ Enables fast seeking within posting list                       │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 2.3 Memory-Mapped I/O

```
┌────────────────────────────────────────────────────────────────────────┐
│                    MEMORY-MAPPED I/O                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Traditional File I/O:                                                 │
│  ┌──────────┐    read()    ┌──────────┐    copy    ┌──────────┐       │
│  │   Disk   │ ───────────▶ │  Kernel  │ ────────▶  │   App    │       │
│  │   File   │              │  Buffer  │            │  Memory  │       │
│  └──────────┘              └──────────┘            └──────────┘       │
│                                                                         │
│  Memory-Mapped I/O:                                                    │
│  ┌──────────┐    mmap()    ┌──────────────────────────────┐           │
│  │   Disk   │ ───────────▶ │   Virtual Memory (shared)    │           │
│  │   File   │              │   App accesses directly      │           │
│  └──────────┘              └──────────────────────────────┘           │
│                                                                         │
│  Benefits:                                                              │
│  - No explicit read() calls needed                                     │
│  - OS handles caching automatically                                    │
│  - Multiple processes can share same mapping                           │
│  - Access file like array in memory                                    │
│                                                                         │
│  Usage:                                                                 │
│  termsFile = mmap("terms.dict", READ_ONLY)                            │
│  term = termsFile[offset:offset+length]  // Direct access             │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 2.4 Segment Merging

```
┌────────────────────────────────────────────────────────────────────────┐
│                    SEGMENT MERGING                                      │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Why Merge?                                                            │
│  - Too many segments = slower searches (must check each)               │
│  - Merging removes deleted documents                                   │
│  - Larger segments = better compression                                │
│                                                                         │
│  Tiered Merge Policy:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Tier 0 (new):     [S] [S] [S] [S] [S]  (5 small segments)      │   │
│  │                         ↓ merge                                 │   │
│  │ Tier 1 (medium):  [  M  ] [  M  ]      (2 medium segments)     │   │
│  │                         ↓ merge                                 │   │
│  │ Tier 2 (large):   [      L      ]      (1 large segment)       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Merge Algorithm:                                                       │
│  1. Open all segments to merge                                         │
│  2. Create new segment                                                 │
│  3. Merge term dictionaries (sorted merge)                             │
│  4. Merge posting lists, renumber doc IDs                              │
│  5. Skip deleted documents                                             │
│  6. Commit new segment                                                 │
│  7. Delete old segments                                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Seg 0: "apple" → [1, 3, 5]                                     │   │
│  │ Seg 1: "apple" → [2, 4]                                        │   │
│  │                                                                 │   │
│  │ Merged: "apple" → [1, 3, 5, 102, 104]                          │   │
│  │         (Seg 1 docs renumbered: +100)                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Segment Settings
segment.flush.threshold.docs = 10000     # Flush after N docs
segment.flush.threshold.bytes = 50MB     # Flush after N bytes
segment.max.size = 5GB                   # Max segment size

# Merge Policy
merge.policy = tiered
merge.max.segments.per.tier = 10
merge.segments.per.merge = 10
merge.floor.segment.bytes = 2MB          # Don't merge tiny segments

# Memory Mapping
mmap.enabled = true
mmap.preload = false                     # Preload into memory on open
```

### API Additions

```
// Segment Management
flush() → success                        // Force flush buffer to segment
commit() → success                       // Make changes visible to readers
forceMerge(maxSegments) → success        // Reduce to N segments
getSegments() → segments[]               // List all segments

// Index Persistence
saveIndex(path) → success
loadIndex(path) → index
```

### Success Criteria
- [ ] Index persists across restarts
- [ ] Memory-mapped file access working
- [ ] Segment files use efficient encoding
- [ ] Segment merging combines segments correctly
- [ ] Index 100k documents with index size < 2x raw data
- [ ] Index loads in under 1 second

---

## Phase 3: Ranking

### Objective
Implement relevance scoring algorithms to rank search results by how well they match the query.

### Functional Requirements

#### 3.1 TF-IDF Scoring

```
┌────────────────────────────────────────────────────────────────────────┐
│                          TF-IDF SCORING                                 │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TF-IDF = Term Frequency × Inverse Document Frequency                  │
│                                                                         │
│  TERM FREQUENCY (TF):                                                   │
│  How often does the term appear in this document?                      │
│                                                                         │
│  tf(t, d) = count of term t in document d                              │
│                                                                         │
│  Variants:                                                              │
│  - Raw: tf = count                                                     │
│  - Log: tf = 1 + log(count)                                           │
│  - Normalized: tf = count / max_count_in_doc                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INVERSE DOCUMENT FREQUENCY (IDF):                                     │
│  How rare is this term across all documents?                           │
│                                                                         │
│  idf(t) = log(N / df(t))                                               │
│                                                                         │
│  Where:                                                                 │
│  - N = total number of documents                                       │
│  - df(t) = number of documents containing term t                       │
│                                                                         │
│  Examples (N = 1,000,000 documents):                                   │
│  - "the" appears in 900,000 docs: idf = log(1M/900K) = 0.1            │
│  - "algorithm" appears in 10,000 docs: idf = log(1M/10K) = 2.0        │
│  - "elasticsearch" appears in 100 docs: idf = log(1M/100) = 4.0       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMBINED SCORE:                                                        │
│  score(q, d) = Σ tf(t, d) × idf(t)   for each term t in query q       │
│                                                                         │
│  Example:                                                               │
│  Query: "quick brown fox"                                               │
│  Document: "The quick brown fox jumps"                                 │
│                                                                         │
│  tf("quick", d) = 1    idf("quick") = 2.5    →  1 × 2.5 = 2.5         │
│  tf("brown", d) = 1    idf("brown") = 3.0    →  1 × 3.0 = 3.0         │
│  tf("fox", d) = 1      idf("fox") = 3.5      →  1 × 3.5 = 3.5         │
│                                               ─────────────            │
│  Total score = 9.0                                                      │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 3.2 BM25 Scoring

```
┌────────────────────────────────────────────────────────────────────────┐
│                          BM25 SCORING                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  BM25 (Best Matching 25) improves on TF-IDF:                           │
│  - Handles term frequency saturation                                   │
│  - Normalizes for document length                                      │
│                                                                         │
│  Formula:                                                               │
│                                                                         │
│                      (k1 + 1) × tf                                     │
│  score = idf × ─────────────────────────────────                       │
│                 k1 × (1 - b + b × dl/avgdl) + tf                       │
│                                                                         │
│  Where:                                                                 │
│  - tf = term frequency in document                                     │
│  - idf = inverse document frequency                                    │
│  - dl = document length (number of terms)                              │
│  - avgdl = average document length                                     │
│  - k1 = term frequency saturation parameter (default: 1.2)             │
│  - b = length normalization parameter (default: 0.75)                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Key Insights:                                                          │
│                                                                         │
│  1. TERM FREQUENCY SATURATION:                                         │
│     TF-IDF: score grows linearly with term frequency                   │
│     BM25: score saturates (10 occurrences ≈ 8 occurrences)            │
│                                                                         │
│     ┌────────────────────────────────────────┐                         │
│     │ Score                                   │                         │
│     │   │      .----- BM25 (saturates)       │                         │
│     │   │   .-'                              │                         │
│     │   │ .'                                 │                         │
│     │   │/        TF-IDF (linear)            │                         │
│     │   /       /                            │                         │
│     │  /      /                              │                         │
│     │ /    /                                 │                         │
│     │/  /                                    │                         │
│     └────────────────────────────────────────┘                         │
│                   Term Frequency →                                     │
│                                                                         │
│  2. LENGTH NORMALIZATION:                                               │
│     Long documents naturally have more term occurrences                │
│     BM25 penalizes longer documents proportionally                     │
│                                                                         │
│     b = 0: No length normalization                                     │
│     b = 1: Full length normalization                                   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 3.3 Field Boosting

```
┌────────────────────────────────────────────────────────────────────────┐
│                        FIELD BOOSTING                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Not all fields are equal in importance:                               │
│  - Title match should rank higher than body match                      │
│  - Author name might be less important than content                    │
│                                                                         │
│  Document:                                                              │
│  {                                                                      │
│    "title": "Introduction to Search Engines",      // boost: 2.0      │
│    "body": "Search engines use inverted indexes...", // boost: 1.0    │
│    "author": "Jane Smith"                           // boost: 0.5     │
│  }                                                                      │
│                                                                         │
│  Query: "search"                                                        │
│                                                                         │
│  Title match:  score = 3.5 × 2.0 = 7.0                                │
│  Body match:   score = 3.5 × 1.0 = 3.5                                │
│  Author match: score = 3.5 × 0.5 = 1.75                               │
│                                                                         │
│  Combined strategies:                                                   │
│  - MAX: Take highest field score                                       │
│  - SUM: Add all field scores                                           │
│  - DISMAX: MAX with tie-breaking                                       │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 3.4 Document Length Normalization

```
┌────────────────────────────────────────────────────────────────────────┐
│                    DOCUMENT LENGTH NORMS                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Problem: Long documents have more terms, score higher unfairly        │
│                                                                         │
│  Solution: Store length normalization factor per document              │
│                                                                         │
│  norm(d) = 1 / √(number of terms in document d)                        │
│                                                                         │
│  Example:                                                               │
│  Doc A (100 terms):  norm = 1/√100 = 0.1                              │
│  Doc B (10000 terms): norm = 1/√10000 = 0.01                          │
│                                                                         │
│  Final score = base_score × norm                                       │
│                                                                         │
│  Storage: Norms are quantized to 1 byte for efficiency                 │
│  - 256 possible values                                                  │
│  - Covers typical document length ranges                               │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Configuration

```
# Scoring Algorithm
similarity = bm25                # tfidf, bm25

# BM25 Parameters
bm25.k1 = 1.2                    # Term frequency saturation
bm25.b = 0.75                    # Length normalization

# Field Boosts
field.title.boost = 2.0
field.body.boost = 1.0
field.author.boost = 0.5

# Multi-field Scoring
multifield.strategy = dismax     # max, sum, dismax
```

### API Additions

```
// Search with Ranking
search(query) → rankedResults[]
explain(query, docId) → scoreExplanation

// Score Explanation
{
  "score": 9.5,
  "explanation": {
    "description": "sum of:",
    "children": [
      {"term": "quick", "score": 2.5, "tf": 1, "idf": 2.5},
      {"term": "brown", "score": 3.0, "tf": 1, "idf": 3.0},
      {"term": "fox", "score": 4.0, "tf": 2, "idf": 2.0}
    ]
  }
}
```

### Success Criteria
- [ ] TF-IDF scoring implemented correctly
- [ ] BM25 scoring implemented correctly
- [ ] Relevant documents rank higher than less relevant
- [ ] Field boosting affects ranking appropriately
- [ ] Document length normalization working
- [ ] Score explanation available for debugging

---

## Phase 4: Advanced Queries

### Objective
Implement a query parser and executor supporting Boolean logic, phrase queries, and fuzzy matching.

### Functional Requirements

#### 4.1 Query Types

```
┌────────────────────────────────────────────────────────────────────────┐
│                          QUERY TYPES                                    │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. TERM QUERY                                                          │
│     Exact term match (after analysis)                                  │
│     Query: fox                                                          │
│     Matches: Documents containing "fox"                                │
│                                                                         │
│  2. BOOLEAN QUERY                                                       │
│     Combine multiple queries with AND, OR, NOT                         │
│                                                                         │
│     Query: quick AND brown                                             │
│     Matches: Documents with both "quick" AND "brown"                   │
│                                                                         │
│     Query: quick OR fast                                               │
│     Matches: Documents with "quick" OR "fast" (or both)                │
│                                                                         │
│     Query: fox NOT lazy                                                │
│     Matches: Documents with "fox" but NOT "lazy"                       │
│                                                                         │
│  3. PHRASE QUERY                                                        │
│     Exact phrase match (terms in order, adjacent)                      │
│     Query: "quick brown fox"                                           │
│     Matches: Documents with exact phrase "quick brown fox"             │
│     Does NOT match: "quick fox brown" or "quick very brown fox"        │
│                                                                         │
│  4. PROXIMITY QUERY                                                     │
│     Terms within N words of each other                                 │
│     Query: "quick fox"~3                                               │
│     Matches: "quick brown fox" (distance 2)                            │
│     Matches: "quick and lazy fox" (distance 3)                         │
│     Does NOT match: "quick and brown lazy fox" (distance 4)            │
│                                                                         │
│  5. PREFIX QUERY                                                        │
│     Match terms starting with prefix                                   │
│     Query: quick*                                                      │
│     Matches: "quick", "quickly", "quicker"                             │
│                                                                         │
│  6. WILDCARD QUERY                                                      │
│     Match with wildcards (* = any chars, ? = single char)              │
│     Query: qu?ck                                                       │
│     Matches: "quick", "quack", "queck"                                 │
│                                                                         │
│  7. FUZZY QUERY                                                         │
│     Match with edit distance tolerance                                 │
│     Query: quikc~1                                                     │
│     Matches: "quick" (1 edit: swap i and k)                           │
│                                                                         │
│  8. RANGE QUERY                                                         │
│     Match numeric or date ranges                                       │
│     Query: date:[2024-01-01 TO 2024-12-31]                            │
│     Query: price:[100 TO 500]                                          │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.2 Query Parser

```
┌────────────────────────────────────────────────────────────────────────┐
│                        QUERY PARSER                                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Query String: title:search AND (body:engine OR body:index) NOT spam   │
│                                                                         │
│  TOKENIZATION (Lexer):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ [FIELD:title] [TERM:search] [AND] [LPAREN] [FIELD:body]        │   │
│  │ [TERM:engine] [OR] [FIELD:body] [TERM:index] [RPAREN]          │   │
│  │ [NOT] [TERM:spam]                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARSING (Grammar):                                                     │
│  Query     → Clause ((AND | OR) Clause)*                              │
│  Clause    → [NOT] (Term | Group)                                      │
│  Group     → '(' Query ')'                                             │
│  Term      → [Field ':'] Value [Modifier]                              │
│  Modifier  → '~' Number | '^' Number | '*'                            │
│                                                                         │
│  ABSTRACT SYNTAX TREE:                                                 │
│                                                                         │
│                      BoolQuery(AND)                                    │
│                     /      |      \                                    │
│                    /       |       \                                   │
│           TermQuery   BoolQuery(OR)  BoolQuery(NOT)                   │
│           title:search    |    \            |                          │
│                          |     \           |                          │
│                   TermQuery  TermQuery  TermQuery                     │
│                   body:engine body:index  spam                        │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.3 Boolean Query Execution

```
┌────────────────────────────────────────────────────────────────────────┐
│                    BOOLEAN QUERY EXECUTION                              │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Query: quick AND brown AND fox                                        │
│                                                                         │
│  Posting Lists (sorted by DocID):                                      │
│  quick: [1, 3, 5, 7, 12, 15, 20]                                      │
│  brown: [1, 2, 5, 7, 8, 15]                                           │
│  fox:   [1, 5, 10, 15, 25]                                            │
│                                                                         │
│  INTERSECTION ALGORITHM:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. Start with shortest list (fox: 5 docs)                       │   │
│  │ 2. For each doc in shortest, check if in all others             │   │
│  │ 3. Use binary search or skip pointers for efficiency            │   │
│  │                                                                  │   │
│  │ Step 1: Check doc 1                                              │   │
│  │   quick[1]? Yes. brown[1]? Yes. → Include doc 1                 │   │
│  │                                                                  │   │
│  │ Step 2: Check doc 5                                              │   │
│  │   quick[5]? Yes. brown[5]? Yes. → Include doc 5                 │   │
│  │                                                                  │   │
│  │ Step 3: Check doc 10                                             │   │
│  │   quick[10]? No. → Skip doc 10                                   │   │
│  │                                                                  │   │
│  │ Step 4: Check doc 15                                             │   │
│  │   quick[15]? Yes. brown[15]? Yes. → Include doc 15              │   │
│  │                                                                  │   │
│  │ Step 5: Check doc 25                                             │   │
│  │   quick[25]? No. → Skip doc 25                                   │   │
│  │                                                                  │   │
│  │ Result: [1, 5, 15]                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNION (OR) ALGORITHM:                                                 │
│  - Merge all posting lists                                             │
│  - Use min-heap for efficient multi-way merge                          │
│                                                                         │
│  DIFFERENCE (NOT) ALGORITHM:                                            │
│  - Get matches from positive query                                      │
│  - Remove docs that match negative query                                │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.4 Phrase Query Execution

```
┌────────────────────────────────────────────────────────────────────────┐
│                    PHRASE QUERY EXECUTION                               │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Query: "quick brown fox"                                               │
│                                                                         │
│  Posting Lists with Positions:                                         │
│  quick: [Doc1: [2, 15], Doc2: [5], Doc3: [1, 8]]                      │
│  brown: [Doc1: [3, 16], Doc2: [3], Doc3: [2, 10]]                     │
│  fox:   [Doc1: [4], Doc3: [3, 11]]                                    │
│                                                                         │
│  PHRASE MATCHING ALGORITHM:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. Find docs containing ALL terms (intersection)               │   │
│  │    Candidates: [Doc1, Doc3]                                     │   │
│  │                                                                  │   │
│  │ 2. For each candidate, check positions                          │   │
│  │                                                                  │   │
│  │ Doc1:                                                            │   │
│  │   quick at [2, 15]                                              │   │
│  │   brown at [3, 16] → 3 = 2+1 ✓, 16 = 15+1 ✓                    │   │
│  │   fox at [4]       → 4 = 3+1 ✓                                  │   │
│  │   Match at position 2! ✓                                        │   │
│  │                                                                  │   │
│  │ Doc3:                                                            │   │
│  │   quick at [1, 8]                                               │   │
│  │   brown at [2, 10] → 2 = 1+1 ✓, 10 ≠ 8+1 ✗                     │   │
│  │   fox at [3, 11]   → 3 = 2+1 ✓, 11 = 10+1 ✓                    │   │
│  │   Match at position 1! ✓                                        │   │
│  │                                                                  │   │
│  │ Result: [Doc1, Doc3]                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Position Intersection:                                                 │
│  - For each term position, check if next term is at position+1         │
│  - Use position delta for efficiency                                    │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.5 Fuzzy Matching

```
┌────────────────────────────────────────────────────────────────────────┐
│                        FUZZY MATCHING                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Edit Distance (Levenshtein Distance):                                 │
│  Minimum number of single-character edits to transform one string      │
│  into another:                                                          │
│  - Insert: cat → cats (1 edit)                                         │
│  - Delete: cats → cat (1 edit)                                         │
│  - Substitute: cat → cut (1 edit)                                      │
│  - Transpose: teh → the (1 edit, Damerau-Levenshtein)                 │
│                                                                         │
│  Query: "quikc"~1 (max 1 edit)                                         │
│                                                                         │
│  NAIVE APPROACH:                                                        │
│  Check edit distance to every term in dictionary                       │
│  Problem: O(V × m × n) where V = vocabulary size                       │
│                                                                         │
│  OPTIMIZED APPROACH - Levenshtein Automaton:                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. Build DFA that accepts all strings within edit distance     │   │
│  │ 2. Traverse term dictionary with DFA                            │   │
│  │ 3. Prune branches that can't possibly match                     │   │
│  │                                                                  │   │
│  │ DFA for "quikc"~1:                                              │   │
│  │ Accepts: quick, quikc, quik, uikc, quikcs, ...                 │   │
│  │ Rejects: apple, orange, xyz, ...                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  N-GRAM APPROACH (Simpler):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. Index terms by n-grams (e.g., bigrams)                       │   │
│  │    "quick" → ["qu", "ui", "ic", "ck"]                          │   │
│  │                                                                  │   │
│  │ 2. Query term's n-grams                                         │   │
│  │    "quikc" → ["qu", "ui", "ik", "kc"]                          │   │
│  │                                                                  │   │
│  │ 3. Find terms sharing enough n-grams                            │   │
│  │    "quick" shares ["qu", "ui"] → 2/4 = 50% → Candidate         │   │
│  │                                                                  │   │
│  │ 4. Verify edit distance for candidates                          │   │
│  │    edit_distance("quikc", "quick") = 1 ✓                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

#### 4.6 Autocomplete / Prefix Queries

```
┌────────────────────────────────────────────────────────────────────────┐
│                    AUTOCOMPLETE / PREFIX QUERIES                        │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Query: "sear*" (find terms starting with "sear")                      │
│                                                                         │
│  APPROACH 1: Binary Search on Sorted Terms                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Terms: [... sea, seal, search, searching, season, seat ...]    │   │
│  │                                                                  │   │
│  │ 1. Binary search for first term >= "sear"                       │   │
│  │ 2. Scan forward until term doesn't start with "sear"            │   │
│  │ 3. Result: [search, searching]                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPROACH 2: Trie / Prefix Tree                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │              (root)                                              │   │
│  │                │                                                 │   │
│  │                s                                                 │   │
│  │                │                                                 │   │
│  │                e                                                 │   │
│  │               / \                                                │   │
│  │              a   t                                               │   │
│  │             / \   \                                              │   │
│  │            r   l   ...                                           │   │
│  │           / \                                                    │   │
│  │          c   s                                                   │   │
│  │          │   │                                                   │   │
│  │          h   o                                                   │   │
│  │          │   │                                                   │   │
│  │       [search] [season]                                          │   │
│  │          │                                                       │   │
│  │          i                                                       │   │
│  │          │                                                       │   │
│  │       [searching]                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPROACH 3: FST (Finite State Transducer)                             │
│  - Compressed trie with shared suffixes                                │
│  - Maps terms to posting list offsets                                  │
│  - Used by Lucene for term dictionary                                  │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

### Query Syntax

```
# Simple Queries
quick                           # Term query
"quick brown fox"               # Phrase query
quick*                          # Prefix query
qu?ck                           # Wildcard query
quick~2                         # Fuzzy query (2 edits)
"quick fox"~3                   # Proximity query (3 words apart)

# Boolean Queries
quick AND brown                 # Both terms required
quick OR fast                   # Either term matches
quick NOT slow                  # Exclude term
+quick -slow brown              # +required, -excluded, optional

# Field Queries
title:search                    # Search in title field
title:"search engine"           # Phrase in title
body:(quick OR fast)            # Group in field

# Range Queries
date:[2024-01-01 TO 2024-12-31] # Inclusive range
price:{100 TO 500}              # Exclusive range
price:[100 TO *]                # Open-ended range

# Boosting
quick^2 brown                   # Boost "quick" by 2x
title:search^3 body:search      # Boost title matches

# Grouping
(quick OR fast) AND fox         # Parentheses for grouping
```

### Configuration

```
# Query Parser
query.default.field = _all       # Default field to search
query.default.operator = OR      # Default boolean operator
query.allow.leading.wildcard = false  # Prevent slow queries
query.fuzzy.max.edits = 2        # Max edit distance
query.fuzzy.prefix.length = 3    # Chars before fuzzy starts

# Query Execution
query.max.clause.count = 1024    # Max boolean clauses
query.timeout.ms = 30000         # Query timeout
```

### API Design

```
// Query API
search(queryString) → results[]
search(queryString, options) → results[]

// Options
{
  "fields": ["title", "body"],
  "from": 0,
  "size": 10,
  "sort": [{"date": "desc"}, "_score"],
  "highlight": {
    "fields": ["body"],
    "preTags": ["<em>"],
    "postTags": ["</em>"]
  }
}

// Response
{
  "took": 15,
  "total": 1250,
  "maxScore": 12.5,
  "hits": [
    {
      "id": "doc-001",
      "score": 12.5,
      "fields": {"title": "...", "body": "..."},
      "highlight": {"body": ["...with <em>quick</em> brown..."]}
    }
  ]
}
```

### Success Criteria
- [ ] Boolean queries (AND, OR, NOT) working correctly
- [ ] Phrase queries match exact phrases
- [ ] Proximity queries respect distance constraint
- [ ] Prefix queries find all matching terms
- [ ] Fuzzy queries find terms within edit distance
- [ ] Query parser handles complex nested queries
- [ ] Sub-100ms query latency for typical queries

---

## Phase 5: Highlighting (Extension)

### Objective
Implement result highlighting to show query matches in context.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        HIGHLIGHTING                                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Query: "search engine"                                                │
│                                                                         │
│  Original text:                                                         │
│  "A search engine is a software system designed to carry out web       │
│   searches. They search the World Wide Web in a systematic way."       │
│                                                                         │
│  Highlighted (with snippets):                                          │
│  "A <em>search engine</em> is a software system designed to carry out  │
│   web <em>search</em>es."                                              │
│                                                                         │
│  Implementation:                                                        │
│  1. Re-analyze stored field content                                    │
│  2. Find positions of query terms                                      │
│  3. Merge overlapping highlights                                       │
│  4. Extract snippets around highlights                                 │
│  5. Apply highlight tags                                               │
│                                                                         │
│  Optimization: Store term offsets at index time                        │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Observability

### Metrics to Expose

| Metric | Description |
|--------|-------------|
| `index_docs_total` | Total documents indexed |
| `index_terms_total` | Total unique terms |
| `index_size_bytes` | Index size on disk |
| `search_requests_total` | Total search requests |
| `search_latency_ms` | Search latency histogram |
| `search_results_total` | Total results returned |
| `segment_count` | Number of segments |
| `segment_merge_total` | Segment merges performed |
| `memory_usage_bytes` | Memory used by index |

### Health Endpoints

```
GET /health              → Overall engine health
GET /stats               → Index statistics
GET /segments            → Segment information
GET /metrics             → Prometheus-format metrics
```

---

## Performance Targets

| Metric | Target |
|--------|--------|
| Indexing throughput | 10,000+ docs/sec |
| Query latency (p50) | < 10ms |
| Query latency (p99) | < 100ms |
| Index size | < 2x raw document size |
| Memory usage | < 20% of index size |
| Document capacity | 100k+ documents |

---

## Testing Strategy

### Unit Tests
- Tokenizer correctness
- Stemmer output validation
- Posting list encoding/decoding
- Boolean query logic
- Scoring algorithm accuracy

### Integration Tests
- End-to-end indexing and search
- Segment merge correctness
- Persistence and recovery
- Complex query execution

### Relevance Tests
- Known relevant/irrelevant document sets
- Measure precision and recall
- Compare ranking algorithms

### Load Tests
- Index 1 million documents
- Concurrent query load
- Memory pressure scenarios

---

## Recommended Resources

| Resource | Type | Notes |
|----------|------|-------|
| [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/) | Book | Free online, comprehensive theory |
| [Lucene in Action](https://www.manning.com/books/lucene-in-action-second-edition) | Book | Production search engine internals |
| [Build a Search Engine](https://www.alexmolas.com/2024/02/05/a-search-engine-in-80-lines.html) | Article | Minimal implementation |
| [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html) | Book | Distributed search architecture |
| [BM25 Paper](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf) | Paper | Original BM25 algorithm |

---

## Project Milestones

| Phase | Milestone | Key Deliverable |
|-------|-----------|-----------------|
| Phase 1 | Indexer | In-memory inverted index |
| Phase 2 | Persistence | Segment-based storage |
| Phase 3 | Ranking | TF-IDF and BM25 scoring |
| Phase 4 | Advanced Queries | Boolean, phrase, fuzzy |
| Phase 5 | Highlighting | Search result snippets |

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
