## Steps
### 1. Parsing, cleaning & normalization
### 2. Chunking & Document segmentation
* Fixed size
* sentence-based
* semantic chunking
* Layout-aware chunking
* Late chunkikng
* Hierarchical Chunking
### 3. Indexing
* ANN (HNSW, IVF, PQ)
* Vector DB: Faiss, Chroma
### 4. Query understanding & rewriting
* Query expansion, Query rewriting, Multi-query retrieval
### 5. Retrieval strategies
* Semantic similarity, Keyword search, Hybrid retrieval, Filtered retrieval, Temporal retrieval
### 6. Re-ranking & filtering
* Cross-encoders, LLM-based rerankers
### 7. Content assembly & Prompt engineering
* Source ordering, Citation tagging, Grounding instructions

### 8. The RAG Triad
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

## Evaluation & Quality Measurements 
* Online: user feedback, implicit signals, A/B testing
* LLM as a judge
Security, Privacy, & Access Control
Performance & Cost optimization

## More RAG Strategies
        - Agentic Rag: Determine retrieval policy (e.g. chucks or documents)
        - Knowledge graph
        - Self reflective RAG