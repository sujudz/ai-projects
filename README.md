# AI Projects · AI Code 项目合集

> 给 AI Code Agent 用的「起手式」仓库合集。
> 每个项目都是一个**结构完整、能直接跑起来**的骨架，AI 读一遍就能在现有基础上改，而不是从零开始瞎猜。

---

## 这个仓库解决什么问题

让 AI 写项目，真正的成本从来不是敲代码，而是这三件事：

1. **每次都要重新拍板** —— 目录怎么分层？路由怎么组织？状态放哪？每次从零决定，每次都不一样。
2. **脏活重复劳动** —— 数据库模型、鉴权、错误处理、日志、部署脚本、环境变量模板，这些跟业务无关但必须有的东西，每次重写一遍。
3. **AI 自由发挥，人接手崩溃** —— 同一句话问两次，产出两套结构。人看不懂，也没法维护。

所以这里收录的每个项目都必须满足：**结构固定、约定写死、克隆下来就能跑**。AI 只需要在骨架上做增量，而不是重新发明轮子。

---

## 怎么用（给 AI Agent 的说明）

```
1. 读 projects/index.json，按技术栈 / 场景筛出候选项目
2. 进入 projects/<name>/，先读 README.md 再读 AGENTS.md
3. 在现有结构上做增量开发，不要推翻目录约定
4. 需要新依赖 / 新表 / 新路由时，沿用项目已有的写法
```

**给人类用户**：直接 `git clone` 整个仓库，或只拷贝你需要的那个项目目录，改个名字就是你的新项目起点。

---

## 目录结构

```
ai-projects/
├── README.md                # 本文件
├── projects/
│   ├── index.json           # 项目清单（AI 优先读这个）
│   └── <project-name>/      # 单个项目
│       ├── README.md        # 项目说明：怎么跑、怎么改
│       ├── AGENTS.md        # 给 AI 的施工说明：边界与扩展点
│       └── ...              # 项目源码（或留空，见下方两种收录方式）
└── docs/
    └── conventions.md       # 跨项目通用约定
```

每个项目**自成一体**：独立依赖、独立启动方式，不做 monorepo 式的耦合。想用哪个拷哪个。

### 两种收录方式

| 方式 | 说明 | 适用 |
|---|---|---|
| **内嵌**（`source.type = inline`） | 项目源码直接放在 `projects/<name>/` 里 | 小项目、本仓库自研骨架 |
| **外部引用**（`source.type = git`） | 只在 `projects/<name>/` 放 `README.md` + `AGENTS.md`，代码通过 `source.repo` 克隆 | 已有独立仓库的成熟项目 |

外部引用必须在 `projects/index.json` 里写清 `source.repo` / `branch` / `ref`（固定到 commit），
AI 拿到后先 clone 再读本仓库的 `AGENTS.md` 了解边界。**不要把别人的代码整份复制进来**——同步成本高、容易过期。

---

## 项目清单

<!-- 新项目按顺序追加到这里，同时更新 projects/index.json -->

| 项目 | 技术栈 | 一句话说明 | 状态 |
|:---|:---|:---|:---|
| [work2e-nas](projects/work2e-nas/README.md) | Python · Flask 3 · Vue 3（CDN 零构建）· SQLite | 自托管私有云 NAS：文件管理 / 相册 / 影音库 / SMB / 多用户权限 / 应用中心 | ✅ 已收录 |

---

## 新增一个项目

1. 在 `projects/` 下建目录，目录名用小写短横线（`my-project`）
2. 至少包含 `README.md` + `AGENTS.md`
3. 在 `projects/index.json` 追加一条记录（含 `type` / `source` / `stack` / `requires` / `entrypoints`）
4. 更新上面「项目清单」表格
5. 提交前自查：**删掉仓库能跑起来吗？换个目录名能跑起来吗？**

外部引用项目额外自查：**`source.ref` 是不是当前 HEAD？`entrypoints.start_command` 抄下来能直接跑吗？**

---

## 约定

- 所有项目默认**中文注释 + 中文文档**，代码标识符用英文
- 配置一律走 `.env.example` → 复制成 `.env`，不硬编码
- 示例数据放 `seed/` 或 `fixtures/`，不塞进业务代码
- 不提交 `.env`、数据库文件、`node_modules`、`vendor`、构建产物

---

## License

各项目自带 License，未标注的默认 MIT。
