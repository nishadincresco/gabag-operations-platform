---
name: architecture
description: Use this skill before making any structural change — adding a package, moving code between packages, changing where data fetching happens, or touching the auth boundary. It defines the invariants that cannot be changed without an explicit architectural decision.
---

# Skill: Architecture Invariants

## 1. Read this first

These are locked invariants. They were chosen for specific reasons and encode lessons that are not obvious from reading the code alone. Do not change them without an explicit decision and documentation.

---

## 2. Locked architecture

These cannot change:

| Layer | Technology | Why it is locked |
|---|---|---|
| Package manager | `bun@1.3.12` | Amplify build uses `npm install -g bun` then `--linker=hoisted`; a different version requires re-testing the Lambda packager compatibility |
| Monorepo tool | Turborepo | Task graph encodes `db:generate → check-types` ordering; switching invalidates the CI cache strategy |
| Frontend | Next.js 16 + App Router | The Amplify `WEB_COMPUTE` platform assumes Next.js SSR conventions; migrating requires IaC changes |
| Auth | NextAuth v5 | The Edge split (`auth.config.ts` / `auth.ts`) and the Prisma adapter shape are tightly coupled; re-implementing would break sessions for active users |
| Database | PostgreSQL 16 on RDS | The Terraform `shared` env creates a single RDS instance shared between dev and prod logical DBs; migrating requires full infrastructure rebuild |
| Hosting | AWS Amplify WEB_COMPUTE | Amplify, EventBridge, IAM, Route53, and S3 are all wired by Terraform as a unit |
| Region | `eu-west-1` (default) | All resources are in one region for latency and cost; cross-region changes require re-running all Terraform envs |

---

## 3. Package boundary rules

These rules prevent the most common class of bugs in monorepos — a package importing from a peer, a client importing from a server-only module, or business logic leaking into the transport layer.

### 3.1 Database access
`@repo/db` is the **only** place that instantiates `PrismaClient`. Never write `new PrismaClient()` outside `packages/db/src/index.ts`.

**Why:** Multiple PrismaClient instances create independent connection pools. On Amplify's serverless Lambda, each cold start creates a new pool that is never reused, exhausting the RDS connection limit under moderate traffic.

### 3.2 External API calls
All external API calls go through `lib/services/` in `apps/web`. Never call external services directly from a page, component, or Server Action.

**Why:** Service modules are the single place to add auth headers, rate limiting, error normalisation, and logging. Calling external APIs from pages or components spreads this concern across the codebase and makes it invisible to reviewers.

### 3.3 Client components
Never import `@repo/db`, `@repo/logger`, or any Node.js-only module into a Client Component or any file that could be bundled for the browser.

**Why:** These modules use Node.js APIs (`process`, `fs`, `net`) that do not exist in the browser or Edge runtime. The import will succeed at build time (Next.js tree-shakes aggressively) but crash at runtime in a way that is difficult to debug.

### 3.4 `auth.ts` vs `auth.config.ts` in middleware
`middleware.ts` must only import from `auth.config.ts`, never from `auth.ts`.

**Why:** `auth.ts` imports Prisma and bcrypt — both Node.js-only. `middleware.ts` runs on the Edge runtime (V8 isolate, no Node.js). Importing `auth.ts` in middleware causes a build-time error: `Module not found: Can't resolve 'net'`.

### 3.5 No cross-app imports
`apps/web` must not import from another app. If code is needed by multiple apps, it belongs in `packages/`.

---

## 4. Data layer invariants

### 4.1 All writes validate first
Every write to the database goes through a Zod parse before touching Prisma. Never call `prisma.create` or `prisma.update` with unchecked user input.

### 4.2 Session is checked before every protected resource
API routes call `auth()` at the top of the handler and return 401 before any database operation. Server Components call `auth()` and `redirect("/login")` before rendering any data. Do not rely on middleware alone as the auth guard — middleware is defence-in-depth, not the primary check.

**Why:** Middleware runs on a subset of routes matched by `config.matcher`. If a route is accidentally excluded from the matcher, it has no protection. Routes that check `auth()` internally are always protected regardless of middleware.

### 4.3 Presigned URLs, not proxy uploads
File uploads go directly from the browser to S3 via a presigned URL. Never proxy file content through the Next.js server.

**Why:** Amplify's WEB_COMPUTE Lambda has a 6 MB request body limit. Proxying a file upload through the Next.js handler would fail for any file over that limit with a cryptic 413 error that does not mention the Lambda constraint.

### 4.4 Structured logging, not `console.log`
All server-side logging goes through `@repo/logger`. Never use `console.log` for application events in production code paths.

**Why:** CloudWatch metric filters match against JSON fields (`"level":"error"`, `"statusCode":5`). `console.log` produces unstructured text that the metric filters skip, so errors logged via `console.log` do not trigger alarms. See [[observability]].

---

## 5. Anti-patterns — and what happens when you hit them

These are the patterns most likely to cause silent production failures. Each one has a characteristic failure mode.

| Antipattern | What actually happens |
|---|---|
| Missing `--linker=hoisted` in `amplify.yml` | App deploys successfully, URL loads a blank white page, zero browser console errors, 200 status code |
| New env var added to code but not to the `amplify.yml` key list | `process.env.MY_VAR` is `undefined` at SSR runtime; API calls using it fail with a cryptic auth or config error |
| New SSR-runtime package not added to the artifact shrink `cp -a` block | Lambda cold-start throws `MODULE_NOT_FOUND` for that package; all pages return 500 |
| `prisma migrate dev` run against the shared RDS URL | Prisma detects schema drift, offers to reset the database, deletes all dev data if accepted |
| `CREATE INDEX` without `CONCURRENTLY` on a live table | Full table exclusive lock; all queries queue behind the index build; app appears hung |
| `console.log` for errors instead of `@repo/logger` | Errors do not trigger the `AppErrorCount` CloudWatch alarm; production errors go undetected |
| Importing `@repo/db` from a Client Component | Build succeeds; runtime crash with `ReferenceError: require is not defined` on first page load |
| `auth()` call missing from a protected API route | Route is publicly accessible if the middleware matcher ever excludes it |
| Password with `@` or `:` in `DATABASE_URL` without URL-encoding | `PrismaClientInitializationError: Can't reach database server` despite correct host/port |
| `terraform apply dev` before `terraform apply shared` | `Error: Invalid data source — data.terraform_remote_state.shared` — plan fails immediately |

---

## 6. Architectural decision process

When a change requires modifying a locked invariant (section 2) or a package boundary rule (section 3):

1. Stop and document the decision before writing code.
2. Write an ADR in `docs/adr/` explaining: what is changing, why the current approach is insufficient, what the new approach is, and what the migration path is.
3. Get explicit sign-off before implementing.
4. Update this skill file and `Agent.md` to reflect the new invariant.

Small tactical changes (adding a new API endpoint, a new Prisma model, a new shadcn component) do not need an ADR. Changes that move a package boundary, introduce a new runtime, or change how auth works do.
