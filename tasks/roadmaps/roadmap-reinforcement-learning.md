---
type: roadmap
name: "强化学习路线"
stage: 2
order: 2
tasks:
  - tasks/challenges/task-rl-basics.md
  - tasks/challenges/task-ppo-implementation.md
  - tasks/challenges/task-sim2real-transfer.md
concepts:
  - wiki/concepts/paradigm-sim2real.md
estimated_total_hours: 28
last_updated: 2026-05-24
---

# 强化学习路线

> Stage 2 — 掌握机器人强化学习核心算法和 Sim2Real 迁移

## 路线概览

强化学习让机器人通过试错自主学习策略。这条路线从 RL 基础概念出发，到 PPO 算法实现，再到 Sim2Real 迁移实战。

## 学习目标

1. 理解 MDP、策略梯度、价值函数等 RL 核心概念
2. 掌握 PPO 算法的原理和实现
3. 学会在仿真中训练策略并迁移到现实

## 前置知识

- Python + PyTorch
- 概率论与优化基础
- 机器人学基础

## 任务序列

### Task 1: RL 基础概念 [8h]

**目标**：建立 RL 理论框架，理解核心概念

- 学习 MDP、策略、价值函数、Bellman 方程
- 实现 Tabular Q-Learning
- 在 CartPole/FrozenLake 上验证

**验收标准**：
- [ ] 用 Q-Learning 解决 CartPole
- [ ] 手动推导 Bellman 方程
- [ ] 理解 on-policy vs off-policy 区别

### Task 2: PPO 算法实现 [12h]

**目标**：实现 PPO 算法，在连续控制任务上训练

- 理解策略梯度定理
- 实现 REINFORCE → Actor-Critic → PPO
- 在 MuJoCo 环境训练 HalfCheetah/Humanoid

**验收标准**：
- [ ] 成功实现 PPO 训练循环
- [ ] 在 HalfCheetah 上达到基准分数
- [ ] 理解 clip ratio 和 GAE 的作用

### Task 3: Sim2Real 迁移 [8h]

**目标**：在仿真中训练策略并探索迁移方法

- 阅读概念页：[Sim2Real](../../wiki/concepts/paradigm-sim2real.md)
- 在 Isaac Gym 中训练机械臂任务
- 实现域随机化
- 分析迁移成功率

**验收标准**：
- [ ] 在仿真中训练策略至收敛
- [ ] 实现至少 3 种域随机化参数
- [ ] 分析 Sim2Real Gap 并提出改进方案

## 完成后

**下一步**：[VLA 路线](roadmap-vla.md)
