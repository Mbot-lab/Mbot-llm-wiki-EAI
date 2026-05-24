---
type: concept
category: framework
name: "LeRobot"
tags: [framework, open-source, HuggingFace, imitation-learning, robotics]
sources:
  - xbotics-embodied-guide:docs/7-real-robots/7.1-LeRobot.md
related:
  - wiki/concepts/algo-diffusion-policy.md
  - wiki/concepts/paradigm-sim2real.md
  - wiki/entities/person-levine-sergey.md
last_updated: 2026-05-24
---

# LeRobot

## 基本信息

| 属性 | 值 |
|------|-----|
| 开发团队 | HuggingFace (Remi Cadene 等) |
| 开源协议 | Apache 2.0 |
| 代码仓库 | https://github.com/huggingface/lerobot |
| 语言 | Python (PyTorch) |
| 定位 | 面向真实机器人的端到端学习框架 |

## 核心特性

LeRobot 旨在降低机器人模仿学习的门槛，提供从数据采集到模型部署的完整工具链：

1. **统一数据集格式**：兼容 ALOHA、Rhyme、UMI 等主流数据集
2. **多种策略架构**：
   - ACT (Action Chunking with Transformers)
   - Diffusion Policy
   - TDM (Temporal Diffusion Model)
3. **硬件支持**：ALOHA、Koch v1.1、SO-100 等
4. **HuggingFace Hub 集成**：数据集和模型一键上传/下载

## 工作流

```
数据采集 → 数据预处理 → 训练策略 → 评估 → 部署到机器人
   ↑                                        ↓
   └──────── 反馈迭代 ←──────────────────────┘
```

## 技术架构

```
LeRobot/
├── lerobot/
│   ├── common/          # 通用组件（配置、日志、可视化）
│   ├── scripts/         # 训练/评估/录制脚本
│   └── policies/        # 策略实现（ACT, Diffusion Policy）
├── examples/            # 示例和教程
└── outputs/             # 训练输出
```

## 与其他框架的对比

| 维度 | LeRobot | RoboMimic | Isaac Lab |
|------|---------|-----------|-----------|
| 定位 | 真实机器人 IL | 仿真 IL | GPU 并行 RL/IL |
| 硬件支持 | ALOHA/Koch/SO-100 | 仿真为主 | 仿真 |
| 策略 | ACT, DP | BC, BC-RNN, HBC | RL + IL |
| 数据管理 | HF Hub | HDF5 | 自定义 |
| 上手难度 | 低 | 中 | 高 |

## 典型使用场景

1. **入门**：用 Koch v1.1 机械臂 + 手机摄像头采集数据 → 训练 ACT → 部署
2. **研究**：复现 Diffusion Policy 论文 → 对比不同架构
3. **竞赛**：ATEC 仿真挑战赛 pick-and-place 任务

## 进一步阅读

- [Diffusion Policy](../concepts/algo-diffusion-policy.md) — LeRobot 支持的核心策略
- [Sim2Real](../concepts/paradigm-sim2real.md) — 从仿真到真实的迁移方法
