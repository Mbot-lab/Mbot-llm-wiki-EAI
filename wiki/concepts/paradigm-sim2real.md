---
type: concept
category: paradigm
name: "Sim2Real"
tags: [simulation, transfer-learning, robotics, domain-gap]
sources:
  - xbotics-embodied-guide:docs/5-sota/5.4-Sim2Real.md
  - xbotics-embodied-guide:docs/1-embodied-overview/1.3-operation-overview.md
related:
  - wiki/concepts/paradigm-vla.md
  - wiki/concepts/framework-lerobot.md
  - wiki/comparisons/compare-sim-platforms.md
last_updated: 2026-05-24
---

# Sim2Real

## 定义

Sim2Real（Simulation to Reality）是指先在仿真环境中训练机器人策略，再将策略迁移到真实机器人的技术和方法论。核心挑战是"仿真-现实差距"（Reality Gap）。

## 为什么需要 Sim2Real

1. **数据效率**：真实机器人数据采集昂贵（人力 + 时间 + 硬件磨损）
2. **安全性**：真实环境探索可能损坏机器人或周围物体
3. **并行化**：仿真可大规模并行（GPU 集群同时运行数千环境）
4. **可控性**：仿真中可精确控制场景、扰动、边界情况

## Reality Gap 的来源

| 差距类型 | 仿真 | 现实 | 影响 |
|---------|------|------|------|
| 视觉差距 | 完美渲染 | 光照/纹理/遮挡 | 视觉策略迁移困难 |
| 物理差距 | 精确动力学 | 摩擦/形变/延迟 | 力控/接触任务失败 |
| 传感器差距 | 无噪声 | 噪声/延迟/偏移 | 状态估计偏差 |
| 动作差距 | 精确执行 | 齿隙/延迟/误差 | 动作执行偏差 |

## 主要方法

### 1. 域随机化（Domain Randomization）

在仿真中随机化视觉/物理参数，使策略对变化鲁棒：

- **视觉随机化**：纹理、光照、相机位姿
- **物理随机化**：摩擦系数、质量、关节阻尼
- **动力学随机化**：延迟、噪声、控制频率

### 2. 系统辨识（System Identification）

从真实数据估计物理参数，缩小仿真与现实的差距。

### 3. 渐进网络（Progressive Nets）

先在仿真预训练，再在真实环境微调，使用渐进式网络结构避免遗忘。

### 4. 仿真到真实蒸馏

在仿真训练教师策略，在真实环境用少量数据蒸馏学生策略。

## 当前进展

- **Isaac Gym / Isaac Lab**：GPU 加速并行仿真，支持数万环境同时训练
- **Genesis**：可微仿真器，支持梯度反传
- **Digital Twin**：高保真数字孪生，缩小渲染差距
- **NVIDIA Omniverse**：物理精确的场景渲染

## 进一步阅读

- [仿真平台对比](../comparisons/compare-sim-platforms.md) — Isaac Gym vs MuJoCo vs Genesis
- [LeRobot](../concepts/framework-lerobot.md) — 支持 Sim2Real 训练流程的框架
