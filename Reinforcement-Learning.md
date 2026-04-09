## Tools
* TRL (Transformer Reinforcement Learning Library), Unsloth
## Preference Data Collection
Use comparative ranking.
* The Process: 
  * A prompt is fed to multiple versions of the LLM, generating two or more responses ($y_w$ and $y_l$). 
  * Human annotators rank these based on criteria like helpfulness, honesty, and harmlessness. 
* The Data: This creates a dataset of pairs: $\{x, y_w, y_l\}$, where $x$ is the prompt, $y_w$ is the "winning" response, and $y_l$ is the "losing" response.
#### Main Failure Modes
* Annotator Bias: Humans often prefer confident-sounding answers even if they are factually incorrect (hallucinations).
* Poor Agreement: If the guidelines are vague, different annotators rank differently, creating a noisy signal that confuses the model.
* Simplistic Ranking: Binary "A is better than B" doesn't capture how much better, losing nuance in the gradient.
## PPO fundamentals
* Policy model (LLM), Reward model (trained from HF), Value function (Estimate rewards at time t)
* Update Value function and Policy model during training
* Steps
> 1. Sample response with policy πθ
> 2. Compute reward R using frozen RM
> 3. Train value function to predict R
> 4. Compute advantage A = R − V
> 5. Update policy using A
## GRPO fundamentals
* Maximize expected relative (group-normalized) advantage, subject to a KL constraint to a reference policy.
* Characteristics
> 1. Relative rewards based on generations
> 2. Reward functions can be anything