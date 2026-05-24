---
type: task
name: "第一周：掌握 Agentic 工具链"
roadmap: tasks/roadmaps/roadmap-vla.md
difficulty: beginner
week: 1
prerequisites: []
skills: [AI工具使用, 提示词工程, 工作流设计]
estimated_hours: 8
acceptance_criteria:
  - "至少安装并使用 2 款 Agentic 编程工具（Claude Code / Cursor / OpenCode / WorkBuddy / CodeBuddy）"
  - "完成大模型能力对比表，理解各模型适用场景和价格差异"
  - "安装至少 1 个实用 Skill/插件（如 Superpowers、DeepScientist 等）"
  - "观看实验室分享视频，理解 Agentic Coding 的核心思路"
  - "产出第一篇技术博客：记录你的工具链选择和配置过程"
submission: tasks/challenges/submission-template.md
---

# 第一周：掌握 Agentic 工具链

> **AI 时代的入门第一步不是学知识点，而是学会用 AI 工具。** 本周你将搭建自己的 Agentic 工作环境，理解各种工具的定位和差异，为后续所有学习任务打好基础。

---

## 本周目标

1. **理解 Agentic Coding 的核心思路** — AI 不只是补全代码，而是自主规划、执行、验证的编程伙伴
2. **搭建自己的工具链** — 至少熟练使用 2 款 Agentic 编程工具
3. **理解大模型生态** — 各家模型的能力、价格、适用场景，学会按需选型
4. **掌握增效插件** — 用 Skill/插件将 AI 能力扩展到科研、写作、测试等场景

---

## 任务清单

### Task 1：观看实验室分享（必做，30min）

Mbot 实验室关于 AI Agent 工作流的实战分享，帮你快速建立整体认知：

