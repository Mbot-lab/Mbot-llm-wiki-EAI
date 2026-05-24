---
type: comparison
title: "大模型选型对比：价格、能力与场景"
category: AI基础设施
tags: [大模型, API, 价格, 对比, 选型]
sources:
  - id: web-segmentfault-2026
    url: https://segmentfault.com/a/1190000047676047
    title: "2026年全网最全大模型API横评"
  - id: web-jingxialai
    url: https://www.jingxialai.com/apipricing
    title: "AI API 价格对比"
related:
  - wiki/concepts/tools-agentic-coding.md
  - tasks/challenges/task-week1-agentic-tools.md
last_updated: 2026-05-24
---

# 大模型选型对比：价格、能力与场景

> 数据截至 2026 年 5 月，来源为各厂商官方文档。正式采购前请再次核实最新定价。

---

## 一、国际模型价格与参数

| 模型 | API ID | 输入($/MTok) | 输出($/MTok) | 上下文 | 特色 |
|:-----|:-------|:-:|:-:|:-:|:-----|
| Claude Opus 4.6 | `claude-opus-4-6` | 5.00 | 25.00 | 1M | Agent 编程行业领先，128k 最大输出 |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | 3.00 | 15.00 | 1M | SWE-bench 72.7%，性价比旗舰 |
| Claude Haiku 4.5 | `claude-haiku-4-5` | 1.00 | 5.00 | 200k | 轻量快速，日常任务首选 |
| GPT-4.1 | `gpt-4.1` | 2.00 | 8.00 | 1M | 指令遵循增强，代码理解提升 |
| GPT-4.1 mini | `gpt-4.1-mini` | 0.40 | 1.60 | 1M | 轻量版，性价比不错 |
| GPT-4o | `gpt-4o` | 2.50 | 10.00 | 128k | 多模态均衡，综合能力强 |
| o3 | `o3` | 10.00 | 40.00 | 200k | 推理天花板（按思考 token 计费） |
| o4-mini | `o4-mini` | 1.10 | 4.40 | 200k | 轻量推理，比 o3 便宜 80% |
| Gemini 2.5 Pro | `gemini-2.5-pro` | 1.25 | 10.00 | 1M | Google 旗舰，多模态强 |
| Gemini 2.5 Flash | `gemini-2.5-flash` | 0.30 | 2.50 | 1M | 速度极快，批量处理首选 |
| Gemini 2.5 Flash-Lite | `gemini-2.5-flash-lite` | 0.10 | 0.40 | 1M | 最便宜的 1M 上下文模型 |

## 二、国内模型价格与参数

| 模型 | API ID | 输入($/MTok) | 输出($/MTok) | 上下文 | 特色 |
|:-----|:-------|:-:|:-:|:-:|:-----|
| DeepSeek-V3.2 | `deepseek-chat` | 0.28 | 0.42 | 128k | 缓存命中 $0.028，极低价格 |
| DeepSeek-R1 | `deepseek-reasoner` | 0.28 | 0.42 | 128k | Thinking Mode，推理链 |
| Qwen3-Max | `qwen3-max` | 0.36-1.00 | 1.43-4.01 | 262k | 中文质量优秀 |
| Qwen3.5-Plus | `qwen3.5-plus` | 0.12-0.57 | 0.69-3.44 | 1M | 长上下文，中文文档 |
| Qwen-Flash | `qwen-flash` | 0.05-0.25 | 0.40-2.00 | 1M | 极致低价，阿里云生态 |
| Kimi K2.5 | `kimi-k2.5` | — | — | 256k | Agentic Coding，中文长文本 |
| GLM-4-Flash | `glm-4-flash` | — | — | 128k | 清华系，知识问答 |

## 三、按价格分区

### 极致性价比区（输出 ≤$2.50/MTok）

| 模型 | 输入→输出 | 核心场景 |
|:-----|:---------|:---------|
| Gemini Flash-Lite | $0.10→$0.40 | 最便宜的 1M 上下文，批量推理 |
| Gemini 2.5 Flash | $0.30→$2.50 | 高并发生产环境 |
| DeepSeek-V3.2 | $0.028→$0.42 | 缓存命中极低，代码补全 |
| Qwen-Flash | $0.05→$0.40 | 中文文档，阿里云部署 |

### 均衡旗舰区（输出 $5-15/MTok）

| 模型 | 输入→输出 | 核心场景 |
|:-----|:---------|:---------|
| Claude Sonnet 4.6 | $3→$15 | 编程/Agent 最强均衡模型 |
| Gemini 2.5 Pro | $1.25→$10 | 多模态，Google 生态 |
| GPT-4.1 | $2→$8 | 指令遵循，代码增强 |

### 顶级旗舰区（输出 ≥$25/MTok）

| 模型 | 输入→输出 | 核心场景 |
|:-----|:---------|:---------|
| Claude Opus 4.6 | $5→$25 | Agent 编程最优 |
| o3 | $10→$40 | 推理天花板 |

## 四、按场景推荐

| 场景 | 推荐模型 | 理由 |
|:-----|:---------|:-----|
| Agent/自主编程 | Claude Sonnet 4.6 | SWE-bench 72.7% |
| 高并发生产 | Gemini 2.5 Flash / DeepSeek-V3.2 | 速度+成本 |
| 复杂推理 | o3 / DeepSeek-R1 | 推理链最强 |
| 超长文档 | Claude Sonnet 4.6 / Gemini Pro | 1M 窗口 |
| 国内部署/中文 | Qwen3-Max / DeepSeek-V3.2 | 低延迟+无需代理 |
| 多模态 | Gemini Pro / GPT-4o | 原生多模态 |
| 极致成本控制 | Flash-Lite / Qwen-Flash | 输入低至 $0.05 |

## 五、API 兼容性

所有国内模型均**兼容 OpenAI SDK**，只需替换 `base_url` 和 `api_key`：

| 厂商 | base_url |
|:-----|:---------|
| DeepSeek | `https://api.deepseek.com` |
| Qwen | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` |
| Kimi | `https://api.moonshot.cn/v1` |
| GLM | `https://open.bigmodel.cn/api/paas/v4/` |
