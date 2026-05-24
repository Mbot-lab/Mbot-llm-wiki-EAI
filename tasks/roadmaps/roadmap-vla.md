---
type: roadmap
name: "VLA 路线"
stage: 3
order: 1
tasks:
  - tasks/challenges/task-vla-inference.md
  - tasks/challenges/task-vla-finetuning.md
  - tasks/challenges/task-vla-deployment.md
concepts:
  - wiki/concepts/paradigm-vla.md
  - wiki/entities/system-openvla.md
  - wiki/comparisons/compare-vla-approaches.md
estimated_total_hours: 24
last_updated: 2026-05-24
---

# VLA 路线

> Stage 3 — 前沿实战，掌握视觉-语言-动作模型

## 路线概览

VLA 是具身智能最前沿的范式，将视觉感知、语言理解和动作执行统一在单一模型中。这条路线带你从 OpenVLA 推理到微调再到部署。

## 学习目标

1. 理解 VLA 架构和训练流程
2. 能用 OpenVLA 进行推理和微调
3. 了解 VLA 部署的工程挑战

## 前置知识

- 完成模仿学习路线（至少 Task 1-2）
- HuggingFace Transformers 基础
- 大语言模型概念

## 任务序列

### Task 1: OpenVLA 推理 [6h]

**目标**：部署 OpenVLA，在 Bridge V2 基准上推理

- 阅读实体页：[OpenVLA](../../wiki/entities/system-openvla.md)
- 阅读对比页：[VLA 技术路线对比](../../wiki/comparisons/compare-vla-approaches.md)
- 下载 OpenVLA 模型权重
- 在 Bridge V2 环境中推理

**验收标准**：
- [ ] 成功加载 OpenVLA 7B 模型
- [ ] 在 Bridge V2 任务上完成推理
- [ ] 记录推理速度和成功率

### Task 2: OpenVLA 微调 [10h]

**目标**：在自己的任务上微调 OpenVLA

- 准备自定义示教数据
- 使用 LoRA 微调 OpenVLA
- 对比微调前后的性能

**验收标准**：
- [ ] 成功格式化自定义数据集
- [ ] LoRA 微调完成，loss 收敛
- [ ] 微调后在目标任务上成功率提升 >30%

### Task 3: VLA 部署优化 [8h]

**目标**：优化 VLA 推理速度，适配实时控制

- 量化模型（INT4/INT8）
- 实现 chunk prediction + action caching
- 测试实时控制频率

**验收标准**：
- [ ] 量化后推理速度提升 2x+
- [ ] 控制频率达到 >10Hz
- [ ] 精度损失 <5%

## 完成后

你将具备：
- VLA 模型全流程实操能力
- 大模型微调经验
- 实时部署优化经验

**下一步**：参与 ATEC 竞赛或开源贡献
