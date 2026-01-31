# 02 — DEVELOPMENT GUIDELINES

Mandatory principles for all implementation work. Violations are blockers — no exceptions.

---

## PRINCIPLE 1: SINGLE SOURCE OF TRUTH

- `PRD.md` is the only place where task status lives
- If a task isn't in the PRD, it doesn't exist
- If the PRD says a task is done, it's done. If code disagrees, the code is wrong — fix it
- Never track status in comments, TODOs, or separate spreadsheets

## PRINCIPLE 2: ARCHITECTURE BEFORE CODE

- No implementation begins without a written architecture document
- Architecture decisions are written in `01-TECHNICAL-ARCHITECTURE.md`
- If you're about to write code and there's no doc explaining *why* this component exists, stop and write the doc first
- Component boundaries must be defined before components are built

## PRINCIPLE 3: TYPE SAFETY IS NON-NEGOTIABLE

- If the language supports types, use strict mode
- TypeScript: `strict: true` in tsconfig, no `any` without a comment explaining why
- Python: type hints on all function signatures, mypy or pyright in CI
- No runtime type errors should be possible for known data shapes

## PRINCIPLE 4: ONE THING PER COMMIT

- Each commit does exactly one thing
- Conventional commit format: `type(scope): description`
  - Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `style`, `perf`
- If you can't describe the commit in one line, it's doing too many things — split it

## PRINCIPLE 5: TESTS ARE NOT OPTIONAL

- Every feature has at least one test
- Critical paths (auth, payments, data mutations) must have integration tests
- Test the behavior, not the implementation
- A feature without tests is not complete, regardless of what the code looks like

## PRINCIPLE 6: NO DEAD CODE

- Do not leave commented-out code in the codebase
- Do not leave unused imports, variables, or functions
- Do not leave TODO comments that aren't tracked in the PRD
- If something isn't needed yet, don't write it yet

## PRINCIPLE 7: ACCESSIBILITY AND PERFORMANCE FROM DAY ONE

- Semantic HTML on all user-facing components
- Keyboard navigation must work
- Lighthouse score > 90 for performance and accessibility on all pages
- No layout shift on initial load
- Images must be lazy-loaded and properly sized

## PRINCIPLE 8: SECURITY BY DEFAULT

- Environment variables for all secrets — never hardcode
- Input validation on all user-facing inputs (client AND server)
- CSRF protection on all state-changing endpoints
- SQL injection protection (parameterized queries or ORM)
- Rate limiting on authentication endpoints
- Dependencies must be pinned and audited

---

## ENFORCEMENT

These principles are enforced through the quality gates defined in `docs/04-AGENT-PROTOCOL.md`. A task cannot be marked as complete unless all applicable principles are satisfied.
