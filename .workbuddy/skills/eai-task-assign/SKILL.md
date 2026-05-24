---
name: eai-task-assign
version: 0.1.0
description: 任务分配与学习进度跟踪
trigger: 学员请求任务指导、用户说"给我一个任务"、新学员入门
agent_created: true
---

# EAI Task Assign Skill

## 用途

根据学员当前水平，从 tasks/ 中分配合适的任务，跟踪学习进度，提供前置知识推荐。

## 前置条件

- 已阅读项目 SKILL.md
- tasks/ 目录下有可分配的任务

## 操作流程

### 1. 评估学员水平

询问或推断学员水平：

```
Level 1 (beginner): 无机器人学习经验
Level 2 (intermediate): 了解 ML/DL 基础，有 PyTorch 经验
Level 3 (advanced): 有机器人学习项目经验，熟悉 RL/IL
```

### 2. 推荐路线

根据水平推荐路线页：

| 水平 | 推荐路线 | 说明 |
|------|---------|------|
| Level 1 | Stage 1 基础路线（待创建） | Python + 机器人学入门 |
| Level 2 | 模仿学习路线 → 强化学习路线 | 实操为主 |
| Level 3 | VLA 路线 → 自选研究方向 | 前沿实战 |

### 3. 分配任务

从路线中提取下一个未完成的任务：

1. 读取路线页的 tasks 列表
2. 检查每个 task 的 prerequisites
3. 找到第一个前置知识已满足的 task
4. 如前置知识缺失，先推荐 concept 页阅读
5. 输出任务描述 + 验收标准 + 提示

### 4. 跟踪进度

在学员完成任务后：

1. 检查验收标准
2. 更新任务状态
3. 推荐下一个任务
4. 追加 log.md

## 输出格式

```markdown
## 📋 你的下一个任务

**任务**：[任务名称](tasks/challenges/task-xxx.md)
**路线**：[路线名称](tasks/roadmaps/roadmap-xxx.md)
**难度**：intermediate
**预估时间**：8 小时

### 前置知识检查
- ✅ [Diffusion Policy](wiki/concepts/algo-diffusion-policy.md) — 已掌握
- ✅ [LeRobot](wiki/concepts/framework-lerobot.md) — 已掌握

### 验收标准
- [ ] 标准 1
- [ ] 标准 2
- [ ] 标准 3

### 提示
- 提示 1
- 提示 2
```

## 前置知识补全

当学员缺少前置知识时：

1. 读取缺失的 concept 页
2. 提取核心概念摘要（3-5 句话）
3. 推荐阅读顺序
4. 阅读后回到任务分配

```markdown
### ⚠️ 前置知识缺失

在开始这个任务之前，建议先了解：

1. **[Diffusion Policy](wiki/concepts/algo-diffusion-policy.md)**
   核心要点：将机器人动作生成建模为去噪扩散过程，天然支持多模态动作分布。

2. **[LeRobot](wiki/concepts/framework-lerobot.md)**
   核心要点：HuggingFace 开源框架，提供从数据采集到模型部署的完整工具链。

阅读完成后告诉我，我会为你分配任务。
```
