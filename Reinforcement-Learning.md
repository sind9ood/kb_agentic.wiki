## Tools
* TRL (Transformer Reinforcement Learning Library), Unsloth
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