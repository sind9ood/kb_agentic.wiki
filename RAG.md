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
### 2.1 Chunking methods
#### Fixed size
* Issue
  * The "Mid-Sentence" Cut
  * Lack of Structure: It ignore
#### Recursive Character Splitting
* Issue
  * The "Goldilocks" Problem: If the document has unusual formatting (like deep nesting or no double-newlines)
  * Fragmented Code: It often breaks code blocks or tables in ways that ruin their syntax
#### Semantic chunking
* Issue 
  * High Latency/Cost
  * Sensitivity to "Noise": If a document has a consistent "voice," the embedding distances might be too subtle to trigger a break, leading to massive, oversized chunks.
#### Hierarchical Chunking: The "Small-to-Big" (Parent Document) Strategy
Instead of choosing one size, many production systems use a Hierarchical Approach:
* Index small chunks (e.g., 200 tokens) for high-precision vector search.
* Store a "Parent" chunk (e.g., 800 tokens) in a document store.
#### Others
* Layout-aware chunking
* Late chunking
### 2.2 How to Choose Chunk Size in Practice
There is no "magic number," but there is a Testing Framework you can follow:
#### The Retrieval vs. Generation Trade-off
* Small Chunks (100–300 tokens): High retrieval precision but low context. Use these for Fact Extraction (e.g., "What is the expiration date?").
* Large Chunks (500–1000 tokens): Low retrieval precision but high context. Use these for Summarization or Reasoning (e.g., "How does this policy impact remote workers?").
#### The Overlap Strategy
Always include an overlap (typically 10–20%). This acts as "contextual insurance." If a key fact is near the boundary of Chunk A, the overlap ensures it is also fully present at the start of Chunk B.
#### Downstream Task Sensitivity
* Code: Use larger chunks. A function needs its entire definition and surrounding comments to be useful.
* Legal/Medical: Use smaller chunks with high overlap to ensure no nuance is lost at a boundary.
### 2.3 Lost in the Middle
The 'Lost in the Middle' phenomenon is a documented behavior in LLMs where they demonstrate significantly higher recall for information located at the very beginning or the very end of a long input context, while frequently "forgetting" or ignoring information in the center.
This creates a serious bottleneck for RAG systems: even if your retrieval engine is perfect and finds the correct document, the LLM might still fail to answer if that document is buried in the middle of a massive prompt.
#### Strategies to Address the Problem
* Lower top-k
* Intelligent Reranking
* Strategic Chunk Ordering like Crescendo/Decrescendo Ordering
* Prompt Engineering: The "Context Sandwich"
* Contextual Compression
## 3. Embedding & Indexing
### Embedding
#### Core Selection Factors
* Training Objective: Retrieval vs. SimilarityThe Trap: Choose Instruction-Tuned or Asymmetric models (e.g., E5, BGE, Voyage, or Gemini Embedding 2). These use prefixes like query:  and passage:  to map questions to their corresponding answers in the vector space, rather than just mapping similar-looking sentences.
  * Bi-Encoders vs. Cross-Encoders: Bi-Encoder for Retriever & Cross-Encoder for Reranker
* Model Size vs. Latency
  * Small (<300M params): Best for high-throughput, CPU-only inference (e.g., nomic-embed-text). Great for simple keyword-adjacent searches.
  * Large (2B - 8B params): Models like Qwen3-VL-2B or BGE-M3 now dominate. They handle complex reasoning and "long-context" (up to 32k tokens) much better, but require GPU acceleration for real-time encoding.
* Domain Adaptation & The "Data Shift"
#### How to Evaluate Quality 
Don't rely solely on MTEB (Massive Text Embedding Benchmark); it is often contaminated. Instead, build a "Domain-Specific" eval
* The Retrieval Metrics: Hit Rate @ K: , MRR (Mean Reciprocal Rank), nDCG
* Visual/Geometric Evaluation
  * T-SNE / UMAP Clusters: Project your embeddings into 2D space
  * The "Zero-Shot" Fail Test: Test the model on your hardest technical acronyms
* Retrieval-Generation AlignmentUse an LLM-as-a-Judge (e.g., G-Eval) to answer
### Indexing
#### Indexing methods
* Exact Search
* ANN
  * HNSW
  * IVF
  * PQ
