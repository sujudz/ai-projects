# work2e-nas · 私有云 NAS 管理系统

> **收录类型**：外部仓库引用（`source.type = git`）
> **上游仓库**：<https://gitee.com/suju/work2e-nas.git>
> **当前 HEAD**：`7069f06` · `docs: 重写 README，新增产品介绍 + AI 安装指南`

一个自托管的私有云 NAS：Flask 3 + Vue 3（CDN 零构建），单体 Web 应用，浏览器打开即用。
文件管理、相册、影音库、SMB 共享、多用户权限、应用中心全在一个界面里，内存占用百 MB 级。

**为什么它是这个合集里第一个项目**：它是一个**结构完整的真实产品**，不是 demo 玩具。
AI 拿到它之后，不是「从零写一个 NAS」，而是「在一个跑得起来的骨架上加功能」——分层、鉴权、权限矩阵、
演示模式守卫、三方应用沙箱、systemd 部署，这些最难拍板的部分已经定死了。

---

## 一、界面预览

桌面本身就是启动台，每个功能都是可拖拽、可缩放的多窗口；下面四个窗口取自真实运行环境。

| 桌面：应用图标 + Dock | Markdown 写作助手（内置应用，带手机预览） |
|---|---|
| ![](screenshots/01-desktop.jpg) | ![](screenshots/02-markdown.jpg) |
| **存储池与磁盘工具**：mergerfs 联合挂载、SMART、容量水位 | **任务管理器**：CPU / 内存 / 每块磁盘的 IO |
| ![](screenshots/03-storage.jpg) | ![](screenshots/04-monitor.jpg) |

## 二、它提供什么样的骨架

| 你已经不用再决定的事 | 项目里的现成实现 |
|---|---|
| 后端怎么分层 | 16 个 Flask 蓝图，一模块一目录（`app/<module>/routes.py`），统一 `/api/*` 前缀 |
| 用户 / 角色 / 权限 | `User` 三角色（admin / user / guest）+ Flask-Login 会话 + 目录级隔离 |
| 三方应用怎么隔离 | iframe 沙箱 + `postMessage` SDK + 12 类 API 权限矩阵 + 每应用独立 token |
| 只读演示怎么做才安全 | 后端按 **HTTP 动词** deny-by-default 拦截（`app/demo.py`），不是只藏按钮 |
| 前端怎么组织 | 桌面式多窗口 SPA，14 个视图，i18n 约 1300 条（中 / 英），**无 npm 构建** |
| 数据怎么存 | SQLAlchemy + SQLite 单文件，19 张表，首次启动自动建表 + seed |
| 怎么部署 | gunicorn 单 worker 多线程 + systemd，无 Docker / Redis / 消息队列 |

## 三、目录地图（真实路径，克隆后即如此）

```
work2e-nas/
├── work2e_nas/                 # ← 应用根目录，.env 放这里
│   ├── config.py               # 全部配置项（从 .env 读）
│   ├── wsgi.py                 # 生产入口：application = create_app()
│   ├── app.py                  # 开发入口：app = create_app()
│   ├── requirements.txt
│   ├── app/                    # 后端，一模块一目录
│   │   ├── __init__.py         # create_app()：注册蓝图 / 建表 / seed / demo 守卫
│   │   ├── models.py           # 19 张表
│   │   ├── demo.py             # 只读演示模式守卫
│   │   ├── auth/ files/ disks/ storage/ system/ users/ smb/
│   │   ├── photos_app/ music_app/ markdown_app/ kanban_app/
│   │   ├── public_api/ admin_api/ apps/   # apps/ = 应用中心 + 权限矩阵
│   │   └── extensions.py       # db / login_manager 单例
│   ├── templates/index.html    # 唯一模板（SPA 外壳）
│   └── static/js/
│       ├── app.js api.js router.js store.js i18n.js
│       ├── views/              # 14 个视图（Files / Photos / Disks / Users / ...）
│       └── apps/               # 5 个内置应用 + sdk.js
├── docs/
│   ├── PRODUCT.md              # 产品介绍（功能全清单）
│   ├── FEATURES.md             # 功能规格（拆到实现细节）
│   └── AI-INSTALL.md           # ★ 写给 AI 的安装指南，含验收命令与故障速查
├── deploy/                     # systemd unit + 原作者发布脚本（别直接用）
└── scripts/install_samba.sh    # Samba + sudoers 白名单，幂等
```

## 四、蓝图与路由一览

