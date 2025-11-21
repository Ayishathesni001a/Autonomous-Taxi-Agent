# 🚗 Autonomous Car Driving Using Q-Learning
*A Simple Reinforcement Learning Project*

---

## 📌 Overview
This project demonstrates how a simple **autonomous car agent** can learn to navigate a grid-based world using **Q-Learning**.  
The agent learns driving behavior completely through **trial and error**, without prior knowledge.

The goal is to:
- Start from **S (Start)**
- Reach **G (Goal)**
- Avoid **obstacles (#)**
- Minimize steps and penalties

This is a beginner-friendly Reinforcement Learning project, perfect for understanding Q-learning and RL fundamentals.

---

## 🎯 Features
- Grid-world driving environment  
- Custom reward system  
- Epsilon-greedy exploration  
- Q-table based learning  
- Training + evaluation scripts  
- Simple, clean, and fully beginner-friendly implementation  

---

## 🧩 Environment
The world is a simple 2D grid:
. . . # . .
. # . . . .
S . . # . G
. . . . # .

- `S` — Start  
- `G` — Goal  
- `.` — Road  
- `#` — Obstacle  

### State Representation
Each state is the agent’s position `(row, col)`.

### Actions
| Action | Meaning |
|--------|---------|
| 0 | Up |
| 1 | Down |
| 2 | Left |
| 3 | Right |

### Reward Function
| Situation | Reward |
|-----------|--------|
| Reach Goal | +10 |
| Hit Obstacle | -10 |
| Normal Move | -1 |

---

## 🤖 Q-Learning Algorithm
The Q-value update rule:
Q(s,a) ← Q(s,a)
+ α * [reward + γ * max(Q(s'),:) - Q(s,a)]


### Hyperparameters
```python
episodes      = 5000
learning_rate = 0.1
gamma         = 0.95
epsilon       = 1.0
epsilon_min   = 0.01
epsilon_decay = 0.995

Sample output:
Path Found:
S → → → ↓ ↓ → G
Total Steps: 12
