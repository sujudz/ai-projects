# 微企看板 · Kanban

> **收录类型**：外部仓库引用（`source.type = git`）
> **上游仓库**：<https://gitee.com/suju/ai-kanban.git>
> **当前 HEAD**：`aadd2fc` · `feat: 导入微企看板（FastAPI + SQLAlchemy + Minia 前端）`

面向 5–50 人小微企业的轻量任务看板：**看板 + 任务 + 成员权限 + 到期提醒 + 操作审计**，
Python 3.13 + FastAPI + SQLAlchemy 2 单体单进程，前端是改过的 Minia（Tailwind Admin）静态页，
一条 `docker compose up -d` 就能上线，数据全在自己机器上。

**为什么它是这个合集里第二个项目**：第一个项目 work2e-nas 是「重运维型」骨架（磁盘、Samba、系统调用），
这个是**纯业务型**骨架的另一端——它把「一个能给客户交付的内部管理系统」里最耗时间的部分全定死了：
JWT 双令牌 + CSRF、角色/权限/数据范围三件套、审计日志、定时提醒、备份、演示数据生成、46 个测试。
AI 拿到它，不是「从零写一个后台」，而是「在一个已经通过安全自检的骨架上加业务模块」。

---

## 一、界面预览

下面六张图取自真实运行环境（本地 8011 端口，演示数据由 `python -m app.cli demo` 生成）。
概览 / 看板 / 任务三张用**部门主管王芳**的账号拍摄，可以直接看到「只能看到本部门数据」的效果；
成员 / 角色 / 审计三张用**企业所有者**账号拍摄。

| 概览首页：进行中 / 我的待办 / 已逾期 / 24h 内到期 + 最近动态 | 看板：四列拖拽，卡片带优先级与到期日 |
|---|---|
| ![](screenshots/01-overview.jpg) | ![](screenshots/02-board.jpg) |
| **任务列表**：关键词 / 看板 / 负责人 / 优先级 / 截止情况多条件筛选 | **成员管理**：部门 / 角色 / 状态 / 最近登录 |
| ![](screenshots/03-tasks.jpg) | ![](screenshots/04-users.jpg) |
| **角色与权限**：5 个内置角色 + 26 项权限勾选 | **审计日志**：谁在什么时候改了什么，可导 CSV |
| ![](screenshots/05-roles.jpg) | ![](screenshots/06-audit.jpg) |

---

## 二、它提供什么样的骨架

| 你已经不用再决定的事 | 项目里的现成实现 |
|---|---|
| 登录与会话怎么做 | JWT 双令牌（access 30min / refresh 14d）+ HttpOnly Cookie + CSRF 双提交 + 空闲超时 |
| 密码怎么存 | Argon2id（OWASP 参数）+ 密码策略 + 失败锁定 + 登录限流 |
| 权限怎么设计 | 26 个权限码（`<资源>.<动作>`）+ 5 个内置角色 + 3 档数据范围（own / dept / all），**服务端强制校验** |
| 组织架构怎么建模 | 部门树 + 用户归属，`/users/options` 已给下拉框用的精简接口 |
| 数据表怎么分 | 18 张表：组织与权限 5 + 认证 2 + 看板含列 3 + 任务 4 + 通知 2 + 审计/设置 2，按域拆在同一个 `models.py` |
| 接口格式怎么统一 | 全部 `/api/*`，分页统一 `{items,total,page,page_size}`，校验错误转中文短提示，异常兜底不泄露栈 |
| 定时任务放哪 | APScheduler `BackgroundScheduler` 随进程启停，**不需要 Celery / Redis**（临期提醒 + 自动备份） |
| 通知怎么发 | 站内信 + 可选 SMTP + 通知渠道表（企业微信/钉钉机器人可扩展），`notify.py` 统一入口 |
| 审计怎么做 | `audit_logs` 表 + 写操作里调 `audit.record()` + 页面筛选 + CSV 导出 |
| 演示数据怎么造 | `python -m app.cli demo` 一键生成 4 部门 / 9 人 / 4 看板 / 49 任务（含 17 条子任务），封面图 Pillow 本地画，不触网 |
| 怎么备份 | SQLite 在线快照到 `data/backups/`，可配保留天数，也可 `scripts/backup.sh` 手动触发 |
| 测试怎么起手 | 46 个 pytest（认证 / 权限 / 安全 / 任务），`conftest.py` 已备好临时库与登录客户端 |

