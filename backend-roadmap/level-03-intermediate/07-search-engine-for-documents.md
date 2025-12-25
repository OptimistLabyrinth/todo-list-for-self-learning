# Project 7: Search Engine for Documents

## Product Requirements Document (PRD)

---

## 1. Overview

### 1.1 Project Summary

Build a full-text search system for document indexing and retrieval, implementing core search concepts including tokenization, inverted indexes, relevance scoring, and search result highlighting. Start with PostgreSQL full-text search, then optionally migrate to a dedicated search engine for comparison.

### 1.2 Learning Focus

This project emphasizes **"How to build reliably"** through:
- Full-text search fundamentals
- Text processing and tokenization
- Inverted index concepts
- Relevance scoring algorithms
- Search result highlighting
- Faceted search and filtering
- Query parsing and boolean operators

### 1.3 Success Criteria

| Criteria | Measurement |
|----------|-------------|
| Basic search works | Returns relevant documents for queries |
| Relevance ranking | Most relevant results appear first |
| Phrase search works | Exact phrases found correctly |
| Boolean operators | AND, OR, NOT queries work |
| Highlighting works | Search terms highlighted in results |
| Faceted filtering | Can filter by category, date, etc. |
| Performance | Search returns in < 200ms for 100K docs |
| Unit test coverage | ≥ 70% on search logic |

---

## 2. Learning Objectives

By completing this project, you will understand:

| Objective | Concepts |
|-----------|----------|
| **Text Processing** | Tokenization, stemming, stop words, normalization |
| **Inverted Index** | Term → document mapping, posting lists |
| **Relevance Scoring** | TF-IDF, BM25, boosting, field weights |
| **Query Parsing** | Boolean operators, phrase queries, wildcards |
| **Highlighting** | Fragment extraction, term marking |
| **Faceted Search** | Aggregations, filters, drill-down |
| **Search UX** | Autocomplete, suggestions, "did you mean" |

---

## 3. Core Concepts

### 3.1 What is Full-Text Search?

Full-text search finds documents containing words or phrases, ranked by relevance:

```
┌─────────────────────────────────────────────────────────────┐
│                    Full-Text Search                          │
│                                                              │
│  Query: "database performance tuning"                       │
│                                                              │
│  ┌───────────────┐    ┌───────────────┐    ┌─────────────┐ │
│  │   Tokenize    │───►│  Search       │───►│   Rank      │ │
│  │   Query       │    │  Index        │    │   Results   │ │
│  └───────────────┘    └───────────────┘    └─────────────┘ │
│         │                    │                    │         │
│         ▼                    ▼                    ▼         │
│  [database,           Find matching         Score by       │
│   performance,        documents             relevance      │
│   tuning]                                                   │
│                                                              │
│  Results:                                                    │
│  1. "Database Performance Tuning Guide" (score: 0.95)      │
│  2. "PostgreSQL Tuning for High Performance" (score: 0.82) │
│  3. "Database Administration Basics" (score: 0.45)         │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Full-Text vs LIKE Search

| Feature | LIKE/ILIKE | Full-Text Search |
|---------|------------|------------------|
| Pattern matching | `WHERE title LIKE '%database%'` | `WHERE search @@ to_tsquery('database')` |
| Word boundaries | No (finds "adatabase") | Yes (only "database") |
| Relevance ranking | No | Yes |
| Multiple terms | Manual AND/OR | Built-in operators |
| Performance | Full table scan | Index-based |
| Stemming | No | Yes ("running" → "run") |
| Stop words | No | Yes (ignores "the", "a") |

### 3.3 Search Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    Search Pipeline                           │
│                                                              │
│  INDEXING (write path):                                      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐│
│  │Document │─►│Tokenize │─►│Normalize│─►│ Store in Index  ││
│  │         │  │         │  │         │  │                 ││
│  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘│
│       │            │            │                           │
│       ▼            ▼            ▼                           │
│  "The Quick    ["The",      ["quick",    {quick: [doc1],  │
│   Brown Fox"    "Quick",     "brown",     brown: [doc1],  │
│                 "Brown",     "fox"]       fox: [doc1]}    │
│                 "Fox"]                                      │
│                                                              │
│  SEARCHING (read path):                                      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐│
│  │ Query   │─►│  Parse  │─►│  Match  │─►│  Rank & Return  ││
│  │         │  │         │  │         │  │                 ││
│  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘│
│       │            │            │              │            │
│       ▼            ▼            ▼              ▼            │
│  "quick fox"   ["quick",   Find docs      Score by        │
│                 "fox"]     containing     relevance       │
│                            both terms                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Text Processing

### 4.1 Tokenization

Breaking text into individual terms (tokens):

```
┌─────────────────────────────────────────────────────────────┐
│                     Tokenization                             │
│                                                              │
│  Input: "The user's email is john.doe@example.com!"         │
│                                                              │
│  Simple tokenizer (split on whitespace):                    │
│  ["The", "user's", "email", "is", "john.doe@example.com!"]  │
│                                                              │
│  Smart tokenizer:                                            │
│  ["The", "user", "s", "email", "is", "john.doe@example.com"]│
│                                                              │
│  Token types:                                                │
│  • Words: "user", "email"                                   │
│  • Possessives: "user's" → "user"                           │
│  • Emails: "john.doe@example.com" (kept as unit)            │
│  • URLs: "https://example.com" (kept as unit)               │
│  • Numbers: "123", "3.14", "2024-01-01"                     │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Normalization

Converting tokens to a standard form:

```
┌─────────────────────────────────────────────────────────────┐
│                    Normalization Steps                       │
│                                                              │
│  1. Lowercasing:                                             │
│     "Database" → "database"                                 │
│     "API" → "api"                                           │
│                                                              │
│  2. Accent folding:                                          │
│     "café" → "cafe"                                         │
│     "naïve" → "naive"                                       │
│                                                              │
│  3. Stemming (reduce to root form):                          │
│     "running", "runs", "ran" → "run"                        │
│     "databases" → "databas"                                 │
│     "connection" → "connect"                                │
│                                                              │
│  4. Lemmatization (proper root form):                        │
│     "better" → "good"                                       │
│     "went" → "go"                                           │
│     "mice" → "mouse"                                        │
│                                                              │
│  Common stemmers:                                            │
│  • Porter Stemmer (English)                                 │
│  • Snowball Stemmer (multi-language)                        │
└─────────────────────────────────────────────────────────────┘
```

### 4.3 Stop Words

Common words with little search value:

```
┌─────────────────────────────────────────────────────────────┐
│                      Stop Words                              │
│                                                              │
│  English stop words:                                         │
│  a, an, the, is, are, was, were, be, been, being,          │
│  have, has, had, do, does, did, will, would, could,        │
│  should, may, might, must, shall, can, need, dare,         │
│  ought, used, to, of, in, for, on, with, at, by,           │
│  from, as, into, through, during, before, after,           │
│  above, below, between, under, again, further, then,       │
│  once, here, there, when, where, why, how, all, each,      │
│  few, more, most, other, some, such, no, nor, not,         │
│  only, own, same, so, than, too, very, just, also          │
│                                                              │
│  Example:                                                    │
│  "The quick brown fox jumps over the lazy dog"             │
│           ↓                                                  │
│  ["quick", "brown", "fox", "jumps", "lazy", "dog"]         │
│                                                              │
│  Note: Context matters! "The Who" (band) needs "The"        │
└─────────────────────────────────────────────────────────────┘
```

### 4.4 Text Processing Pipeline

