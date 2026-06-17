# Agent.md — GABAG Operations Platform

**For:** any AI agent (Claude Code, Cursor, Copilot, Aider) or human contributor writing code in this repo.

**Status:** these conventions reflect the codebase as scaffolded. Update this file when reality shifts — then it stays true.

---

## 1. Project at a glance

Swiss sanitary items.

- **Stack:** Next.js 16 App Router + Tailwind 4 + shadcn/ui, Prisma 7 + PostgreSQL 16, NextAuth v5, AWS Amplify (WEB_COMPUTE), Terraform (3-env), GitHub Actions CI/CD, Bun 1.3.12
- **Monorepo:** Turborepo + Bun workspaces — `apps/web` + `packages/*`
- **Region:** eu-west-1

---

## 2. Reading order

Before making any change, read in this order:

1. **This file** — locked invariants, anti-patterns, PR standards
2. **`CLAUDE.md`** — Claude Code–specific rules, file placement, build commands
3. **`.claude/skills/<topic>/SKILL.md`** — deep-dive per-topic (auto-loaded by Claude Code based on task context):

| Skill | When it is loaded |
|---|---|
| `bootstrap` | Setting up the project on a new machine or provisioning AWS for the first time |
| `architecture` | Before any structural change, package move, or auth boundary change |
| `app-development` | Creating pages, API routes, components, Server Actions, cron jobs, S3 uploads |
| `auth` | Touching `auth.ts`, `auth.config.ts`, `middleware.ts`, session access, RBAC |
| `db-migrations` | Schema changes, `prisma migrate`, adding indexes, backfilling data |
| `env-config` | Adding env vars, rotating secrets, onboarding new services |
| `iac-terraform` | Any `.tf` file, new AWS resource, Terraform plan/apply |
| `ci-cd` | GitHub Actions workflows, `amplify.yml`, CI secrets, deploy pipeline |
| `observability` | CloudWatch logs, alarms, metric filters, structured logging |
| `project-scaffolding` | Adding new apps or packages to the monorepo |

4. **`.env.example`** — canonical list of required environment variables

---

## 3. Architecture invariants (locked)

These cannot change without an explicit decision documented in `docs/adr/`. They encode lessons that are not obvious from reading the code.

| Invariant | Why it is locked |
|---|---|
| `bun@1.3.12` everywhere — no npm/yarn/pnpm | Amplify build uses `--linker=hoisted`; different Bun versions have different linker defaults that produce blank-page deploys |
| `@repo/db` is the only place `PrismaClient` is instantiated | Multiple PrismaClient instances exhaust the RDS connection pool on serverless cold-starts |
| All external API calls go through `lib/services/` | Service modules are the single place for auth headers, rate limiting, logging, and error normalisation |
| `middleware.ts` imports only `auth.config.ts`, never `auth.ts` | `auth.ts` imports Node.js-only modules; the Edge runtime crashes at build time if they are imported in middleware |
| File uploads use presigned S3 URLs, never proxied through Next.js | Amplify Lambda has a 6 MB request body limit; proxied uploads fail silently for files over that size |
| All server-side logging uses `@repo/logger`, never `console.log` | CloudWatch metric filters match `"level":"error"` in JSON; `console.log` produces unstructured text that alarms cannot detect |
| `eu-west-1` is the default AWS region | All Terraform state, RDS, S3, Amplify, EventBridge resources are in one region; changing regions requires full infra rebuild |

---

## 4. Run / build / test

```bash
# Install (always from monorepo root)
bun install

# Dev
bun run dev             # apps/web on :3000

# Build chain
bun run db:generate     # regenerate Prisma client (after schema changes)
bun run check-types     # typecheck all packages (runs db:generate first via turbo)
bun run lint            # ESLint across all packages
bun run build           # production build

# Database
bun run db:migrate      # create a new migration (dev only, against local PostgreSQL)
bun run db:migrate:deploy  # apply pending migrations (CI/production)
bun run db:seed         # seed admin user (dev only)
```

**Always run `bun run check-types` after any code change before committing.** Do not run `tsc --noEmit` directly inside a package — it bypasses Turbo's dependency graph and will not pick up Prisma type generation.

---

## 5. Anti-patterns — and what happens when you hit them

These are real failure modes, not theoretical risks. Each one has a characteristic symptom that is hard to diagnose without knowing the root cause.

| Antipattern | What actually happens |
|---|---|
| Missing `--linker=hoisted` in `amplify.yml` | App deploys, build exits 0, URL opens to a blank white page, zero browser errors |
| New env var added to code but not to the `amplify.yml` key list | `process.env.MY_VAR` is `undefined` at SSR runtime; API calls using it fail with a cryptic error |
| New SSR-runtime package not added to the artifact shrink `cp -a` block | Lambda cold-start throws `MODULE_NOT_FOUND`; all pages return 500 |
| `prisma migrate dev` run against the shared RDS URL | Prisma may offer to reset the database; if accepted, all dev data is lost for all team members |
| `CREATE INDEX` without `CONCURRENTLY` on a live table | Full table exclusive lock; all queries queue behind the index build; app appears hung |
| `console.log` for errors instead of `@repo/logger` | Errors do not trigger the `AppErrorCount` CloudWatch alarm; production errors go undetected |
| Importing `@repo/db` from a Client Component | Build succeeds; runtime crash with `ReferenceError: require is not defined` on page load |
| `auth()` call missing from a protected API route | Route is publicly accessible if the middleware matcher ever excludes it |
| Password with `@` or `:` in `DATABASE_URL` without URL-encoding | `PrismaClientInitializationError: Can't reach database server` despite correct host and port |
| `terraform apply dev` before `terraform apply shared` | `Error: Invalid data source — data.terraform_remote_state.shared` — plan fails immediately |
| Adding a `tailwind.config.ts` file | `bunx shadcn@latest add` writes v3-style CSS that conflicts with the v4 `globals.css` setup |
| Running `bun install` inside a package directory | Creates a nested `bun.lock`; workspace resolution breaks across the monorepo |
| `bun.lock` added to `.gitignore` | `bun install --frozen-lockfile` fails in CI; build is non-reproducible |

