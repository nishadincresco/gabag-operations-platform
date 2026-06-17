---
name: ci-cd
description: Use this skill whenever creating, editing, or debugging CI/CD pipeline files — including GitHub Actions workflows, the Amplify build spec, adding a new CI job, changing trigger branches, fixing a failing pipeline step, or wiring a new secret into CI. Read this before editing any .github/workflows/*.yml file or amplify.yml.
---

# Skill: CI/CD Pipeline

## 1. When to use

Read this skill before acting on any of the following:

- Editing `.github/workflows/ci.yml` or `.github/workflows/terraform.yml`
- Editing `amplify.yml`
- Adding a new CI job or step (lint, test, build, deploy, migrate)
- Changing which branches trigger a workflow
- Adding a new GitHub Actions secret to CI
- Debugging a failing pipeline step (migration error, type error, build error, artifact size error)
- Adding a new environment variable that must be available during the Amplify build
- Wiring Terraform plan/apply into CI

Do not use this skill for application-level changes (schema changes, new routes, etc.) — those belong to [[db-migrations]] and [[project-scaffolding]].

---

## 2. Pipeline overview

This project has two CI pipelines and one build spec:

| File | Runner | Triggers | Purpose |
|------|--------|----------|---------|
| `.github/workflows/ci.yml` | GitHub Actions | push + PR on `main`, `dev` | Lint, typecheck, Prisma migrate deploy |
| `.github/workflows/terraform.yml` | GitHub Actions | push + PR on `main`, `dev` | Terraform plan (all); apply (push-only, branch-gated) |
| `amplify.yml` | AWS Amplify build | Every Amplify build (git push triggers via Console) | Install, Prisma generate, build Next.js, shrink artifact |

Amplify builds are triggered by Amplify Console when it detects a push to the connected branch — not by GitHub Actions. GitHub Actions and Amplify run in parallel after a push. Migrations (GitHub Actions) and the Amplify build therefore race. Always make schema changes backward-compatible so the old app version can coexist with the new schema during the transition window. See [[db-migrations]] section 5.

---

## 3. `ci.yml` — lint, typecheck, migrate

### Jobs

| Job | Runs on | Condition | Steps |
|-----|---------|-----------|-------|
| `lint` | ubuntu-latest | always | `bun install --frozen-lockfile` → `bun run lint` |
| `typecheck` | ubuntu-latest | always | `bun install --frozen-lockfile` → `bun run db:generate` → `bun run check-types` |
| `migrate` | ubuntu-latest | push to `main` or `dev` only (not PRs) | `bun install --frozen-lockfile` → `bun run db:generate` → `bun run db:migrate:deploy` |

### Branch routing for migrate

```yaml
- name: Migrate (dev / RDS)
  if: github.ref == 'refs/heads/dev'
  env:
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
    DIRECT_URL: ${{ secrets.DATABASE_URL }}
  run: bun run db:migrate:deploy

- name: Migrate (prod / RDS)
  if: github.ref == 'refs/heads/main'
  env:
    DATABASE_URL: ${{ secrets.PROD_DATABASE_URL }}
    DIRECT_URL: ${{ secrets.PROD_DATABASE_URL }}
  run: bun run db:migrate:deploy
```

`DATABASE_URL` → dev RDS. `PROD_DATABASE_URL` → prod RDS. These must match what Terraform sets in Amplify env vars.

### Secrets consumed by `ci.yml`

| Secret name | Used by | Where to get it |
|-------------|---------|----------------|
| `DATABASE_URL` | `typecheck`, `migrate` (dev) | Dev RDS connection string from `.env` after `aws-setup.sh` |
| `PROD_DATABASE_URL` | `migrate` (prod) | Prod RDS connection string (same format, prod DB name) |

### Bun conventions

```yaml
- uses: oven-sh/setup-bun@v2
  with:
    bun-version: "1.3.12"

- run: bun install --frozen-lockfile
```

Always use `oven-sh/setup-bun@v2` with the pinned `bun-version: "1.3.12"`. Never use `npm ci`, `yarn install`, or `pnpm install`. Never use `bun ci` — it does not exist; the correct command is `bun install --frozen-lockfile`.

The `setup-bun` action caches `~/.bun/install/cache` automatically when `bun-version` is specified — do not add a separate cache step for bun.

---

## 4. `terraform.yml` — plan and apply

### Job structure

```
push/PR
  └─► shared   (always first — VPC + RDS)
        └─► matrix-prep   (builds dev + prod matrix JSON)
              └─► terraform   (fan-out: dev, prod)
```

### Job: `shared`

- Runs `terraform init` + `terraform plan` on every trigger
- Runs `terraform apply -auto-approve` only on push to `dev` or `main`
- AWS credentials: `aws-actions/configure-aws-credentials@v4`, region `eu-west-1`

### Job: `terraform` (matrix)

- Needs: `[shared, matrix-prep]`
- Matrix: `dev` (apply branch: `dev`) and `prod` (apply branch: `main`)
- Plan always; apply only when `github.ref == matrix.apply_branch`
- Working directory: `terraform/envs/${{ matrix.env }}`

### Secrets consumed by `terraform.yml`

| Secret | Purpose |
|--------|---------|
| `AWS_ACCESS_KEY_ID` | Terraform AWS provider auth |
| `AWS_SECRET_ACCESS_KEY` | Terraform AWS provider auth |
| `DB_PASSWORD` | `TF_VAR_db_password` for shared + dev + prod |
| `AUTH_SECRET` | `TF_VAR_auth_secret` for dev + prod |
| `CRON_SECRET` | `TF_VAR_cron_secret` for dev + prod |
| `S3_ACCESS_KEY_ID` | `TF_VAR_s3_access_key_id` for dev + prod |
| `S3_SECRET_ACCESS_KEY` | `TF_VAR_s3_secret_access_key` for dev + prod |

Pass secrets as `TF_VAR_*` environment variables — never as `-var` CLI flags, and never in `terraform.tfvars`. See [[iac-terraform]] section 7 for the full secret-passing pattern.

---

## 5. `amplify.yml` — Amplify build spec

The Amplify build spec runs inside the Amplify build environment, not GitHub Actions. It is a YAML file at the repo root consumed directly by AWS Amplify.

### preBuild phase

```
1. Export REPO_ROOT (git rev-parse --show-toplevel)
2. corepack enable
3. npm install -g bun          ← Amplify image does not ship bun
4. bun install --frozen-lockfile --linker=hoisted
5. prisma generate (gated: test -n "$DATABASE_URL")
```

**Critical**: `--linker=hoisted` is required in both `bun install` and `bunfig.toml`. Amplify's WEB_COMPUTE Lambda packaging looks for `apps/web/node_modules/next/package.json`. Bun's default isolated linker uses a `.bun` symlink store that the Lambda packager cannot follow. Without `linker = "hoisted"` the app boots as a blank page with no errors.

### build phase

```
1. Write .env.production from Amplify Console env vars (node script)
2. rm -rf apps/web/node_modules packages/types/dist   (stale cache protection)
3. bun x turbo run build --filter=@repo/types --force  (must emit dist/ first)
4. Verify packages/types/dist/index.js exists
5. rm -rf node_modules/@repo/types + re-symlink         (stale cache protection)
6. bun x turbo run build --filter=web --force
7. Verify apps/web/.next/required-server-files.json exists
8. Shrink artifact (see below)
9. Symlink apps/web/node_modules/next → repo-root/node_modules/next
```

### Why `.env.production` must be written at build time

Next.js SSR on Amplify WEB_COMPUTE cannot read Amplify Console environment variables at Lambda runtime — they are only available during the build step. The `amplify.yml` build phase writes all required keys to `apps/web/.env.production` using a Node.js inline script so Next.js can read them at `process.env.*` during SSR.

Keys written to `.env.production`:
```
DATABASE_URL, DIRECT_URL, AUTH_SECRET, NEXTAUTH_SECRET, AUTH_TRUST_HOST,
NEXTAUTH_URL, AUTH_URL, NEXT_PUBLIC_APP_URL, S3_ACCESS_KEY_ID, S3_SECRET_ACCESS_KEY,
S3_REGION, S3_BUCKET_NAME, S3_PUBLIC_URL, CRON_SECRET, NODE_ENV
```

When adding a new env var that must be available at SSR runtime, add it to **both**:
1. The `keys` array in the `amplify.yml` inline Node.js script
2. The `amplify_env` local in `terraform/envs/dev/main.tf` and `terraform/envs/prod/main.tf`

See [[env-config]] for the full list of required keys and the sync checklist.

### Artifact shrink (230 MB Amplify limit)

Amplify SSR artifacts are capped at 230 MB. The build phase includes a shrink step that:

1. Deletes `.next/cache`, `.next/standalone` (not needed for SSR Lambda)
2. Copies only PostgreSQL Prisma runtime packages into `.next/node_modules/`
3. Symlinks hashed `@prisma/client-<hash>` packages to `client/`
4. Deletes non-PostgreSQL WASM runtimes from `@prisma/client/runtime/`
5. Deletes `.map` files, `generator-build/`, trace files

If a new package is needed at SSR runtime (e.g. a new AWS SDK client), add a `cp -a` for it inside the shrink block. Otherwise the Lambda will fail to import it at runtime with a `MODULE_NOT_FOUND` error.

### Artifacts and cache

```yaml
artifacts:
  baseDirectory: apps/web/.next
  files:
    - "**/*"
