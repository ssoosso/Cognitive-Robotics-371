# Cognitive-Robotics-371
#  Autonomous Service Robot for Table Navigation 🤖 -DQN-

A Deep Reinforcement Learning-DRL- research and implementation project featuring an autonomous waiter robot that learns navigation and dynamic obstacle avoidance in a simulated restaurant environment using Webots and PyTorch.

# Project Overview
In modern service robotics, navigating dynamic indoor environments safely and efficiently is a critical challenge. This project develops a cognitive navigation system for a TurtleBot3 waiter robot. 

Using a **Deep Q-Network -DQN-** architecture, the robot processes multi-modal spatial sensor data to learn an optimal navigation policy toward target tables without prior environment mapping.

> 🔺 **Intellectual Property Notice:** Source code, Webots simulation files (`.wbt`), and pre-trained neural network weights (`.pth`) are kept private to protect academic and intellectual property. Demonstrations and architectural details are provided below.

## System Architecture & Perception Space
The cognitive engine is built around a continuous state-representation framework to bridge raw perception with control actions.

### 1. Multi-Modal Perception Vector (11-Dimensional State Space)
The robot constructs its spatial awareness using three onboard sensors:
* **LiDAR Sensor (360°):** Downsampled into **8 directional spatial sectors** to measure immediate proximity to obstacles.
* **GPS Unit:** Computes real-time Euclidean distance to the designated target table (Normalized $[0, 1]$).
* **Compass Sensor:** Measures the heading orientation relative to the target angle (Normalized $[-1, 1]$).

### 2. Action Space (Discrete Control)
The Deep Q-Network evaluates sensory vectors to select one of three primitive maneuvers:
* `Action 0`: Move Forward (Linear velocity)
* `Action 1`: Rotate Left (Angular velocity)
* `Action 2`: Rotate Right (Angular velocity)


##  Reward Function Engineering 

To guide policy convergence and mitigate sparse reward issues, a multi-component continuous reward function was formulated:
1. **Target Arrival Reward:** $+500$ upon reaching the target table radius.
2. **Collision Penalty:** $-100$ upon colliding with static obstacles or walls.
3. **Continuous Distance Progress:** Positive/negative reward based on relative distance reduction toward the target per step.
4. **Heading Alignment Reward:** Encourages orientation directly facing the goal to eliminate unnecessary rotation loops.
5. **Step Penalty:** Small negative penalty per time step to encourage shortest-path efficiency.


## Key Results & Performance Metrics

The agent was trained across **1,300 training episodes**. Policy convergence and optimal navigation stability were established around **Episode 500**.

### Quantitative Outcomes:
* **Task Success Rate:** **100%** completion rate upon policy convergence.
* **Collision Rate:** **0%** collision occurrence during evaluation phases.
* **Path Optimization:** Smooth trajectories with minimal oscillation around obstacles.


## Technical Stack & Frameworks

* **Primary Language:** Python
* **Deep Learning Framework:** PyTorch (`torch.nn`, Adam Optimizer)
* **Simulation Engine:** Webots (TurtleBot3 Platform)
* **Mathematical & Visual Analysis:** NumPy, Matplotlib


##  Authors & Academic Context
Developed as part of the **Cognitive Robotics** course requirements at **Taibah University**, College of Computer Science and Engineering.

* **Sarah Alsarraf** *
* Team Members: Leen, Rose, Rahaf



https://github.com/user-attachments/assets/4453c9bb-ab9a-46fa-9de6-08f8ea503002






