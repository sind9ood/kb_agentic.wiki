## Model & Training Basics (must-know before touching fine-tuning)
#### Key Questions
* How are LLMs trained?
* Pretraining vs fine-tuning?
* What is instruction tuning?
* How does RLHF work?
#### Strong Answers
* Pretraining uses self-supervised learning on raw text with next-token prediction.
* Fine-tuning adapts the pretrained model to specific tasks or domains.
* Instruction tuning trains models on (instruction, response) pairs so the model:
  * Follows human intent
  * Generalizes better to unseen tasks
#### RLHF (Reinforcement Learning from Human Feedback) pipeline:
* Supervised fine-tuning (SFT)
* Train a reward model from human preferences
* Optimize the policy using PPO
  * Reward model provides scalar reward
  * Value function estimates expected reward
  * Policy updated via advantage estimation
## Tokenization
#### BPE
BPE is a subword tokenization method that balances the efficiency of whole-word tokens with the flexibility of character-level tokens. It solves the "Out of Vocabulary" (OOV) problem by breaking unknown words into known sub-units.
#### SentencePiece
SentencePiece is a more advanced, "language-agnostic" approach. Its biggest innovation is treating the input as a raw stream of characters, including spaces.
* Whitespace as a Symbol: It replaces spaces with a special character (usually a meta-symbol like _ or  ).
## LLM Training
#### Causal LLM (Decoder only)
Causal models are designed for Generative AI. 
They are trained to predict the next token in a sequence based strictly on the tokens that came before it.
* Attention Mechanism: They use Masked Self-Attention (not to be confused with Masked Language Modeling). This ensures that the model cannot "cheat" by looking at future words during training.
* Directionality: Unidirectional (Left-to-Right).
* Best For: Creative writing, chatbots, code generation, and following complex instructions.
* Examples: GPT-4, Llama 3, Mistral, Claude.
#### Masked LM (Encoder only)
Masked models are designed for Understanding and Representation. 
During training, a certain percentage of words in a sentence are hidden (masked), and the model must predict them using the context of the entire sentence.
* Attention Mechanism: They use Bi-directional Self-Attention. The model looks at both the words to the left and the words to the right of the mask to understand the meaning.
* Directionality: Bidirectional.
* Best For: Sentiment analysis, named entity recognition (NER), text classification, and sentence embeddings.
* Examples: BERT, RoBERTa, ALBERT.
## LLM Fine-tuning Strategies
#### Full Fine-Tuning (FFT)
FFT involves updating all parameters of the model.
* Parameter Efficiency: Low.
* Catastrophic Forgetting: High
* Inference Overhead: None.
* ```Best For: When you have massive, high-quality datasets and require the absolute maximum performance for a single, specific domain.```
#### LoRA (Low-Rank Adaptation)
Instead of updating the massive weight matrix $W$, it freezes $W$ and injects two smaller, trainable matrices, $A$ and $B$.
* Parameter Efficiency: Extremely High. You only save the small $A$ and $B$ matrices (adapters).
* Catastrophic Forgetting: Low. 
* Inference Overhead: Zero (post-merge). 
* ```Best For: General use cases, consumer hardware (via QLoRA), and multi-tenant environments where you swap adapters for different users.```
#### Prefix Tuning
* It prepends a sequence of trainable continuous vectors (virtual tokens) to the input of every layer in the transformer.
* How it works: Unlike a text prompt ("Translate this:"), these "prefixes" are embedding vectors that the model optimizes. The model "thinks" it is seeing a specific prefix that steers its behavior toward a task.
* Parameter Efficiency: High. You only store the prefix vectors.
* Inference Overhead: Low but Present. Every input sequence length is effectively reduced because the "prefix" takes up some of the context window, and the model must process these extra tokens in the self-attention layers.
* ```Best For: Tasks where you want to keep the model weights 100% static and only "steer" the attention mechanism.```
## LLM Decoding Strategies
#### Greedy decoding
* Picks highest-probability token each step
* Fast but repetitive
#### Beam Search
* Keep top B sequences (beams)
* Expand all beams at each step
* Choose the highest-probability full sequence
#### Top-K Sampling
Keep only the K most probable tokens
#### Top-P Sampling
* Sort tokens by probability
* Take the smallest set whose cumulative probability ≥ p
* Sample from that dynamic set
#### Why Beam Search is bad for chat
Optimizes likelihood → generic phrases
Repetition loop (“I’m sorry, I’m sorry…”)
No exploration
#### Why Top-P beats Top-K in practice
Language distributions are heavy-tailed
Confidence varies by context
Top-P adapts naturally
#### Temperature
* Temperature rescales probabilities before Top-K / Top-P
* Low T → deterministic, High T → creative / risky
`Temperature controls entropy; Top-K/P control support size.`

