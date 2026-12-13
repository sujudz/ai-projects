# AI Projects · A Collection of AI-Code Starter Repos

> Starter skeletons for AI code agents.
> Every project here is **structurally complete and runnable as-is** — an AI reads it once and extends it, instead of guessing from zero.

---

## The problem this solves

Typing code is not the expensive part of building software with AI.

**1. Token burn — the groundwork gets rewritten every time**
Directory layout, route structure, model boundaries, logging and error handling, env templates. None of it is your business logic, yet every new project pays an AI to redo it from scratch. The output looks much the same; the invoice doesn't.

**2. Time sink — even simple projects have a long tail of features**
A plain to-do app still needs login, permissions, pagination, form validation, error fallbacks. Start from zero and half the effort goes into invisible plumbing — with no guarantee it was built correctly.

**3. Going in circles — most people using AI are not programmers**
Many users have no engineering background. They can't describe what a feature really involves, so the AI improvises off a vague brief. By the time the result looks wrong, it has already been rewritten seven times.

So every project here is a **complete, working skeleton**: groundwork already done, supporting branches already in place, boundaries already documented. AI extends an existing structure and spends its tokens where you actually care.

---

## How to use

Paste the **project directory link** into your AI and say what you want.

In Claude Code / Cursor:

> https://gitee.com/suju/ai-projects/tree/master/projects/work2e-nas
> Read README.md and AGENTS.md first, then tell me what this project does and which files must not change. Wait for my next instruction.

If a web agent (ChatGPT / Claude / Kimi) can't read Gitee, paste the contents of `README.md` and `AGENTS.md` instead — same result.

Or skip the agent entirely: `git clone` it and rename the directory to start a new project.

---

## Projects

| Project | Stack | One-liner | Status |
|:---|:---|:---|:---|
| [work2e-nas](projects/work2e-nas/README.md) | Python · Flask 3 · Vue 3 (CDN, no build) · SQLite | Self-hosted private-cloud NAS: files / photos / media library / SMB / multi-user roles / app center | ✅ included |
| [kanban](projects/kanban/README.md) | Python · FastAPI · SQLAlchemy 2 · Minia (Tailwind) · SQLite | Lightweight task board for small businesses: boards / tasks / RBAC / due reminders / audit log, one-command deploy | ✅ included |

---

## Layout

```
ai-projects/
├── README.md                # this file
├── README.en.md
├── projects/
│   ├── index.json           # project manifest (AI reads this first)
│   └── <project-name>/
│       ├── README.md        # how to run, how to extend
│       ├── AGENTS.md        # boundaries and extension points for AI
│       └── ...              # source, or a pointer to it
```

Each project is **self-contained**: its own dependencies, its own start command, no monorepo coupling. Copy the one you need.

---

## License

Each project carries its own license; unmarked ones default to MIT.
