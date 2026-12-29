[Lecture 10](<Notes from Lecture 10.md>) · [Table of contents](README.md)

Every wee on twitter: Robotics is solved! (haha)
Twitter is flooded with announcments.

* Recipe for perfect demo
	* Collect expert teleop examples
	* Not working?
		* Keep collecting until extrapolation becomes interpolation
	* Train/test the same day, avoid setup changes


* We need more than just "more data", we need reasoning ability to generalize![Pasted image 20261129190559](pictures/Pasted%20image%2020261129190559.png)

What's missing is physical grounding for the foundation models:
* Web data->simulated data-> real world data
* Web data-> real world data

There are many data recipes.

Videos from the internet are much better training data than Visual Question answering type of data.

Data collection interfaces are abundant

Online there is alot of human data but less robot data (teleop-follower-leader, Universal maipulation interface, gloves etc..)
![Pasted image 20261130163316](pictures/Pasted%20image%2020261130163316.png)
Egocentric videos should be leveraged by a teleop (since we have alot of data from egocenter, but it's not aligned with hardware)- open problem.

Dexterity vs. generalization
* Dexterity needs high control frequency
* But it contradicts sometimes large  foudnation models
* ![Pasted image 20261130163700](pictures/Pasted%20image%2020261130163700.png)

In general, Dexterity requires more than vision:
* Grasping objects can ruin them, harder to udnerstand if you don;t have pressure sensors
Long tail of Robot sensing:
* Scarcity - many relevant sensing modalities (touch) not available at scale
* pairing - corss modal paired data is nearly nonexistent.
* heterogeneity - sensors vary across robot embodiments, making transfer hard even when data exists.

Reason across modalities:
* Using Language!
* VLAs can use audio and tactile (input as spectrograms or other) with language as a glue
* "Grab the object that is brown and soft" prompt can teach the VLA how does a soft object looks like in the tactile modality

When and how to reason:
* Policy confidence should trigger less or more reasoning
* Certain tasks that are familiar should have less reasoning (high control frequency, less tokens)
* Should escalate slowly towards more reasoning
* Ambigous tasks need orientation from a person,
* Like the "wait" token that was added to the LLM.

Open problem:
* Introspection - how does a model know what it doesn't know.
* Generalization across many axes (objects, environment..)
* Large models are good at pattern completion while fully calibrated because the'yve seen so much data.
* In robotics, failure can happen in so many different dimensions, it's hard to get the robot to be more or less confident

Current robot models rely on imitation learning
* Policy bounded by demonstrations in the dataset.
* RL is a good way to find novel ways beyond seen behaviors data from imitation learning ,  stitces suboptimal trajectores
* Getting RL to work at scale for robotics is really high impact
![Pasted image 20261130170620](pictures/Pasted%20image%2020261130170620.png)

The data flywheel cycle
better models lead to better data
![Pasted image 20261130170744](pictures/Pasted%20image%2020261130170744.png)

This is a complicated problem
(we need to co training expert like trajectories and autonmous data like RL)
* These two different streams are very different in distribution (state spaces don;t overlap)
* And also in there temporal difference
![Pasted image 20261130170724](pictures/Pasted%20image%2020261130170724.png)

Another open problem:

![Pasted image 20261130172231](pictures/Pasted%20image%2020261130172231.png)

How do we get there?

Rapid adaptation:
In context learning - give language feedback in the middle of the action and it can understand during context

Instead of retraining the model from scratch we want the model to be able to adapt if it encounters something new, like few-shot learning.


----
Unified model for mobile manipulation (still Traditional SLAM stack)
Robots move slowly to open VLA planing and execution.

![Pasted image 20261130173318](pictures/Pasted%20image%2020261130173318.png)

---
Multimodal memories across time and space

What experiences are meaningful to store during rollout?

Mobility and multimodal maps
* VLM fusion with 3D maps

Autnomous improvelment:
* Leverage foundation model to improve policy adaptations w/o human intervention
* ![Pasted image 20261130180720](pictures/Pasted%20image%2020261130180720.png)

Adaptation via human feedback
* PALO - non parametric approach , allows general policies to adapt to long horizon tasks

Ingredients for embodied intelligence to be solved:
![Pasted image 20261130180934](pictures/Pasted%20image%2020261130180934.png)


Personal points how to do research
* It's incremental
	* Self driving cars rely on 40 years of research
* Most ideas don't become papers
* Most papers don't stand the test of time
* Most impactful ideas are often simplest because simple ideas can be scaled.
	* 