---

## 三、目录地图（真实路径，克隆后即如此）

```
ai-kanban/
├── backend/
│   ├── app/
│   │   ├── main.py             # FastAPI 入口：中间件、路由挂载、静态资源托管
│   │   ├── config.py           # 全部配置项（pydantic-settings，从 .env 读）
│   │   ├── database.py         # engine / session / init_db / session_scope
│   │   ├── models.py           # 18 张表
│   │   ├── schemas.py          # Pydantic 出入参模型
│   │   ├── security.py         # Argon2 / JWT / CSRF / 限流 / 密码策略
│   │   ├── deps.py             # 当前用户、权限校验、客户端 IP、CSRF 依赖
│   │   ├── permissions.py      # ★ 权限目录 + 5 个内置角色定义
│   │   ├── audit.py            # 审计写入
│   │   ├── notify.py           # 站内信 / SMTP 统一发送
│   │   ├── scheduler.py        # 临期提醒 + 定时备份
│   │   ├── backup.py           # SQLite 快照与清理
│   │   ├── demo.py             # ★ 演示数据生成器（含本地画封面图）
│   │   ├── seed.py             # 首次启动：权限/角色/初始管理员
│   │   ├── cli.py              # 运维命令（见「六、快速开始」）
│   │   └── routers/            # ★ 一域一文件：auth / users / boards / tasks / notifications / admin
│   ├── tests/                  # 46 个 pytest
│   ├── requirements.txt
│   └── pytest.ini
├── frontend/
│   ├── src/                    # Minia 模板源（82 个 html + assets）
│   └── dist/                   # 构建产物，FastAPI 直接 StaticFiles 托管（不入库）
├── docs/
│   ├── 产品介绍.md             # 对外商务沟通用
│   └── 安装指南.md             # ★ 写给 AI 的安装指南，每步带验收命令
├── scripts/
│   ├── dev.sh                  # 构建前端 + venv + 起后端
│   └── backup.sh               # 手动备份
├── Dockerfile                  # 两阶段：node 构建前端 → python 运行
├── docker-compose.yml          # 一条命令起服务 + 健康检查 + 数据卷
└── .env.example                # 全部配置项与注释（含局域网/HTTPS 两种范式）
```

---

## 四、API 路由一览

前缀全部在 `/api` 下（`main.py` 统一挂载），除 `/api/health` 与 `/api/auth/login` 外均需登录。

| 前缀 | 文件 | 说明 |
|---|---|---|
| `/api/auth` | `routers/auth.py` | 登录 / 刷新 / 登出 / 登出全部 / 当前用户 / 改密码 |
| `/api/users` `/api/departments` `/api/roles` `/api/permissions` | `routers/users.py` | 组织与权限管理、重置密码、解锁、用户下拉选项 |
| `/api/boards` | `routers/boards.py` | 看板 CRUD、成员增删、列 CRUD |
| `/api/tasks` `/api/attachments` | `routers/tasks.py` | 任务 CRUD、移动（拖拽）、评论、活动流、附件上传下载 |
| `/api/notifications` `/api/notification-channels` | `routers/notifications.py` | 站内信、未读数、渠道配置与测试发送 |
| `/api/audit-logs` `/api/dashboard/summary` `/api/admin/*` `/api/health` | `routers/admin.py` | 审计查询与导出、首页统计、系统设置、备份、健康检查 |
| `/` | `main.py` | `frontend/dist` 静态托管，`html=True`（去掉就是纯 API 服务） |
| `/api/docs` | — | Swagger UI（FastAPI 自带） |

---

## 五、三个典型扩展点

**1）加一张业务表 + 一组接口**
`models.py` 加 ORM 类（记得 `Mapped[...]` 注解）→ `schemas.py` 加出入参 → `routers/<domain>.py` 新建
`APIRouter(prefix="/api/<domain>")` → `main.py` 里 `app.include_router(...)`。
`init_db()` 走 `create_all()`，新表启动即建；**给已有表加列必须自己写迁移**（项目没有 Alembic）。