```
function processText(text, config):
  // Step 1: Tokenize
  tokens = tokenize(text, config.tokenizer)

  // Step 2: Normalize each token
  normalized = []
  for token in tokens:
    // Lowercase
    t = token.toLowerCase()

    // Remove accents
    if config.foldAccents:
      t = foldAccents(t)

    // Skip stop words
    if config.removeStopWords and isStopWord(t, config.language):
      continue

    // Apply stemming
    if config.stemmer:
      t = stem(t, config.stemmer)

    // Skip very short tokens
    if t.length < config.minTokenLength:
      continue

    normalized.push(t)

  return normalized

// Example usage
processText("The Quick Brown Foxes", {
  tokenizer: 'standard',
  foldAccents: true,
  removeStopWords: true,
  stemmer: 'porter',
  minTokenLength: 2,
  language: 'english'
})
// Result: ["quick", "brown", "fox"]
```

---

## 5. Inverted Index

### 5.1 What is an Inverted Index?

A data structure mapping terms to documents containing them:

```
┌─────────────────────────────────────────────────────────────┐
│                     Inverted Index                           │
│                                                              │
│  Documents:                                                  │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ doc1: "The quick brown fox"                             │ │
│  │ doc2: "The lazy brown dog"                              │ │
│  │ doc3: "Quick foxes are clever"                          │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Forward Index (document → terms):                          │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ doc1 → [quick, brown, fox]                              │ │
│  │ doc2 → [lazy, brown, dog]                               │ │
│  │ doc3 → [quick, fox, clever]                             │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Inverted Index (term → documents):                         │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ brown  → [doc1, doc2]                                   │ │
│  │ clever → [doc3]                                         │ │
│  │ dog    → [doc2]                                         │ │
│  │ fox    → [doc1, doc3]                                   │ │
│  │ lazy   → [doc2]                                         │ │
│  │ quick  → [doc1, doc3]                                   │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  Search "quick fox":                                         │
│  quick → [doc1, doc3]                                       │
│  fox   → [doc1, doc3]                                       │
│  Intersection: [doc1, doc3]                                 │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Posting List

Each term maps to a posting list with document references and metadata:

```
┌─────────────────────────────────────────────────────────────┐
│                      Posting List                            │
│                                                              │
│  Term: "database"                                            │
│                                                              │
│  Simple posting list:                                        │
│  [doc1, doc5, doc12, doc23, doc45]                          │
│                                                              │
│  Enhanced posting list (with positions):                     │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ doc1:  positions=[5, 42], tf=2                          ││
│  │ doc5:  positions=[1], tf=1                              ││
│  │ doc12: positions=[10, 25, 100], tf=3                    ││
│  │ doc23: positions=[3], tf=1                              ││
│  │ doc45: positions=[15, 30], tf=2                         ││
│  └─────────────────────────────────────────────────────────┘│
│                                                              │
│  Metadata:                                                   │
│  • df (document frequency): 5 documents contain "database"  │
│  • positions: word positions for phrase search              │
│  • tf (term frequency): count per document for scoring      │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 Index Data Structures

```
// Inverted index structure
InvertedIndex:
  terms: Map<string, PostingList>
  documentCount: number
  avgDocumentLength: number

PostingList:
  term: string
  documentFrequency: number        // Number of docs containing term
  postings: Posting[]

Posting:
  documentId: string
  termFrequency: number            // How many times term appears
  positions: number[]              // Word positions (for phrase search)
  fieldName: string                // Which field (title, body, etc.)

// Example
{
  terms: {
    "database": {
      term: "database",
      documentFrequency: 150,
      postings: [
        { docId: "doc1", tf: 3, positions: [5, 42, 108], field: "body" },
        { docId: "doc5", tf: 1, positions: [0], field: "title" },
        ...
      ]
    },
    ...
  },
  documentCount: 10000,
  avgDocumentLength: 500
}
```

### 5.4 PostgreSQL tsvector/tsquery

PostgreSQL implements inverted index via `tsvector`:

```sql
-- Create tsvector from text
SELECT to_tsvector('english', 'The quick brown foxes jumped');
-- Result: 'brown':3 'fox':4 'jump':5 'quick':2

-- Breakdown:
-- 'brown':3  → word "brown" at position 3
-- 'fox':4    → word "foxes" stemmed to "fox" at position 4
-- 'jump':5   → word "jumped" stemmed to "jump" at position 5
-- "the" removed (stop word)
-- "quick" at position 2

-- Create tsquery for searching
SELECT to_tsquery('english', 'quick & fox');
-- Result: 'quick' & 'fox'

-- Search
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english', 'quick & fox');
```

---

## 6. Relevance Scoring

### 6.1 TF-IDF (Term Frequency - Inverse Document Frequency)

```
┌─────────────────────────────────────────────────────────────┐
│                        TF-IDF                                │
│                                                              │
│  TF (Term Frequency): How often term appears in document    │
│  ─────────────────────────────────────────────────────────  │
│  tf(t,d) = count of term t in document d                    │
│                                                              │
│  Normalized TF (prevents bias toward longer docs):          │
│  tf(t,d) = count(t,d) / total_terms(d)                      │
│                                                              │
│  Log-normalized TF (diminishing returns):                   │
│  tf(t,d) = 1 + log(count(t,d))  if count > 0, else 0       │
│                                                              │
│                                                              │
│  IDF (Inverse Document Frequency): How rare is the term     │
│  ─────────────────────────────────────────────────────────  │
│  idf(t) = log(N / df(t))                                    │
│                                                              │
│  Where:                                                      │
│  • N = total number of documents                            │
│  • df(t) = number of documents containing term t            │
│                                                              │
│  Example (10,000 documents):                                 │
│  • "the" appears in 9,500 docs → idf = log(10000/9500) = 0.02│
│  • "database" appears in 150 docs → idf = log(10000/150) = 1.82│
│  • "postgresql" appears in 50 docs → idf = log(10000/50) = 2.30│
│                                                              │
│                                                              │
│  TF-IDF Score:                                               │
│  ─────────────────────────────────────────────────────────  │
│  score(t,d) = tf(t,d) × idf(t)                              │
│                                                              │
│  Multi-term query: sum of individual term scores            │
│  score(query, d) = Σ tf(t,d) × idf(t) for each term t      │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 BM25 (Best Match 25)

```
┌─────────────────────────────────────────────────────────────┐
│                         BM25                                 │
│                                                              │
│  Modern improvement over TF-IDF, used by most search engines│
│                                                              │
│  Formula:                                                    │
│  score(D,Q) = Σ IDF(qi) × (f(qi,D) × (k1 + 1))             │
│               ─────────────────────────────────────────      │
│               f(qi,D) + k1 × (1 - b + b × |D|/avgdl)        │
│                                                              │
│  Where:                                                      │
│  • qi = query term i                                        │
│  • f(qi,D) = term frequency in document D                   │
│  • |D| = document length                                    │
│  • avgdl = average document length                          │
│  • k1 = term frequency saturation (typically 1.2-2.0)       │
│  • b = length normalization (typically 0.75)                │
│                                                              │
│  Key improvements over TF-IDF:                               │
│  • Term frequency saturation (diminishing returns)          │
│  • Document length normalization                            │
│  • Tunable parameters (k1, b)                               │
│                                                              │
│  Example:                                                    │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Query: "database performance"                          │  │
│  │                                                         │  │
│  │ Doc1 (100 words): mentions "database" 5 times         │  │
│  │ Doc2 (1000 words): mentions "database" 10 times       │  │
│  │                                                         │  │
│  │ TF-IDF: Doc2 scores higher (more mentions)            │  │
│  │ BM25:   Doc1 scores higher (higher density)           │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 6.3 Field Boosting

