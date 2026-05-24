---
type: concept
title: "Agentic Coding 工具生态"
category: AI基础设施
tags: [Agentic-Coding, Claude-Code, Cursor, OpenCode, WorkBuddy, Skills, 插件]
sources:
  - id: web-lushbinary-2026
    url: https://lushbinary.com/blog/opencode-vs-claude-code-vs-cursor-ai-coding-comparison/
    title: "OpenCode vs Claude Code vs Cursor 对比"
  - id: github-thematteroftime-agentic-md
    url: https://github.com/thematteroftime/agentic-md-for-dummies
    title: "agentic-md-for-dummies: 论文驱动MD框架"
  - id: bilibili-mbot-agentic
    url: https://www.bilibili.com/video/BV1dVG766Eb7/
    title: "Mbot实验室基于AI Agent工作流分享"
related:
  - wiki/comparisons/compare-llm-models.md
  - wiki/concepts/paradigm-vla.md
  - tasks/challenges/task-week1-agentic-tools.md
last_updated: 2026-05-24
---

# Agentic Coding 工具生态

> Agentic Coding 不仅仅是"AI 补全代码"，而是 AI 作为自主代理，能够规划任务、执行代码、运行测试、修复 Bug、提交变更的完整编程工作流。

---

## 一、什么是 Agentic Coding

传统 AI 编程助手（如 GitHub Copilot）做的是"补全"——你写一半，它补另一半。Agentic Coding 做的是"代理"——你描述需求，它自主规划步骤、逐个执行、遇到错误自动修复、直到任务完成。

核心差异：

| 维度 | 传统 AI 补全 | Agentic Coding |
|:-----|:-----------|:--------------|
| 交互方式 | 逐行/逐块补全 | 自然语言描述需求 |
| 工作范围 | 当前文件 | 整个项目（多文件读写） |
| 错误处理 | 无 | 自动检测、自动修复 |
| 规划能力 | 无 | 拆分子任务、排序执行 |
| 工具使用 | 无 | 调用终端、浏览器、LSP 等 |

---

## 二、主流 Agentic 编程工具对比

### 总览

| 维度 | Claude Code | Cursor | OpenCode | WorkBuddy |
|:-----|:-----------|:------|:---------|:----------|
| 价格 | $20/月(Pro) | $20/月(Pro) | 免费(BYOK) | — |
| 界面 | 终端 CLI | IDE(VS Code 分支) | 终端 TUI + 桌面 | 桌面应用 |
| 开源 | 否 | 否 | 是(MIT) | 否 |
| 模型 | 仅 Claude | 15+ 模型 | 75+ 模型 | 多模型 |
| MCP | 支持 | 支持 | 支持 | 支持 |
| 本地模型 | 不支持 | 有限 | 完整(Ollama) | — |
| 插件系统 | 无 | VS Code 生态 | 25+ 钩子 | Skill 系统 |

### 各工具定位

**Claude Code — 复杂任务之王**
- 核心优势：复杂多步推理最强，自主代理循环（计划→编辑→测试→修复）
- SWE-bench 72.7%（行业领先）
- 适合：大型重构、复杂 Bug 修复、多文件联动编辑
- 局限：仅 Anthropic 模型，无 GUI

**Cursor — IDE 体验之王**
- 核心优势：内联补全最快，可视化 Diff 审查体验最佳
- Composer 模式处理多文件变更
- 适合：日常编码、喜欢 IDE 环境、快速小改动
- 局限：非开源，请求限制

**OpenCode — 自由与成本之王**
- 核心优势：免费 + 75+ 模型可选 + 开源 + 本地模型支持
- 插件系统 25+ 生命周期钩子，可深度定制
- 适合：预算敏感、多模型策略、隐私合规、CI/CD 集成
- 局限：质量取决于所选模型

**WorkBuddy — 全流程 AI 办公**
- 集成 Skill 系统、自动化、多模态生成
- 适合：不限于编程的全流程 AI 辅助
- 本项目（Mbot EAI Camp）的推荐工具

---

## 三、Agentic Coding 实战参考

### agentic-md-for-dummies

Mbot 实验室成员开发的论文驱动分子动力学框架，是 Agentic Coding 在科研场景的典型应用：

- **四层架构**：Config(数据) → Adapter(每论文) → Platform(通用) → Infrastructure(核心)
- **AI Skill 工作流**：论文 PDF → 填写设计模板 → 生成实验配置 → 验证 → 运行
- **核心约束**：每个可观测值必须引用论文公式，缺失参数必须 `ASK USER`，Smoke 测试必须在 Production 之前
- **Git 仓库**: https://github.com/thematteroftime/agentic-md-for-dummies
- **B站分享**: https://www.bilibili.com/video/BV1dVG766Eb7/

这个项目展示了 Agentic Coding 的三个关键思想：
1. **论文驱动**：不是从代码开始，而是从论文/需求文档开始
2. **分层解耦**：AI 只维护特定层，人类控制核心层
3. **强制验证**：每一步都有自动检查点，防止 AI "自由发挥"

---

## 四、实用 Skill/插件生态

### 科研增强

| 名称 | 说明 | 安装 |
|:-----|:-----|:-----|
| DeepScientist | 本地优先 AI 科研工作室，论文复现→实验→写作全流程，ICLR 2026 | `npm i -g @researai/deepscientist` |
| Understand-Anything | 将代码库/知识库转为交互式知识图谱 | Claude Code 插件 |

### 开发增强（Claude Code Skills）

| 名称 | 说明 | 安装 |
|:-----|:-----|:-----|
| Superpowers | 20+ 开发全流程 Skill 打包（brainstorming/TDD/审查/Git） | `claude plugin install superpowers` |
| Planning with Files | 任务规划持久化到本地文件，防丢失 | `claude plugin install planning-with-files` |
| Code Review | 多 Agent 并行代码审查 | `claude plugin install code-review` |
| Ralph Loop | 强制 Claude 完成完整任务 | `claude plugin install ralph-loop` |
| Skill Creator | 创建自定义 Skill，含 eval 测试框架 | `claude plugin install skill-creator` |

### 内容生成

| 名称 | 说明 | 安装 |
|:-----|:-----|:-----|
| PPTX | 直接生成 .pptx 文件 | `claude plugin install document-skills` |
| UI UX Pro Max | 67 种 UI 风格 + 161 套配色方案 | `claude plugin install ui-ux-pro-max` |