#### Sparse Retrieval VS Dense Retrieval
|Feature | Sparse (BM25) Failure Mode | Dense (Vector) Failure Mode|
|-- | -- | --|
|Vocabulary Mismatch | Fails if the user uses different words | Excels but can "hallucinate" relevance for semantically similar but factually incorrect terms|
|Rare Tokens/IDs | Strongest| Weak.|
|Out-of-Vocabulary | Works perfectly as long as the string exists in the text. | Fails or degrades significantly|
|Contextual Ambiguity | Cannot distinguish "Apple" (fruit) from "Apple" (tech)  | Excels|
#### Retrieval in Practice
* Hybrid Retrieval & Fusion
* Learned Sparse Models (SPLADE)
Produces a sparse vector (compatible with inverted indexes) but uses a transformer to expand the vocabulary.
#### Vector DB: Faiss, Chroma

## 4. Query understanding & rewriting
### Hypothetical Document Embeddings (HyDE)
#### What
* a query-side retrieval technique designed to bridge the semantic gap between a short, information-sparse user query and the dense, fact-filled documents in a vector database.
* Instead of embedding the user's raw question, HyDE uses an LLM to generate a "fake" or hypothetical document that answers the query. This "fake" document is then embedded and used to search the vector space.
#### When to use
* Short query
* Cold Start RAG (no Fine-tuning)
* Semantic gap between query and document
#### Risks of HyDE
* Hallucination Bias
* Latency & Cost
* Irrelevant expansion
### Other techniques
* Multi-query retrieval (query expansion): generate multiple variations of the user's query from different perspectives.
* Step-Back Prompting: This technique involves the LLM taking a "step back" to ask a more generalized, high-level question that covers the underlying concepts of the original query.
## 5. Retrieval strategies
* Semantic similarity, Keyword search, Hybrid retrieval, Filtered retrieval, Temporal retrieval
## 6. Re-ranking & filtering
* Bi-encoder VS Cross-encoder
* LLM-based rerankers
  * Cohere Rerank is the industry standard for "Reranking-as-a-Service," offering high performance with minimal setup.
  * Open Source: The BGE (Beijing Google Earth) reranker
## 7. Content assembly & Prompt engineering
#### Structuring the Context Window
The order and formatting of your context chunks significantly impact the model's ability to "reason."
* Lost in the Middle: Place the most relevant chunks (based on your reranker score) at the very top or bottom of the context block.
* Clear Delimiters: Use explicit XML-like tags or Markdown headers to separate the instruction, the context, and the user query.
#### Prompt Engineering
* Explicit Grounding Instructions
To prevent the LLM from ignoring the context in favor of its own "internal" knowledge, you must provide strict constraints:
  * The "Strictness" Clause
  * Handling Conflict
  * Parametric vs. Contextual: Use a "Step-Back" or "Think First" instruction: "First, identify which parts of the context are relevant to the user query. Then, synthesize the answer based exclusively on those parts."
* Source Citation & Verification:
Asking the model to cite its sources is one of the most effective ways to reduce hallucinations.
  * Inline Citations
  * Verification Step
## Evaluation & Quality Measurements 
### RAGAS(Retrieval Augmented Generation Assessment)
uses an LLM-as-a-Judge to evaluate the "RAG Triad."
#### The RAGAS Metrics
* Context Precision: Is the truly relevant information ranked high in the retrieved results?
* Context Recall: Did the retrieved chunks actually contain all the information needed to answer the question?
* Faithfulness: Is every claim in the answer derived only from the retrieved context?
* Answer Relevance: Does the answer actually address the user's question, or is it just a correct but irrelevant statement?
#### Limitations and Pitfalls
* LLM-as-a-Judge Bias: Self-Preference Bias, Position Bias
* The "N-way" Semantic Gap: Context Recall is notoriously difficult for LLMs to judge.
* Human Eval vs. Automated
### Online: user feedback, implicit signals, A/B testing
* LLM as a judge
Security, Privacy, & Access Control
Performance & Cost optimization
### Synthetic Eval Data Generation
#### Workflow
* Sampling doc chunks
* Generate query
* Generate answers
* Complexity evolution
  * Reasoning query
  * Conditioning query
  * Multi-context query
#### Diversifying the dataset (Beyond happy path)
* Adversarial queries
* Negative samples (Out-of-distribution) queries
* Noisy queries
#### Risks
* Self-Referential Bias
* Distribution Shift: (e.g.) more "formal" and "complete" than real user queries
* Lack of Domain Nuance
#### Expert-in-the-Loop: The Hybrid Approach
To mitigate these risks, use the 80/20 Rule:
* Generate 1,000 synthetic pairs
* Select 50–100 "Hard" cases and have a Domain Expert (like the researchers you mentor) review them.
* Bootstrap from Logs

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