Different fields can have different importance:

```
┌─────────────────────────────────────────────────────────────┐
│                     Field Boosting                           │
│                                                              │
│  Document:                                                   │
│  {                                                           │
│    "title": "PostgreSQL Performance Tuning",                │
│    "body": "This guide covers database optimization...",    │
│    "tags": ["postgresql", "performance", "database"]        │
│  }                                                           │
│                                                              │
│  Field weights:                                              │
│  • title: 3.0 (most important)                              │
│  • tags: 2.0 (important)                                    │
│  • body: 1.0 (baseline)                                     │
│                                                              │
│  Query: "postgresql"                                         │
│                                                              │
│  Score calculation:                                          │
│  title_score = bm25("postgresql", title) × 3.0              │
│  body_score  = bm25("postgresql", body) × 1.0               │
│  tags_score  = bm25("postgresql", tags) × 2.0               │
│  total_score = title_score + body_score + tags_score        │
│                                                              │
│  PostgreSQL example:                                         │
│  setweight(to_tsvector(title), 'A') ||                      │
│  setweight(to_tsvector(tags), 'B') ||                       │
│  setweight(to_tsvector(body), 'C')                          │
└─────────────────────────────────────────────────────────────┘
```

### 6.4 PostgreSQL Ranking Functions

```sql
-- ts_rank: basic ranking based on frequency
SELECT title,
       ts_rank(search_vector, query) as rank
FROM documents, to_tsquery('english', 'database & performance') query
WHERE search_vector @@ query
ORDER BY rank DESC;

-- ts_rank_cd: considers term proximity (cover density)
SELECT title,
       ts_rank_cd(search_vector, query) as rank
FROM documents, to_tsquery('english', 'database & performance') query
WHERE search_vector @@ query
ORDER BY rank DESC;

-- With weights (A=1.0, B=0.4, C=0.2, D=0.1)
SELECT title,
       ts_rank(search_vector, query, 1) as rank  -- normalization flag
FROM documents, to_tsquery('english', 'database') query
WHERE search_vector @@ query
ORDER BY rank DESC;

-- Custom weights array {D, C, B, A}
SELECT title,
       ts_rank('{0.1, 0.2, 0.4, 1.0}', search_vector, query) as rank
FROM documents
WHERE search_vector @@ to_tsquery('english', 'database');
```

---

## 7. Query Parsing

### 7.1 Query Types

```
┌─────────────────────────────────────────────────────────────┐
│                      Query Types                             │
│                                                              │
│  Simple term query:                                          │
│  "database" → find docs containing "database"               │
│                                                              │
│  Multi-term (implicit AND):                                  │
│  "database performance" → docs with BOTH terms              │
│                                                              │
│  Boolean operators:                                          │
│  "database AND performance" → explicit AND                  │
│  "database OR optimization" → either term                   │
│  "database NOT mysql" → has database, not mysql             │
│  "database -mysql" → shorthand for NOT                      │
│                                                              │
│  Phrase query:                                               │
│  "\"database performance\"" → exact phrase                  │
│                                                              │
│  Proximity query:                                            │
│  "database performance"~5 → within 5 words of each other   │
│                                                              │
│  Prefix/Wildcard:                                            │
│  "data*" → database, datatype, dataflow, etc.              │
│                                                              │
│  Field-specific:                                             │
│  "title:postgresql body:tuning" → specific fields          │
│                                                              │
│  Grouping:                                                   │
│  "(postgresql OR mysql) AND performance"                    │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Query Parser Implementation

```
function parseQuery(queryString):
  tokens = tokenizeQuery(queryString)
  return buildQueryTree(tokens)

function tokenizeQuery(query):
  tokens = []
  current = ""
  inPhrase = false

  for char in query:
    if char == '"':
      if inPhrase:
        tokens.push({ type: 'PHRASE', value: current })
        current = ""
      inPhrase = !inPhrase

    else if char == ' ' and !inPhrase:
      if current:
        token = classifyToken(current)
        tokens.push(token)
        current = ""

    else:
      current += char

  if current:
    tokens.push(classifyToken(current))

  return tokens

function classifyToken(token):
  upperToken = token.toUpperCase()

  if upperToken == 'AND':
    return { type: 'AND' }
  if upperToken == 'OR':
    return { type: 'OR' }
  if upperToken == 'NOT' or token.startsWith('-'):
    return { type: 'NOT', value: token.replace('-', '') }
  if token.endsWith('*'):
    return { type: 'PREFIX', value: token.slice(0, -1) }
  if token.includes(':'):
    [field, value] = token.split(':')
    return { type: 'FIELD', field, value }

  return { type: 'TERM', value: token }

// Example
parseQuery('title:postgresql AND "performance tuning" -mysql')
// Result:
// [
//   { type: 'FIELD', field: 'title', value: 'postgresql' },
//   { type: 'AND' },
//   { type: 'PHRASE', value: 'performance tuning' },
//   { type: 'NOT', value: 'mysql' }
// ]
```

### 7.3 PostgreSQL Query Syntax

```sql
-- AND (all terms required)
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english', 'database & performance');

-- OR (any term)
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english', 'postgresql | mysql');

-- NOT (exclude term)
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english', 'database & !mysql');

-- Phrase search (using <->)
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english', 'performance <-> tuning');

-- Proximity search (within N words)
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english', 'database <2> performance');

-- Prefix search
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english', 'optim:*');

-- Combined
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english',
  '(postgresql | mysql) & performance & !beginner'
);
```

---

## 8. Search Result Highlighting

### 8.1 Highlighting Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                    Highlighting                              │
│                                                              │
│  Query: "database performance"                               │
│                                                              │
│  Original text:                                              │
│  "This guide covers database optimization techniques for    │
│   improving performance in high-traffic applications.       │
│   Database tuning requires understanding of query           │
│   performance metrics and indexing strategies."             │
│                                                              │
│  Highlighted result:                                         │
│  "This guide covers <mark>database</mark> optimization      │
│   techniques for improving <mark>performance</mark> in      │
│   high-traffic applications. <mark>Database</mark> tuning   │
│   requires understanding of query <mark>performance</mark>  │
│   metrics..."                                                │
│                                                              │
│  Fragment extraction (snippets):                             │
│  "...covers <mark>database</mark> optimization techniques   │
│   for improving <mark>performance</mark> in high-traffic..." │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 PostgreSQL ts_headline

```sql
-- Basic highlighting
SELECT
  title,
  ts_headline('english', body, query,
    'StartSel=<mark>, StopSel=</mark>'
  ) as highlighted_body
FROM documents, to_tsquery('english', 'database & performance') query
WHERE search_vector @@ query;

-- With options
SELECT
  ts_headline('english', body, to_tsquery('database & performance'),
    'StartSel=<mark>,
     StopSel=</mark>,
     MaxWords=35,
     MinWords=15,
     ShortWord=3,
     HighlightAll=false,
     MaxFragments=3,
     FragmentDelimiter=" ... "'
  ) as snippet
FROM documents
WHERE search_vector @@ to_tsquery('database & performance');