| 前缀 | 蓝图 | 说明 |
|---|---|---|
| `/api/auth` | auth | 登录 / 登出 / 当前用户 |
| `/api/files` | files | 文件 CRUD、搜索、上传下载 |
| `/api/shares` | files.shares | 分享链接（token + 可选密码 / 过期） |
| `/api/disks` | disks | 块设备、SMART（注意结尾斜杠，否则 308） |
| `/api/storage-pools` | storage.pool_routes | 存储池、mergerfs 联合挂载 |
| `/api/system` | system | 资源指标、进程、日志 |
| `/api/users` | users | 账号与角色 |
| `/api/photos` | photos_app | 相册、缩略图、EXIF |
| `/api/smb` | smb | Samba 托管配置 |
| `/api/admin` | admin_api | API Key 签发管理 |
| `/api/public` | public_api | 只读 OpenAPI 接口 |
| `/api/apps` | apps | 应用中心：安装 / 授权 / token |
| `/api/app-call/music` | music_app | 音乐播放（含服务端 mpv） |
| `/api/app-call/markdown` | markdown_app | Markdown 写作助手 |
| `/api/app-call/kanban` | kanban_app | 团队看板 |
| `/apps/<slug>/` | — | 三方应用静态资源（iframe 加载） |
| `/health` | — | 健康检查，返回 `demo_mode` 标志 |

## 五、三个典型扩展点

**1）加一个后端模块**
在 `app/<module>/` 下建 `routes.py`（`bp = Blueprint(...)`），在 `app/__init__.py` 的蓝图注册段追加一行，
新表写进 `app/models.py`。别改现有蓝图的 URL 前缀。

**2）加一个内置应用（随系统发布）**
`static/js/apps/<slug>/index.html` + `app/<slug>_app/`（自带 `url_prefix="/api/app-call/<slug>"`），
在 `app/apps/seed.py` 里加一个幂等的 `seed_<slug>(app)`，并在 `create_app()` 的 seed 段调用。

**3）加一个第三方应用（用户自己上传）**
不用改代码：打包 zip（根目录 `index.html` + 可选 `icon.png`）→ 应用中心上传 → 在权限矩阵里勾选能力。
应用内部用 `static/js/apps/sdk.js` 的 `NAS_APP` 拿 token、调 `/api/app-call/<cat>/<act>`。

## 六、快速开始

```bash
git clone https://gitee.com/suju/work2e-nas.git
cd work2e-nas/work2e_nas
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env && chmod 600 .env
# 必改 3 项：SECRET_KEY / ADMIN_PASSWORD / STORAGE_PATH
.venv/bin/python wsgi.py          # 或 ./run.sh
curl -fsS http://127.0.0.1:5000/health
```

生产：`gunicorn -w 1 --threads 8 --worker-class gthread --bind 0.0.0.0:5000 wsgi:application` + systemd。
完整步骤（系统依赖、sudoers、Samba、mergerfs、反代、验收清单、故障速查）见上游 `docs/AI-INSTALL.md`。

## 七、必须知道的硬约束

| 约束 | 原因 |
|---|---|
| **必须单 worker**（`-w 1`，并发靠 `--threads`） | mpv 播放状态、缩略图线程、应用注册表都在进程内存里；开 2 个 worker 会随机 401 |
| **入口是 `wsgi:application`** | systemd 不经过 shell，`app:create_app()` 的括号转义会传成字面量给 gunicorn |
| **`.env` 在 `work2e_nas/` 里** | `BASE_DIR = config.py 所在目录` |
| **不要用 Docker** | 要直接调用宿主机的 `mount` / `mergerfs` / `smbd` / `systemctl` |
| **Python ≥ 3.10** | 代码用了 `str \| None` 运行时注解，3.8/3.9 会 `TypeError` |
| **前端走 unpkg CDN** | 浏览器那台机器必须能上外网，否则白屏；服务端不需要外网 |
| **存储池无冗余** | mergerfs 联合挂载，不是 RAID；RAID 字段只是预留 |
| **格式化 = `mkfs.ext4 -F`** | 不可逆，任何自动化流程都必须先要用户确认 |

## 八、已知边界

- 分享链接公开浏览页未实现：后端 `/api/shares/<token>` 可用，前端缺 `/share/:token` 路由
- 视频转码未实现，依赖浏览器原生解码
- 三方应用内部按钮级权限没做，靠后端 403 兜底
- 单机单进程，不能横向扩容
- `deploy/deploy.sh` 是原作者发到自己服务器的，写死了目标主机，给别人装**不要用**

## 九、文档索引

| 文档 | 位置 |
|---|---|
| 产品介绍（功能全清单 / 适用场景 / 与成品 NAS 对比） | 上游 `docs/PRODUCT.md` |
| 功能规格（拆到实现细节） | 上游 `docs/FEATURES.md` |
| **AI 安装指南**（每步带验收命令 + 故障速查） | 上游 `docs/AI-INSTALL.md` |
| 生产部署（原作者环境） | 上游 `deploy/README.md` |
| 给 AI 的施工说明（本合集补充） | [AGENTS.md](AGENTS.md) |
