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

## Inclusion criteria

A project qualifies only if it satisfies all of:

| Criterion | Meaning |
|---|---|
| **Runnable** | `git clone` then at most three steps per README |
| **Fixed structure** | Clear conventions for layout, naming, config — not left to AI whim |
| **Has AGENTS.md** | States what may change, what must not, where the extension points are |
| **Starts without external deps** | No paid API key or private service required; falls back to mocks / local impl |
| **Ships sample data** | At least one seed / fixture set — not a blank page |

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
│       └── ...              # source (inline projects only)
└── docs/
    └── conventions.md       # shared conventions
```

### Two inclusion modes

| Mode | Description | Fits |
|---|---|---|
| **Inline** (`source.type = inline`) | Source lives in `projects/<name>/` | Small projects, in-house skeletons |
| **External ref** (`source.type = git`) | Only `README.md` + `AGENTS.md` in `projects/<name>/`; code cloned from `source.repo` | Mature projects with their own repo |

External refs must record `source.repo` / `branch` / `ref` (pinned to a commit) in `projects/index.json`.
AI clones the repo, then reads this collection's `AGENTS.md` for boundaries.
**Do not vendor other people's code wholesale** — sync cost is high and it goes stale.

---

## Projects

| Project | Stack | One-liner | Status |
|:---|:---|:---|:---|
| [work2e-nas](projects/work2e-nas/README.md) | Python · Flask 3 · Vue 3 (CDN, no build) · SQLite | Self-hosted private-cloud NAS: files / photos / media library / SMB / multi-user roles / app center | ✅ included |

---

## Adding a project

1. Create `projects/<name>/` (lowercase kebab-case)
2. Include at least `README.md` + `AGENTS.md`
3. Append a record to `projects/index.json` (`type` / `source` / `stack` / `requires` / `entrypoints`)
4. Update the table above
5. Self-check: **does it run after deleting the repo? does it run after renaming the directory?**

For external refs, also check: **is `source.ref` the current HEAD? does `entrypoints.start_command` run verbatim?**

---

## Conventions

- Chinese docs and comments by default; identifiers in English
- Config always `.env.example` → copy to `.env`; never hardcode
- Sample data in `seed/` or `fixtures/`, not inside business code
- Never commit `.env`, database files, `node_modules`, `vendor`, or build artifacts

---

## License

Each project carries its own license; unmarked ones default to MIT.
