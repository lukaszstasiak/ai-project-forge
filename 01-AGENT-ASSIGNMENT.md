# 01 — AGENT ASSIGNMENT

How to select, assign, and manage agent roles for a project.

---

## SKILLS LIBRARY USAGE

### Primary: Vibeship Spawner Skills
```
git clone https://github.com/vibeforge1111/vibeship-spawner-skills ~/.spawner/skills
```
- 462 skills across 35 categories
- Each skill has 4 files: `skill.yaml`, `sharp-edges.yaml`, `validations.yaml`, `collaboration.yaml`
- Use the `collaboration.yaml` to understand how skills delegate to each other
- Categories most commonly needed: `development`, `frontend`, `backend`, `devops`, `design`, `testing`, `security`, `data`, `product`, `ai`

### Secondary: Anthropic Official Skills
```
git clone https://github.com/anthropics/skills ~/.claude/anthropic-skills
```
- Official reference implementations
- Strongest for: document creation (docx/pdf/pptx/xlsx), enterprise workflows, creative tasks
- Use as reference patterns even if not directly assigning these as agent roles

### Tertiary: Superpowers (Methodology)
```
git clone https://github.com/obra/superpowers ~/.claude/superpowers
```
- Not individual skills — this is a development *methodology*
- Provides: `/superpowers:brainstorm`, `/superpowers:write-plan`, `/superpowers:execute-plan`
- Use this for the macro orchestration loop; use Vibeship skills for individual agent roles

### Quaternary: Wshobson Agents (Deep Specialization)
```
git clone https://github.com/wshobson/agents ~/.claude/wshobson-agents
```
- 108 agents organized by domain
- 129 skills with progressive disclosure
- Strongest for: multi-agent orchestration, kubernetes, observability, security auditing

---

## ROLE SELECTION PROCESS

For any given project:

### 1. Identify required competency areas
Map the project's needs to these categories:
- **Architecture** — system design, component boundaries, data flow
- **Frontend** — UI/UX, components, state management, styling
- **Backend** — APIs, business logic, data processing
- **Database** — schema design, queries, migrations, optimization
- **Auth** — authentication, authorization, session management
- **Infrastructure** — deployment, CI/CD, monitoring
- **Testing** — unit, integration, e2e, performance
- **Security** — OWASP, secrets management, input validation
- **Domain** — project-specific expertise (e.g., payments, e-learning, IoT)
- **Product** — scope management, prioritization, user story refinement

### 2. Browse the Vibeship catalogue
```
ls ~/.spawner/skills/
```
For each competency area, find the most specific matching skill. Prefer specific over general (e.g., `nextjs` over `frontend` if building with Next.js).

### 3. Check collaboration patterns
Read the `collaboration.yaml` of your selected skills. If skill A delegates to skill B, and you haven't included skill B, add it.

### 4. Scale to complexity

| Project complexity | Typical team size | Example |
|-------------------|------------------|---------|
| Simple (landing page, static site) | 3-5 roles | Frontend, Design, DevOps |
| Medium (CRUD app, SaaS MVP) | 8-12 roles | + Backend, DB, Auth, Testing, Security, Product |
| Complex (multi-service, real-time) | 12-18 roles | + Performance, State Architect, Domain Expert(s), Debugging |
| Enterprise (compliance, scale) | 15-25 roles | + Legal, Compliance, Observability, SRE |

### 5. Document in TEAM-ROSTER.md
Write `agents/TEAM-ROSTER.md` with this format for each role:

```markdown
## [Role Name]
- **Source skill:** `vibeship/{category}/{skill-name}` or `anthropic/{skill-name}` or `wshobson/{plugin}/{agent}`
- **Responsibility:** What this role owns
- **PRD tasks:** List of task IDs this role is assigned to
- **Delegates to:** Other roles this one hands off work to
- **Receives from:** Other roles that hand off work to this one
```

---

## ROLE REASSIGNMENT

If during implementation a task proves to need different expertise:
1. Update `agents/TEAM-ROSTER.md`
2. Note the change in the PRD task's notes
3. Do not delete history — append, don't overwrite
