---
name: eai-paper-ingest
version: 0.1.0
description: 从论文/文章批量摄入知识到 EAI Wiki
trigger: 用户提交新素材、定期扫描 sources/、用户要求 ingest
agent_created: true
---

# EAI Paper Ingest Skill

## 用途

从论文、文章、教程等素材中提取知识，批量摄入到 Wiki 知识库。遵循 SKILL.md 定义的 Ingest 8 步流程。

## 前置条件

- 已阅读项目 SKILL.md
- 素材已注册到 sources.yml

## 操作流程

### 1. 单源摄入

```bash
# 用户说"摄入这个论文"或"ingest xbotics-embodied-guide:docs/5-sota/5.1-VLA.md"
```

1. 从 sources.yml 查找素材路径
2. 读取素材全文
3. 提取关键实体、概念、关系
4. 生成 summary 页 → `wiki/summaries/summary-<source-id>-<filename>.md`
5. 创建或更新 entity 页
6. 创建或更新 concept 页
7. 更新 comparison 页（如有对比需求）
8. 更新 index.md（新增条目）
9. 追加 log.md

### 2. 批量摄入

```bash
# 用户说"批量摄入 xbotics-embodied-guide 的所有 SOTA 综述"
```

1. 从 sources.yml 读取 source 的 mapping
2. 遍历指定子目录下所有文件
3. 对每个文件执行单源摄入流程
4. 每摄入 5 个素材做一次 index.md 批量更新
5. 最终追加 log.md

### 3. 新源首次摄入

```bash
# 用户说"接入新源 lerobot-docs"
```

1. 确认 sources/ 下有对应目录
2. 在 sources.yml 中注册新源
3. 执行批量摄入
4. 更新 index.md 素材统计

## 页面命名规范

| 类型 | 命名规则 | 示例 |
|------|---------|------|
| summary | `summary-<source-id>-<path-slug>.md` | `summary-xbotics-sota-vla.md` |
| entity | `person-<name>.md` / `system-<name>.md` / `org-<name>.md` | `person-levine-sergey.md` |
| concept | `paradigm-<name>.md` / `algo-<name>.md` / `framework-<name>.md` | `algo-diffusion-policy.md` |
| comparison | `compare-<topic>.md` | `compare-vla-approaches.md` |

## 矛盾处理

当新素材与已有 wiki 内容矛盾时：

```markdown
> [!contradiction]
> **来源A**（wiki/concepts/paradigm-vla.md）：VLA 推理速度约 6Hz
> **来源B**（新摄入论文）：优化后的 VLA 推理速度可达 15Hz
> **可能原因**：来源B 使用了量化 + chunk prediction 优化
```

## 检查清单

每次摄入后确认：
- [ ] summary 页已创建
- [ ] 相关 entity/concept 页已更新
- [ ] related 字段已双向链接
- [ ] index.md 已更新
- [ ] log.md 已追加
