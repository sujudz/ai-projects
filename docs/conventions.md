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

## 收录方式

| 方式 | `source.type` | 目录内容 |
|---|---|---|
| 内嵌 | `inline` | `projects/<name>/` 里放完整源码 |
| 外部引用 | `git` | `projects/<name>/` 只放 `README.md` + `AGENTS.md`，代码在 `source.repo` |

外部引用必须固定 `ref`（commit SHA），并在 `entrypoints` 里写可直接执行的 `start_command`。
本仓库只维护「怎么跑 / 怎么改 / 边界在哪」，不复制上游代码。
