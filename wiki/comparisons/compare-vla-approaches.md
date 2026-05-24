---
type: comparison
name: "VLA 技术路线对比"
entities:
  - wiki/entities/system-openvla.md
tags: [VLA, comparison, robotics, foundation-model]
last_updated: 2026-05-24
---

# VLA 技术路线对比

## 总览

当前 VLA 模型的三大技术路线：离散动作 token、扩散/Flow Matching 动作生成、视频预测 + 动作提取。

## 核心对比

| 维度 | OpenVLA | RT-2 | Octo | π₀ | GR-2 |
|------|---------|------|------|-----|------|
| **团队** | Stanford | Google DeepMind | Berkeley | Physical Intelligence | ByteDance |
| **参数量** | 7B | 55B | 93M | 未公开 | 未公开 |
| **动作空间** | 离散 (256 bins) | 离散 (256 bins) | 连续 | 连续 (Flow) | 连续 |
| **动作生成** | LLM 自回归 | LLM 自回归 | Diffusion | Flow Matching | 视频生成 → 动作 |
| **开源** | 完全开源 | 未开源 | 完全开源 | 未开源 | 部分开源 |
| **基座** | Prismatic VLM | PaLI-X/PaLM-E | Transformer | VLM + Flow | 视频生成模型 |
| **训练数据** | Open X-Embodiment | Internet + Robot | Open X-Embodiment | 私有大数据 | 视频数据 + 机器人 |
| **语言理解** | 强（LLM backbone） | 强（PaLM-E） | 弱 | 中 | 中 |
| **推理速度** | ~6Hz | ~3Hz | ~10Hz | ~8Hz | ~5Hz |
| **精度** | 中（离散损失） | 中 | 高 | 高 | 高 |

## 技术路线分析

### 路线1：离散动作 Token（OpenVLA / RT-2）

**思路**：将连续动作量化为离散 token，复用 LLM 的自回归生成能力。

```
优势: 架构统一，语言-动作共享词表，开源生态好
劣势: 量化损失精度，自回归生成慢，长序列退化
适用: 开放指令、多任务、需要语言推理的场景
```

### 路线2：扩散/Flow Matching（Octo / π₀）

**思路**：用扩散模型或 Flow Matching 生成连续动作，保留动作精度。

```
优势: 动作精度高，多模态分布，实时性好
劣势: 语言推理弱，架构复杂，开源资源少
适用: 精密操作、高速任务、单任务优化
```

### 路线3：视频生成 + 动作提取（GR-2）

**思路**：先生成未来视频帧，再从视频中提取动作。

```
优势: 世界模型 + 策略统一，长时规划能力强
劣势: 计算成本极高，训练数据需求大
适用: 长时序复杂任务、需要规划的操控场景
```

## 选型建议

| 场景 | 推荐 | 原因 |
|------|------|------|
| 入门学习 | OpenVLA | 完全开源，文档完善 |
| 精密操控 | π₀ / Octo | 连续动作空间精度高 |
| 研究复现 | OpenVLA + Octo | 两者都开源，对比方便 |
| 长时序任务 | GR-2 | 视频预测提供隐式规划 |
| 资源受限 | Octo | 参数量最小（93M） |

## 趋势判断

1. **动作空间统一**：离散和连续的界限正在模糊（π₀ 的 Flow Matching 兼顾两者）
2. **世界模型融合**：VLA + 世界模型将是下一代架构（GR-2 已验证）
3. **开源追赶闭源**：OpenVLA/Octo 正在缩小与 RT-2/π₀ 的差距
4. **数据是瓶颈**：高质量多 embodiment 数据比模型架构更重要
