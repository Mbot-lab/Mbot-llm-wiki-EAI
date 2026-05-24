# SKILL.md — EAI Learning Assistant 规则层

> 基于 Karpathy LLM Wiki 哲学，适配具身智能领域的 AI Agent 驱动知识库。
> Agent 读取此文件后，从"聊天机器人"变为"知识库维护者"。

---

## 一、项目定位

Mbot-llm-wiki-EAI 是一个 **AI Agent 驱动的具身智能增量式知识库 + 任务驱动学习平台**。

三大核心逻辑：
1. **多源知识库** — 聚合多个开源仓库/网站/PDF素材，Agent 维护互链 Wiki
2. **任务驱动学习** — 以任务为中心驱动实践，AI 时代理解框架 > 记忆知识点
3. **社区协作** — 开放 PR/Issue，鼓励更多人贡献素材、任务、概念页

---

## 二、五层架构

```
Layer 1  规则层      SKILL.md（本文件）— Agent 行为规范
Layer 2  素材层      sources/ + sources.yml — 多源注册表
Layer 3  Wiki层      wiki/ — Agent 全权维护的知识网络
Layer 4  任务层      tasks/ — 任务页 + 路线页
Layer 5  协作层      CONTRIBUTING.md + .github/ — 社区贡献规范
```

索引文件：`index.md`（内容目录）+ `log.md`（操作日志）

---

## 三、6 种页面类型

所有 wiki/ 和 tasks/ 下的页面 **必须** 使用 YAML frontmatter。

### 3.1 entity — 实体页

人物、机构、系统、平台等具体存在。

```yaml
---
type: entity
category: person | system | organization | platform
name: "Sergey Levine"
tags: [RL, robotics, VLA]
sources:
  - xbotics-embodied-guide:docs/8-people/8.1-Sergey-Levine.md
  - arxiv:2306.13593
related:
  - wiki/concepts/paradigm-vla.md
  - wiki/entities/system-openvla.md
last_updated: 2026-05-24
---
```

### 3.2 concept — 概念页

算法、框架、范式、理论等抽象知识。

```yaml
---
type: concept
category: algorithm | framework | paradigm | platform | theory
name: "Vision-Language-Action Model"
tags: [VLA, robotics, foundation-model]
sources:
  - xbotics-embodied-guide:docs/5-sota/5.1-VLA.md
related:
  - wiki/concepts/algo-diffusion-policy.md
  - wiki/entities/system-openvla.md
  - wiki/comparisons/compare-vla-approaches.md
last_updated: 2026-05-24
---
```

### 3.3 comparison — 对比页

结构化对比分析，必须包含对比表格。

```yaml
---
type: comparison
name: "VLA 技术路线对比"
entities:
  - wiki/entities/system-openvla.md
  - wiki/entities/system-rt2.md
  - wiki/entities/system-octo.md
tags: [VLA, comparison]
last_updated: 2026-05-24
---
```

### 3.4 summary — 摘要页

单个素材的摘要提炼，是 raw source → wiki 知识的桥梁。

```yaml
---
type: summary
source: xbotics-embodied-guide:docs/5-sota/5.1-VLA.md
title: "VLA 综述摘要"
ingested: 2026-05-24
related:
  - wiki/concepts/paradigm-vla.md
  - wiki/entities/system-openvla.md
last_updated: 2026-05-24
---
```

### 3.5 task — 任务页

实践任务，关联前置知识 + 验收标准。

```yaml
---
type: task
name: "用 LeRobot 训练 Pick-and-Place Agent"
roadmap: tasks/roadmaps/roadmap-imitation-learning.md
difficulty: beginner | intermediate | advanced
prerequisites:
  - wiki/concepts/algo-behavior-cloning.md
  - wiki/concepts/framework-lerobot.md
skills: [PyTorch, 数据采集, 模型训练]
estimated_hours: 8
acceptance_criteria:
  - "成功加载 ALOHA 数据集"
  - "训练 ACT 策略至收敛"
  - "在仿真环境中完成 pick-and-place"
submission: tasks/challenges/submission-template.md
last_updated: 2026-05-24
---
```

### 3.6 roadmap — 路线页

学习路线，由一组有序的任务 + 概念页构成。

```yaml
---
type: roadmap
name: "模仿学习路线"
stage: 2
order: 3
tasks:
  - tasks/challenges/task-bc-basics.md
  - tasks/challenges/task-diffusion-policy.md
  - tasks/challenges/task-lerobot-training.md
concepts:
  - wiki/concepts/algo-behavior-cloning.md
  - wiki/concepts/algo-diffusion-policy.md
  - wiki/concepts/framework-lerobot.md
estimated_total_hours: 24
last_updated: 2026-05-24
---
```

---

## 四、4 种核心操作流程

### 4.1 Ingest — 素材摄入

当新素材进入 sources/ 或用户提及新内容时触发。

```
步骤1: 读取素材全文
步骤2: 提取关键实体、概念、关系
步骤3: 生成 summary 页（wiki/summaries/）
步骤4: 创建或更新相关 entity 页
步骤5: 创建或更新相关 concept 页
步骤6: 更新 comparison 页（如有对比需求）
步骤7: 更新 index.md（新增条目）
步骤8: 追加 log.md（记录操作）
```

