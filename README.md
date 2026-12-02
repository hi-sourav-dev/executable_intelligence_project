# Executable Intelligence: Reinforcement Learning Meets Large Language Models

### Enabling LLM-Driven Autonomous Navigation via Reinforcement Learning

An intelligent navigation system that combines natural-language processing and Reinforcement Learning to translate human commands into actions in a simulated environment.

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [System Architecture](#system-architecture)
- [Methodology](#methodology)
- [Technologies Used](#technologies-used)
- [Features](#features)
- [Environment and Coordinates](#environment-and-coordinates)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [Training the Agent](#training-the-agent)
- [Demonstration and Results](#demonstration-and-results)
- [Future Scope](#future-scope)
- [References](#references)

## Project Overview

Executable Intelligence demonstrates a Sense-Plan-Act framework that combines Large Language Models (LLMs) and Reinforcement Learning (RL) for autonomous navigation.

The system accepts natural-language commands from users, identifies the intended destination, and provides the corresponding coordinates to a trained Reinforcement Learning agent.

The agent uses a Proximal Policy Optimization (PPO) policy to navigate a custom 10×10 grid environment and reach the target location.

The project demonstrates how high-level human instructions can be translated into low-level actions through an Artificial Neural Network (ANN).

## Problem Statement

Traditional pathfinding algorithms, such as Dijkstra's algorithm, generally rely on predefined maps and explicit search procedures.

They do not directly understand human-language commands and may require additional logic to interpret user instructions.

This project explores an alternative approach by combining language-based goal identification with a trained Reinforcement Learning agent.

The main objectives are:

- Understand human navigation instructions.
- Convert destination names into spatial coordinates.
- Learn navigation through trial and reward.
- Support different destinations using a shared navigation policy.
- Visualize the agent's movements in real time.

## System Architecture

The project follows a hybrid Sense-Plan-Act architecture.

### 1. Large Language Model Planner

The planner processes natural-language commands and identifies the intended destination.

The current implementation uses Python keyword extraction to map destination names to spatial coordinates.

### 2. Reinforcement Learning Agent

The agent uses a trained Proximal Policy Optimization model to predict navigation actions based on its current position and target coordinates.

### 3. Simulation Environment

A custom Gymnasium-based 10×10 grid environment provides the agent with observations, available actions, and reward feedback.

### 4. Graphical User Interface

A Python Tkinter dashboard allows users to enter commands, view the environment, and observe the agent's navigation.

### Architecture Flow

```text
             User Command
                  |
                  v
          Natural Language Input
                  |
                  v
            LLM Planner
         Keyword Extraction
                  |
                  v
          Target Coordinates
                  |
                  v
           PPO RL Agent
      Artificial Neural Network
                  |
                  v
          Navigation Action
      (Up / Down / Left / Right)
                  |
                  v
       Gymnasium Environment
                  |
                  v
           Reward Feedback
                  |
                  +----> Repeat until goal is reached
```

## Methodology

The system operates through a five-step execution cycle.

### Step 1: User Input

The user enters a natural-language command in the application.

Example:

"Go to the warehouse."

### Step 2: Entity Mapping

The planner extracts the destination keyword and maps it to its corresponding coordinates.

```text
Command: Go to the warehouse
Destination: Warehouse
Coordinates: [2, 8]
```

### Step 3: State Observation

The agent receives a four-dimensional observation containing its current position and the target position.

```text
[current_x, current_y, goal_x, goal_y]
```

### Step 4: Action Prediction

The trained PPO policy uses the observation to predict the next movement.

The available actions are:

- UP
- DOWN
- LEFT
- RIGHT

### Step 5: Feedback and Navigation

The agent performs the predicted action in the environment.

The environment calculates the reward and provides the updated state. The process repeats until the agent reaches the target.

The system uses reward shaping, including a Manhattan distance penalty, to encourage efficient navigation.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Large Language Models (LLMs) | Natural-language understanding concept |
| Reinforcement Learning (RL) | Learning navigation behavior |
| Proximal Policy Optimization (PPO) | Training the navigation policy |
| Artificial Neural Network (ANN) | Predicting navigation actions |
| Gymnasium | Simulation environment |
| Stable-Baselines3 | PPO implementation and model training |
| NumPy | Numerical operations and state representation |
| Tkinter | Graphical user interface |

## Features

- Natural-language command input.
- Destination keyword extraction and coordinate mapping.
- PPO-based autonomous navigation.
- Custom 10×10 grid environment.
- Dynamic destination setting.
- Reward-based learning and navigation.
- Real-time movement visualization.
- Interactive Tkinter dashboard.
- Pre-trained Reinforcement Learning model.

## Environment and Coordinates

The simulation uses a 10×10 grid with the entry gate at coordinate `[0, 0]`.

| Location | Coordinates |
|---|---|
| Entry Gate | `[0, 0]` |
| Office | `[1, 1]` |
| Warehouse | `[2, 8]` |
| Sorting Area | `[5, 5]` |
| Manager Desk | `[7, 2]` |
| Emergency Exit | `[0, 9]` |
| Charging Station | `[9, 9]` |

The agent uses its current coordinates and the destination coordinates to determine its next movement.

## Installation and Setup

### Prerequisites

- Python 3.8 or later.
- Git.
- A desktop environment that supports Tkinter.

### Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Executable-Intelligence.git
cd Executable-Intelligence
```

Replace `YOUR-USERNAME` with your GitHub username.

### Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

If you do not have a `requirements.txt` file, install the dependencies listed in your project documentation:

```bash
pip install stable-baselines3 shimmy gymnasium numpy
```

Tkinter is generally included with standard Python installations. On some Linux systems, it may need to be installed separately.

## Running the Application

Start the application using:

```bash
python main.py
```

The Tkinter dashboard will open.

Enter a navigation command in the input box and click Execute to start the navigation process.

Example commands:

- Go to the warehouse.
- Navigate to the emergency exit.
- I need to recharge at the charging station.
- Take documents to the manager desk.

## Training the Agent

The project includes a trained PPO model.

To train the agent again, execute:

```bash
python train_agent.py
```

The training process saves the model to:

```text
assets/models/rl_model_v1.zip
```

The trained model can then be loaded by the application for navigation.

## Demonstration and Results

The project demonstrates successful navigation for the following test cases.

| Test Case | Expected Destination | Result |
|---|---|---|
| Go to the warehouse | `[2, 8]` | Success |
| Navigate to the emergency exit | `[0, 9]` | Success |
| The battery is low, find the charging station | `[9, 9]` | Success |
| Take documents to the manager desk | `[7, 2]` | Success |

The test cases demonstrate that the system can identify destination keywords from different natural-language commands and use the trained navigation policy to reach the corresponding locations.

## Future Scope

### Dynamic Obstacle Avoidance

Introduce moving obstacles and obstacle sensors to improve navigation in changing environments.

### Live Large Language Model API Integration

Integrate a live Large Language Model API to support more complex semantic understanding and destination selection.

### Online and Continuous Learning

Allow the agent to improve its navigation policy through additional experience after deployment.

### Multi-Agent Coordination

Extend the system to support multiple agents navigating the same environment while avoiding collisions.

### 3D and Continuous Environments

Expand the current grid-based simulation into continuous and three-dimensional environments for more advanced navigation tasks.

### Conversational Task Planning

Support multi-turn conversations in which the system can ask clarifying questions when a command is ambiguous.

## References

1. Schulman, J. et al. (2017). *Proximal Policy Optimization Algorithms.*
2. Farama Foundation (2023). *Gymnasium: An Open-Source Python Library for Reinforcement Learning.*
3. Vaswani, A. et al. (2017). *Attention Is All You Need.*
4. Ahn, M. et al. (2022). *Do As I Can, Not As I Say: Grounding Language in Robotic Affordances.*

---

**Project Title:** Executable Intelligence

