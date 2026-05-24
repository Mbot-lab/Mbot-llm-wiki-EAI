---
name: eai-wiki-lint
version: 0.1.0
description: Wiki 健康巡检，检测矛盾、过时、孤立、悬空引用等问题
trigger: 用户要求 lint、定期巡检、用户说"检查一下 wiki"
agent_created: true
---

# EAI Wiki Lint Skill

## 用途

对 Wiki 知识库进行健康巡检，检测并报告各类问题，遵循 SKILL.md 定义的 Lint 8 步流程。

## 前置条件

- 已阅读项目 SKILL.md
- wiki/ 目录下有页面

## 巡检项

### 1. 矛盾检测

检查同一主题在不同页面中的说法是否矛盾：

- 同一实体在不同页面的描述不一致
- 同一概念的参数/数据点不同
- 互相矛盾的结论

**输出格式**：
```markdown
### ⚠️ 矛盾 #1
- **页面A** (wiki/concepts/paradigm-vla.md)：VLA 推理约 6Hz
- **页面B** (wiki/entities/system-openvla.md)：OpenVLA 推理约 3Hz
- **建议**：统一引用来源，标注测试条件差异
```

### 2. 过时检测

检查 `last_updated` 超过 90 天的页面：

```markdown
### 🕐 过时页面
| 页面 | 最后更新 | 天数 |
|------|---------|------|
| wiki/concepts/paradigm-vla.md | 2026-02-01 | 112 |
```

### 3. 孤立页面检测

检查无 inbound 链接的页面（没有任何其他页面的 related 字段指向它）：

```markdown
### 🏝️ 孤立页面
| 页面 | 建议 |
|------|------|
| wiki/summaries/summary-xxx.md | 在相关 concept 页添加 related 引用 |
```

### 4. 悬空引用检测

检查 related 字段中引用但实际不存在的页面：

```markdown
### 🔗 悬空引用
| 来源页面 | 引用目标 | 建议 |
|---------|---------|------|
| wiki/concepts/paradigm-vla.md | wiki/entities/system-rt2.md | 创建 RT-2 实体页 |
```

### 5. 缺失页面检测

检查多个页面提及但未成页的概念：

```markdown
### 📝 缺失页面
| 概念 | 被引用次数 | 建议 |
|------|-----------|------|
| Behavior Cloning | 5 | 创建 wiki/concepts/algo-behavior-cloning.md |
```

### 6. Frontmatter 完整性

检查所有页面的 frontmatter 是否完整：

```markdown
### 📋 Frontmatter 缺失
| 页面 | 缺失字段 |
|------|---------|
| wiki/xxx.md | last_updated, tags |
```

## 输出格式

```markdown
# Wiki Lint 报告

**巡检时间**：YYYY-MM-DD
**页面总数**：XX
**问题总数**：XX

| 类型 | 数量 | 严重度 |
|------|------|--------|
| 矛盾 | X | 🔴 高 |
| 过时 | X | 🟡 中 |
| 孤立 | X | 🟡 中 |
| 悬空引用 | X | 🔴 高 |
| 缺失页面 | X | 🟢 低 |
| Frontmatter 缺失 | X | 🟢 低 |

[详细问题列表]
```

## 操作步骤

1. 遍历 wiki/ 下所有 .md 文件
2. 逐项检查上述 6 类问题
3. 生成 Lint 报告
4. 追加 log.md
5. 如用户同意，自动修复 Frontmatter 缺失和简单悬空引用
