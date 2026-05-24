---
type: entity
category: system
name: "OpenVLA"
tags: [VLA, open-source, robotics, foundation-model]
sources:
  - xbotics-embodied-guide:docs/5-sota/5.1-VLA.md
related:
  - wiki/concepts/paradigm-vla.md
  - wiki/concepts/algo-diffusion-policy.md
  - wiki/comparisons/compare-vla-approaches.md
last_updated: 2026-05-24
---

# OpenVLA

## 基本信息

| 属性 | 值 |
|------|-----|
| 全称 | OpenVLA: An Open-Source Vision-Language-Action Model |
| 开发团队 | Stanford + Google DeepMind |
| 开源协议 | Apache 2.0 |
| 代码仓库 | https://github.com/openvla/openvla |
| 基座模型 | Prismatic VLM (基于 LLaMA-2 7B) |
| 训练数据 | Open X-Embodiment (970k episodes) |

## 核心特性

- **开源 VLA 基座模型**：7B 参数，支持微调适配新任务
- **视觉-语言-动作统一架构**：图像 + 语言指令 → 离散动作 token
- **跨 embodiment 泛化**：在 Open X-Embodiment 多机器人数据上联合训练
- **动作离散化**：将连续动作空间量化为 256 bins，转为 token 预测

## 技术架构

```
图像 → ViT (SigLIP) → 视觉编码
                          ↓
语言指令 → LLaMA-2 → 融合解码 → 动作 token (256 bins × 7 DoF)
```

## 关键结果

- 在 WidowX Bridge V2 基准上达到 SOTA
- 微调仅需少量示教数据即可适配新任务
- 支持多机器人平台（WidowX、Franka、Google Robot 等）

## 局限性

- 动作离散化损失精度，不适合高精度操作
- 推理速度受限（~6Hz），实时性不足
- 长时序任务需要 chunk prediction 优化

## 与其他 VLA 的对比

参见 [VLA 技术路线对比](../comparisons/compare-vla-approaches.md)
