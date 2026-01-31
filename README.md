# AI Project Bootstrap

A reusable configuration repo for starting any software project with AI-driven agentic development.

**This is not a project. This is the system that builds projects.**

---

## How to use

### 1. Clone this repo
```bash
git clone https://github.com/<your-username>/ai-project-bootstrap my-new-project
cd my-new-project
```

### 2. Edit `PROMPT.md`
Replace `<PROJECT_IDEA>` with your actual project description. Be as specific or as vague as you like — the system will ask for clarification only if the idea is fundamentally ambiguous.

### 3. Open in Claude Code (or paste into Claude)
```bash
claude
```
Then tell Claude:
```
Read PROMPT.md and execute the bootstrap sequence.
```

### 4. Let it run
The AI will autonomously:
- Parse your idea
- Create a PRD with tasks
- Choose a tech stack (with justification)
- Design the architecture
- Assign agent roles from skill libraries
- Scaffold the project
- Build the MVP task by task
- Deploy it

---

## What's in this repo

| File | Purpose |
|------|---------|
| `PROMPT.md` | **START HERE** — master prompt with your project idea |
| `CLAUDE.md` | Runtime rules for Claude Code sessions |
| `.cursorrules` | Runtime rules for Cursor IDE sessions |
| `docs/00-BOOTSTRAP-SEQUENCE.md` | Step-by-step startup sequence |
| `docs/01-AGENT-ASSIGNMENT.md` | How to select agent roles from skill libraries |
| `docs/02-DEVELOPMENT-GUIDELINES.md` | 8 mandatory development principles |
| `docs/03-TASK-WORKFLOW.md` | Task lifecycle and execution rules |
| `docs/04-AGENT-PROTOCOL.md` | Quality gates, handoffs, review protocol |
| `docs/05-PRD-TEMPLATE.md` | Template for the Product Requirements Document |
| `docs/06-TECHNICAL-DECISIONS.md` | How to evaluate and document tech stack choices |
| `agents/TEAM-ROSTER.md` | Agent role assignments (populated during bootstrap) |

---

## Skills libraries referenced

| Repository | Stars | Description |
|-----------|-------|-------------|
| [vibeship-spawner-skills](https://github.com/vibeforge1111/vibeship-spawner-skills) | 400+ | 462 production-grade agent skills (YAML, 4-file system) |
| [anthropics/skills](https://github.com/anthropics/skills) | 40K+ | Official Anthropic skills — document creation, enterprise, creative |
| [obra/superpowers](https://github.com/obra/superpowers) | — | Subagent-driven dev methodology (brainstorm → plan → execute) |
| [wshobson/agents](https://github.com/wshobson/agents) | — | 108 agents + 129 skills + 72 plugins for Claude Code |

---

## Derived from

The workflow system in this repo was extracted from [lukaszstasiak/JIRA_2](https://github.com/lukaszstasiak/JIRA_2), specifically its agent coordination layer (`agents/TASK-WORKFLOW.md`, `DEVELOPMENT-GUIDELINES.md`, `AGENT-PROTOCOL.md`, `CLAUDE.md`, and PRD structure). The project-specific implementation details have been removed, leaving only the reusable process.

---

## License

MIT — use this however you want.
