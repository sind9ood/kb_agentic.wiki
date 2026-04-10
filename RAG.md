## 1. Parsing, cleaning & normalization
#### 1. Unified Format Parsing
You need a modular routing system based on MIME types.
* PDFs
* HTML/Web: strip "clutter" (navigation bars, footers, ads) while keeping the core article body.
* Code: Use Tree-sitter to parse the abstract syntax tree (AST). This allows you to treat a "function" or a "class" as a logical unit rather than a random block of text.
* Office (Word/PPT): Use python-docx or unstructured.io to extract not just text, but table structures and headers
#### 2. OCR and Image Processing
A common failure in RAG is the "image-only PDF."
#### 3. Structural Cleaning & Boilerplate Removal
* Boilerplate Stripping: For HTML, remove <footer>, <nav>, and <script> tags. For corporate PDFs, use regex or layout analysis to strip repeating headers/footers (e.g., "Company Confidential - Page X").
* Whitespace & Character Normalization: Convert non-standard unicode characters to ASCII equivalents.
  * Collapse multiple newlines and spaces.
  * Fix "broken words" caused by hyphenation at the end of lines in PDFs.
* Language Filtering
#### 4. Deduplication: Global vs. Local
At a 500k document scale, you likely have 10–15% redundancy.
* Exact Deduplication: Generate an MD5 or SHA-256 hash of the raw file content. If the hash exists, drop the duplicate.
* Near-Deduplication (MinHash LSH): This is crucial for documents that are 95% identical (e.g., "Terms of Service v1.1" vs. "v1.2"). MinHash with Locality Sensitive Hashing allows you to cluster similar documents and only index the most recent or most complete version.
#### 5. Rich Metadata Extraction
Metadata is the "secret sauce" that allows you to perform Hybrid Search (vector search + metadata filtering)
* Temporal Data: Last modified dates (vital for the "Knowledge Freshness" problem).
* Source Authority: A "score" based on the document source (e.g., official documentation vs. an old Slack log).
* Structural Markers: Extract H1/H2 tags or section titles. These should be prepended to chunks later to maintain "global context" (e.g., "Section: Security Protocol > Sub-section: Encryption").
* Summary Generation
## 2. Chunking & Document segmentation
* Fixed size
* sentence-based
* semantic chunking
* Layout-aware chunking
* Late chunkikng
* Hierarchical Chunking
## 3. Indexing
* ANN (HNSW, IVF, PQ)
* Vector DB: Faiss, Chroma
## 4. Query understanding & rewriting
* Query expansion, Query rewriting, Multi-query retrieval
## 5. Retrieval strategies
* Semantic similarity, Keyword search, Hybrid retrieval, Filtered retrieval, Temporal retrieval
## 6. Re-ranking & filtering
* Cross-encoders, LLM-based rerankers
## 7. Content assembly & Prompt engineering
* Source ordering, Citation tagging, Grounding instructions

## Evaluation & Quality Measurements 
* Online: user feedback, implicit signals, A/B testing
* LLM as a judge
Security, Privacy, & Access Control
Performance & Cost optimization

## More retrieval Strategies
- Agentic Rag: Determine retrieval policy (e.g. chucks or documents)
- Knowledge graph
- Self reflective RAG

## The RAG Triad
#### Retrieval — “Did we fetch the right information?”
Finding the most relevant documents from a knowledge base for a query.
* Key questions to explain
  * Are the retrieved chunks relevant?
  * Is recall high enough?
  * Are we missing critical context?
* Common failure modes
  * Wrong documents retrieved
  * Important docs missing
  * Query–document mismatch
  * Embeddings not aligned with task
* Metrics
  * Recall@K, Precision@K, MRR, nDCG
#### Augmentation — “Did we present the information correctly?”
How retrieved content is formatted, filtered, and injected into the prompt.
* Key questions to explain
  * Are chunks too large or too small?
  * Is context ordered logically?
  * Are we mixing irrelevant info?
  * Are instructions clear?
* Common failure modes
  * Context overflow
  * Noisy chunks confuse the model
  * Conflicting documents
  * Poor prompt structure
* What good augmentation does
  * Compresses without losing meaning
  * Highlights salient facts
  * Separates instructions from evidence
#### Generation — “Did the model use the context correctly?”
The LLM producing the final answer grounded in retrieved context.
* Key questions
  * Did the model follow instructions?
  * Did it hallucinate beyond context?
  * Did it ignore evidence?
* Common failure modes
  * Hallucination
  * Over-generalization
  * Mixing prior knowledge with retrieved facts
  * Wrong reasoning over correct facts
* Controls
  * Prompt constraints
  * Citation enforcement
  * Answer verification