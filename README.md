# Mbot LLM Wiki — 具身智能 AI Agent 学习路线

> **AI 时代不缺知识，缺的是把知识变成判断力的能力。**

---

## 为什么做这个项目

具身智能（Embodied AI）正在从实验室走向现实。VLA 模型、人形机器人、Diffusion Policy、Sim2Real……每周都有新突破，但一个想入门的同学面对的问题不是"信息太少"，而是**信息太多、太散、太浅**。

传统的学习方式是这样的：收藏一堆 GitHub 仓库 → 星标几十篇论文 → 买了三本书 → 半年后还在第一章。问题不是你不努力，而是**没有结构、没有反馈、没有 AI 驱动的增量积累**。

我们做这个项目，核心出发点有三：

1. **AI Agent 应该替你做"簿记"，而不是替你思考** — Karpathy 的 LLM Wiki 哲学证明了一件事：让 AI 维护知识库（交叉引用、摘要提炼、矛盾标注），人类专注理解和判断，效率可以提升一个数量级
2. **任务驱动 > 被动阅读** — AI 时代不需要花太多时间记忆知识点，而是从上层理解技术框架、掌握原理、快速完成任务。每周一个核心任务，比泛读十篇论文更有价值
3. **知识库应该是活的、可协作的** — 不是一个人在 Obsidian 里自说自话，而是一群人共同构建、互相 PR、持续进化的开放知识网络

---

## 我们站在谁的肩膀上

本项目不是从零开始。我们整合了四个高质量开源知识库，形成一个**多源知识库**：

