# 贡献指南

感谢你对 Mbot-llm-wiki-EAI 项目的关注！这是一个 AI Agent 驱动的具身智能知识库 + 任务驱动学习平台，我们欢迎任何形式的贡献。

---

## 贡献方式

### 1. 素材贡献（Source PR）

添加新的学习素材（论文、教程、博客等）。

**流程**：
1. 在 `sources/` 下创建对应子目录（或在已有目录中添加文件）
2. 在 `sources.yml` 中注册新素材源（如果是新源）
3. 提交 PR，标题格式：`[Source] 添加 XXX 素材`

**PR 内容**：
- 素材文件或链接
- sources.yml 更新（如适用）
- 简短说明素材价值和适用范围

### 2. 任务贡献（Task PR）

添加新的学习任务或学习路线。

**流程**：
1. 在 `tasks/challenges/` 下创建任务页（遵循 task 页 frontmatter 规范）
2. 或在 `tasks/roadmaps/` 下创建路线页（遵循 roadmap 页 frontmatter 规范）
3. 确保任务关联了正确的 wiki 概念页和前置知识
4. 提交 PR，标题格式：`[Task] 添加 XXX 任务`

**PR 内容**：
- 任务页文件（含 frontmatter + 详细描述 + 验收标准）
- 如创建了新路线页，一并提供
- 标注难度和预估时间

### 3. Wiki 贡献（Wiki PR）

修正或补充已有 wiki 页面内容。

**流程**：
1. 修改 `wiki/` 下对应页面
2. 遵循页面 frontmatter 规范
3. 更新 `index.md` 中的相关信息
4. 提交 PR，标题格式：`[Wiki] 修正/补充 XXX 页面`

**注意事项**：
- 修正事实错误：直接修改，在 PR 描述中说明
- 补充新内容：添加到页面末尾，标注来源
- 发现矛盾：使用 `> [!contradiction]` 标注，不要删除已有内容

### 4. 路线贡献（Roadmap PR）

添加或修改学习路线。

**流程**：
1. 在 `tasks/roadmaps/` 下创建或修改路线页
2. 确保路线中的任务页都已存在或同时创建
3. 更新 `index.md` 中的路线部分
4. 提交 PR，标题格式：`[Roadmap] 添加/修改 XXX 路线`

---

## 页面规范

### Frontmatter 必填字段

所有 wiki/ 和 tasks/ 下的页面必须包含 YAML frontmatter：

```yaml
---
type: entity | concept | comparison | summary | task | roadmap
name: "页面标题"
tags: [tag1, tag2]
last_updated: YYYY-MM-DD
---
```

### 交叉引用规范

- 使用相对路径：`[概念名](../concepts/xxx.md)`
- 同时在 frontmatter 的 `related` 字段中记录
- 引用素材源使用 `source_id:path/to/file` 格式

---

## PR 审查流程

1. **自动检查**：frontmatter 格式、文件路径、交叉引用
2. **人工审查**：内容准确性、任务可行性、素材质量
3. **Agent 合并**：审查通过后 Agent 合并 PR 并触发 Ingest 流程

---

## Issue 模板

### 素材请求

```
### 素材名称
### 来源（URL/论文/仓库）
### 涉及的 Wiki 页面
### 为什么需要这个素材
```

### 任务请求

```
### 任务名称
### 所属路线
### 难度（beginner/intermediate/advanced）
### 前置知识
### 验收标准
```

### Bug 报告

```
### 问题页面
### 问题描述
### 期望行为
### 实际行为
```

---

## 许可证

本项目采用 CC-BY-4.0 许可证。贡献的内容将在此许可证下发布。

素材源保留各自原有许可证，在 sources.yml 中标注。
