# CLAUDE.md

Runtime rules for Claude Code sessions on this project.

---

## ON SESSION START

1. Read `PROMPT.md` to understand the project
2. Read `PRD.md` to understand current state and next tasks
3. Read `progress.txt` to understand where the last session left off
4. Read `agents/TEAM-ROSTER.md` to understand role assignments
5. If this is a fresh project (no PRD yet), execute the bootstrap sequence in `docs/00-BOOTSTRAP-SEQUENCE.md`

## WORKING RULES

- **Always update `PRD.md`** when you start, complete, or block a task
- **Always append to `progress.txt`** at the end of each work session
- **Commit after every completed task** with conventional commit format
- **Do not ask for permission** unless the project idea is genuinely ambiguous
- **Read the docs** in `docs/` before making architectural decisions — the answer is probably already there
- **Run tests and linters** before marking any task as DONE
- **No placeholder code** — if a function exists, it must work. If it's not ready, don't create it yet

## CODE STYLE

- Use the language's standard formatter (prettier for JS/TS, black for Python, gofmt for Go, etc.)
- Prefer explicit over clever
- Prefer composition over inheritance
- Prefer small files over large ones (300 line max)
- Prefer small functions over large ones (50 line max)
- Name things for what they do, not what they are

## FILE ORGANIZATION

```
/
├── PROMPT.md              # Master prompt (do not modify after bootstrap)
├── PRD.md                 # Single source of truth for tasks
├── CLAUDE.md              # This file
├── README.md              # User-facing project docs
├── progress.txt           # Append-only session log
├── 01-TECHNICAL-ARCHITECTURE.md
├── 02-DATABASE-SCHEMA.sql (if applicable)
├── agents/
│   └── TEAM-ROSTER.md     # Agent role assignments
├── docs/                  # Process documentation (do not modify)
│   ├── 00-BOOTSTRAP-SEQUENCE.md
│   ├── 01-AGENT-ASSIGNMENT.md
│   ├── 02-DEVELOPMENT-GUIDELINES.md
│   ├── 03-TASK-WORKFLOW.md
│   ├── 04-AGENT-PROTOCOL.md
│   ├── 05-PRD-TEMPLATE.md
│   └── 06-TECHNICAL-DECISIONS.md
└── [app-directory]/       # Actual application code (name varies by project)
```

## WHEN THINGS GO WRONG

- If a build breaks: fix it before doing anything else
- If tests fail: fix them before writing new code
- If you're stuck in a loop: step back, re-read the architecture doc, and reconsider the approach
- If the architecture doc is wrong: update it, then update the code
- Never band-aid a structural problem — fix it properly or flag it in the PRD as technical debt