-- Options explained:
-- MaxWords: maximum words in headline
-- MinWords: minimum words in headline
-- ShortWord: minimum word length to include
-- HighlightAll: highlight all occurrences or just fragments
-- MaxFragments: number of text fragments to show
-- FragmentDelimiter: separator between fragments
```

### 8.3 Custom Highlighting Implementation

```
function highlightText(text, terms, options = {}):
  startTag = options.startTag || '<mark>'
  endTag = options.endTag || '</mark>'
  maxFragments = options.maxFragments || 3
  fragmentSize = options.fragmentSize || 150

  // Find all term positions
  positions = []
  for term in terms:
    regex = new RegExp(`\\b(${escapeRegex(term)})\\b`, 'gi')
    while match = regex.exec(text):
      positions.push({
        start: match.index,
        end: match.index + match[0].length,
        term: match[0]
      })

  // Sort by position
  positions.sort((a, b) => a.start - b.start)

  // Extract fragments around matches
  fragments = []
  for pos in positions:
    fragmentStart = max(0, pos.start - fragmentSize / 2)
    fragmentEnd = min(text.length, pos.end + fragmentSize / 2)

    // Expand to word boundaries
    while fragmentStart > 0 and text[fragmentStart] != ' ':
      fragmentStart--
    while fragmentEnd < text.length and text[fragmentEnd] != ' ':
      fragmentEnd++

    fragments.push({
      start: fragmentStart,
      end: fragmentEnd,
      text: text.slice(fragmentStart, fragmentEnd)
    })

  // Merge overlapping fragments
  mergedFragments = mergeFragments(fragments)

  // Take top N fragments
  topFragments = mergedFragments.slice(0, maxFragments)

  // Highlight terms in each fragment
  result = topFragments.map(fragment => {
    highlighted = fragment.text
    for term in terms:
      highlighted = highlighted.replace(
        new RegExp(`\\b(${escapeRegex(term)})\\b`, 'gi'),
        `${startTag}$1${endTag}`
      )
    return highlighted
  })

  return result.join(' ... ')
```

---

## 9. Faceted Search

### 9.1 Facet Concepts

```
┌─────────────────────────────────────────────────────────────┐
│                    Faceted Search                            │
│                                                              │
│  Query: "database"                                           │
│  Results: 150 documents                                      │
│                                                              │
│  ┌─────────────────────────┬───────────────────────────────┐│
│  │  Facets (filters)        │  Search Results              ││
│  ├─────────────────────────┼───────────────────────────────┤│
│  │                          │                               ││
│  │  Category                │  1. PostgreSQL Performance   ││
│  │  □ Tutorials (45)       │     Guide                     ││
│  │  ☑ Guides (38)          │     Category: Guides          ││
│  │  □ Reference (67)       │     Date: 2024-12-15          ││
│  │                          │                               ││
│  │  Author                  │  2. MySQL vs PostgreSQL      ││
│  │  □ Alice (23)           │     Category: Guides          ││
│  │  □ Bob (31)             │     Date: 2024-11-20          ││
│  │  ☑ Charlie (15)         │                               ││
│  │                          │  3. Database Design          ││
│  │  Date                    │     Patterns                  ││
│  │  □ Last week (12)       │     Category: Guides          ││
│  │  □ Last month (45)      │     Date: 2024-10-05          ││
│  │  ☑ Last year (120)      │                               ││
│  │                          │  Showing 3 of 15 results     ││
│  │  Tags                    │                               ││
│  │  □ postgresql (25)      │                               ││
│  │  □ mysql (30)           │                               ││
│  │  □ optimization (18)    │                               ││
│  │                          │                               ││
│  └─────────────────────────┴───────────────────────────────┘│
│                                                              │
│  Facet selection narrows results:                            │
│  Category=Guides AND Author=Charlie → 15 results            │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Facet Types

| Type | Example | Use Case |
|------|---------|----------|
| Terms | Category: [Guides (38), Tutorials (45)] | Categorical data |
| Range | Price: [$0-$50 (120), $50-$100 (80)] | Numeric ranges |
| Date | Date: [Last week (12), Last month (45)] | Time periods |
| Hierarchical | Location: [USA > California > SF] | Nested categories |
| Boolean | In Stock: [Yes (150), No (30)] | True/false |

### 9.3 Facet Queries in PostgreSQL

```sql
-- Get facet counts alongside search results
WITH search_results AS (
  SELECT *
  FROM documents
  WHERE search_vector @@ to_tsquery('english', 'database')
)
SELECT
  -- Results
  (SELECT json_agg(row_to_json(r))
   FROM (SELECT id, title, ts_rank(search_vector, query) as score
         FROM search_results, to_tsquery('english', 'database') query
         ORDER BY score DESC
         LIMIT 10) r
  ) as results,

  -- Category facet
  (SELECT json_agg(row_to_json(c))
   FROM (SELECT category, COUNT(*) as count
         FROM search_results
         GROUP BY category
         ORDER BY count DESC) c
  ) as category_facets,

  -- Author facet
  (SELECT json_agg(row_to_json(a))
   FROM (SELECT author, COUNT(*) as count
         FROM search_results
         GROUP BY author
         ORDER BY count DESC
         LIMIT 10) a
  ) as author_facets,

  -- Date range facet
  (SELECT json_agg(row_to_json(d))
   FROM (SELECT
           CASE
             WHEN created_at > NOW() - INTERVAL '7 days' THEN 'last_week'
             WHEN created_at > NOW() - INTERVAL '30 days' THEN 'last_month'
             ELSE 'older'
           END as date_range,
           COUNT(*) as count
         FROM search_results
         GROUP BY date_range) d
  ) as date_facets;

-- Apply facet filter
SELECT * FROM documents
WHERE search_vector @@ to_tsquery('english', 'database')
  AND category = 'Guides'
  AND author = 'Charlie'
  AND created_at > NOW() - INTERVAL '1 year';
```

### 9.4 Facet Response Structure

```json
{
  "query": "database",
  "totalResults": 150,
  "results": [
    {
      "id": "doc-1",
      "title": "PostgreSQL Performance Guide",
      "score": 0.95,
      "highlight": "...optimizing <mark>database</mark> performance..."
    }
  ],
  "facets": {
    "category": [
      { "value": "Reference", "count": 67 },
      { "value": "Tutorials", "count": 45 },
      { "value": "Guides", "count": 38, "selected": true }
    ],
    "author": [
      { "value": "Bob", "count": 31 },
      { "value": "Alice", "count": 23 },
      { "value": "Charlie", "count": 15, "selected": true }
    ],
    "dateRange": [
      { "value": "last_year", "label": "Last year", "count": 120, "selected": true },
      { "value": "last_month", "label": "Last month", "count": 45 },
      { "value": "last_week", "label": "Last week", "count": 12 }
    ],
    "tags": [
      { "value": "mysql", "count": 30 },
      { "value": "postgresql", "count": 25 },
      { "value": "optimization", "count": 18 }
    ]
  },
  "appliedFilters": {
    "category": "Guides",
    "author": "Charlie",
    "dateRange": "last_year"
  }
}
```

---

## 10. PostgreSQL Full-Text Search Implementation

### 10.1 Schema Design

```sql
-- Documents table with search vector
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  category TEXT,
  author TEXT,
  tags TEXT[],
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  -- Computed search vector
  search_vector TSVECTOR GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(array_to_string(tags, ' '), '')), 'B') ||
    setweight(to_tsvector('english', coalesce(body, '')), 'C')
  ) STORED
);

-- GIN index for fast searching
CREATE INDEX idx_documents_search ON documents USING GIN(search_vector);

-- Indexes for facets
CREATE INDEX idx_documents_category ON documents(category);
CREATE INDEX idx_documents_author ON documents(author);
CREATE INDEX idx_documents_created ON documents(created_at);
CREATE INDEX idx_documents_tags ON documents USING GIN(tags);
```

