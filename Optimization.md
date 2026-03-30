## Data parallelization
* Batching: Static batching VS In-flight batching
## Model parallelization
* Pipeline parallelization: Shard model into chunks. each chunk comprises a subset of layers
* Tensor parallelism: sharding (horizontally) individual layers of the model into smaller, independent blocks of computation
* Sequence paralleism
## Optimizing attention mechanism
* Multi-head attention
* Multi query attention (shares K/V vectors)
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