| 知识库 | 定位 | 角色 | 规模 |
|--------|------|------|------|
| [Xbotics-Embodied-Guide](https://github.com/Xbotics-Embodied-AI-club/Xbotics-Embodied-Guide) | 社区驱动的具身智能学习指南 | **核心参考** | 10 条学习路线 + 5 篇前沿综述 + 13 篇教程 + 120 位人物名录 |
| [Embodied-AI-Guide](https://github.com/tianxingchen/Embodied-AI-Guide) | 百科全书式具身智能中文知识库 | 补充扩展 | 7 大篇章（实践/认知/算法/基础设施/控制/硬件）+ RoboTwin 2.0 实践教程 |
| [Awesome-Embodied-AI](https://github.com/wadeKeith/Awesome-Embodied-AI) | 330+ 精选论文/数据集/仿真器索引 | 论文检索 | 10 大主题（感知/大脑模型/VLA/RL/安全/仿真器等） |
| [Awesome-Robotics-Manipulation](https://github.com/BaiShuanghao/Awesome-Robotics-Manipulation) | 机器人操作领域论文/基准/数据集 | 操作专题 | 全链条（抓取→灵巧操作→规划→动作建模→瓶颈→应用） |

**核心参考**是 Xbotics-Embodied-Guide，它提供了最系统的学习路线和中文素材。其余三个库分别从百科覆盖、论文索引、操作专题三个维度补充。

---

## 设计哲学：从 RAG 到 Wiki

本项目基于 [Karpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 的设计哲学，核心理念：

> **不要每次查询都临时检索片段、重新拼凑答案。而是让 AI Agent 增量式地构建和维护一个持久的 Wiki——交叉引用已经存在、矛盾已经被标注、综合分析已经反映了一切你读过的内容。**

### 传统 RAG vs LLM Wiki

| | 传统 RAG | LLM Wiki（我们的方式） |
|---|---------|---------------------|
| 知识状态 | 每次查询从零开始 | 持久积累、复合增长 |
| 交叉引用 | 不存在 | 自动建立、级联更新 |
| 矛盾处理 | 忽略或混淆 | 明确标注 `[!contradiction]` |
| 维护成本 | 人类承担 → 放弃 | AI Agent 承担 → 零负担 |
| 角色分工 | 人做一切 | 人策展 + AI 簿记 |

### 三层架构

```
┌──────────────────────────────────────────────┐
│            Layer 1 · 规则层                    │
│   SKILL.md — 告诉 Agent 如何组织 Wiki          │
│   从"聊天机器人"变为"知识库维护者"               │
├──────────────────────────────────────────────┤
│            Layer 2 · 素材层                    │
│   sources/ + sources.yml — 多源注册表          │
│   四个开源知识库 + 你的笔记 = 不可变的事实源      │
├──────────────────────────────────────────────┤
│            Layer 3 · Wiki 层                   │
│   wiki/ — Agent 全权维护的知识网络               │
│   你阅读它，Agent 编写它                        │
├──────────────────────────────────────────────┤
│            Layer 4 · 任务层                    │
│   tasks/ — 任务页 + 学习路线                    │
│   任务驱动，而非被动阅读                         │
├──────────────────────────────────────────────┤
│            Layer 5 · 协作层                    │
│   CONTRIBUTING.md + PR/Issue 模板             │
│   开放协作，知识共享                             │
└──────────────────────────────────────────────┘
```

---

## 辅助工具

### Understand-Anything — 知识图谱可视化

[Understand-Anything](https://github.com/Lum1104/Understand-Anything) 是一个 Claude Code 插件，可以将整个 Wiki 转化为交互式力导向知识图谱：

- 从 `index.md` 提取 wikilinks 和类别
- 发现隐式关系、提取实体和声明
- 生成可交互的知识图谱，辅助理解知识拓扑

> 知识库不是一维列表，而是一张网。Understand-Anything 帮你"看见"这张网的形状。

### EAI Skills — 领域增强

项目内置 4 个 EAI 专属 Skill，增强 Agent 的领域操作能力：

| Skill | 用途 |
|-------|------|
| `eai-paper-ingest` | 从论文/文章批量摄入知识到 Wiki |
| `eai-task-assign` | 根据你的水平分配任务、跟踪进度 |
| `eai-wiki-lint` | Wiki 健康巡检（矛盾/孤立/过时/缺失） |
| `eai-knowledge-graph` | 调用 Understand-Anything 生成知识图谱 |

---

## 你要做什么

### 学习循环

```
每周核心循环：

  ┌─────────────┐     ┌──────────────┐     ┌───────────────┐
  │  AI 快速阅读  │ ──→ │  核心任务实践  │ ──→ │  产出技术博客   │
  │  理解知识库   │     │  每周一个任务  │     │  沉淀你的思考   │
  └─────────────┘     └──────────────┘     └───────────────┘
         ↑                                         │
         │                                         ↓
         └─────────── 丰富知识库 ←── PR / 笔记 ←────┘
```

具体来说，你每周需要完成三件事：

### 1. 结合 AI 快速阅读和理解知识库

- 使用 AI Agent（如 WorkBuddy）阅读素材源中的内容
- Agent 会自动提炼摘要、建立交叉引用、标注矛盾
- 你需要**理解框架和原理**，不需要逐字记忆细节
- 善用 Understand-Anything 查看知识图谱，理解概念间的关系

### 2. 完成每周核心学习任务

- 每周我们会设计一个核心任务（见 [tasks/](tasks/)）
- 任务关联前置知识（概念页）和所需工具（实体页）
- 任务设计参考企业面试的思考维度，但**不着重表面知识点，而是培养你的思考和判断力**

> 例：不是"请说出 PPO 的更新公式"，而是"在 Sim2Real 场景中，为什么 PPO 往往比 SAC 更适合作为基线？你会如何设计实验验证？"

### 3. 每周产出一篇技术博客

- 结合本周知识点 + 任务实践，写一篇有深度的技术博客
- 博客不是笔记搬运，而是**你自己的思考和判断**
- 好的博客会被归档回 Wiki，成为知识库的一部分
- 同时你可以通过 PR 将新发现的知识贡献到项目中

---

## 学习路线

### 三阶段框架

| 阶段 | 主题 | 核心目标 | 关键路线 |
|------|------|---------|---------|
| **Stage 1** | 夯实基础 | 建立领域认知 + 数学/编程基础 | 3D视觉 · 深度学习基础 |
| **Stage 2** | 机器人理论与技术 | 掌握核心算法 + 框架实操 | 模仿学习 · 强化学习 · 机器人规划 |
| **Stage 3** | 具身智能前沿 | 深入 VLA · 世界模型 · Sim2Real | VLA · 世界模型 · Sim2Real · 数据飞轮 |

### 已有路线

| 路线 | 阶段 | 核心概念 | 任务数 | 预估时间 |
|------|------|---------|--------|---------|
| [模仿学习路线](tasks/roadmaps/roadmap-imitation-learning.md) | Stage 2 | BC, Diffusion Policy, LeRobot | 3 | 24h |
| [强化学习路线](tasks/roadmaps/roadmap-reinforcement-learning.md) | Stage 2 | PPO, SAC, Sim2Real | 3 | 24h |
| [VLA 路线](tasks/roadmaps/roadmap-vla.md) | Stage 3 | VLA, OpenVLA, Fine-tuning | 3 | 24h |

> 路线持续扩展中，欢迎通过 [Issue](../../issues) 提议新路线。

---

## 核心思考题

每周的任务不只是完成技术操作，更重要的是培养**思考和判断力**。以下是贯穿学习全程的核心思考维度（参考企业面试但超越表面知识）：

### 架构判断力

- "为什么 VLA 选择端到端而非模块化？什么场景下模块化可能更优？"
- "Diffusion Policy 用了去噪扩散来建模动作分布，为什么不直接用 GMM 或 VAE？"
- "世界模型在机器人中的价值是什么？和纯 RL 方法相比，什么条件下世界模型是必要的？"

### 工程决策力

- "如果给你一个双臂操作任务，你会选择 ACT 还是 Diffusion Policy？依据是什么？"
- "Sim2Real 的 Gap 在你的任务中主要来自哪里？你如何量化它？"
- "数据采集的成本很高，你会如何设计最少数据量的高效采集方案？"

### 前沿洞察力

- "VLA 模型的 Scaling Law 成立吗？更大的模型/数据一定更好吗？"
- "人形机器人的操作和固定臂操作，在算法层面的核心差异是什么？"
- "如果让你设计一个通用的家用机器人操作方案，你会选择什么技术栈？为什么？"

> 这些问题没有标准答案。你的博客就是你回答这些问题的方式。

---

## 项目结构

```
Mbot-llm-wiki-EAI/
├── SKILL.md                    ← 规则层：Agent 行为规范（6种页面类型 + 4种操作）
├── sources.yml                 ← 多源注册表：4个开源知识库 + 自建素材
├── sources/                    ← 素材文件目录（不可变的事实源）
│   ├── xbotics-embodied-guide/ ← 核心参考
│   └── user-notes/             ← 你的学习笔记
├── wiki/                       ← Wiki 核心层（Agent 全权维护）
│   ├── entities/               实体页（人物/机构/系统/平台）
│   ├── concepts/               概念页（算法/框架/范式/理论）
│   ├── comparisons/            对比页（结构化对比分析）
│   └── summaries/              摘要页（素材提炼桥梁）
├── tasks/                      ← 任务驱动层
│   ├── roadmaps/               学习路线（路线页）
│   └── challenges/             实战任务（任务页）
├── CONTRIBUTING.md             ← 社区协作规范
├── .github/                    ← Issue/PR 模板
├── .workbuddy/skills/          ← EAI 专属 Skills
├── index.md                    ← 内容目录（替代向量 RAG 的结构化索引）
└── log.md                      ← 操作日志（仅追加，记录 Wiki 演化）
```

---

## 快速开始

### 作为学习者

1. **克隆项目**：`git clone` 本仓库
2. **阅读 [index.md](index.md)**：了解知识库当前有哪些内容
3. **选择一条路线**：从 [tasks/roadmaps/](tasks/roadmaps/) 中选择适合你阶段的路线
4. **开始第一个任务**：Agent 会检查你的前置知识并给出指引
5. **每周产出**：完成任务 + 写博客 + 贡献知识库

### 作为贡献者

1. **阅读 [CONTRIBUTING.md](CONTRIBUTING.md)**：了解 4 种贡献方式
2. **选择贡献类型**：素材 / 任务 / Wiki / 路线
3. **提交 PR**：按模板提交，Agent 审查后合并

### 作为 AI Agent

1. **读取 [SKILL.md](SKILL.md)**：加载规则，从"聊天机器人"变为"知识库维护者"
2. **通过 sources.yml 发现素材**：四源注册表自动定位
3. **执行 4 种操作**：Ingest（摄入）/ Query（查询）/ Lint（巡检）/ Assign（分配任务）
4. **每次操作后更新**：index.md + log.md

---

## 四种操作：Agent 的工作方式

### Ingest — 素材摄入

新素材进入 → Agent 读取 → 提炼摘要 → 建立实体/概念页 → 级联更新 5-15 个关联页面 → 更新 index.md + log.md

> 单篇论文的摄入可能触发整条知识链路的同步——这是和 RAG 最本质的区别。

### Query — 知识查询

提问 → Agent 读 index.md 定位 → 深入读取 Wiki 页面 → 综合带引用的答案 → **好答案归档回 Wiki**

> 你的好问题不会消失在聊天记录里。有价值的对比分析、新发现的关联，都会成为 Wiki 的新页面。

### Lint — 健康巡检

定期检测：页面间矛盾 / 过时内容 / 孤立页面 / 悬空引用 / 缺失概念 / frontmatter 完整性

> 知识库和代码库一样需要"编译检查"。

### Assign — 任务分配

评估水平 → 选择路线 → 分配任务 → 检查前置知识 → 输出指引 → 跟踪完成

> AI 时代的导师不是告诉你答案，而是给你合适的挑战。

---

## FAQ

**Q：我需要什么基础？**
A：Python 基础 + 深度学习入门（了解 Transformer、Loss、Gradient Descent 的概念即可）。如果你能跑通一个 PyTorch 训练脚本，你就准备好了。

**Q：每周需要投入多少时间？**
A：建议 8-12 小时。AI Agent 帮你完成阅读提炼和知识整理，你把时间集中在理解和实践上。

**Q：技术博客写在哪里？**
A：推荐发布到个人博客/公众号/知乎专栏，同时将核心洞察通过 PR 贡献到本项目的 Wiki 中。

**Q：我可以只学不贡献吗？**
A：当然可以。但你会发现，把你的理解写出来并贡献到知识库，是检验你是否真正理解的最好方式——费曼学习法。

**Q：我不是机器人方向的，这个项目对我有用吗？**
A：本项目的核心方法论（LLM Wiki + 任务驱动 + 社区协作）适用于任何技术领域的学习。具身智能只是我们的切入点。

---

## 致谢

本项目站在以下开源项目的肩膀上：

- [Karpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — 设计哲学的源头
- [Xbotics-Embodied-Guide](https://github.com/Xbotics-Embodied-AI-club/Xbotics-Embodied-Guide) — 核心知识库
- [Embodied-AI-Guide](https://github.com/tianxingchen/Embodied-AI-Guide) — 百科全书式补充
- [Awesome-Embodied-AI](https://github.com/wadeKeith/Awesome-Embodied-AI) — 论文/数据集索引
- [Awesome-Robotics-Manipulation](https://github.com/BaiShuanghao/Awesome-Robotics-Manipulation) — 操作专题
- [Understand-Anything](https://github.com/Lum1104/Understand-Anything) — 知识图谱可视化

---

## 许可证

CC-BY-4.0（素材源保留各自原有许可证）