- B站视频：[Mbot实验室基于AI Agent工作流分享](https://www.bilibili.com/video/BV1dVG766Eb7/)（33min）
- 参考仓库：[agentic-md-for-dummies](https://github.com/thematteroftime/agentic-md-for-dummies) — 论文驱动的分子动力学框架，展示如何用 AI Skill 将论文转为可运行实验

**看完后思考**：这个项目的四层架构（Config → Adapter → Platform → Infrastructure）和 AI Skill 工作流，能否迁移到具身智能的学习中？

### Task 2：安装并体验 Agentic 编程工具（必做，2-3h）

从以下工具中**至少选择 2 款**安装并体验，记录使用感受：

| 工具 | 类型 | 价格 | 核心特点 | 适合谁 |
|------|------|------|---------|--------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | 终端 CLI | $20/月(Pro) / $100/月(Max) | 复杂多步推理最强，自主代理循环，SWE-bench 72.7% | 重度重构、复杂项目 |
| [Cursor](https://cursor.com/) | IDE（VS Code 分支） | $20/月(Pro) | 内联补全最快，Composer 多文件编辑，可视化 Diff 审查 | 日常编码、喜欢 IDE |
| [OpenCode](https://github.com/opencode-ai/opencode) | 终端 TUI | 免费（BYOK） | 75+ 模型可选，开源，支持本地模型，25+ 插件钩子 | 预算敏感、多模型策略 |
| [WorkBuddy](https://www.codebuddy.cn/) | 桌面应用 | — | 集成 Skill 系统、自动化、多模态生成 | 全流程 AI 办公 |
| [CodeBuddy](https://www.codebuddy.cn/) | 桌面应用 | — | WorkBuddy 的轻量版，专注代码辅助 | 轻量代码辅助 |

**体验要点**：
- 用同一个任务（如"写一个简单的 MNIST 分类器"）测试不同工具
- 对比：响应速度、代码质量、理解上下文的能力、多文件编辑体验
- 记录你最终选择哪款作为主力工具，以及为什么

### Task 3：理解大模型生态（必做，1-2h）

完成以下大模型对比表，理解各模型定位：

#### 国际模型

| 模型 | 输入价格($/MTok) | 输出价格($/MTok) | 上下文窗口 | 核心优势 |
|------|:-:|:-:|:-:|---------|
| Claude Opus 4.6 | 5.00 | 25.00 | 1M | Agent 编程最强，128k 最大输出 |
| Claude Sonnet 4.6 | 3.00 | 15.00 | 1M | 性价比旗舰，SWE-bench 72.7% |
| GPT-4.1 | 2.00 | 8.00 | 1M | 指令遵循强，代码理解增强 |
| GPT-4o | 2.50 | 10.00 | 128k | 多模态，综合均衡 |
| o3 | 10.00 | 40.00 | 200k | 推理天花板，竞赛数学级 |
| o4-mini | 1.10 | 4.40 | 200k | 轻量推理，比 o3 便宜 80% |
| Gemini 2.5 Pro | 1.25 | 10.00 | 1M | Google 旗舰，多模态强 |
| Gemini 2.5 Flash | 0.30 | 2.50 | 1M | 速度极快，批量首选 |

#### 国内模型

| 模型 | 输入价格($/MTok) | 输出价格($/MTok) | 上下文窗口 | 核心优势 |
|------|:-:|:-:|:-:|---------|
| DeepSeek-V3.2 | 0.28（缓存0.028） | 0.42 | 128k | 缓存命中极低价，FIM 补全 |
| DeepSeek-R1 | 0.28（缓存0.028） | 0.42 | 128k | 推理链，学术推理高性价比 |
| Qwen3-Max | 0.36-1.00 | 1.43-4.01 | 262k | 中文质量优秀，阿里云生态 |
| Qwen3.5-Plus | 0.12-0.57 | 0.69-3.44 | 1M | 长上下文，中文文档生成 |
| Kimi K2.5 | — | — | 256k | Agentic Coding，中文长文本 |

**思考题**：
1. 如果你只有 $20/月的预算，你会选哪个模型？为什么？
2. 做具身智能的论文复现，需要什么能力？该选哪个模型？
3. 日常写技术博客和代码注释，最经济的组合是什么？

> 详细对比数据参考：[wiki/comparisons/compare-llm-models.md](wiki/comparisons/compare-llm-models.md)

### Task 4：安装实用 Skill/插件（必做，1h）

从以下 Skill/插件中**至少选择 1 个**安装并使用：

#### 科研增强类

| 名称 | 定位 | 安装方式 | 说明 |
|------|------|---------|------|
| [DeepScientist](https://github.com/ResearAI/DeepScientist) | 本地优先的 AI 科研工作室 | `npm install -g @researai/deepscientist` | ICLR 2026 论文，支持论文复现→实验→写作全流程，内置 Claude Code / OpenCode / Codex / Kimi Code 四个 Runner |
| [Understand-Anything](https://github.com/Lum1104/Understand-Anything) | 知识图谱可视化 | Claude Code 插件 | 将代码库/知识库转为交互式力导向图谱 |

#### 开发增强类（Claude Code Skills）

| 名称 | 定位 | 安装方式 | 说明 |
|------|------|---------|------|
| [Superpowers](https://github.com/jnMetaCode/superpowers-zh) | 20+ 开发全流程 Skill 打包 | `claude plugin install superpowers` | 涵盖 brainstorming、TDD、代码审查、Git 提交等，159k+ Stars |
| Planning with Files | 任务规划持久化 | `claude plugin install planning-with-files` | 解决 Plan Mode 规划丢失，写入本地 Markdown |
| Code Review | 多 Agent 并行审查 | `claude plugin install code-review` | Anthropic 官方，并行检查逻辑/安全/风格 |
| Ralph Loop | 强制完成任务 | `claude plugin install ralph-loop` | 防止 Claude 做到一半就停 |
| Skill Creator | 创建自定义 Skill | `claude plugin install skill-creator` | Anthropic 官方元技能，含 eval 测试框架 |

#### 内容生成类

| 名称 | 定位 | 安装方式 | 说明 |
|------|------|---------|------|
| PPTX | 生成 PPT | `claude plugin install document-skills` | 直接生成 .pptx，支持母版/图表 |
| UI UX Pro Max | 67 种 UI 风格 | `claude plugin install ui-ux-pro-max` | 解决 AI 生成页面同质化问题 |

### Task 5：产出第一篇技术博客（必做，2h）

基于本周的学习体验，写一篇技术博客，建议主题（选一）：

1. **"我的 Agentic 工具链配置"** — 介绍你选择的工具组合、配置过程、踩过的坑
2. **"Claude Code vs Cursor vs OpenCode 实测"** — 用同一任务对比三款工具的代码质量、速度、体验
3. **"大模型选型指南：具身智能研究者的视角"** — 从具身智能研究需求出发，分析各模型适用场景
4. **"从 agentic-md-for-dummies 看论文驱动开发"** — 结合实验室分享，分析 AI Agent 如何改变科研工作流

---

## 参考资料汇总

### 必读

| 资料 | 说明 |
|------|------|
| [Mbot实验室AI Agent工作流分享（B站）](https://www.bilibili.com/video/BV1dVG766Eb7/) | 33min 视频，建立整体认知 |
| [agentic-md-for-dummies](https://github.com/thematteroftime/agentic-md-for-dummies) | 论文驱动 MD 框架，Agentic Coding 实战参考 |
| [OpenCode vs Claude Code vs Cursor 对比](https://lushbinary.com/blog/opencode-vs-claude-code-vs-cursor-ai-coding-comparison/) | 三大编程工具详细对比 |

### 推荐阅读

| 资料 | 说明 |
|------|------|
| [2026年大模型API横评](https://segmentfault.com/a/1190000047676047) | 8 大厂商 20+ 模型价格/能力对比 |
| [AI API 价格对比](https://www.jingxialai.com/apipricing) | 实时价格查询工具 |
| [DeepScientist](https://github.com/ResearAI/DeepScientist) | AI 科研自动化工作室（ICLR 2026） |
| [Superpowers 中文版](https://github.com/jnMetaCode/superpowers-zh) | 159k+ Stars 的开发全流程 Skill |
| [十大 Claude Code Skills](https://www.123ai.org/post/2026-04-22-top-10-claude-code-skills-superpowers-planning-ui-review-testing.html) | 精选 Skill 推荐 |

---

## 学员资料与笔记区

> 以下是供学员放置自己收集的资料和使用笔记的区域。请在本节下方追加你的内容，格式参照示例。

### 示例格式

```markdown
### [你的名字] 的笔记

**我的工具链**：Claude Code (主力) + Cursor (日常) + DeepSeek-V3 (API)

**踩坑记录**：
1. Claude Code 在 Windows 上需要 WSL2，直接用 Git Bash 会有编码问题
2. OpenCode 配置 Ollama 本地模型时，需要先 `ollama pull qwen3`

**好用的插件/技巧**：
- Superpowers 的 brainstorming 模式很好用，先让 AI 讨论方案再写代码
- DeepSeek 的缓存命中后价格极低，适合大量重复查询

**我的博客链接**：[待补充]
```

### 学员笔记

<!-- 请在下方追加你的笔记 -->

---

## 核心思考题

> 这些问题没有标准答案。重点不是"记住什么"，而是**形成自己的判断力**。

1. **架构判断力**：Claude Code 为什么在复杂任务上比 Cursor 表现好？是模型能力差异还是架构设计差异？如果未来 Claude 模型被超越，Claude Code 的架构还有优势吗？
2. **工程决策力**：你是一个 5 人团队的技术负责人，预算 $200/月，需要同时完成前端开发和后端 AI 模型集成。你会如何分配工具和模型预算？
3. **前沿洞察力**：DeepScientist 用"一个任务一个仓库"的方式管理研究过程，这和传统"一个项目一个仓库"有什么本质区别？这种模式能否迁移到具身智能的学习中？