cache:
  paths:
    - node_modules/**/*
    - node_modules/.prisma/**/*
    - apps/web/.next/cache/**/*
    - ~/.bun/install/cache/**/*
```

---

## 6. Trigger and branch conventions

| Branch | `ci.yml` | `terraform.yml` migrate job | Amplify environment |
|--------|-----------|-----------------------------|---------------------|
| `dev` | lint + typecheck + migrate (dev RDS) | shared apply + dev apply | dev Amplify app |
| `main` | lint + typecheck + migrate (prod RDS) | shared apply + prod apply | prod Amplify app |
| PR (any) | lint + typecheck only (no migrate) | plan only (no apply) | no Amplify build (Console-gated) |

Both `main` and `dev` are protected branches. Direct pushes are restricted; all changes come through PRs. The `migrate` job uses `github.event_name == 'push'` to gate apply — PRs only plan.

---

## 7. GitHub Actions secrets reference

All secrets are set at: `Settings → Secrets and variables → Actions` in the GitHub repo.

| Secret | Required by | Description |
|--------|-------------|-------------|
| `AWS_ACCESS_KEY_ID` | `terraform.yml` | IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | `terraform.yml` | IAM user secret key |
| `DATABASE_URL` | `ci.yml`, `terraform.yml` | Dev RDS PostgreSQL connection string |
| `PROD_DATABASE_URL` | `ci.yml`, `terraform.yml` | Prod RDS PostgreSQL connection string |
| `DB_PASSWORD` | `terraform.yml` | RDS master password (TF_VAR_db_password) |
| `AUTH_SECRET` | `terraform.yml` | NextAuth secret (TF_VAR_auth_secret) |
| `CRON_SECRET` | `terraform.yml` | Cron bearer token (TF_VAR_cron_secret) |
| `S3_ACCESS_KEY_ID` | `terraform.yml` | S3 IAM key (TF_VAR_s3_access_key_id) |
| `S3_SECRET_ACCESS_KEY` | `terraform.yml` | S3 IAM secret (TF_VAR_s3_secret_access_key) |
| `GITHUB_ACCESS_TOKEN` | `terraform.yml` | GitHub PAT for Amplify → GitHub connection (TF_VAR_github_access_token) |

After running `aws-setup.sh`, copy the values from `.env` and `.tf-secrets` into GitHub Actions secrets manually. There is no automated sync.

---

## 8. Adding a new CI step

### Adding a new job to `ci.yml`

```yaml
jobs:
  my-new-job:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
        with:
          bun-version: "1.3.12"
      - run: bun install --frozen-lockfile
      - run: bun run my-script