## LLM Limitations
* Hallucinations
* Bias from training data
* Lack of true reasoning / grounding
* High compute cost
### Failures
* Exposure bias: performance degradation caused by a mismatch between training and inference
* Bias amplification
* Domain shift
* Catastrophic forgetting
### Alignment
* Model behavior matches human intent and values
* Achieved via instruction tuning + RLHF
### Hallucination
#### Why it happen
* The "Next-Token" Incentive ProblemLLMs are trained on Maximum Likelihood Estimation (MLE). 
* Exposure Bias & Snowballing: During training, the model is fed "ground truth" tokens (Teacher Forcing). At inference, it predicts tokens based on its own previous (potentially wrong) predictions. A single early mistake—like hallucinating a fake year—forces the model to invent fake names and events to remain "consistent" with its own error, leading to a hallucination snowball.
* RLHF & Helpfulness Bias: Reinforcement Learning from Human Feedback (RLHF) often inadvertently rewards "bluffing." Human annotators tend to give higher ratings to confident, polite, and authoritative-sounding answers. Consequently, models learn that saying "I don't know" is "unhelpful," encouraging them to guess when they are uncertain.
#### Main category
* Intrinsic (Fact-Conflicting): The model generates information that contradicts its training data or real-world facts.
* Extrinsic (Faithfulness/Context-Conflicting): The model generates information that is unsupported by or contradicts the prompt or provided source document. 
#### Types
* Fabrication
* Context/Dialogue Errors: Mixing up entities, names, or relationships mentioned earlier in the conversation.
* Logical/Reasoning Errors: Producing, for example, code that is syntactically correct but functionally useless.
* Temporal Disorientation: Placing historical events in the wrong time period.
* Overclaiming: Making extreme or unsupported assertions.
* Nonsensical/Irrelevant Output: Generating text that has no coherence or relevance to the input. 
#### Evaluation
* Algorithmic Metrics (NLI & Entailment)
  * Using a smaller, specialized "Judge" model (like a Natural Language Inference or NLI model) to check for Factual Consistency.
* Self-Consistency Checking
* Modern Benchmarks
### Hallucination Mitigation
#### Retrieval-Augmented Generation (RAG): 
* Factual Grounding (Citation grounding)
* Traceability
#### Advanced Prompt Engineering
* Instructional Constraints
* Chain-of-Thought (CoT)
* Few-Shot Prompting
#### Training and Fine-Tuning
* RLHF 
* Domain-Specific Fine-Tuning
#### Generation-Time Controls
* Temperature Adjustment
* Confidence Scoring
#### Post-Processing and Verification
* Self-Correction (Generator-Critic)
* External Tool Use

## LLM Fine-Tuning Methods
#### Parameter-Efficient Fine-Tuning (PEFT)
* LoRA / QLoRA
* AdaLoRA
* Prefix tuning: adds trainable tokens to the input embedding
* Prompt tuning: trainable parameters (soft vectors) to each layer's input
* IA³

## Data Engineering for Fine-Tuning
#### Data Collection & Curation
* Instruction datasets
* Chat formatting (system / user / assistant roles)
* Deduplication
* Data leakage prevention
* Train / eval splits
#### Data Processing
* Token length filtering
* Packing vs padding
* Curriculum learning
* Mixing ratios (domain balancing)

## Hyperparameter Optimization (where performance is won/lost)
#### Key Hyperparameters
* Learning rate (most critical)
* Batch size / gradient accumulation
* LoRA rank & alpha
* Weight decay
* Warmup steps
* Sequence length

## Compute & Memory Optimization
#### Memory Optimization
* Gradient checkpointing
* Activation recomputation
* Mixed precision: FP16, BF16
* Quantized training (4-bit, 8-bit)
#### Compute Optimization
* FlashAttention
* xFormers
* Fused optimizers
* CUDA graph capture
## Advanced / Research-Level Topics (optional but powerful)
* Mixture of Experts (MoE)
* Continual fine-tuning & catastrophic forgetting
* Multi-adapter routing
* Self-training / bootstrapping
* Synthetic data generation
* Model merging (LoRA merge, SLERP)
* Mental Model Summary