### 10.2 Alternative: Separate Search Index Table

```sql
-- For more control over indexing
CREATE TABLE document_search_index (
  document_id UUID PRIMARY KEY REFERENCES documents(id) ON DELETE CASCADE,
  title_vector TSVECTOR,
  body_vector TSVECTOR,
  tags_vector TSVECTOR,
  combined_vector TSVECTOR,
  indexed_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_search_combined ON document_search_index USING GIN(combined_vector);
CREATE INDEX idx_search_title ON document_search_index USING GIN(title_vector);

-- Trigger to keep index updated
CREATE OR REPLACE FUNCTION update_search_index()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO document_search_index (
    document_id,
    title_vector,
    body_vector,
    tags_vector,
    combined_vector
  )
  VALUES (
    NEW.id,
    to_tsvector('english', NEW.title),
    to_tsvector('english', NEW.body),
    to_tsvector('english', array_to_string(NEW.tags, ' ')),
    setweight(to_tsvector('english', NEW.title), 'A') ||
    setweight(to_tsvector('english', array_to_string(NEW.tags, ' ')), 'B') ||
    setweight(to_tsvector('english', NEW.body), 'C')
  )
  ON CONFLICT (document_id) DO UPDATE SET
    title_vector = EXCLUDED.title_vector,
    body_vector = EXCLUDED.body_vector,
    tags_vector = EXCLUDED.tags_vector,
    combined_vector = EXCLUDED.combined_vector,
    indexed_at = NOW();

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_update_search_index
AFTER INSERT OR UPDATE ON documents
FOR EACH ROW EXECUTE FUNCTION update_search_index();
```

### 10.3 Search Function

```sql
-- Comprehensive search function
CREATE OR REPLACE FUNCTION search_documents(
  search_query TEXT,
  p_category TEXT DEFAULT NULL,
  p_author TEXT DEFAULT NULL,
  p_date_from TIMESTAMP DEFAULT NULL,
  p_date_to TIMESTAMP DEFAULT NULL,
  p_tags TEXT[] DEFAULT NULL,
  p_limit INTEGER DEFAULT 10,
  p_offset INTEGER DEFAULT 0
)
RETURNS TABLE (
  id UUID,
  title TEXT,
  body TEXT,
  category TEXT,
  author TEXT,
  tags TEXT[],
  created_at TIMESTAMP,
  score REAL,
  headline TEXT
) AS $$
DECLARE
  ts_query TSQUERY;
BEGIN
  -- Parse search query
  ts_query := websearch_to_tsquery('english', search_query);

  RETURN QUERY
  SELECT
    d.id,
    d.title,
    d.body,
    d.category,
    d.author,
    d.tags,
    d.created_at,
    ts_rank_cd(d.search_vector, ts_query) as score,
    ts_headline('english', d.body, ts_query,
      'StartSel=<mark>, StopSel=</mark>, MaxWords=50, MinWords=20'
    ) as headline
  FROM documents d
  WHERE d.search_vector @@ ts_query
    AND (p_category IS NULL OR d.category = p_category)
    AND (p_author IS NULL OR d.author = p_author)
    AND (p_date_from IS NULL OR d.created_at >= p_date_from)
    AND (p_date_to IS NULL OR d.created_at <= p_date_to)
    AND (p_tags IS NULL OR d.tags && p_tags)
  ORDER BY score DESC
  LIMIT p_limit
  OFFSET p_offset;
END;
$$ LANGUAGE plpgsql;

-- Usage
SELECT * FROM search_documents(
  'database performance',
  p_category := 'Guides',
  p_limit := 20
);
```

### 10.4 Autocomplete/Suggestions

```sql
-- Separate table for search terms (autocomplete)
CREATE TABLE search_terms (
  term TEXT PRIMARY KEY,
  frequency INTEGER DEFAULT 1,
  last_used TIMESTAMP DEFAULT NOW()
);

-- Extract and store terms from documents
CREATE OR REPLACE FUNCTION extract_search_terms()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO search_terms (term, frequency)
  SELECT word, 1
  FROM ts_stat('SELECT search_vector FROM documents WHERE id = ''' || NEW.id || '''')
  WHERE length(word) > 2
  ON CONFLICT (term) DO UPDATE
  SET frequency = search_terms.frequency + 1,
      last_used = NOW();

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Autocomplete query
CREATE OR REPLACE FUNCTION autocomplete(prefix TEXT, limit_count INTEGER DEFAULT 10)
RETURNS TABLE(term TEXT, frequency INTEGER) AS $$
BEGIN
  RETURN QUERY
  SELECT st.term, st.frequency
  FROM search_terms st
  WHERE st.term LIKE prefix || '%'
  ORDER BY st.frequency DESC, st.term
  LIMIT limit_count;
END;
$$ LANGUAGE plpgsql;

-- Usage
SELECT * FROM autocomplete('data', 5);
-- Returns: database, datatype, data, dataflow, dataset
```

---

## 11. Search Engine Comparison

### 11.1 When to Upgrade from PostgreSQL FTS

| Factor | PostgreSQL FTS | Dedicated Search Engine |
|--------|----------------|------------------------|
| Documents | < 1M | > 1M |
| Search traffic | Low-medium | High |
| Latency needs | < 200ms ok | < 50ms needed |
| Typo tolerance | Manual | Built-in |
| Faceting | Basic (SQL) | Advanced |
| Relevance tuning | Limited | Extensive |
| Synonyms | Manual | Built-in |
| Language support | Good | Excellent |
| Infrastructure | Existing DB | Additional service |

### 11.2 Meilisearch Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      Meilisearch                             │
│                                                              │
│  Features:                                                   │
│  • Typo tolerance (built-in)                                │
│  • Instant search (< 50ms)                                  │
│  • Faceted search                                           │
│  • Synonyms                                                 │
│  • Stop words                                               │
│  • Customizable ranking                                     │
│                                                              │
│  // Index documents                                          │
│  POST /indexes/documents/documents                          │
│  [                                                           │
│    { "id": 1, "title": "PostgreSQL Guide", ... },           │
│    { "id": 2, "title": "MySQL Tutorial", ... }              │
│  ]                                                           │
│                                                              │
│  // Search                                                   │
│  POST /indexes/documents/search                             │
│  {                                                           │
│    "q": "postgre guide",  // typo: "postgre" → "postgresql" │
│    "filter": "category = 'Guides'",                         │
│    "facets": ["category", "author"],                        │
│    "limit": 10                                               │
│  }                                                           │
│                                                              │
│  // Response includes facet counts                           │
│  {                                                           │
│    "hits": [...],                                            │
│    "facetDistribution": {                                   │
│      "category": { "Guides": 15, "Tutorials": 8 }           │
│    }                                                         │
│  }                                                           │
└─────────────────────────────────────────────────────────────┘
```

### 11.3 Typesense Overview

```
┌─────────────────────────────────────────────────────────────┐
│                       Typesense                              │
│                                                              │
│  Features:                                                   │
│  • Typo tolerance                                           │
│  • Geo search                                               │
│  • Faceting & filtering                                     │
│  • Synonyms                                                 │
│  • Curation (pin/hide results)                              │
│  • High availability                                        │
│                                                              │
│  // Create collection (schema)                               │
│  POST /collections                                           │
│  {                                                           │
│    "name": "documents",                                      │
│    "fields": [                                               │
│      { "name": "title", "type": "string" },                 │
│      { "name": "body", "type": "string" },                  │
│      { "name": "category", "type": "string", "facet": true },│
│      { "name": "created_at", "type": "int64", "sort": true }│
│    ],                                                        │
│    "default_sorting_field": "created_at"                    │
│  }                                                           │
│                                                              │
│  // Search with facets                                       │
│  GET /collections/documents/documents/search                │
│  ?q=database                                                 │
│  &query_by=title,body                                        │
│  &filter_by=category:Guides                                  │
│  &facet_by=category,author                                   │
│  &sort_by=_text_match:desc,created_at:desc                  │
└─────────────────────────────────────────────────────────────┘
```

### 11.4 Migration Path

```
Phase 1: PostgreSQL FTS (this project)
- Implement full search functionality
- Learn core concepts
- Measure performance baseline

