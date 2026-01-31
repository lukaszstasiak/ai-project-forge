# 03 — TASK WORKFLOW

How tasks are created, assigned, executed, reviewed, and completed.

---

## TASK LIFECYCLE

```
BACKLOG → IN PROGRESS → REVIEW → DONE
   ↑                       |
   └── BLOCKED (with reason)
```

### Status definitions

| Status | Meaning |
|--------|---------|
| `BACKLOG` | Defined but not yet started |
| `IN PROGRESS` | Actively being worked on |
| `REVIEW` | Implementation complete, quality gate check in progress |
| `DONE` | Passed quality gate, merged, verified |
| `BLOCKED` | Cannot proceed — must include blocker description and blocking task ID |

---

## TASK STRUCTURE IN PRD

Every task in `PRD.md` must have:

```markdown
### TASK-XXX: [Short title]
- **Status:** BACKLOG | IN PROGRESS | REVIEW | DONE | BLOCKED
- **Assigned to:** [Agent role from TEAM-ROSTER.md]
- **Priority:** P0 (critical path) | P1 (important) | P2 (nice to have)
- **Depends on:** TASK-YYY, TASK-ZZZ (or "none")
- **Acceptance criteria:**
  - [ ] Criterion 1
  - [ ] Criterion 2
  - [ ] Criterion 3
- **Notes:** Any additional context
```

---

## TASK EXECUTION RULES

### Before starting a task
1. Check that all dependencies are `DONE`
2. Read the acceptance criteria — they define "done", not your interpretation
3. Read the relevant architecture docs
4. If anything is unclear, check the PRD for context before asking the user

### During a task
1. Work on one task at a time
2. If you discover something that needs to happen but isn't in the PRD, add it as a new task before doing it
3. If the task turns out to be bigger than expected, split it into subtasks in the PRD
4. Commit incrementally as you work — do not accumulate a massive diff

### After completing a task
1. Run the quality gate checklist from `docs/04-AGENT-PROTOCOL.md`
2. Update the task status in `PRD.md` to `REVIEW`, then to `DONE` once verified
3. Check: does completing this task unblock any other tasks? If so, note it

---

## PRIORITY RULES

- P0 tasks form the critical path — they must be done in order
- P1 tasks are parallelizable but important for the MVP
- P2 tasks are cut first if time is short
- When in doubt about priority, ask: "Can the MVP ship without this?" If yes, it's P2

---

## DEPENDENCY MANAGEMENT

- Never start a task whose dependencies aren't `DONE`
- If a task is BLOCKED, immediately check if there's a parallel task you can work on instead
- If everything is BLOCKED, escalate to the user — something is structurally wrong with the plan

---

## PROGRESS TRACKING

After each work session, write a brief status update to `progress.txt`:

```
[YYYY-MM-DD HH:MM] Session summary
- Completed: TASK-001, TASK-002
- In progress: TASK-003 (estimated 60% done)
- Blocked: TASK-005 (waiting on TASK-004)
- Next session: Continue TASK-003, then start TASK-006
```

This file is append-only. Never delete previous entries.
