# 用户自建素材

此目录存放用户个人的学习笔记、实验记录等素材。

## 目录结构

```
user-notes/
├── README.md          ← 本文件
├── experiments/       ← 实验记录
└── *.md               ← 个人笔记
```

## 添加素材

1. 将笔记文件放入此目录
2. 在 sources.yml 的 `user-notes` 条目下更新 mapping
3. 运行 Ingest 流程将笔记提炼到 wiki

## 引用格式

```yaml
sources:
  - user-notes:my-rl-notes.md
```
