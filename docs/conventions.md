# 跨项目通用约定

## 目录

- 项目目录名：小写短横线，如 `my-project`
- 每个项目必须有：`README.md`（怎么跑）、`AGENTS.md`（给 AI 的边界说明）

## 配置

- 一律提供 `.env.example`，实际配置放 `.env`（不提交）
- 不硬编码密钥、路径、端口

## 示例数据

- 放 `seed/` 或 `fixtures/`，保证首次启动有可见内容

## 不提交

`.env`、`*.db` / `*.sqlite`、`node_modules/`、`vendor/`、`dist/`、`build/`、日志、上传文件

## 文档语言

中文文档 + 中文注释，代码标识符英文。
