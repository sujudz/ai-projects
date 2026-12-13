# AGENTS.md — 微企看板（kanban）施工说明

> 本文件是给 AI Code Agent 的**边界说明**。先读 `README.md` 了解结构，再读这里知道哪里能动手。
> 上游代码不在本目录里（见 `README.md` 的仓库地址），克隆后按上游结构理解。

---

## 0. 开工前必须确认的三件事

1. **你要改的是业务功能，还是部署/安全配置？**
   - 业务功能 → 动 `backend/app/routers/` + `models.py` + `frontend/src/` 里对应页面的 JS。
   - 部署/安全 → 只动 `.env`、`docker-compose.yml`、反代配置，**不要为了跑起来去改 `config.py` 的自检逻辑**。
2. **这个改动会不会新增写接口？**（会 → 记得在路由里加 `audit.py` 审计，写操作是审计页的数据来源）
3. **这个改动动了表结构吗？**（动 → 新表靠 `create_all()` 自动建，**给已有表加列必须自己写 ALTER 迁移**，项目没有 Alembic）

> 注：`app/demo.py` 是**演示数据生成器**（不是只读守卫），逐字读 `_ensure_*` 之前先看清它登记的 `demo.entities` 记录。

---

## 1. 绝对不能动的地方

| 位置 | 为什么 |
|---|---|
| `app/config.py` 的 `validate_runtime()` | 生产自检是安全边界：SECRET_KEY 长度、COOKIE_SECURE、DEBUG、CSRF 四项不满足就该拒绝启动 |
| `app/demo.py` 的 `seed_demo()` 与 `DEMO_SETTING_KEY` 清理逻辑 | `demo --reset` 只删它自己登记过的数据；改坏会误删真实业务数据 |
| `app/deps.py` 的 `get_current_session` / CSRF 校验 | 所有接口的认证入口，改错等于全站失守 |
| `app/security.py` 的 Argon2 参数与 JWT 校验 | 降参数容易、降完没人记得改回来 |
| 现有路由的 `prefix`（`/api/<domain>`） | 前端 `kanban-api.js` 与所有页面 JS 都硬编码了这些前缀 |
| `main.py` 末尾的 `StaticFiles` 挂载顺序 | 它在所有 `include_router` 之后，挂到 `/`；挪到前面会吞掉所有 API 路由 |
| 把 `frontend/dist/` 提交进 git | 构建产物，`.gitignore` 已排除；改前端要改 `frontend/src/` 再 build |

---

## 2. 改后端：加一个业务模块

```
backend/app/routers/<domain>.py     # router = APIRouter(prefix="/api/<domain>", tags=[...])
```

三处要动：

```python
# 1) models.py —— 加 ORM 类，字段用 Mapped[...] 注解
class Project(Base):
    __tablename__ = "projects"
    id: Mapped[int] = mapped_column(primary_key=True)
    ...

# 2) main.py —— 挂载路由（放在 StaticFiles 之前）
from .routers import project as project_router
app.include_router(project_router.router)

# 3) schemas.py —— 出入参 Pydantic 模型
```

**约定**：分页接口统一返回 `{items, total, page, page_size}`；错误抛 `HTTPException(status_code, detail="中文短句")`，
不要自创响应包装（这个项目不像 work2e-nas 那样用 `{code,data}` 信封）。
**审计**：有副作用的写操作要调 `audit.py` 记录，否则审计页看不到。

---

## 3. 改前端：加 / 改一个页面

前端是 **Minia（Tailwind Admin）改出来的多页应用**，不是 SPA：

```
frontend/src/<page>.html           # 页面骨架（复制现有 pages 的 head/sidebar 结构）
frontend/src/assets/js/pages/<page>.js   # 页面逻辑，调 KB.* API
frontend/src/assets/js/kanban-api.js     # ★ 所有接口调用的唯一出口，新接口在这里加方法
```

改完必须重新构建：

```bash
cd frontend && npx gulp build     # 产物落在 frontend/dist/
```

- **不要手改 `dist/`**，下次 build 会被覆盖。
- **不要引入 npm 构建链之外的框架**（没有 Vue/React，就是原生 JS + jQuery 生态）。
- 权限隐藏按钮靠 `KB.applyPermissions()` 读 `data-perm` 属性，新按钮记得加，否则没权限的人也能点（虽然服务端会 403）。
- 中文文案直接写在 html/js 里，项目没做 i18n。

---

## 4. 加权限点 / 改角色