Phase 2: Abstract search layer
- Create SearchService interface
- Implement PostgresSearchAdapter

Phase 3: Add Meilisearch (optional comparison)
- Implement MeilisearchAdapter
- Dual-write to both systems
- Compare performance/relevance
- A/B test with users

// Search service abstraction
interface SearchService {
  index(document: Document): Promise<void>
  search(query: SearchQuery): Promise<SearchResult>
  delete(documentId: string): Promise<void>
  suggest(prefix: string): Promise<string[]>
}

class PostgresSearchService implements SearchService {
  // PostgreSQL FTS implementation
}

class MeilisearchService implements SearchService {
  // Meilisearch implementation
}

// Factory for selecting implementation
function createSearchService(config): SearchService {
  if (config.engine === 'meilisearch') {
    return new MeilisearchService(config)
  }
  return new PostgresSearchService(config)
}
```

---

## 12. Functional Requirements

### 12.1 REST API Endpoints

#### Document Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/documents` | Create/index document |
| PUT | `/api/documents/:id` | Update document |
| DELETE | `/api/documents/:id` | Delete document |
| GET | `/api/documents/:id` | Get document by ID |
| POST | `/api/documents/bulk` | Bulk index documents |

#### Search

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/search` | Search documents |
| GET | `/api/search/suggest` | Autocomplete suggestions |
| GET | `/api/search/facets` | Get available facets |

### 12.2 Search Request/Response

```json
GET /api/search?q=database+performance&category=Guides&limit=10

Response: 200 OK
{
  "query": "database performance",
  "totalResults": 45,
  "took": 23,
  "results": [
    {
      "id": "doc-123",
      "title": "PostgreSQL Performance Tuning",
      "body": "...",
      "category": "Guides",
      "author": "Alice",
      "tags": ["postgresql", "performance"],
      "createdAt": "2024-12-15T10:00:00Z",
      "score": 0.95,
      "highlights": {
        "title": "<mark>PostgreSQL</mark> <mark>Performance</mark> Tuning",
        "body": "...optimizing <mark>database</mark> <mark>performance</mark>..."
      }
    }
  ],
  "facets": {
    "category": [
      { "value": "Guides", "count": 20, "selected": true },
      { "value": "Tutorials", "count": 15 },
      { "value": "Reference", "count": 10 }
    ],
    "author": [
      { "value": "Alice", "count": 12 },
      { "value": "Bob", "count": 8 }
    ],
    "tags": [
      { "value": "postgresql", "count": 18 },
      { "value": "performance", "count": 15 }
    ]
  },
  "pagination": {
    "page": 1,
    "limit": 10,
    "totalPages": 5,
    "hasNext": true,
    "hasPrev": false
  }
}
```

### 12.3 Advanced Search Request

```json
POST /api/search
{
  "query": "database",
  "filters": {
    "category": ["Guides", "Tutorials"],
    "author": "Alice",
    "dateRange": {
      "from": "2024-01-01",
      "to": "2024-12-31"
    },
    "tags": ["postgresql"]
  },
  "sort": {
    "field": "createdAt",
    "order": "desc"
  },
  "highlight": {
    "enabled": true,
    "fields": ["title", "body"],
    "preTag": "<mark>",
    "postTag": "</mark>",
    "fragmentSize": 150
  },
  "facets": ["category", "author", "tags"],
  "pagination": {
    "page": 1,
    "limit": 20
  }
}
```

### 12.4 Autocomplete Request

```json
GET /api/search/suggest?prefix=data&limit=5

Response: 200 OK
{
  "prefix": "data",
  "suggestions": [
    { "term": "database", "count": 150 },
    { "term": "datatype", "count": 45 },
    { "term": "data", "count": 38 },
    { "term": "dataflow", "count": 22 },
    { "term": "dataset", "count": 18 }
  ]
}
```

---

## 13. Non-Functional Requirements

### 13.1 Performance

| Metric | Target |
|--------|--------|
| Search latency (p95) | < 200ms |
| Index latency | < 100ms per document |
| Throughput | 100+ searches/second |
| Result set | First 1000 results ranked |
| Facet computation | < 50ms additional |

### 13.2 Scalability

| Document Count | Expected Performance |
|----------------|---------------------|
| 10,000 | < 50ms |
| 100,000 | < 100ms |
| 1,000,000 | < 200ms (may need dedicated engine) |

### 13.3 Observability

| Component | Implementation |
|-----------|----------------|
| Logging | Query logs with timing, result counts |
| Metrics | Search latency, queries/sec, zero results rate |
| Health check | `/health` with index status |

### 13.4 Prometheus Metrics

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `search_requests_total` | Counter | status | Total searches |
| `search_latency_seconds` | Histogram | | Search duration |
| `search_results_total` | Histogram | | Results per query |
| `search_zero_results_total` | Counter | | Queries with no results |
| `index_operations_total` | Counter | operation | Index/update/delete |
| `documents_indexed` | Gauge | | Total indexed documents |

---

## 14. Technical Architecture

### 14.1 Tech Stack Options

| Component | Options | Notes |
|-----------|---------|-------|
| Language | Node.js, Python, Go, Java | Any with PostgreSQL support |
| Database | PostgreSQL 15+ | For built-in FTS |
| Search Engine | Meilisearch, Typesense | Optional comparison |
| Cache | Redis (optional) | For popular queries |

### 14.2 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Load Balancer                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Server                              │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Rate Limit  │  │ Query       │  │  Result             │ │
│  │ Middleware  │──│ Parser      │──│  Formatter          │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│         │                                                    │
│         ▼                                                    │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                  Search Service                         │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │ │
│  │  │   Indexer    │  │   Searcher   │  │  Highlighter │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │ │
│  │  │Query Builder │  │ Facet Engine │  │  Suggester   │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
     ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
     │ PostgreSQL  │  │   Redis     │  │ Meilisearch │
     │ (Primary)   │  │  (Cache)    │  │ (Optional)  │
     │             │  │             │  │             │
     │ ┌─────────┐ │  └─────────────┘  └─────────────┘
     │ │Documents│ │
     │ │ + GIN   │ │
     │ │ Index   │ │
     │ └─────────┘ │
     └─────────────┘
```

### 14.3 Database Schema

