---
type: concept
category: paradigm
name: "Vision-Language-Action Model (VLA)"
tags: [VLA, robotics, foundation-model, multimodal]
sources:
  - xbotics-embodied-guide:docs/5-sota/5.1-VLA.md
related:
  - wiki/concepts/algo-diffusion-policy.md
  - wiki/concepts/paradigm-sim2real.md
  - wiki/entities/system-openvla.md
  - wiki/comparisons/compare-vla-approaches.md
last_updated: 2026-05-24
---

# VLA 范式

## 定义

VLA（Vision-Language-Action）是一种将视觉感知、语言理解和动作执行统一在单一模型中的机器人学习范式。模型接收图像观测和语言指令作为输入，直接输出机器人动作。

## 核心思想

传统机器人学习将感知→规划→控制分离为独立模块，每个模块单独训练。VLA 的核心创新是将三者融合为端到端模型：

```
传统: 视觉 → 感知模块 → 规划模块 → 控制模块 → 动作
VLA:  [图像 + 语言] → 统一 Transformer → 动作
```

## 发展脉络

| 时间 | 模型 | 里程碑 |
|------|------|--------|
| 2023 | RT-2 (Google) | 首个大规模 VLA，证明 LLM 可直接输出动作 |
| 2023 | RT-1-X | 跨 embodiment 泛化验证 |
| 2024 | OpenVLA (Stanford) | 首个开源 VLA 基座 |
| 2024 | Octo (Berkeley) | 通用机器人策略，支持多动作空间 |
| 2024 | π₀ (Physical Intelligence) | Flow-matching 动作生成 |
| 2025 | GR-2 (ByteDance) | 视频生成 + 动作预测统一 |

## 关键技术要素

1. **视觉编码**：ViT (SigLIP/CLIP) 提取视觉特征
2. **语言理解**：预训练 LLM backbone 提供指令理解
3. **动作解码**：
   - 离散化：将连续动作量化为 token（OpenVLA）
   - 连续化：用扩散模型/flow matching 生成动作（π₀）
4. **跨 embodiment 训练**：Open X-Embodiment 数据集上联合训练

## 与其他范式的关系

- **VLA vs 纯 IL（如 Diffusion Policy）**：VLA 引入语言理解，支持开放指令；DP 仅支持示教任务
- **VLA vs 世界模型**：VLA 直接预测动作，世界模型先预测未来状态再规划
- **VLA vs 经典规划**：VLA 端到端隐式规划，经典方法显式搜索规划空间

## 当前挑战

1. **动作精度**：离散化损失精度，高精度操作仍困难
2. **推理速度**：7B 参数模型推理 ~6Hz，实时性不足
3. **长时序任务**：缺少显式规划导致长任务失败率高
4. **数据需求**：大规模多 embodiment 数据仍然稀缺
5. **安全保证**：端到端模型缺少可解释的安全约束

## 进一步阅读

- [Diffusion Policy](../concepts/algo-diffusion-policy.md) — VLA 的动作解码替代方案
- [VLA 技术路线对比](../comparisons/compare-vla-approaches.md) — 各 VLA 模型详细对比
- [OpenVLA](../entities/system-openvla.md) — 开源 VLA 实现
