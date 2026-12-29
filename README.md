# ETH robotics lecture notes

Personal study notes from an ETH robotics / robot-learning course. The notes run from lecture 3 through lecture 11 and follow one thread: how a robot goes from copying an expert, to learning a value or a policy, to generating actions, to vision-language-action models, and then to world models, generalist policies, and reasoning.

These are working notes, written while watching the lectures. Wording is informal, and the figures are screenshots pasted from the slides. The repo is meant to stay private.

Course exercises live in a separate repository: [Z30G0D/ethz-robotics-ml-2026](https://github.com/Z30G0D/ethz-robotics-ml-2026).

## What is in here

| Path | What it is |
| --- | --- |
| `Notes from Lecture 3.md` … `Notes from Lecture 11 (final!).md` | One file per lecture |
| `points_from_articles.md` | Notes on papers read for the course: AMP, large behavior models, PPO, and SAC |
| `pictures/` | Slide screenshots linked from the lecture notes |

The text itself is small. Almost all of the size is the images in `pictures/`.

## Lectures

**[Lecture 3 — Imitation learning](<Notes from Lecture 3.md>).** Behavioral cloning, why distribution shift compounds, DAgger and online intervention, causal confusion, and why a single mean-squared-error action fails when the expert is multimodal (mixture of Gaussians, discretization, diffusion, conditional VAEs). Closes with learning a policy from play data.

**[Lecture 4 — Value-based reinforcement learning](<Notes from Lecture 4.md>).** Why the expected return is smooth even when the reward is binary, the Bellman equation and why it lets you train on transitions instead of full rollouts, V versus Q, Q-learning versus SARSA, DQN (replay buffer and target network), overestimation and Double DQN, and continuous actions via discretization, the cross-entropy method, and DDPG.

**[Lecture 5 — Policy gradients](<Notes from Lecture 5.md>).** Optimizing the policy directly: the policy gradient theorem, REINFORCE, reward-to-go and the advantage, on-policy versus off-policy updates, importance sampling, and why the policy cannot move too far in one step. Ends with TRPO’s KL constraint and PPO’s clipped objective, read as an actor-critic method.

**[Lecture 6 — Generative models for actions](<Notes from Lecture 6.md>).** Why a robot policy has to represent many ways of doing the same thing. Autoencoders, VAEs and posterior collapse, VQ-VAE, diffusion (DDPM training, DDIM sampling, classifier-free guidance) applied as a diffusion policy, then flow matching, rectified flow, and the Pi0 sampling schedule.

**[Lecture 7 — Sequence models and robot foundation models](<Notes from Lecture 7.md>).** Memory and smooth actions, transformers and tokenization, scaling laws, CLIP and LLaVA, early versus late fusion, then action tokens (RT-2, OpenVLA), action chunking, and compressing high-frequency actions with a discrete cosine transform.

**[Lecture 8 — World models](<Notes from Lecture 8.md>).** Predicting how the world changes, from pixel action-conditioned models to latent RSSMs, Dreamer and DayDreamer, video tokenization, and the split between action-conditioned world models, world-action models, and video-action models. Closes with JEPA, which predicts the next embedding instead of the next pixels.

**[Lecture 9 — Generalist robot policies](<Notes from Lecture 9.md>).** Why specialist policies such as ACT and diffusion policies are hard to scale across robots, Octo’s design, cross-embodiment transfer, and the practical VLA training recipe: action-token accuracy, sequence packing, dataloading, and separate heads versus one padded action head. Ends with why real-world evaluation is expensive and what a simulator has to match, including the SIMPLER setup.

**[Lecture 10 — Reasoning for robot policies](<Notes from Lecture 10.md>).** Embodied chain-of-thought, reasoning pretraining and dropout, and test-time compute. Covers why reasoning helps, what it costs at inference, and how GRPO-style reinforcement learning produces reasoning without human prompts.

**[Lecture 11 — What is still missing](<Notes from Lecture 11 (final!).md>).** Why a polished demo is not a solved robot, and the open problems after the course: physical grounding, dexterity versus generalist models, tactile sensing, confidence and introspection, scaling reinforcement learning, co-training expert and autonomous data, mobile manipulation, memory, and adaptation. Closes with a few notes on how research actually proceeds.

**[Notes from articles](points_from_articles.md).** Notes on papers read for the course: AMP, large behavior models, PPO, and SAC.

## How to read the notes

Open the lecture files in [Obsidian](https://obsidian.md) or on GitHub. Figures are standard Markdown images stored in `pictures/`, so both Obsidian and the GitHub preview show them.
