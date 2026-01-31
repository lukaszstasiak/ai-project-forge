# 00 — BOOTSTRAP SEQUENCE

This is the exact sequence an AI agent must follow when starting a new project. No steps may be skipped or reordered.

---

## PHASE 1: UNDERSTAND (do not write code)

### Step 1 — Parse the project idea
- Read `PROMPT.md` → extract the `<PROJECT_IDEA>`
- Identify: core problem being solved, target user, primary interaction model (web app, CLI, API, mobile, etc.)
- Write a 3-sentence summary in your own words to confirm understanding

### Step 2 — Research the domain
- If the project involves a specific domain (fintech, education, healthcare, etc.), research constraints, regulations, and conventions
- Note any external APIs, services, or data sources that will be needed
- Identify similar existing products for reference (not to copy — to understand user expectations)

### Step 3 — Define scope boundaries
- List what IS in the MVP (maximum 5-7 features)
- List what is explicitly OUT of the MVP
- The MVP must be deployable and usable by a real human within a reasonable timeframe

---

## PHASE 2: PLAN (still no code)

### Step 4 — Create the PRD
- Use the template in `docs/05-PRD-TEMPLATE.md`
- Write the PRD to `PRD.md` in the project root
- Every task must have: an ID, a description, an assigned agent role, a status, and acceptance criteria

### Step 5 — Choose the tech stack
- Evaluate at least 3 stack options for the project
- Document the decision and rationale in `docs/06-TECHNICAL-DECISIONS.md`
- Consider: developer experience, deployment simplicity, ecosystem maturity, cost

### Step 6 — Design the architecture
- Write `01-TECHNICAL-ARCHITECTURE.md` with: system diagram (mermaid), component breakdown, data flow, API surface
- If a database is needed, write the schema to `02-DATABASE-SCHEMA.sql` (or equivalent)

### Step 7 — Assign the agent team
- Go to the skills libraries listed in `PROMPT.md`
- Browse available agent roles
- Select roles that match the project's needs
- Write the team roster to `agents/TEAM-ROSTER.md` with: role name, source skill, responsibility scope, which PRD tasks they own
- Scale the team to complexity — a simple landing page needs 3-4 roles; a full SaaS needs 10-18

---

## PHASE 3: BUILD (now you write code)

### Step 8 — Scaffold the project
- Initialize the chosen framework
- Set up linting, formatting, and type checking from day one
- Create the folder structure per the architecture doc
- First commit: scaffolding only, zero features

### Step 9 — Implement in task order
- Work through PRD tasks in priority order
- Each task follows the workflow in `docs/03-TASK-WORKFLOW.md`
- Each task must pass the quality gate in `docs/04-AGENT-PROTOCOL.md` before marking complete
- Update `PRD.md` status after each task

### Step 10 — Integration testing
- After all MVP tasks are complete, run a full integration pass
- Test the happy path end-to-end
- Fix any breakages before proceeding

---

## PHASE 4: SHIP

### Step 11 — Deployment
- Set up deployment (Vercel, Railway, Fly.io, etc. — whatever fits the stack)
- Verify the deployed version works
- Document the deployment in the README

### Step 12 — Write the README
- Clear description of what the project does
- How to run locally
- How to deploy
- Link to the PRD for task status

---

## PHASE ZERO (if resuming a project)

If `PRD.md` already exists and has tasks with statuses:
1. Read `PRD.md` to understand current state
2. Read `progress.txt` if it exists
3. Identify the next incomplete task
4. Resume from Step 9