```sql
-- Main documents table
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  category TEXT,
  author TEXT,
  tags TEXT[],
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  search_vector TSVECTOR GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(array_to_string(tags, ' '), '')), 'B') ||
    setweight(to_tsvector('english', coalesce(body, '')), 'C')
  ) STORED
);

-- Indexes
CREATE INDEX idx_documents_search ON documents USING GIN(search_vector);
CREATE INDEX idx_documents_category ON documents(category);
CREATE INDEX idx_documents_author ON documents(author);
CREATE INDEX idx_documents_tags ON documents USING GIN(tags);
CREATE INDEX idx_documents_created ON documents(created_at DESC);

-- Search terms for autocomplete
CREATE TABLE search_terms (
  term TEXT PRIMARY KEY,
  frequency INTEGER DEFAULT 1,
  last_used TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_search_terms_prefix ON search_terms(term text_pattern_ops);
CREATE INDEX idx_search_terms_freq ON search_terms(frequency DESC);

-- Search analytics (optional)
CREATE TABLE search_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  query TEXT NOT NULL,
  result_count INTEGER,
  latency_ms INTEGER,
  filters JSONB,
  user_id UUID,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_search_logs_created ON search_logs(created_at DESC);
CREATE INDEX idx_search_logs_query ON search_logs(query);
```

### 14.4 Project Structure

```
src/
├── config/
│   ├── database.{ext}
│   ├── search.{ext}
│   └── environment.{ext}
├── api/
│   ├── routes/
│   │   ├── documents.{ext}
│   │   └── search.{ext}
│   └── middleware/
│       ├── validation.{ext}
│       └── rate_limit.{ext}
├── services/
│   ├── search/
│   │   ├── search.service.{ext}
│   │   ├── indexer.{ext}
│   │   ├── query_parser.{ext}
│   │   ├── highlighter.{ext}
│   │   ├── facet_engine.{ext}
│   │   └── suggester.{ext}
│   └── document.service.{ext}
├── adapters/
│   ├── postgres_search.{ext}
│   └── meilisearch.{ext}         # Optional
├── utils/
│   ├── text_processor.{ext}
│   ├── tokenizer.{ext}
│   └── logger.{ext}
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── server.{ext}
```

---

## 15. Implementation Phases

### Phase 1: Basic Text Search with PostgreSQL tsvector

**Deliverables:**
- [ ] Document model with search_vector column
- [ ] GIN index creation
- [ ] Basic search endpoint
- [ ] Simple query parsing (terms → tsquery)
- [ ] Result ranking with ts_rank
- [ ] Unit tests for search

**Key Learning:**
- PostgreSQL tsvector/tsquery
- GIN index
- Basic ranking

**Acceptance Criteria:**
- Can index documents with tsvector
- Search returns relevant documents
- Results ranked by relevance
- Tests verify basic search works

---

### Phase 2: Search Ranking and Relevance

**Deliverables:**
- [ ] Field weighting (title, tags, body)
- [ ] ts_rank_cd for proximity ranking
- [ ] Custom weights configuration
- [ ] Score normalization
- [ ] Relevance tuning options
- [ ] Tests for ranking correctness

**Key Learning:**
- TF-IDF concepts
- Field boosting
- Ranking functions

**Acceptance Criteria:**
- Title matches rank higher
- Proximity affects ranking
- Weights are configurable
- Ranking is consistent

---

### Phase 3: Phrase Search and Boolean Operators

**Deliverables:**
- [ ] Query parser for boolean operators
- [ ] Phrase search with `<->`
- [ ] AND, OR, NOT operators
- [ ] Prefix search with `:*`
- [ ] Operator precedence handling
- [ ] Tests for complex queries

**Key Learning:**
- Query parsing
- tsquery operators
- Phrase matching

**Acceptance Criteria:**
- `"exact phrase"` finds exact matches
- `term1 AND term2` requires both
- `term1 OR term2` finds either
- `-term` excludes results
- `prefix*` matches prefixes

---

### Phase 4: Search Result Highlighting

**Deliverables:**
- [ ] ts_headline implementation
- [ ] Custom highlight tags
- [ ] Fragment extraction
- [ ] Multiple field highlighting
- [ ] Configurable fragment size
- [ ] Tests for highlighting

**Key Learning:**
- Text snippet extraction
- HTML-safe highlighting
- Fragment merging

**Acceptance Criteria:**
- Search terms highlighted in results
- Fragments show relevant context
- HTML tags properly escaped
- Configurable styling

---

### Phase 5: Faceted Search

**Deliverables:**
- [ ] Category facet with counts
- [ ] Author facet with counts
- [ ] Date range facets
- [ ] Tag facets
- [ ] Filter application
- [ ] Combined facet + search query
- [ ] Tests for faceting

**Key Learning:**
- Aggregation queries
- Filter performance
- Facet UI patterns

**Acceptance Criteria:**
- Facets show accurate counts
- Clicking facet filters results
- Multiple facets can be combined
- Facet counts update after filtering

---

### Phase 6: (Optional) Meilisearch Migration Comparison

**Deliverables:**
- [ ] Search service abstraction
- [ ] Meilisearch adapter
- [ ] Data sync mechanism
- [ ] Typo tolerance comparison
- [ ] Performance benchmarks
- [ ] Feature comparison report

**Key Learning:**
- Search engine APIs
- Typo tolerance algorithms
- Performance profiling

**Acceptance Criteria:**
- Both adapters work with same API
- Meilisearch handles typos
- Performance comparison documented
- Easy to switch between engines

---

### Phase 7: Docker Setup + Integration Tests + Documentation

**Deliverables:**
- [ ] Multi-stage Dockerfile with non-root user
- [ ] docker-compose.yml (app + PostgreSQL)
- [ ] Seed script with sample documents
- [ ] Health check endpoint
- [ ] `/metrics` endpoint (Prometheus format)
- [ ] Full integration test suite
- [ ] OpenAPI/Swagger documentation
- [ ] README with setup and examples

**Key Learning:**
- Container orchestration
- Test data seeding
- API documentation

**Acceptance Criteria:**
- `docker-compose up` runs complete system
- Sample data searchable on startup
- All tests pass in Docker
- API documentation complete

---

## 16. Key Challenges and Solutions

### 16.1 Indexing Large Documents Efficiently

**Challenge:** Large documents (>100KB) slow down indexing and increase storage.

**Solution: Chunking and Selective Indexing**

```
Strategies:

1. Index only relevant sections:
   - First N paragraphs
   - Headings and subheadings
   - Summary/abstract if available

2. Chunk large documents:
   - Split into 1-2KB sections
   - Index each chunk separately
   - Store chunk position for retrieval

3. Async indexing:
   - Queue indexing operations
   - Process in background
   - Don't block document creation

Implementation:
function indexDocument(doc):
  if doc.body.length > MAX_INLINE_SIZE:
    // Index summary inline
    indexSummary(doc)

    // Queue full indexing
    queue.add('index-document', { docId: doc.id })
  else:
    // Index inline
    saveWithSearchVector(doc)

async function processIndexJob(docId):
  doc = getDocument(docId)

  // Process in chunks
  chunks = splitIntoChunks(doc.body, CHUNK_SIZE)
  for (i, chunk) in enumerate(chunks):
    indexChunk(docId, i, chunk)
```

---

### 16.2 Handling Search Across Multiple Fields

**Challenge:** Different fields need different weights and treatment.

**Solution: Weighted Field Vectors**

```sql
-- Create weighted combined vector
search_vector =
  setweight(to_tsvector('english', title), 'A') ||      -- Weight A: 1.0
  setweight(to_tsvector('english', tags), 'B') ||       -- Weight B: 0.4
  setweight(to_tsvector('english', summary), 'C') ||    -- Weight C: 0.2
  setweight(to_tsvector('english', body), 'D')          -- Weight D: 0.1

-- Query with custom weights
SELECT *,
  ts_rank_cd('{0.1, 0.2, 0.4, 1.0}', search_vector, query) as score
FROM documents
WHERE search_vector @@ to_tsquery('database')
ORDER BY score DESC;

-- Field-specific search
-- Search only in title
WHERE to_tsvector(title) @@ to_tsquery('database')

-- Search title and tags only
WHERE (
  setweight(to_tsvector(title), 'A') ||
  setweight(to_tsvector(tags), 'B')
) @@ to_tsquery('database')
```