**2）加一个权限点**
`permissions.py` 的 `PERMISSIONS` 列表追加 `Permission("xxx.yyy", "中文名", "分组")`，
再把码加进需要的 `ROLE_DEFS[*].permissions`。接口里用 `require_perm("xxx.yyy")` 依赖即可；
前端 `KB.applyPermissions()` 会自动隐藏没有权限的按钮（**只是体验，服务端才是边界**）。

**3）换通知渠道（如企业微信机器人）**
`notify.py` 里按 `channel.type` 分派；`notification_channels` 表已有 `type/config/is_enabled` 字段，
`POST /api/notification-channels/{id}/test` 可自测。加类型不用改表结构。

---

## 六、快速开始

```bash
# 1) 配置
cp .env.example .env && chmod 600 .env
# 必改 3 项：SECRET_KEY（生成命令见 .env 注释）、ALLOWED_HOSTS（含局域网 IP）、COOKIE_SECURE（内网 HTTP 必须 false）

# 2) 启动（推荐 Docker）
docker compose up -d && docker compose logs -f app

# 或源码运行
./scripts/dev.sh          # 自动装依赖 + 构建前端 + 起 uvicorn（含 --reload）

# 3) 验证
curl -fsS http://127.0.0.1:8000/api/health     # {"status":"ok",...}
# 浏览器打开 http://<本机IP>:8000/login.html

# 4) 初始管理员密码
docker compose logs app | grep -A3 "初始密码"   # 只在首次启动打印一次
# 忘了就重置：
docker compose exec app python -m app.cli reset-password admin

# 5) 造演示数据（给客户看之前先跑这个）
docker compose exec app python -m app.cli demo
docker compose exec app python -m app.cli list-users
```

完整步骤（端口占用、局域网 Host 白名单、HTTPS 生产模式、故障排查表、运维命令表、安装后自检清单）
见上游 `docs/安装指南.md`——那份是写给 AI Agent 执行的，每步都有验收命令。

---

## 七、必须知道的硬约束

| 约束 | 原因 |
|---|---|
| **容器内固定 8000**，改端口只能改 `docker-compose.yml` 的 `ports:` 并 `up -d` 重建 | `restart` 不会重读端口映射；`PORT` 环境变量是被 compose 写死的 |
| **内网明文 HTTP 必须 `COOKIE_SECURE=false`** | 否则浏览器不回传 Cookie，表现为「登录成功又跳回登录页」 |
| **`ALLOWED_HOSTS` 必须含访问用的 IP / 域名** | `TrustedHostMiddleware` 会直接 400，启动日志会点名缺失项 |
| **`ENV=production` 会强制自检**：SECRET_KEY ≥32 位、`COOKIE_SECURE=true`、不得 DEBUG、不得关 CSRF | 不满足就拒绝启动，属预期行为，不要改代码绕过 |
| **单进程单副本** | 限流计数、APScheduler 都在进程内；多副本要换 Redis 限流 + 独立调度 |
| **上传不收 SVG** | 防脚本注入（SVG 可内嵌 JS），白名单在 `routers/tasks.py` |
| **`data/` 是业务数据** | SQLite 库 + 附件 + 备份，禁止删除或覆盖 |
| **给已有表加列要手写迁移** | 项目用 `create_all()`，没有 Alembic |

---

## 八、已知边界

- 没有 Alembic：表结构变更靠手工 SQL，长期维护需要自己引入迁移
- 看板拖拽是原生 JS + 自写排序（`position` 浮点），超大列表频繁插入会退化
- 统计只有首页汇总卡片，没有按人 / 按项目的时间序列报表
- 通知渠道现成实现是站内信 + SMTP；企业微信/钉钉只留了表结构与分派位
- 附件存本地磁盘，没有对象存储适配
- 前端是模板改出来的多页应用（每页一个 html + 一个 `pages/*.js`），不是 SPA

---

## 九、文档索引

| 文档 | 位置 |
|---|---|
| 产品介绍（问题 / 目标用户 / 核心功能 / 安全设计 / 成本 / FAQ） | 上游 `docs/产品介绍.md` |
| **AI 安装指南**（执行契约 + 每步验收 + 故障排查 + 运维命令） | 上游 `docs/安装指南.md` |
| 部署说明（Docker / 源码双方案） | 上游 `README.md` |
| 给 AI 的施工说明（本合集补充） | [AGENTS.md](AGENTS.md) |
