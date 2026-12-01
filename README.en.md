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

The core idea: **paste this repo's link (or the link of the one project you picked) into your AI, then say what you want to build.**

Entry points differ by agent type.

### Terminal agents (Claude Code / Codex CLI / Gemini CLI / Cline / Aider)

These work inside a local directory — clone first, then talk:

```bash
git clone https://gitee.com/suju/ai-projects.git
cd ai-projects/projects/work2e-nas
claude      # or codex / gemini / aider
```

Then just state the requirement:

> This is a NAS admin skeleton. I want to add a recycle bin — deleted files go there and auto-purge after 30 days. Read README.md and AGENTS.md first, then tell me which files you plan to change. Don't write code yet.

### Editor agents (Cursor / Windsurf / Trae)

In Cursor, `File → Open Folder` on the cloned `projects/work2e-nas`, then `Cmd/Ctrl + L` to open the chat and describe the task. `@Codebase` makes it scan the whole project first.

**Or simpler** — paste the link straight into the chat:

> https://gitee.com/suju/ai-projects/tree/master/projects/work2e-nas
> Look at this project. I want photo albums to support video thumbnails.

### Web agents (ChatGPT / Claude / Kimi / Doubao)

These can read pages directly — paste the **project directory** link:

> https://gitee.com/suju/ai-projects/tree/master/projects/work2e-nas
> This is my starter skeleton. Help me build a custom notification module on top of it.

⚠️ Gitee browsing can be flaky for them. If it can't load, paste the contents of `README.md` and `AGENTS.md` directly — that works just as well.

### Prompts you can copy

```
[Look before you touch]
Here is <project link>. Read README.md and AGENTS.md first, then tell me
in three sentences what this project does and which files must not change.
Then wait for my next instruction.

[Add a feature to the skeleton]
Here is <project link>. I want to add <feature>. Tell me which files you
plan to change and why. Wait for my confirmation before writing code.

[Not sure which project to use]
Here is <repo link>. I want to build <need>. Read projects/index.json and
tell me which project is the best starting point, and why.
```

### Why "read README.md and AGENTS.md first" matters

`AGENTS.md` states what may change, what must not, and where the extension points are. Skip it and the AI will happily modify things it shouldn't — like turning a single-worker app into multi-process and breaking it.

### For humans

Skip the agent entirely: `git clone` the repo, or copy just the one project directory you need and rename it. That's your new project's starting point.

---

## Projects

| Project | Stack | One-liner | Status |
|:---|:---|:---|:---|
| [work2e-nas](projects/work2e-nas/README.md) | Python · Flask 3 · Vue 3 (CDN, no build) · SQLite | Self-hosted private-cloud NAS: files / photos / media library / SMB / multi-user roles / app center | ✅ included |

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
