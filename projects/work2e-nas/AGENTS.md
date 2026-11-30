# AGENTS.md — work2e-nas 施工说明

> 本文件是给 AI Code Agent 的**边界说明**。先读 `README.md` 了解结构，再读这里知道哪里能动手。
> 上游代码不在本目录里（见 `README.md` 的仓库地址），克隆后按上游结构理解。

---

## 0. 开工前必须确认的三件事

1. **你要做的是「加功能」还是「改部署」？**
   - 加功能 → 改 `app/` 下的蓝图 + `static/js/` 下的视图，不要碰 `deploy/`。
   - 改部署 → 只动 `.env`、systemd unit、nginx，不要改业务代码来「迁就」环境。
2. **这个改动会不会影响单 worker 假设？**（新增后台线程 / 定时任务 / 进程内缓存 = 会）
3. **这个改动会不会新增写接口？**（会 → 确认 `app/demo.py` 的动词级拦截仍然覆盖它，默认是覆盖的，别加白名单）

---

## 1. 绝对不能动的地方

| 位置 | 为什么 |
|---|---|
| `wsgi.py` 的 `application = create_app()` | systemd 依赖这个模块级对象，改成 factory 调用会导致 gunicorn 解析失败 |
| `app/demo.py` 的 `_MUTATING_METHODS` / 默认拦截逻辑 | 这是安全边界，不是 UI 便利；放宽 = 演示环境可被写坏 |
| `app/__init__.py` 里 `_ensure_*_schema()` 的执行顺序 | `_ensure_default_admin` 依赖前面的列补齐，换序会启动报错 |
| 现有蓝图的 `url_prefix` | 前端 `static/js/api.js` 与所有内置应用的 SDK 调用都硬编码了这些前缀 |
| `deploy/work2e-nas.service` 的 `User=root` | 应用要直调 `mount`/`mergerfs`/`smbd`；改普通用户必须同步配第 7 节 sudoers |

---

## 2. 改后端：加一个模块

```
app/<module>/
├── __init__.py          # 可选，导出 bp
└── routes.py            # bp = Blueprint("<module>", __name__)
```

然后在 `app/__init__.py` 的 `# Blueprints` 段落里：

```python
from .<module>.routes import bp as <module>_bp
app.register_blueprint(<module>_bp, url_prefix="/api/<module>")
```

**新表**：写进 `app/models.py`，并在 `create_app()` 的 `with app.app_context():` 段里
仿照 `_ensure_pool_schema` 加一个幂等的 `_ensure_<x>_schema(app)`（`db.create_all()` 只管新表，
给已有表加列必须手写 ALTER，参考现有实现）。

**返回格式**：所有 `/api/*` 统一 `{"code": 0, "data": ...}`，错误用 `{"code": 4xx, "message": "..."}`。
参考任意现有 `routes.py`，不要自创格式。

---

## 3. 改前端：加一个视图

```
static/js/views/<Name>.js      # defineComponent，参考 Files.js 的窗口生命周期
```

需要注册的地方：
- `static/js/router.js` — 加路由（深链接 `/<path>` 直接打开对应窗口）
- `static/js/app.js` — 桌面磁贴、Dock 项、Launchpad 条目
- `static/js/i18n.js` — 中英两份文案（**必须两边都加，否则切换语言显示 key**）

**前端零构建**：没有 npm / vite / webpack。改完刷新浏览器即生效（`SEND_FILE_MAX_AGE_DEFAULT = 0`）。
不要引入构建工具，不要改 CDN 版本，不要新增 npm 依赖。

**多窗口**：一个应用可以开多个窗口，状态要放在窗口实例里，不能放全局 `store`，
否则第二个窗口会串第一个窗口的数据。参考 `Files.js` 的窗口作用域写法。

---

## 4. 加内置应用 vs 第三方应用

| | 内置应用（随仓库发布） | 第三方应用（用户上传） |
|---|---|---|
| 前端 | `static/js/apps/<slug>/` | zip 包内 `index.html` |
| 后端 | `app/<slug>_app/`，自带 `url_prefix="/api/app-call/<slug>"` | 无后端，只能调已有 `/api/app-call/<cat>/<act>` |
| 注册 | `app/apps/seed.py` 加 `seed_<slug>(app)`，在 `create_app()` 里调用（必须幂等） | 应用中心上传即安装 |
| 权限 | 在 seed 里写 `AppPermission` 矩阵 | 管理员在 UI 里勾选 |

内置应用参考 `app/markdown_app/`（最小，只有文件读写）和 `app/kanban_app/`（带表 + 活动记录）。
第三方应用参考 `static/js/apps/example-hello/`，SDK 用法见 `static/js/apps/sdk.js` 头部注释。

**权限矩阵新增类别**：改 `app/apps/` 里的能力表 + `static/js/views/AppCenter.js` 的勾选 UI，
两边必须同步，否则授权了但后端不认。

---

## 5. 前端资源与样式约定

- 样式优先用 Element Plus 组件 + 内联 class，不新建独立 CSS 文件（现有 `static/css/` 只有全局基础样式）
- 图标用 Element Plus Icons（CDN 已加载），不要引入图标字体
- 颜色 / 间距沿用现有视图，不要自创设计系统
- 所有面向用户的文案走 i18n，不硬编码中文或英文

---

## 6. 改动后的自检清单

```bash
# 1) 语法 / 导入
.venv/bin/python -c "from app import create_app; create_app(); print('ok')"

# 2) 健康检查（服务跑起来后）
curl -fsS http://127.0.0.1:5000/health

# 3) 新接口能通（带 cookie）
curl -fsS -b /tmp/nas.jar http://127.0.0.1:5000/api/<your-endpoint>

# 4) 演示模式仍然拦截写操作
#    .env 设 DEMO_MODE=true 重启后：
curl -sS -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:5000/api/<write-endpoint>
#    期望 403，不是 200/404

# 5) 重启无异常
systemctl restart work2e-nas && journalctl -u work2e-nas -n 30 --no-pager
```

前端改动**必须截图核对**（桌面 → 打开对应窗口 → 中英各看一遍），不能只看代码就说完成。

---

## 7. 明确不要做的事

- ❌ 为了跑起来改业务代码、删类型注解、把 SQLite 换成别的库、加多 worker、加 Docker
- ❌ 在没有用户确认的情况下调用格式化 / 挂载 / 删除磁盘的接口（`mkfs.ext4 -F` 不可逆）
- ❌ 把 `.env` 提交进 git 或贴进聊天（含 `SECRET_KEY` / `ADMIN_PASSWORD`）
- ❌ 把服务直接暴露公网还留着默认密码
- ❌ 用 `deploy/deploy.sh` 给别人装（写死了原作者主机和远端路径）
- ❌ 引入 npm 构建链、前端框架升级、CSS 框架替换

---

## 8. 装不上时先看这里

上游 `docs/AI-INSTALL.md` 第 9 节是完整的症状 → 原因 → 处理表。最常见的四条：

| 症状 | 处理 |
|---|---|
| 登录成功又跳回登录页 / 随机 401 | 开了多 worker，改回 `-w 1` |
| `Failed to parse 'create_app\\(\\)'` | 入口写成 `app:create_app()`，改 `wsgi:application` |
| `TypeError: unsupported operand ... for \|` | Python < 3.10，升 Python 别改代码 |
| 页面白屏、`unpkg.com` 加载失败 | 浏览器访问不到 CDN，不是服务端问题 |
