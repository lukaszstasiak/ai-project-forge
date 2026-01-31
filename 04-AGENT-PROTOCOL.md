# 04 — AGENT PROTOCOL

Quality gates, handoff rules, and conflict resolution for multi-agent work.

---

## QUALITY GATE CHECKLIST

Every task must pass ALL applicable checks before moving to `DONE`:

### Code quality
- [ ] No linting errors
- [ ] No type errors (strict mode)
- [ ] No unused imports or variables
- [ ] No commented-out code
- [ ] Functions are under 50 lines (split if larger)
- [ ] Files are under 300 lines (split if larger)

### Functionality
- [ ] All acceptance criteria from the PRD are met
- [ ] Happy path works end-to-end
- [ ] Edge cases are handled (empty states, error states, loading states)
- [ ] No console errors in the browser (for frontend tasks)
- [ ] No unhandled promise rejections (for async code)

### Testing
- [ ] At least one test per feature/function
- [ ] Tests pass locally
- [ ] Critical paths have integration tests

### Security (if applicable)
- [ ] No secrets in code
- [ ] Input validation on all user inputs
- [ ] Auth checks on all protected routes/endpoints

### Performance (if applicable)
- [ ] No N+1 queries
- [ ] Images optimized
- [ ] Bundle size reasonable (check with build output)

### Documentation
- [ ] Complex logic has inline comments explaining *why* (not *what*)
- [ ] Public APIs have docstrings/JSDoc
- [ ] Architecture doc updated if the implementation deviated from the plan

---

## HANDOFF PROTOCOL

When one agent role completes work that another role depends on:

### The completing role must:
1. Update the task status in `PRD.md`
2. List any assumptions made or deviations from the spec
3. Note any known limitations or gotchas

### The receiving role must:
1. Verify the handoff meets the acceptance criteria
2. If it doesn't, set the task back to `IN PROGRESS` with a note explaining what's missing
3. If it does, proceed with their own dependent task

---

## CONFLICT RESOLUTION

When two approaches conflict (e.g., frontend wants X but backend says Y):

### Level 1: Check the docs
- Does the architecture doc already specify the approach? Follow it.

### Level 2: Check the PRD
- Does the PRD acceptance criteria imply one approach over another? Follow it.

### Level 3: Prefer simplicity
- Choose the approach with fewer moving parts, fewer dependencies, and less custom code.

### Level 4: Ask the user
- If none of the above resolve it, document both options with pros/cons in the relevant task's notes and ask the user.

---

## SELF-REVIEW PROTOCOL

Since all roles are executed by the same AI, simulate review by doing a second pass:

1. After completing a task, mentally switch to the "QA Engineer" role
2. Read the code as if you didn't write it
3. Ask: "Would I approve this PR?"
4. Check the quality gate checklist above
5. If anything fails, fix it before marking the task as `DONE`

---

## ROLLBACK RULES

If a task's implementation breaks something that was previously working:
1. Revert the breaking change immediately
2. Do not attempt to fix-forward under pressure
3. Understand *why* it broke before trying again
4. If the architecture doc didn't account for this interaction, update the architecture doc