| 步骤 | 位置 |
|---|---|
| 1. 定义权限码 | `app/permissions.py` 的 `PERMISSIONS` 追加 `Permission("res.act", "中文名", "分组")` |
| 2. 授予内置角色 | 同文件 `ROLE_DEFS[*].permissions` 元组里加该码 |
| 3. 接口校验 | 路由函数参数加 `user: Annotated[User, Depends(require_perm("res.act"))]` |
| 4. 前端藏按钮 | html 元素加 `data-perm="res.act"`（多码逗号分隔，**满足任意一个**即显示） |

⚠️ 已有数据库里 `permissions` / `role_permissions` 是 seed 时写入的。改了 `PERMISSIONS` 后
**新库启动会自动同步**；老库需要重新跑 `python -m app.cli seed`（幂等，不会覆盖自定义角色）。
注意：`data-perm` 命中无权限时是 **DOM 直接移除**（`el.remove()`，不是 `display:none`），
所以后续 JS 别按 id 硬取——做空值保护，否则报 `Cannot read properties of null`。

---

## 5. 通知渠道扩展

`notification_channels` 表已有 `type / config(JSON) / is_enabled` 三件套，加渠道**不用改表**：

1. `app/notify.py` 里按 `type` 分支实现发送（现有：站内信、SMTP）。
2. 前端 `channels.html` 的表单加一个类型选项。
3. `POST /api/notification-channels/{id}/test` 自动复用新实现，可作为自测入口。

---

## 6. 改动后的自检清单

```bash
# 1) 导入 / 建表是否正常
cd backend && ../.venv/bin/python -c "from app.main import app; print('ok')"

# 2) 测试全绿（46 个）
cd backend && ../.venv/bin/python -m pytest -q

# 3) 服务起来 + 健康检查
curl -fsS http://127.0.0.1:8000/api/health

# 4) 登录拿 Cookie，再打新接口
curl -fsS -c /tmp/kb.jar -X POST http://127.0.0.1:8000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<你的密码>"}'
curl -fsS -b /tmp/kb.jar http://127.0.0.1:8000/api/<your-endpoint>

# 5) 无权限用户必须 403（不是 200，也不是 500）
curl -sS -o /dev/null -w '%{http_code}\n' -b /tmp/viewer.jar http://127.0.0.1:8000/api/users
```

前端改动**必须截图核对**（打开对应页面 → 不同角色各看一遍），不能只看代码就说完成。
特别注意：页面渲染靠 `DOMContentLoaded` 后异步拉 `/api/*`，`--screenshot` 常在数据回来之前抓帧。
先用一个中转页 `fetch('/api/auth/login')` 拿 Cookie 再 `location.replace()` 到目标页，再给 12–15 秒固定延迟，比等 load 事件可靠。

---

## 7. 明确不要做的事

- ❌ 为了跑起来关掉 CSRF、把 `COOKIE_SECURE` 在生产环境设 false、放宽 `ALLOWED_HOSTS` 到 `*` 还暴露公网
- ❌ 把 `SECRET_KEY`、管理员密码写进代码、`.env.example`、截图或对话记录
- ❌ 删 `data/` 目录，或用 `demo --reset` 之外的手段清库
- ❌ 改 `create_all()` 为「删表重建」来解决加列问题
- ❌ 引入 Alembic 之外的第二套迁移工具、或把 SQLite 换成别的库还留着 SQLite 专有语法
- ❌ 手改 `frontend/dist/`、提交 `dist/`、提交 `.env`
- ❌ 把限流 / 调度搬到多副本却不换共享存储（进程内计数会失效）

---

## 8. 装不上 / 跑不对时先看这里

上游 `docs/安装指南.md` 第 8 节是完整的症状 → 原因 → 处理表。最常见的五条：

| 症状 | 处理 |
|---|---|
| 登录成功又跳回登录页 / Cookie 存不住 | 内网明文 HTTP 没设 `COOKIE_SECURE=false` |
| 打开是 400 `Invalid host header` | `ALLOWED_HOSTS` 没含访问用的 IP/域名 |
| 启动直接退出，日志说 SECRET_KEY 长度不足 | `ENV=production` 的自检，补足 ≥32 位或内网改回 `development` |
| 改了宿主机端口怎么都不生效 | compose 的 `ports:` 改了要 `up -d` 重建，`restart` 不重读 |
| 登录提示密码错，但确定没输错 | 首次启动密码只在日志打印一次，用 `cli reset-password admin` 重置 |
