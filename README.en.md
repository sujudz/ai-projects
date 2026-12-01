# AI Projects · A Collection of AI-Code Starter Repos

> Starter skeletons for AI code agents.
> Every project here is **structurally complete and runnable as-is** — an AI reads it once and extends it, instead of guessing from zero.

---

## The problem this solves

Writing software with AI is cheap. Deciding things over and over is not:

1. **Re-deciding every time** — how to layer directories, organize routes, hold state. Fresh decisions every run, different results every run.
2. **Repeated grunt work** — models, auth, error handling, logging, deploy scripts, env templates. All mandatory, none business-specific, rewritten from scratch each time.
3. **AI improvises, humans suffer** — ask twice, get two architectures. Unmaintainable.

So every project here must be: **fixed structure, locked conventions, clone-and-run**. AI extends the skeleton instead of reinventing it.

---

## How to use (for AI agents)

```
1. Read projects/index.json, filter by stack / scenario
2. Enter projects/<name>/, read README.md then AGENTS.md
3. Extend the existing structure — do not redesign the layout
4. When adding deps / tables / routes, follow the project's existing patterns
```

**For humans**: clone the whole repo, or copy just the project directory you need and rename it.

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

## Projects

| Project | Stack | One-liner | Status |
|:---|:---|:---|:---|
| [work2e-nas](projects/work2e-nas/README.md) | Python · Flask 3 · Vue 3 (CDN, no build) · SQLite | Self-hosted private-cloud NAS: files / photos / media library / SMB / multi-user roles / app center | ✅ included |

---

## License

Each project carries its own license; unmarked ones default to MIT.
