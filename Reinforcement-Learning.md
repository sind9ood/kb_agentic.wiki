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
  * 1. Sample response with policy πθ
  * 2. Compute reward R using frozen RM
  * 3. Train value function to predict R
  * 4. Compute advantage A = R − V
  * 5. Update policy using A
#### The Loss Function: 
The RM is trained using a Bradley-Terry model. The objective is to maximize the difference between the score of the winning response and the losing response:$$L(\theta) = -E_{(x, y_w, y_l) \sim D} [\log(\sigma(r_\theta(x, y_w) - r_\theta(x, y_l)))]$$
* The Role of the KL Penalty
To prevent the model from drifting too far from its original language capabilities
* Clipped objective
Standard Policy Gradient methods are unstable. If the update step is too large, the model's performance collapses.
#### Main Failure Modes:
* OOD (Out-of-Distribution) Inputs: If the RM is used to score responses during PPO that look nothing like the training data, the scores become arbitrary and unreliable.
* Overfitting: The RM might learn to reward specific "tokens" (like "I'm happy to help!") rather than the actual quality of the reasoning.
## GRPO fundamentals
* Maximize expected relative (group-normalized) advantage, subject to a KL constraint to a reference policy.
* Characteristics
> 1. Relative rewards based on generations
> 2. Reward functions can be anything