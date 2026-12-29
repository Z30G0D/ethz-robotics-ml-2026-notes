[Table of contents](README.md)

---
Bagherieh, O., Balaji, N. N. A., Chen, C., Gonzalez, J. T., Heravi, N., Islam, F., Li, X., Regli, J.-B., Ren, K., Švec, P., Yoon, D. J., Müller, M., & Koltun, V. (2026). _On Agentic Manipulation Policies_. http://arxiv.org/abs/2611.09892

* in the article the people at apple create AMP which is essentially an agentic harness for robots.
	* Putting Opus 5.5 in control, giving it an SDK of python 
	* It doesn't output low level instruction like motor movements but high level python commands to move the robot
	* The python interperter persists through the entire episode
	* The model stay in the closed control loop and gets constant feedback on the execution
* There are some amazing emergent behaviours
	* More instructions by text hurt the performence (it doesn't capture the actual scene) - substantially!
	* It understands slipping issues by itself
	* It understand geometry it cannot grasp and takes a difference approach
	* Removing camera calibration the model can also inference over it
	* Removing depth sensor also doesn't hinder the robot so much and it can adapt
	* It understands failures in a visual way (not just reward . yes or no, it understand why it failed when comparing his execution and the expected one visually)
	* 
* Inference time is pretty long and heavy
* Both in zero shot and few shot
* The harness acts as the model's interface to the physical or simulated environment
	* Exposing rgb camera images, depth, camera calibration, joint position and gripper status
	* Rendering and visualization tools:
		* Includes functions that project 3D points ,BB, planned trajectories onto camera images or render PCL from arbitrary view points
	* Perception:
		* Tracking 3D objects using PCL fusion , segmentation and clustering over time, bounding meshes.
		* Query, inspect or edit missegmented object geometry using SDK tools.
	* Motion interface:
		* Waypoint trajectories (Rigid transformation, time to arrive, gripper status)
		* Kinematic validation and safety- before executing a trajectory the harness computes joint space interpolation using IK and quintic polynomials time scaling, collision risks, returning model rejected plan with diagnostics.
* Closed loop agentic control cycle:
	* observe and inspect -> generate code-> preview and execute-> visual verify and replanning
* AMP1+ , compared to AMP1 is just another memory bank extension for learning from experience, harness is augmented with persistent memory folder.
* The generalist model records markdown strategy notes and reusable python code libraries across practice episodes, allowing to improve performence without changing the model's weighs.

---

TRI LBM Team, Barreiros, J., Beaulieu, A., Bhat, A., Cory, R., Cousineau, E., Dai, H., Fang, C.-H., Hashimoto, K., Irshad, M. Z., Itkina, M., Kuppuswamy, N., Lee, K.-H., Liu, K., McConachie, D., McMahon, I., Nishimura, H., Phillips-Grafflin, C., Richter, C., … Tedrake, R. (2025). _A Careful Examination of Large Behavior Models for Multitask Dexterous Manipulation_. http://arxiv.org/abs/2507.05331


The article essentialy saying that multi-task training for robot policies is better as a baseline policy for specialized tasks than training a robot for a VLA specifialized task.
The plethora of different tasks contribute to the generalization ability of the model for other tasks, with less exampels needed and make a more robust and less brittle policy.

The article eveluates many type of tasks (co-train, sim and real dataset mixed from various sources and different embodiments) using metrics like success rate, task completion (evaluated by an external robot evaluator)

Seems like scaling laws also applies to robotics, just like LLMs(!)
LBMs are more robust to distribution shifts.

* New tasks can be learned with less data
* policies achieve better performence
* policies are more robust under distribution shift


---
Schulman, J., Wolski, F., Dhariwal, P., Radford, A., & Klimov, O. (2017). _Proximal Policy Optimization Algorithms_. http://arxiv.org/abs/1707.06347

Point from PPO article (exercise 3 HW 4)

Proximal Policy optimization:
The article list the PPO algorithm as developed from the previous TRPO method that was introduced earlier where:
![Pasted image 20261217132135](pictures/Pasted%20image%2020261217132135.png)
Where the advantage function is:
![Pasted image 20261217132345](pictures/Pasted%20image%2020261217132345.png)
(Advantage function gives the added value of taking a specific action given a state)

PPO achieves the **stability and data efficiency of TRPO** while relying entirely on **first-order gradient optimization** (such as Adam), making it fast, robust, and straightforward to implement with just a few lines of code changes


The core objective function maximizes: $$L^{\text{CLIP}}(\theta) = \hat{\mathbb{E}}_t \left[ \min \left( r_t(\theta) \hat{A}_t, \, \text{clip}(r_t(\theta), 1 - \epsilon, 1 + \epsilon) \hat{A}_t \right) \right]$$

- $\hat{A}_t$: The estimated advantage function at timestep $t$
- $\epsilon$: A clipping hyperparameter (typically $\epsilon = 0.2$).
- **Intuition**: Taking the minimum of the unclipped and clipped terms ensures that updates are ignored if they increase $r_t$ past $1+\epsilon$ for positive advantage, or decrease $r_t$ below $1-\epsilon$ for negative advantage, forming a pessimistic lower bound.


Combined Actor-Critic Objective (**$L_t$**)

When using a neural network that shares parameters between the policy and state-value function $V(s)$, the full loss function maximized each iteration combines the clipped policy surrogate, value function error, and an entropy bonus for exploration1014: $$L_t(\theta) = \hat{\mathbb{E}}_t \left[ L^{\text{CLIP}}_t(\theta) - c_1 L^{\text{VF}}_t(\theta) + c_2 S[\pi_\theta](s_t) \right]$$

- $L^{\text{VF}}_t(\theta) = (V_\theta(s_t) - V_t^{\text{targ}})^2$: Squared error loss for the value function estimator.
- $S[\pi_\theta](s_t)$: Entropy bonus to encourage sufficient exploration1014.
- $c_1, c_2$: Hyperparameter coefficients.

The critic is the Value function in PPO and it is usually a different network(get state, predict value).
The actor is the agent (get state, predict action)
### What $V_t^{\text{targ}}$ actually is

It **uses** the rollout data, but it has to incorporate **rewards** from the rollout:

- **Monte Carlo / empirical return:** $\sum_{k \ge 0} \gamma^k r_{t+k}$ (discounted sum of observed rewards from step $t$).
    
- **Bootstrapped / GAE target:** $\hat{A}_t + V_{\theta_{\text{old}}}(s_t)$ (which _combines_ the old rollout value with TD residuals built from the observed rewards).



---
Haarnoja, T., Zhou, A., Hartikainen, K., Tucker, G., Ha, S., Tan, J., Kumar, V., Zhu, H., Gupta, A., Abbeel, P., & Levine, S. (2019). _Soft Actor-Critic Algorithms and Applications_. http://arxiv.org/abs/1812.05905

**Soft Actor-Critic (SAC)** is an **off-policy model-free deep reinforcement learning algorithm** designed for continuous state and action spaces. Built on the **maximum entropy reinforcement learning framework**, SAC trains an agent to simultaneously maximize its expected reward and its policy entropy.

Key Distinctions Between SAC and PPO

| Dimension               | **PPO (Proximal Policy Optimization)**                                                                                                                                   | **SAC (Soft Actor-Critic)**                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Learning Setup**      | **On-policy:** Must collect fresh environment samples for nearly every policy update1unfold_less.                                                                        | **Off-policy:** Stores transitions in a replay buffer ($\mathcal{D}$) and reuses past experience across gradient steps.                             |
| **Sample Efficiency**   | **Lower sample efficiency:** Requires large trajectory batches to maintain update stability.                                                                             | **High sample efficiency:** Outperforms on-policy methods by significantly reducing the total environment steps needed.                             |
| **Core Objective**      | **Clipped surrogate loss (**$L^{\text{CLIP}}$**):** Restricts the policy ratio $r_t(\theta)$ within $[1-\epsilon, 1+\epsilon]$ to prevent destructive policy updates910. | **Maximum entropy loss:** Optimizes expected return plus entropy ($r + \alpha \mathcal{H}$) directly in the soft Bellman backup.                    |
| **Role of Entropy**     | **Auxiliary bonus:** Entropy ($c_2 S[\pi_\theta]$) is added to the objective as an optional scalar regularizer for exploration1112.                                      | **Core framework:** Entropy is part of the optimization objective and its weight ($\alpha$) is automatically tuned via gradient descent2more_horiz. |
| **Critic Architecture** | Uses a single state-value estimator $V(s)$ (or a shared policy-value network).                                                                                           | Uses **Clipped Double Q-Learning** (two soft Q-functions, $Q_{\theta_1}, Q_{\theta_2}$) and target networks to eliminate value overestimation bias. |
| **Target Domains**      | General-purpose algorithm across both discrete (e.g., Atari) and continuous domains.                                                                                     | Specialized for complex **high-dimensional continuous control** and real-world robotics (e.g., quadrupedal locomotion and dexterous manipulation)   |


Summary of Differences

1. **Reusing Data vs. Fresh Rollouts:** PPO discards trajectory batches after running a few epochs of minibatch SGD15. SAC stores experience in a replay pool, making it far more sample-efficient when interacting with physical or costly environments
2. **First-Order Simplicity vs. Dual Q-Learning:** PPO relies on first-order updates with a simple clipping trick to enforce a pessimistic lower bound on policy updates10more_horiz. SAC combines two soft Q-networks with automatic temperature adjustment ($\alpha$) to balance exploration and exploitation dynamically
3. **Exploration Strategy:** PPO relies on stochastic noise or a fixed entropy bonus1112. SAC forces the policy to remain as random as possible while accomplishing the task, leading to multi-modal behavior and strong robustness against model or estimation errors

* SAC has a stochastic actor (unlike PPO where it's deterministic) since the action is sampeld out of a distribution and doesn't take the max from the possible options.
* Maximum entropy reinforcement learning optimizes policies to maximize both the expected return and the expected entropy of the policy
* Maximum entropy loss is good because:
	* Encourages exploration
	* Assigns high probability for two possible actions that lead to good reward (multi modal)
