## 1. Document Chunking / Granularity

Why it matters: Vector embeddings are typically limited in size (e.g., OpenAI embeddings max ~8k tokens). Chunking affects retrieval relevance.

#### Decisions to make:
* Chunk size (e.g., 500–1000 tokens vs 100 tokens for finer granularity).
* Overlap between chunks (helps preserve context across splits).
* Chunking strategy: sentence-based, paragraph-based, or semantic-aware.

```Impact: Too large → embeddings lose specificity. Too small → more vectors, higher storage & slower queries.```

# 2. Embedding Model & Vector Dimensions

Choice of embedding model: Determines semantic understanding quality.

Vector dimensionality: Higher dimensions → better expressiveness but more storage & slower ANN searches.

Consistency: All documents and queries should use the same embedding model to avoid retrieval mismatch.

# 3. Metadata & Filtering

Why it matters: Metadata allows filtering during retrieval (e.g., date, author, document type), improving relevance and supporting hybrid search.

Decisions:

What metadata to store per chunk (document ID, section, source, timestamps, categories).

Indexing metadata for fast filtering.

Standardization: consistent format ensures predictable filtering behavior.

# 4. Indexing & Search Strategy

ANN vs exact search: ANN (HNSW, IVF, PQ) for large datasets; exact for small datasets or high precision.

## HNSW (Hierarchical Navigable Small World)

How it works: Builds a graph where vectors are nodes, connecting nearby vectors. Uses a hierarchical structure to quickly navigate to approximate nearest neighbors.

Pros:

Extremely fast search for high-dimensional data.

Good recall (accuracy) even for ANN searches.

Supports dynamic insertions and deletions efficiently.

Cons:

Index can be memory-intensive.

Construction time is higher for very large datasets.

Use cases: Real-time RAG, large-scale NLP embeddings.

## IVF (Inverted File / Inverted Index)

How it works: Clusters vectors into n centroids (e.g., via k-means). At query time, only searches vectors in the closest cluster(s). Often used with a secondary method like PQ.

Pros:

Reduces search space drastically.

Scalable for millions of vectors.

Cons:

Requires clustering during index construction.

Approximate, may miss some neighbors if cluster assignment isn’t perfect.

Use cases: Large datasets where memory is constrained.

## PQ (Product Quantization)

How it works: Compresses vectors into shorter codes by splitting them into sub-vectors and quantizing each. Approximate distances can then be computed on compressed codes.

Pros:

Reduces memory/storage usage significantly.

Speeds up ANN search.

Cons:

Some loss in accuracy due to compression.

Often combined with IVF for best performance.

Use cases: High-dimensional embeddings with tight memory constraints.

Batch indexing: Useful for initial large dataset ingestion.

Reindexing strategy: How to handle updates, deletions, or new documents without downtime.

# 5. Storage & Persistence

Vector storage: In-memory vs disk-backed.

Compression / quantization: Reduce memory but may lose precision.

Durability: Ensure persistence and backups for production systems.

# 6. Query Strategy

Top-k vs thresholding: How many candidates to retrieve before RAG augmentation.

Hybrid search: Combine vector similarity + metadata filters.

Multi-vector queries: If query has multiple concepts or embeddings (e.g., multi-turn context).

# 7. Document Lifecycle

Updates & deletions: How vectors are updated or removed when documents change.

Versioning: Keep track of document/embedding versions for reproducibility.

Feedback loop: Optionally store query/response logs to refine embeddings or improve retrieval.

# 8. Operational & Dev Considerations

Scalability: Anticipate growth from thousands → millions of vectors.

Monitoring & logging: Track query latency, retrieval accuracy, and indexing failures.

Testing / evaluation: Periodically measure retrieval quality (e.g., precision@k, recall).
