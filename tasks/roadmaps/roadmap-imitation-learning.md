---
type: roadmap
name: "模仿学习路线"
stage: 2
order: 1
tasks:
  - tasks/challenges/task-bc-basics.md
  - tasks/challenges/task-diffusion-policy.md
  - tasks/challenges/task-lerobot-training.md
concepts:
  - wiki/concepts/algo-diffusion-policy.md
  - wiki/concepts/framework-lerobot.md
estimated_total_hours: 24
last_updated: 2026-05-24
---

# 模仿学习路线

> Stage 2 — 从模仿开始，掌握机器人学习最实用的技术栈

## 路线概览

模仿学习（Imitation Learning）是机器人学习最直接的入门方式——不需要设计奖励函数，只需要人类示教数据。这条路线带你从行为克隆基础到 Diffusion Policy，最终用 LeRobot 完成真实机器人训练。

## 学习目标

1. 理解行为克隆（BC）的原理和局限
2. 掌握 Diffusion Policy 的核心思想和实现
3. 能用 LeRobot 框架完成从数据采集到部署的完整流程

## 前置知识

- Python 基础 + PyTorch 基本用法
- 机器人学基础概念（关节空间、工作空间）
- 深度学习基础（Transformer、扩散模型概念）

## 任务序列

### Task 1: 行为克隆基础 [8h]

**目标**：实现一个简单的 BC 策略，理解 IL 的基本流程

- 阅读概念页：[Diffusion Policy](../../wiki/concepts/algo-diffusion-policy.md) 中的 BC 部分
- 使用 MuJoCo 环境采集示教数据
- 训练 MLP 策略网络
- 分析 BC 的分布偏移问题

**验收标准**：
- [ ] 成功采集 50+ 条示教轨迹
- [ ] 训练 BC 策略在简单任务上达到 >70% 成功率
- [ ] 写出分布偏移问题的分析报告

### Task 2: Diffusion Policy 实现 [8h]

**目标**：理解并实现 Diffusion Policy，对比 BC 的改进

- 阅读概念页：[Diffusion Policy](../../wiki/concepts/algo-diffusion-policy.md) 完整内容
- 实现 1D U-Net 去噪网络
- 在 Push-T 或类似环境训练
- 对比 BC vs Diffusion Policy 的表现差异

**验收标准**：
- [ ] 成功实现 Diffusion Policy 训练流程
- [ ] 在多模态任务上 Diffusion Policy 显著优于 BC
- [ ] 可视化去噪过程

### Task 3: LeRobot 端到端训练 [8h]

**目标**：用 LeRobot 框架完成真实/仿真机器人训练全流程

- 阅读概念页：[LeRobot](../../wiki/concepts/framework-lerobot.md)
- 安装 LeRobot 并配置环境
- 下载 ALOHA 数据集
- 训练 ACT 策略
- 在仿真环境中评估

**验收标准**：
- [ ] 成功加载 ALOHA 数据集
- [ ] 训练 ACT 策略至收敛
- [ ] 在仿真中完成 pick-and-place 任务
- [ ] 记录训练日志和超参数

## 完成后

完成此路线后，你将具备：
- 模仿学习全流程实操能力
- Diffusion Policy 实现和调优经验
- LeRobot 框架使用经验

**下一步**：[强化学习路线](roadmap-reinforcement-learning.md) 或 [VLA 路线](roadmap-vla.md)
