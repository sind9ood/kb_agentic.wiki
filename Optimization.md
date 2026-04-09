## Data parallelization
* Batching: Static batching VS In-flight batching
## Model parallelization
* Pipeline parallelization: Shard model into chunks. each chunk comprises a subset of layers
* Tensor parallelism: sharding (horizontally) individual layers of the model into smaller, independent blocks of computation
* Sequence paralleism
## Optimizing attention mechanism
#### K/V caching
* Prefill Phase: The model processes the entire input prompt. It computes the $K$ and $V$ tensors for every token and stores them in GPU VRAM (the "KV Cache")
* Decode Phase: For the next token, the model only computes the Query ($Q$), $K$, and $V$ for the new token. It then retrieves the stored $K$ and $V$ tensors from the cache to perform the attention calculation.
* Update: The new token's $K$ and $V$ are appended to the cache for the next step.

```The Memory Bottleneck: The KV cache grows linearly with the batch size, sequence length, and number of attention heads.```
#### Efficient Attention
* Multi head attention: 
every Query head ($H_Q$) has its own dedicated Key head ($H_K$) and Value head ($H_V$).
* Multi query attention (shares K/V vectors):
uses multiple Query heads but shares a single Key and Value head across all of them
* Grouped-Query Attention (GQA):
interpolates between MHA and MQA by dividing Query heads into groups, with each group sharing a single $K$ and $V$ head.
* Flash attention
## Model reduction: distillation, quantization, compression
* Distillation
  * Soft assignment
  * Synthetic data generation from teacher model
* Quantization
* Sparse to Dense
## Inference optimization:
* vLLM for fast inference
  * Paged attention: optimize KV caching
  * Continuous batching
  * Prefix caching
* Speculative inference
* In-flight batching
* Multi-LoRA Serving