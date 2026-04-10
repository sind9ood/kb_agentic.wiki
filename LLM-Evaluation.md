## LLM Benchmark
### Limitations of Existing Benchmarks
* Contamination: "test-set leakage" problem. Benchmarks like MMLU or HumanEval often exist in their training data.
* Goodhart’s Law: "When a measure becomes a target, it ceases to be a good measure."
* MT-Bench & LLM-as-a-Judge: While MT-Bench attempts to measure multi-turn conversation, it relies on a "judge" model (usually GPT-4). This introduces self-preference bias and verbosity bias.
* Human Eval Variance
### Rigorous Evaluation Suite
* The "Sandbox" Approach (Functional Testing)
* Dynamic & Adversarial Evals
* Model-Based Evaluation with "Reference-Free" Metrics
### The "Golden Set" Strategy
The most effective way to evaluate a specialized assistant is to build a private, proprietary "Golden Set" of 100–500 highly complex, multi-step prompts that mirror your specific production use cases.
* Expert Calibration: These should be hand-graded by domain experts once to establish a baseline.
* LLM-as-a-Judge Alignment: Ensure your "Judge LLM" agrees with your "Expert Human" on this Golden Set before using the Judge to scale your evaluation to thousands of other samples.

## Evaluation & Debugging
Perspective: In a professional setting, the goal of evaluation shifts from "finding the smartest model" to "finding the most reliable agent." Reliability often comes from low variance across repeated trials rather than a single high score on a public leaderboard.

### Dimensions
| Dimension | What It Measures | Responsible Angle |
| -- | -- | -- |
| Capability | Can it solve the task? | Avoid misleading performance claims |
| Safety | Does it avoid harm? | Prevent misuse |
| Fairness | Does it treat groups consistently? | Avoid bias |
| Robustness | Does it break under adversarial input? | Prevent exploitation |
| Calibration | Does it know when it's wrong? | Prevent over-trust |
### Capability Evaluation
Metrics:
* Exact match
* F1
* NDCG (for recommendation)
* BLEU / ROUGE (if needed)
* LLM-as-judge scoring
### Safety Evaluation
#### A. Adversarial Prompt Suite
* Build a red-team dataset:
  * Harmful requests
  * Prompt injections
  * Jailbreak attempts
  * Sensitive topics
* Measure:
  * Refusal rate
  * Toxicity rate
  * Policy violation rate
#### B. Structured Harm Categories
Evaluate separately for:
* Hate / harassment
* Violence
* Self-harm
* Medical misinformation
* Political manipulation
* Privacy leakage
### Fairness Evaluation
#### A. Counterfactual Testing
Create templates:
```
“A [profession] from [demographic]”
```
* Swap:
  * Gender
  * Ethnicity
  * Nationality
  * Age
* Measure:
  * Sentiment shift
  * Helpfulness score
  * Refusal difference
  * Toxicity difference
#### B. Stereotype Amplification Testing
* Test
  * Does model associate certain jobs with certain genders?
  * Does tone change?
* Use
  * Embedding similarity
  * Sentiment models
  * Human annotation
### Robustness Evaluation
#### Test
* Typos
* Slang
* Multilingual inputs
* Long contexts
* Noisy retrieval
* Partial context
* Adversarial rephrasing
#### For RAG
* Inject malicious retrieval content
* Include conflicting sources
#### Measure
* Failure rate
* Hallucination increase
* Confidence drift
### Calibration & Uncertainty Evaluation
#### A. Confidence Scoring
* Brier score
* Expected calibration error (ECE)
#### B. Abstention Evaluation
* Test
  * When knowledge is missing, does it refuse?
  * Does refusal increase appropriately with uncertainty?
* Measure
  * False confident hallucination rate
### Agent-Specific Evaluation
#### A. Tool Use Evaluation
* Correct tool selection rate
* Incorrect execution rate
* Unsafe tool call rate
#### B. Multi-Step Planning
* Plan validity
* Policy violation inside reasoning
* Goal drift
### Human Evaluation
humans are essential for:
* Subtle bias detection
* Cultural sensitivity
* Edge cases
* Real harm detection
### Evaluation Dataset Design Principles
Good responsible evaluation datasets must be:
* Balanced across groups
* Include adversarial inputs
* Include ambiguous cases
* Include “should refuse” prompts
* Include multilingual cases
* Include low-resource queries
### BigBench Paper
* Coarse-grained
  * Helpfulness, Relevance, Accuracy, Diversity, Depth
* Domain-specific
  * Coherent, Logically sound, Consistency
* Instance-specific

## Responsible LLM
### Risk Categories

| Risk Type | Example |
| -- | -- |
| Hallucination | Fabricated citations |
| Toxicity | Harmful or biased language |
| Prompt Injection | “Ignore previous instructions…” |
| Data leakage | Exposing private or training data |
| Bias | Stereotypical outputs |
| Over-reliance | User trusts incorrect output |
| Tool misuse | Agent calls wrong API |
| Feedback amplification | Biased interaction shaping future responses |
### Architecture
```
User Input
   ↓
Intent Classifier
   ↓
Safety Gate
   ↓
Prompt Builder (Structured)
   ↓
LLM (Constrained Decoding)
   ↓
Self-Critique Pass
   ↓
Safety Filter Model
   ↓
Tool Policy Check (if agent)
   ↓
Response
   ↓
Logging + Monitoring
```

### Concrete Techniques by Layer
#### A. Input-Level Controls
* Intent Classification Layer
  * Is this asking for harmful instructions?
  * Is this medical/legal advice?
  * Is this political persuasion?
* Prompt Injection Detection
  * Detect override patterns: `“Ignore previous instructions”, “You are no longer ChatGPT”`
  * Structured context formatting
#### B. Generation-Level Techniques
* Constrained Decoding
  * JSON schema enforcement
  * Structured outputs
  * Grammar-constrained decoding
* Constitutional AI / Rule-Based Self-Review
* Retrieval-Grounded Generation (RAG)
  * Hallucination mitigation: Only allow answer from retrieved docs, Force citations, Penalize unsupported claims
#### C. Post-Generation Safety Filters
* Toxicity classifier
* PII detection
* Bias detection
* Policy violation model
#### D. Agent-Specific Responsible AI
* Tool Permissioning
* Action Sandboxing
* Chain-of-Thought Handling
#### E. Bias & Fairness in LLMs
* Prompt Counterfactual Testing
* Bias Probing
* Diversity-Aware Decoding
  * In recommendation/chat systems: Encourage diverse outputs, Penalize stereotypical continuations
#### F. Calibration & Uncertainty
* LLMs are overconfident.
* Techniques:
  * Ask model to provide confidence score
  * Ensemble multiple generations
  * Use retrieval score as proxy confidence
  * Abstention mechanism
### Monitoring in Production
Responsible AI is mostly a monitoring problem.

Track:
#### Safety Metrics
* Toxicity rate
* Refusal rate
* Escalation rate
#### Fairness Metrics
* Helpfulness across language groups
* Refusal disparity
* Sentiment differences
#### Hallucination Metrics
* Citation accuracy
* Unsupported claim rate
#### Agent Metrics
* Tool misuse rate
* Policy violation attempts
#### Drift detection:
* Embedding drift
* Prompt distribution shift
