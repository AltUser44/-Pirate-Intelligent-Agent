# CS 370 - Pirate Intelligent Agent
**Kester Nkese | Southern New Hampshire University | CS 370**

## Project Overview

This repository contains my Jupyter Notebook for the CS 370 Project Two: Pirate Intelligent Agent.
The project applies deep Q-learning to train an NPC pirate to navigate an 8×8 maze and find 
treasure before the human player.

---

## Reflection

### What code was I given? What did I create myself?

I was provided with two Python support files: `TreasureMaze.py`, which defines the maze 
environment as a NumPy matrix and handles state transitions and rewards, and `GameExperience.py`, 
which manages the experience replay buffer used during training. I was also given starter code 
in the Jupyter Notebook that included imports, the maze definition, helper functions (`show()`, 
`play_game()`, `completion_check()`), the neural network architecture (`build_model()`), and a 
`train_step()` function using TensorFlow's GradientTape. 

What I created was the core of the project: the `qtrain()` function implementing the full 
deep Q-learning training loop. This included the epsilon-greedy exploration/exploitation policy, 
the experience replay training cycle, a target network that periodically syncs with the online 
model for training stability, epsilon decay scheduling, win-rate tracking, and early stopping 
logic using `completion_check()` to ensure the agent could solve the maze from every valid 
starting position — not just one.

---

### What do computer scientists do and why does it matter?

Computer scientists design systems that solve real problems — from search algorithms that help 
people find information, to machine learning models that detect disease or power intelligent 
agents. What makes this field matter is the sheer scope of its impact: nearly every industry 
today depends on software systems built by people who can think algorithmically and translate 
complex problems into code. In this project, that meant translating a pathfinding challenge 
into a reward-driven learning problem that a neural network could solve through experience. 
Computer scientists bridge the gap between human intent and machine capability.

---

### How do I approach a problem as a computer scientist?

I start by understanding the problem constraints before writing any code — in this case, 
studying how `TreasureMaze.py` defined the state space, what rewards were possible, and what 
the termination conditions were. From there, I selected an appropriate algorithm (deep Q-learning) 
based on the problem type (sequential decision-making with delayed rewards), then implemented 
and iterated. When something didn't work — like unstable training — I applied known fixes from 
the literature (target networks, experience replay). I verified correctness not just by 
watching win rates, but by running `completion_check()` to confirm the solution was globally 
robust. This pattern — understand, design, implement, verify — applies across all of computer 
science.

---

### What are my ethical responsibilities to the end user and the organization?

In a gaming context, my primary ethical responsibility is to create an agent that provides a 
fair and engaging experience — one that is challenging but not impossibly so. If the pirate 
always wins by an unfair margin, the game stops being fun. More broadly, as AI systems become 
more capable, developers have a responsibility to ensure their agents behave predictably and 
transparently. For an organization, this means writing maintainable code with clear documentation 
so other developers can understand, audit, and modify the system. It also means being honest 
about the limitations of the model — for example, acknowledging that the agent learned to solve 
*this* maze and may not generalize to significantly different layouts without retraining.

---

*Note: GitHub Copilot (Claude Sonnet 4.6) was used to assist with code implementation 
and README drafting in this project.*
