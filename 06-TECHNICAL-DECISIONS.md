# 06 — TECHNICAL DECISIONS

How to choose and document the tech stack. You are free to pick any stack — but you must justify it.

---

## DECISION PROCESS

For each layer of the stack (frontend, backend, database, auth, hosting, CI/CD):

### 1. List at least 3 candidates
Do not default to a familiar stack without considering alternatives.

### 2. Evaluate against these criteria

| Criterion | Weight | Description |
|-----------|--------|-------------|
| **Fit for purpose** | High | Does it naturally solve the project's core problems? |
| **Developer velocity** | High | How fast can we go from idea to working feature? |
| **Deployment simplicity** | High | How easy is it to get from local to production? |
| **Ecosystem maturity** | Medium | Are there libraries, docs, and community support? |
| **Cost at scale** | Medium | What does this cost at 100, 1K, 10K users? |
| **Type safety** | Medium | Does it support strong typing out of the box? |
| **Hiring/AI compatibility** | Low | Can AI tools (Claude, Copilot) work effectively with this? |

### 3. Document the decision

Use this format for each layer:

```markdown
## [Layer]: [Chosen technology]

### Candidates evaluated
1. **[Option A]** — [one-line summary]
2. **[Option B]** — [one-line summary]
3. **[Option C]** — [one-line summary]

### Decision: [Chosen option]

### Rationale
[2-3 sentences explaining why this option won]

### Trade-offs accepted
- [What we're giving up by not choosing the alternatives]

### Reversal cost
- [How hard would it be to switch later? High/Medium/Low]
```

---

## COMMON STACK PATTERNS

These are reference patterns, not prescriptions. Choose what fits the project.

### Pattern A: Modern full-stack JavaScript
- Frontend: Next.js (App Router) + TypeScript + Tailwind
- Backend: Next.js API routes or tRPC
- Database: Supabase (PostgreSQL) or PlanetScale (MySQL)
- Auth: Supabase Auth or NextAuth
- Hosting: Vercel
- Best for: SaaS MVPs, dashboards, CRUD apps

### Pattern B: Python-first
- Frontend: React/Next.js or HTMX
- Backend: FastAPI or Django
- Database: PostgreSQL (via SQLAlchemy or Django ORM)
- Auth: Custom JWT or Django Auth
- Hosting: Railway or Fly.io
- Best for: Data-heavy apps, ML integrations, APIs

### Pattern C: Serverless-first
- Frontend: React/Vue + TypeScript
- Backend: AWS Lambda or Cloudflare Workers
- Database: DynamoDB or Turso
- Auth: Clerk or Auth0
- Hosting: AWS/Cloudflare
- Best for: Event-driven systems, high-scale APIs

### Pattern D: Mobile-first
- Frontend: React Native or Flutter
- Backend: Supabase or Firebase
- Database: Supabase PostgreSQL or Firestore
- Auth: Supabase Auth or Firebase Auth
- Hosting: Expo/EAS or Firebase Hosting
- Best for: Mobile apps with real-time features

### Pattern E: Static + headless
- Frontend: Astro or 11ty
- Backend: Headless CMS (Sanity, Strapi, Contentful)
- Database: CMS-managed
- Auth: Not needed or simple JWT
- Hosting: Netlify or Vercel
- Best for: Content sites, blogs, marketing pages

---

## WHEN TO DEVIATE FROM PATTERNS

- If the project has unique constraints (real-time, offline-first, IoT, etc.), deviate freely
- If the user has expressed a technology preference, honor it unless it's fundamentally unsuitable
- Always document *why* you deviated