**级联更新规则**：
- 单个素材摄入应触发 5-15 个关联页面的更新
- 新发现的关系必须写入 `related` 字段
- 新素材与已有认知矛盾时，使用 `> [!contradiction]` 标注，不隐瞒

### 4.2 Query — 知识查询

当用户提问时触发。

```
步骤1: 读取 index.md 定位相关页面
步骤2: 深入读取相关 wiki 页面内容
步骤3: 综合生成带引用的答案
步骤4: 如果答案包含有价值的对比分析或新发现，创建新页面归档回 wiki
步骤5: 如创建了新页面，更新 index.md + log.md
```

**引用规则**：答案中每个论点必须标注来源页面，格式 `[概念名](wiki/concepts/xxx.md)`

### 4.3 Lint — 健康巡检

定期或用户要求时触发。

```
步骤1: 检查页面间矛盾（同主题不同说法）
步骤2: 检查过时内容（last_updated 超过 90 天）
步骤3: 检查孤立页面（无 inbound 链接的页面）
步骤4: 检查悬空引用（related 中引用但不存在的页面）
步骤5: 检查缺失页面（多个页面提及但未成页的概念）
步骤6: 检查 frontmatter 完整性
步骤7: 输出 Lint 报告
步骤8: 追加 log.md
```

### 4.4 Assign — 任务分配

当学员需要任务指导时触发（新增操作）。

```
步骤1: 评估学员当前水平（基于已完成的任务）
步骤2: 从 tasks/roadmaps/ 选择合适的路线
步骤3: 从路线中提取下一个未完成的 task
步骤4: 检查前置知识是否就绪
步骤5: 如前置知识缺失，先推荐 concept 页阅读
步骤6: 输出任务描述 + 验收标准 + 提示
步骤7: 学员完成后，更新 task 页状态
步骤8: 追加 log.md
```

---

## 五、素材源管理

### sources.yml 注册表

所有素材源在 `sources.yml` 中注册，Agent 通过此文件发现和定位素材。

```yaml
sources:
  - id: xbotics-embodied-guide    # 唯一标识
    type: git_repo                 # git_repo | web | pdf | local
    path: ./sources/xbotics-embodied-guide/
    description: "Xbotics 社区具身智能学习指南"
    license: CC-BY-4.0
    status: active                 # active | planned | archived
    priority: primary              # primary | secondary
    mapping:                       # 素材子目录映射
      papers: files/source/
      tutorials: files/foundations/
      interviews: files/interviews/
      docs: docs/
      roadmaps: docs/2-roadmaps/
      people: docs/8-people/
```

**引用格式**：`source_id:path/to/file`

### 新源接入流程

1. 在 sources/ 下创建子目录或符号链接
2. 在 sources.yml 中注册新源
3. 运行 Ingest 批量处理
4. 更新 index.md + log.md

---

## 六、交叉引用规范

Wiki 内链接使用相对路径：

```markdown
参见 [VLA 概念页](../concepts/paradigm-vla.md) 和 [OpenVLA 系统页](../entities/system-openvla.md)
```

所有交叉引用 **必须** 同时写入 frontmatter 的 `related` 字段，保证 Lint 可检测。

---

## 七、Skills 集成

项目在 `.workbuddy/skills/` 下维护 EAI 专属 Skills，增强 Agent 的领域操作能力。

当前已注册 Skills（详见各 SKILL.md）：

| Skill | 用途 | 触发条件 |
|-------|------|---------|
| `eai-paper-ingest` | 从论文/文章批量摄入知识 | 用户提交新素材或定期扫描 |
| `eai-task-assign` | 任务分配与进度跟踪 | 学员请求任务指导 |
| `eai-wiki-lint` | Wiki 健康巡检 | 定期或用户要求 |
| `eai-knowledge-graph` | 知识图谱可视化 | 用户要求可视化知识结构 |

Skills 可通过 WorkBuddy 的 Skill 系统加载，也可独立使用。

---

## 八、操作日志格式

```markdown
## [YYYY-MM-DD] 操作类型 | 内容摘要

- Ingest | 从 xbotics-embodied-guide 摄入 VLA 综述 → 生成 summary + 更新 5 个关联页
- Query | 回答"VLA 和 Diffusion Policy 区别" → 新建 comparison 页归档
- Lint | 发现 3 个悬空引用 + 1 个矛盾标注
- Assign | 分配"模仿学习路线"任务给学员
```

---

## 九、重要约束

1. **sources/ 下的原始素材只读不可改**，事实源头不可变
2. **wiki/ 由 Agent 全权维护**，人类不直接编辑 wiki 内容（通过 PR 间接贡献）
3. **每次操作后必须更新 index.md 和 log.md**
4. **矛盾不隐瞒**，用 `> [!contradiction]` 标注
5. **任务驱动优先**，鼓励学员通过完成任务学习，而非被动阅读
6. **新源接入必须注册到 sources.yml**，未注册的源 Agent 不读取
