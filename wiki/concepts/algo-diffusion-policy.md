---
type: concept
category: algorithm
name: "Diffusion Policy"
tags: [diffusion, imitation-learning, robotics, policy-learning]
sources:
  - xbotics-embodied-guide:docs/5-sota/5.2-Diffusion-Policy.md
related:
  - wiki/concepts/paradigm-vla.md
  - wiki/concepts/framework-lerobot.md
  - wiki/entities/person-levine-sergey.md
last_updated: 2026-05-24
---

# Diffusion Policy

## 定义

Diffusion Policy 是一种将去噪扩散概率模型（DDPM）应用于机器人策略学习的方法。核心思想：将机器人动作序列生成建模为一个去噪扩散过程，从高斯噪声逐步去噪生成连贯的动作序列。

## 核心创新

传统行为克隆（BC）用高斯分布或 GMM 建模动作分布，难以表达多模态动作。Diffusion Policy 用扩散模型天然支持多模态动作分布：

```
BC:  观测 → 策略网络 → μ, σ → 采样 → 动作（单模态/GMM）
DP:  噪声动作 → 去噪网络 × N步 → 干净动作（多模态，隐式）
```

## 两种架构

### CNN-based（DDPM）

```
观测图像 → CNN 编码 → 条件特征
                          ↓
噪声动作序列 → 1D U-Net → 去噪动作（重复 N 步）
```

- 适合固定长度动作序列
- 训练稳定，推理较慢（需多步去噪）

### Transformer-based（DDIM）

```
观测 tokens + 噪声动作 tokens → Transformer → 去噪动作（单步或少步）
```

- 支持变长动作序列
- DDIM 加速推理（1-10 步）

## 关键结果

| 基准 | Diffusion Policy | 最佳传统方法 | 提升 |
|------|-----------------|------------|------|
| Push-T | 97.5% | 72.5% | +25% |
| Kitchen | 77.3% | 56.0% | +21% |
| Block Pushing | 92.0% | 65.0% | +27% |
| ALOHA Sim | 95.2% | 78.5% | +16.7% |

## 为什么有效

1. **多模态表达**：扩散模型天然表达多模态分布，适配演示中的多样策略
2. **动作序列一致性**：去噪过程保证生成动作的时间连贯性
3. **训练稳定性**：避免 GAN 的模式坍塌和 VAE 的后验坍塌
4. **灵活条件化**：视觉/语言条件化通过 classifier-free guidance 注入

## 局限性

- **推理速度**：多步去噪导致延迟（~100ms/step × N步）
- **实时性**：需要 chunk prediction + action caching 应对实时需求
- **数据效率**：比 BC 需要更多示教数据
- **泛化能力**：对未见场景泛化有限，不如大模型 VLA

## 与 VLA 的关系

Diffusion Policy 和 VLA 不是对立关系，而是互补：
- Diffusion Policy 是**动作生成机制**，VLA 是**端到端范式**
- π₀ (Physical Intelligence) 已经将 diffusion/flow matching 作为 VLA 的动作解码器
- 未来趋势：VLA 架构 + Diffusion Policy 动作头

## 进一步阅读

- [VLA 范式](../concepts/paradigm-vla.md) — 端到端机器人学习范式
- [LeRobot](../concepts/framework-lerobot.md) — 集成 Diffusion Policy 的开源框架
- [Sergey Levine](../entities/person-levine-sergey.md) — Diffusion Policy 核心作者
