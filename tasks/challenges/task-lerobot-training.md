---
type: task
name: "用 LeRobot 训练 Pick-and-Place Agent"
roadmap: tasks/roadmaps/roadmap-imitation-learning.md
difficulty: intermediate
prerequisites:
  - wiki/concepts/algo-diffusion-policy.md
  - wiki/concepts/framework-lerobot.md
skills: [PyTorch, 数据采集, 模型训练]
estimated_hours: 8
acceptance_criteria:
  - "成功加载 ALOHA 数据集"
  - "训练 ACT 策略至收敛"
  - "在仿真环境中完成 pick-and-place"
submission: tasks/challenges/submission-template.md
last_updated: 2026-05-24
---

# 用 LeRobot 训练 Pick-and-Place Agent

## 任务描述

使用 HuggingFace LeRobot 框架，在 ALOHA 仿真环境中训练一个 pick-and-place 策略。这是模仿学习路线的最终任务，要求你独立完成从数据准备到模型评估的全流程。

## 前置知识

在开始之前，确保你已理解以下内容：

- [Diffusion Policy](../../wiki/concepts/algo-diffusion-policy.md) — 理解模仿学习的核心算法
- [LeRobot](../../wiki/concepts/framework-lerobot.md) — 了解框架架构和使用方法

## 步骤指引

### 1. 环境准备

```bash
conda create -n lerobot python=3.10
conda activate lerobot
pip install -e .
```

### 2. 数据准备

```python
from lerobot.common.datasets.lerobot_dataset import LeRobotDataset

dataset = LeRobotDataset("aloha_sim_transfer_cube_human")
```

### 3. 训练策略

```bash
python lerobot/scripts/train.py \
    policy=act \
    env=aloha_sim \
    wandb.enable=false
```

### 4. 评估

```bash
python lerobot/scripts/eval.py \
    -p outputs/act/checkpoint.pth
```

## 验收标准

- [ ] 成功加载 ALOHA 数据集
- [ ] 训练 ACT 策略至收敛（loss < 0.05）
- [ ] 在仿真环境中完成 pick-and-place（成功率 >80%）
- [ ] 记录训练超参数和最终指标

## 提交方式

按照 [提交模板](submission-template.md) 格式提交你的成果。

## 提示

- 如果 GPU 内存不足，尝试减少 batch_size 或使用 gradient checkpointing
- ACT 的 chunk_size 参数对性能影响很大，建议从 100 开始调试
- 训练 3000-5000 步通常足以收敛