---

### 16.3 Typo Tolerance and Fuzzy Matching

**Challenge:** PostgreSQL FTS doesn't have built-in typo tolerance.

**Solution: Trigram Extension + Fallback**

```sql
-- Enable trigram extension
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- Add trigram index
CREATE INDEX idx_documents_title_trgm ON documents
USING GIN(title gin_trgm_ops);

-- Fuzzy search fallback
CREATE OR REPLACE FUNCTION search_with_fuzzy(query TEXT)
RETURNS TABLE(id UUID, title TEXT, score REAL) AS $$
BEGIN
  -- Try exact FTS first
  RETURN QUERY
  SELECT d.id, d.title, ts_rank(d.search_vector, to_tsquery(query))
  FROM documents d
  WHERE d.search_vector @@ to_tsquery(query)
  ORDER BY ts_rank DESC
  LIMIT 20;

  -- If no results, try fuzzy
  IF NOT FOUND THEN
    RETURN QUERY
    SELECT d.id, d.title, similarity(d.title, query) as score
    FROM documents d
    WHERE d.title % query  -- Trigram similarity
    ORDER BY score DESC
    LIMIT 20;
  END IF;
END;
$$ LANGUAGE plpgsql;

-- "Did you mean" suggestions
CREATE OR REPLACE FUNCTION suggest_correction(query TEXT)
RETURNS TEXT AS $$
  SELECT term
  FROM search_terms
  WHERE term % query  -- Similar to query
    AND term != query
  ORDER BY similarity(term, query) DESC, frequency DESC
  LIMIT 1;
$$ LANGUAGE sql;
```

---

## 17. Testing Strategy

### 17.1 Unit Tests

| Module | Test Cases |
|--------|------------|
| Query Parser | Boolean operators, phrases, field specifiers |
| Tokenizer | Word boundaries, special characters, emails |
| Highlighter | Tag insertion, fragment extraction, escaping |
| Text Processor | Stemming, stop words, normalization |
| Facet Engine | Count aggregation, filter application |

### 17.2 Integration Tests

| Flow | Test Cases |
|------|------------|
| Basic Search | Term search returns relevant docs |
| Phrase Search | Exact phrase matching |
| Boolean Search | AND, OR, NOT operators |
| Highlighting | Terms highlighted in results |
| Facets | Counts correct, filters work |
| Ranking | Title matches rank higher |
| Pagination | Correct page size, offsets |

### 17.3 Test Data

```
// Sample test documents
fixtures:
  documents:
    - id: doc-1
      title: "PostgreSQL Performance Tuning Guide"
      body: "This guide covers database optimization..."
      category: "Guides"
      author: "Alice"
      tags: ["postgresql", "performance"]

    - id: doc-2
      title: "MySQL vs PostgreSQL Comparison"
      body: "Comparing two popular database systems..."
      category: "Tutorials"
      author: "Bob"
      tags: ["mysql", "postgresql", "comparison"]

    - id: doc-3
      title: "Introduction to Database Design"
      body: "Learn the fundamentals of database design..."
      category: "Tutorials"
      author: "Alice"
      tags: ["database", "design", "beginner"]

// Test cases
describe('Search'):
  it('finds documents by term'):
    results = search("postgresql")
    expect(results).to include doc-1, doc-2

  it('ranks title matches higher'):
    results = search("PostgreSQL")
    expect(results[0].id).to equal "doc-1"

  it('handles phrase search'):
    results = search('"database design"')
    expect(results).to include doc-3

  it('applies facet filters'):
    results = search("database", { category: "Tutorials" })
    expect(results).to include doc-2, doc-3
    expect(results).not to include doc-1
```

### 17.4 Performance Tests

```
describe('Search Performance'):
  beforeAll():
    // Seed 100,000 documents
    seedDocuments(100000)

  it('searches 100K docs in < 200ms'):
    start = now()
    results = search("database performance")
    duration = now() - start

    expect(duration).to be_less_than 200ms
    expect(results.length).to be_greater_than 0

  it('handles concurrent searches'):
    results = await Promise.all([
      search("term1"),
      search("term2"),
      search("term3"),
      // ... 50 concurrent searches
    ])

    // All should complete in < 500ms total
```

---

## 18. Resources

### PostgreSQL Full-Text Search
- [PostgreSQL FTS Documentation](https://www.postgresql.org/docs/current/textsearch.html)
- [PostgreSQL FTS Tutorial](https://www.postgresql.org/docs/current/textsearch-intro.html)
- [PostgreSQL FTS vs Elasticsearch](https://iniakunhuda.medium.com/postgresql-full-text-search-a-powerful-alternative-to-elasticsearch-for-small-to-medium-d9524e001fe0)

### Search Engine Concepts
- [Inverted Index Explained](https://www.elastic.co/blog/found-elasticsearch-from-the-bottom-up)
- [TF-IDF and BM25](https://www.elastic.co/blog/practical-bm25-part-2-the-bm25-algorithm-and-its-variables)
- [How Search Works](https://www.youtube.com/watch?v=wjZofJX0v4M)

### Alternative Search Engines
- [Meilisearch Documentation](https://www.meilisearch.com/docs)
- [Typesense Documentation](https://typesense.org/docs/)
- [Meilisearch vs Elasticsearch](https://www.meilisearch.com/blog/elasticsearch-alternatives)

### Relevance Tuning
- [Relevance in Search](https://opensourceconnections.com/blog/2014/06/10/what-is-search-relevancy/)
- [Ranking Algorithms](https://nlp.stanford.edu/IR-book/html/htmledition/okapi-bm25-a-non-binary-model-1.html)

---

## 19. Architecture Decision Records (ADRs)

Document the following key decisions during implementation:

| Decision | Context |
|----------|---------|
| Search engine choice | Why PostgreSQL FTS vs dedicated engine |
| Indexing strategy | Generated column vs trigger vs application |
| Ranking algorithm | ts_rank vs ts_rank_cd vs custom |
| Stemming language | English vs multi-language |
| Facet implementation | SQL aggregation vs materialized |
| Typo tolerance | Trigrams vs dedicated engine |

---

## 20. Definition of Done

Project is complete when:

- [ ] Documents indexed with tsvector
- [ ] GIN index created for fast search
- [ ] Basic term search works
- [ ] Multi-term search with AND/OR
- [ ] Phrase search with exact matching
- [ ] NOT operator excludes results
- [ ] Prefix search with wildcards
- [ ] Field weighting (title > body)
- [ ] Results ranked by relevance
- [ ] Search terms highlighted in results
- [ ] Fragment extraction works
- [ ] Category facet with counts
- [ ] Author facet with counts
- [ ] Date range facets
- [ ] Facet filters narrow results
- [ ] Search latency < 200ms for 100K docs
- [ ] Autocomplete suggestions work
- [ ] Unit test coverage ≥ 70% on search logic
- [ ] Integration tests cover all query types
- [ ] Performance tests verify latency targets
- [ ] Application runs with `docker-compose up`
- [ ] Sample data seeded on startup
- [ ] `/health` endpoint returns index status
- [ ] `/metrics` endpoint returns Prometheus format
- [ ] OpenAPI/Swagger documentation complete
- [ ] README documents query syntax
- [ ] Structured JSON logging implemented
- [ ] Architecture Decision Records documented
