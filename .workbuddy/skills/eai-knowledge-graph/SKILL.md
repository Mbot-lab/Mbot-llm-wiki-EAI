---
name: eai-knowledge-graph
version: 0.1.0
description: 基于 Understand-Anything 的知识图谱可视化
trigger: 用户要求可视化知识结构、用户说"知识图谱"、"show me the graph"
agent_created: true
---

# EAI Knowledge Graph Skill

## 用途

将 EAI Wiki 知识库转化为交互式知识图谱，可视化概念之间的关系网络。

## 技术方案

### 方案1：Understand-Anything 集成

[Understand-Anything](https://github.com/Lum1104/Understand-Anything) 是 Claude Code 插件，可以将知识库转为交互式力导向图谱。

**使用方式**：
1. 安装 Understand-Anything 插件
2. 运行 `/understand-knowledge D:\工作\WorkBuddy\hjc\Mbot-llm-wiki-EAI`
3. 生成 `.understand-anything/knowledge-graph.json`
4. 用 `/understand-dashboard` 打开交互式图谱

**注意**：
- 该工具主要面向代码库分析，对纯 Markdown 知识库需通过 article-analyzer 代理
- 生成的图谱 JSON 可提交到 Git，让社区成员也看到

### 方案2：自建图谱（推荐备选）

当 Understand-Anything 不可用时，使用以下方案：

1. **解析 index.md**：提取所有页面条目和分类
2. **解析 frontmatter**：从每个页面的 related 字段提取关系
3. **生成 Mermaid 图**：输出 Mermaid 格式的知识图谱
4. **生成交互式 HTML**：用 D3.js 或 Cytoscape.js 渲染

**Mermaid 输出示例**：

```mermaid
graph TD
    VLA[paradigm-vla] --> OpenVLA[system-openvla]
    VLA --> DP[algo-diffusion-policy]
    VLA --> Compare[compare-vla-approaches]
    DP --> LeRobot[framework-lerobot]
    DP --> Levine[person-levine-sergey]
    Sim2Real[paradigm-sim2real] --> SimCompare[compare-sim-platforms]
    WM[paradigm-world-model] --> VLA
```

**HTML 交互式图谱**：

```html
<!-- 使用 Cytoscape.js 渲染力导向图 -->
<!-- 节点 = wiki 页面，边 = related 引用 -->
<!-- 节点颜色 = 页面类型（entity/concept/comparison/summary/task/roadmap）-->
<!-- 节点大小 = 被引用次数 -->
<!-- 支持点击跳转到 wiki 页面 -->
```

## 图谱节点设计

| 页面类型 | 颜色 | 形状 |
|---------|------|------|
| entity | 蓝色 | 圆形 |
| concept | 绿色 | 圆角矩形 |
| comparison | 橙色 | 菱形 |
| summary | 灰色 | 小圆 |
| task | 红色 | 六边形 |
| roadmap | 紫色 | 大圆角矩形 |

## 操作步骤

1. 读取 index.md 获取所有页面列表
2. 遍历 wiki/ 下所有页面的 frontmatter
3. 提取 related 字段构建邻接表
4. 生成图谱数据（JSON/Mermaid/HTML）
5. 追加 log.md

## 输出位置

- Mermaid 图：嵌入 index.md 底部
- HTML 图谱：`graph/index.html`
- Understand-Anything 数据：`.understand-anything/`
