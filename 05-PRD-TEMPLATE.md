# 05 — PRD TEMPLATE

Copy this template to `PRD.md` in the project root and fill it in.

---

```markdown
# PRD: [Project Name]

> **Status:** PLANNING | IN PROGRESS | MVP COMPLETE | SHIPPED
> **Last updated:** [date]
> **Owner:** AI Agent Team

---

## 1. OVERVIEW

### Problem statement
[What problem does this solve? For whom? Why now?]

### Solution summary
[One paragraph describing the solution at a high level]

### Success criteria
- [ ] [Measurable outcome 1]
- [ ] [Measurable outcome 2]
- [ ] [Measurable outcome 3]

---

## 2. SCOPE

### In scope (MVP)
1. [Feature 1]
2. [Feature 2]
3. [Feature 3]
4. [Feature 4]
5. [Feature 5]

### Out of scope (MVP)
- [Feature A — why it's deferred]
- [Feature B — why it's deferred]
- [Feature C — why it's deferred]

---

## 3. TECH STACK

| Layer | Choice | Justification |
|-------|--------|---------------|
| Frontend | | |
| Backend | | |
| Database | | |
| Auth | | |
| Hosting | | |
| CI/CD | | |

> Full analysis in `docs/06-TECHNICAL-DECISIONS.md`

---

## 4. ARCHITECTURE

> Detailed architecture in `01-TECHNICAL-ARCHITECTURE.md`
> Database schema in `02-DATABASE-SCHEMA.sql`

---

## 5. AGENT TEAM

> Full roster in `agents/TEAM-ROSTER.md`

| Role | Tasks owned |
|------|-------------|
| [Role 1] | TASK-001, TASK-002 |
| [Role 2] | TASK-003, TASK-004 |

---

## 6. TASKS

### PHASE 1: Foundation

#### TASK-001: [Title]
- **Status:** BACKLOG
- **Assigned to:** [Role]
- **Priority:** P0
- **Depends on:** none
- **Acceptance criteria:**
  - [ ] Criterion 1
  - [ ] Criterion 2

#### TASK-002: [Title]
- **Status:** BACKLOG
- **Assigned to:** [Role]
- **Priority:** P0
- **Depends on:** TASK-001
- **Acceptance criteria:**
  - [ ] Criterion 1
  - [ ] Criterion 2

### PHASE 2: Core features

#### TASK-003: [Title]
...

### PHASE 3: Polish & deploy

#### TASK-XXX: [Title]
...

---

## 7. RISKS

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Risk 1] | High/Med/Low | High/Med/Low | [What to do] |

---

## 8. CHANGELOG

| Date | Change | Tasks affected |
|------|--------|---------------|
| [date] | Initial PRD created | All |
```
