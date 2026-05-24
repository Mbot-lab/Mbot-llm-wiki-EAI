---
type: concept
category: paradigm
name: "世界模型"
tags: [world-model, generative-model, planning, robotics]
sources:
  - xbotics-embodied-guide:docs/1-embodied-overview/1.2-world-model.md
related:
  - wiki/concepts/paradigm-vla.md
  - wiki/concepts/paradigm-sim2real.md
last_updated: 2026-05-24
---

# 世界模型

## 定义

世界模型（World Model）是指能够预测环境未来状态的生成模型。给定当前状态和动作，世界模型预测下一状态（图像/特征/物理量），使智能体可以在"想象的"环境中进行规划。

## 核心思想

```
VLA:  [状态, 指令] → 动作（隐式规划）
世界模型: [状态, 动作] → 下一状态（显式预测）→ 基于预测规划动作
```

VLA 是"直接反应型"，世界模型是"先想后做型"。

## 发展脉络

| 时间 | 模型 | 里程碑 |
|------|------|--------|
| 2018 | World Models (Ha & Schmidhuber) | 概念提出：VAE + MDN-RNN |
| 2020 | Dreamer (Hafner) | 在潜在空间中规划，Atari/MuJoCo SOTA |
| 2022 | DreamerV2/DreamerV3 | 扩展到多域，无需超参调优 |
| 2023 | UniSim (NVIDIA) | 视频生成式世界模型 |
| 2024 | Genie (DeepMind) | 从视频学习可交互世界模型 |
| 2024 | Cosmos (NVIDIA) | 物理感知世界基础模型 |
| 2025 | GR-2 (ByteDance) | 视频生成 + 机器人动作预测统一 |

## 两大技术路线

### 1. 潜在空间世界模型

在学习的潜在空间中预测未来：

```
观测 → 编码器 → 潜在状态 → RSSM/Transformer → 预测下一潜在状态 → 规划
```

代表：Dreamer 系列

**优点**：计算高效，长时预测稳定
**缺点**：潜在空间信息损失

### 2. 像素空间世界模型

直接预测未来图像帧：

```
[当前帧, 动作] → 视频扩散模型 → 下一帧
```

代表：UniSim, Genie, Cosmos

**优点**：信息无损，可生成可视预测
**缺点**：计算量大，长时预测模糊

## 与 VLA 的关系

| 维度 | VLA | 世界模型 |
|------|-----|---------|
| 输出 | 动作 | 未来状态 |
| 规划 | 隐式 | 显式 |
| 推理速度 | 快（单次前向） | 慢（多步规划） |
| 长时任务 | 弱 | 强 |
| 可解释性 | 低 | 高（可检查预测） |

趋势：VLA + 世界模型融合（如 GR-2 先预测视频再提取动作）

## 当前挑战

1. **长时预测误差累积**：多步预测后图像模糊/偏离
2. **计算成本**：视频扩散模型推理缓慢
3. **物理一致性**：生成视频未必遵守物理定律
4. **动作条件化**：精确将动作影响注入预测困难

## 进一步阅读

- [VLA 范式](../concepts/paradigm-vla.md) — 与世界模型互补的端到端范式
- [Sim2Real](../concepts/paradigm-sim2real.md) — 仿真环境中的世界模型
