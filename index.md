# EAI Learning Assistant — 内容目录

> 基于 Karpathy LLM Wiki 哲学的具身智能知识库索引
> 此文件替代向量 RAG，Agent 通过此文件快速定位相关页面

---

## Entities（实体页）

| 页面 | 类别 | 简介 | 关联概念 |
|------|------|------|---------|
| [OpenVLA](wiki/entities/system-openvla.md) | system | 开源视觉-语言-动作模型 | VLA, Diffusion Policy |
| [Sergey Levine](wiki/entities/person-levine-sergey.md) | person | 机器人学习领域核心研究者 | VLA, RL, Diffusion Policy |

## Concepts（概念页）

| 页面 | 类别 | 简介 | 关联实体 |
|------|------|------|---------|
| [VLA 范式](wiki/concepts/paradigm-vla.md) | paradigm | 视觉-语言-动作模型范式 | OpenVLA, RT-2 |
| [Diffusion Policy](wiki/concepts/algo-diffusion-policy.md) | algorithm | 基于扩散的策略学习算法 | OpenVLA, DP3 |
| [Sim2Real](wiki/concepts/paradigm-sim2real.md) | paradigm | 仿真到现实迁移范式 | Isaac Gym, Genesis |
| [世界模型](wiki/concepts/paradigm-world-model.md) | paradigm | 机器人世界模型范式 | Dreamer, UniSim |
| [LeRobot](wiki/concepts/framework-lerobot.md) | framework | HuggingFace 机器人学习框架 | ACT, Diffusion Policy |
| [Agentic Coding 工具生态](wiki/concepts/tools-agentic-coding.md) | tools | AI Agent 驱动的编程工具与插件生态 | Claude Code, Cursor, DeepScientist |

## Comparisons（对比页）

| 页面 | 对比主题 | 涉及实体 |
|------|---------|---------|
| [VLA 技术路线对比](wiki/comparisons/compare-vla-approaches.md) | OpenVLA vs RT-2 vs Octo | OpenVLA, RT-2, Octo |
| [仿真平台对比](wiki/comparisons/compare-sim-platforms.md) | Isaac Gym vs MuJoCo vs Genesis | Isaac Gym, MuJoCo, Genesis |
| [大模型选型对比](wiki/comparisons/compare-llm-models.md) | 国际/国内模型价格与能力 | Claude, GPT, DeepSeek, Qwen |

## Summaries（摘要页）

| 页面 | 素材来源 | 摄入日期 |
|------|---------|---------|
| （待 Ingest 后填充） | | |

## Tasks（任务页）

| 页面 | 所属路线 | 难度 | 前置知识 |
|------|---------|------|---------|
| [第一周：掌握 Agentic 工具链](tasks/challenges/task-week1-agentic-tools.md) | Week 1 | beginner | 无 |

## Roadmaps（路线页）

| 页面 | 阶段 | 包含任务数 | 核心概念 |
|------|------|-----------|---------|
| [模仿学习路线](tasks/roadmaps/roadmap-imitation-learning.md) | Stage 2 | 3 | BC, Diffusion Policy, LeRobot |
| [强化学习路线](tasks/roadmaps/roadmap-reinforcement-learning.md) | Stage 2 | 3 | PPO, SAC, Sim2Real |
| [VLA 路线](tasks/roadmaps/roadmap-vla.md) | Stage 3 | 3 | VLA, OpenVLA, Fine-tuning |

---

## 素材源统计

| 源 ID | 类型 | 状态 | 已摄入 | 待摄入 |
|-------|------|------|--------|--------|
| xbotics-embodied-guide | git_repo | active | 0 | 283 |
| user-notes | local | active | 0 | - |
| lerobot-docs | git_repo | planned | 0 | - |
| arxiv-robotics | web | planned | 0 | - |

---

*最后更新：2026-05-24 | 页面总数：11 | 素材源：5（2 active, 3 planned）*

## 项目文档

| 文档 | 说明 |
|------|------|
| [如何参与 Mbot 具身共学营](HOW-TO-JOIN.md) | 新成员参与指南：获取资料 → 任务驱动学习 → 交流投稿 |