---

## 6. PR and commit standards

### Branch naming
```
feat/<short-kebab-description>
fix/<short-kebab-description>
chore/<short-kebab-description>
docs/<short-kebab-description>
```

### Commit messages — Conventional Commits
```
feat(api): add invoice creation endpoint
fix(auth): handle expired session redirect on Edge
chore(deps): bump next to 16.1.0
docs: update db-migrations skill with backfill pattern
```

Body explains **why**, not what. The diff already shows what changed.

### PR scope
One concern per PR. Do not bundle a feature with a schema change with a dependency bump. If two changes are genuinely inseparable (the feature exposes an existing bug that makes the PR a regression without the fix), call it out explicitly in the PR body.

### Before marking a PR ready for review
- [ ] `bun run check-types` passes
- [ ] `bun run lint` passes with zero warnings
- [ ] `bun run build` succeeds locally (catches unused-var ESLint errors that `check-types` misses)
- [ ] If the PR includes a schema change: the `migrate` CI job passed on the `dev` branch and the Amplify dev build succeeded
- [ ] PR description has: What changed / Why / How to test

### Merging
- Squash-merge is the default.
- `main` is production — never push directly.
- `dev` is staging — merges to `dev` trigger the dev Amplify build and dev database migration.

---

## 7. Review checklist

Run top-to-bottom on every PR.

**Scope**
- [ ] PR title is Conventional Commits
- [ ] One concern per PR — no unrelated commits bundled in
- [ ] PR description has What / Why / How to test

**Architecture**
- [ ] No `new PrismaClient()` outside `packages/db/src/index.ts`
- [ ] No external API calls outside `lib/services/`
- [ ] No `@repo/db` or `@repo/logger` imported in a Client Component
- [ ] `middleware.ts` imports only `auth.config.ts` — not `auth.ts`
- [ ] File uploads use presigned S3 URLs — not proxied through Next.js

**Auth**
- [ ] Protected API routes call `auth()` and return 401 before any DB operation
- [ ] Protected Server Components call `auth()` and `redirect("/login")` before fetching data
- [ ] `auth.config.ts` has `trustHost: true` (required for Amplify behind load balancer)

**Data / migrations**
- [ ] Schema changes are backwards-compatible (nullable additions first; drops in a follow-up)
- [ ] Migrations converge in one clean step — no trial-and-error sequences committed
- [ ] Any new `CREATE INDEX` uses `CONCURRENTLY` and the `-- prisma-migrate: disable-transactions` directive
- [ ] No `prisma migrate dev` command documented for the shared RDS URL

**CI / Env**
- [ ] New env var added to: `.env.example`, `turbo.json` globalEnv, `amplify.yml` key list, Terraform `amplify_env`
- [ ] Secrets passed as `TF_VAR_*` — not as `-var` CLI flags
- [ ] Actions pinned to a tag (`@v4`) — not `@latest` or `@main`

**Observability**
- [ ] No `console.log` for application errors in production code paths
- [ ] New error paths use `logger.error(...)` with structured context fields
- [ ] Any new SSR-runtime package added to the artifact shrink `cp -a` block in `amplify.yml`

**UI**
- [ ] No files hand-edited in `components/ui/` (shadcn-managed)
- [ ] No `tailwind.config.ts` created
- [ ] Icons use `lucide-react` — no other icon libraries

---

## 8. Security rules

- **Secrets never in source.** No API keys, passwords, or tokens hardcoded in any file, comment, or test fixture.
- **Never commit `.env`, `.env.production`, or `.tf-secrets`.** All three are gitignored. If `git status` shows any as staged, `git rm --cached <file>` and rotate the exposed secret immediately.
- **`NEXT_PUBLIC_` is browser-visible.** Only `NEXT_PUBLIC_APP_URL` carries this prefix. Never prefix `DATABASE_URL`, `AUTH_SECRET`, `S3_SECRET_ACCESS_KEY`, or `CRON_SECRET` with `NEXT_PUBLIC_`.
- **Validate all user input at the boundary.** Parse request bodies with Zod before touching the database. Validate file types and names server-side before generating presigned URLs.
- **Sanitise file paths.** Never use user-supplied filenames directly as S3 keys. Prefix with `uploads/{userId}/{uuid}-{filename}`.
- **`CRON_SECRET` is a bearer token.** The `/api/cron` handler validates `Authorization: Bearer <CRON_SECRET>` on every POST. Never remove this check.

---

## 9. When to write an ADR

Create a document in `docs/adr/` when the decision:
- Introduces or moves a system boundary (new package, new layer, moved responsibility)
- Locks in an invariant AI agents need to enforce going forward
- Costs something to reverse (data-model commitments, dependency choices, infra changes)

Don't write an ADR for a tactical fix or a new feature that fits within the existing architecture. A code comment explaining the WHY is enough for those.

ADRs are numbered sequentially: `docs/adr/0001-<title>.md`, `0002-<title>.md`, etc.
