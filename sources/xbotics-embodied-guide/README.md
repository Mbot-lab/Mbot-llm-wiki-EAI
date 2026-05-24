# Xbotics Embodied Guide 素材映射

此目录为 Xbotics-Embodied-Guide 仓库的素材入口。

> **注意**：原始素材位于 `../../Xbotics-Embodied-Guide/`（即 D:\工作\WorkBuddy\hjc\EAI-Leaning-Agent\Xbotics-Embodied-Guide\）
> 此目录不复制原文件，Agent 通过 sources.yml 中的 path 映射定位素材。

## 素材目录映射

| 本项目引用路径 | Xbotics 原始路径 | 内容 |
|---|---|---|
| `files/source/` | `Xbotics-Embodied-Guide/files/source/` | 35篇论文摘要/整理稿 |
| `files/foundations/` | `Xbotics-Embodied-Guide/files/foundations/` | 13篇基础教程 |
| `files/papers/` | `Xbotics-Embodied-Guide/files/papers/` | 5篇论文笔记 |
| `files/interviews/` | `Xbotics-Embodied-Guide/files/interviews/` | 4篇访谈记录 |
| `docs/1-embodied-overview/` | `Xbotics-Embodied-Guide/docs/1-embodied-overview/` | 具身智能综述 |
| `docs/2-roadmaps/` | `Xbotics-Embodied-Guide/docs/2-roadmaps/` | 10条学习路线 |
| `docs/4-classical/` | `Xbotics-Embodied-Guide/docs/4-classical/` | 经典算法 |
| `docs/5-sota/` | `Xbotics-Embodied-Guide/docs/5-sota/` | 前沿综述 |
| `docs/8-people/` | `Xbotics-Embodied-Guide/docs/8-people/` | 120位人物名录 |

## 引用格式

在 wiki 页面的 frontmatter `sources` 字段中：
```yaml
sources:
  - xbotics-embodied-guide:docs/5-sota/5.1-VLA.md
```

在正文中：
```markdown
> 来源：[VLA 综述](xbotics-embodied-guide:docs/5-sota/5.1-VLA.md)
```