```

Always start from `actions/checkout@v4` and `oven-sh/setup-bun@v2`. Do not reuse outputs from other jobs unless they are explicitly passed via `outputs:` — each job starts from a fresh runner.

### Adding a new env var to the Amplify build

When a new third-party service requires keys at SSR runtime:

1. Add the key to the `keys` array in `amplify.yml` build phase inline script
2. Add the key to `amplify_env` in `terraform/envs/dev/main.tf` and `terraform/envs/prod/main.tf`
3. Add a Terraform variable for it in `terraform/envs/dev/variables.tf` and `prod/variables.tf`
4. Add the secret to GitHub Actions secrets (`terraform.yml` will push it to Amplify)
5. Add the key to `.env.example`
6. Add the key to `turbo.json` `globalEnv`

See [[env-config]] for the full new-service checklist.

---

## 9. Do not

| Antipattern | Why |
|-------------|-----|
| Use `npm`, `yarn`, or `pnpm` in any workflow step | Package manager is `bun@1.3.12` — use `bun install --frozen-lockfile` |
| Use `bun ci` | This command does not exist; the correct equivalent is `bun install --frozen-lockfile` |
| Run `terraform apply` without `shared` completing first | `dev` and `prod` read shared state via `terraform_remote_state` — applying them before `shared` causes a plan failure |
| Hardcode secrets as `env:` values in workflow YAML | Use `${{ secrets.SECRET_NAME }}` exclusively — hardcoded values appear in logs and git history |
| Add secrets as `-var` flags to `terraform` commands | Terraform logs commands; secrets would appear in the CI log. Use `TF_VAR_*` env vars |
| Add `DATABASE_URL` to the `amplify.yml` env block at the top-level | It would be visible in the Amplify console build log; it is written to `.env.production` via the inline Node.js script instead |
| Add a new required env var to `amplify.yml` without also adding it to Terraform `amplify_env` | The Amplify Console branch would not have the var set, causing the build to write an empty value to `.env.production` |
| Pin action versions with `@main` or `@latest` | Pin to a tag (`@v4`) or commit SHA; `@latest` is unpinned and breaks silently on major version bumps |
| Add a `bun.lock` file to `.gitignore` | The lockfile must be committed for `--frozen-lockfile` to work in CI |
| Modify `amplify.yml` without testing the build on the dev Amplify app first | Amplify build errors have a slow feedback loop — always validate on dev before pushing to main |

---

## 10. Debugging common failures

### `bun install --frozen-lockfile` fails in CI

Cause: `bun.lock` is out of sync with `package.json`. Run `bun install` locally, commit the updated `bun.lock`, and push.

### `bun run db:generate` fails in CI with "DATABASE_URL not set"

Cause: The `DATABASE_URL` secret is missing or has an incorrect name. Go to **Settings → Secrets → Actions** and confirm `DATABASE_URL` exists and matches the dev RDS connection string.

### `bun run check-types` fails with Prisma type errors

Cause: `db:generate` must run before `check-types`. Confirm `turbo.json` has `"check-types": { "dependsOn": ["^build", "^check-types", "^db:generate"] }` and the CI `typecheck` job runs `bun run db:generate` before `bun run check-types`.

### Amplify build fails: "Artifact size exceeds 230 MB"

Cause: A new package was added that is needed at SSR runtime but was not included in the shrink step. Add a `cp -a "$REPO_ROOT/node_modules/<pkg>" "$ARTIFACT_NM/<pkg>"` line inside the shrink block in `amplify.yml`.

### Amplify app loads as blank page after deploy

Cause: `--linker=hoisted` is missing. Confirm `bunfig.toml` has `linker = "hoisted"` and `amplify.yml` passes `--linker=hoisted` to `bun install`.

### Amplify build fails: "ERROR Set DATABASE_URL in Amplify Environment variables"

Cause: `DATABASE_URL` is not set on the Amplify app. Run `terraform apply` in `terraform/envs/dev/` (or `prod/`) to push the env vars to Amplify Console, then trigger a new build.

### Terraform apply fails: "state lock acquired by another process"

Cause: A previous apply was interrupted and left a DynamoDB lock. Check if another apply is running. If not, manually delete the lock item from the DynamoDB table: `aws dynamodb delete-item --table-name <project>-terraform-locks --key '{"LockID": {"S": "..."}}'`.

### `prisma migrate deploy` fails in CI with "schema drift detected"

Cause: The database schema was modified outside of Prisma Migrate (e.g. a manual `psql` command). Run `prisma migrate diff` to identify the drift, create a migration that restores the expected state, and push it. See [[db-migrations]] section 8.
