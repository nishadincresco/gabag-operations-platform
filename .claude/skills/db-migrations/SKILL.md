---
name: db-migrations
description: Use this skill whenever creating, reviewing, or running database migration files — including adding or removing columns, creating or dropping tables, adding indexes, backfilling data, or running migrate commands during deployment. Read this before generating any migration file or running any database schema command.
---

# Skill: Database Migrations

## 1. When to use

Read this skill before acting on any of the following:

- Adding a new model or table to `packages/db/prisma/schema.prisma`
- Adding, renaming, or removing a column on an existing model
- Adding or removing a unique constraint, index, or foreign key
- Backfilling data into existing rows (e.g. populating a new required column)
- Deploying a branch that includes schema changes
- Running any `prisma migrate` or `prisma db push` command
- Debugging a migration that failed during CI or a manual deploy
- Rotating `DATABASE_URL` or `DIRECT_URL` on a database that has pending migrations

Do not run migrations locally against the shared RDS instance — always target a local PostgreSQL instance for development.

---

## 2. File naming and location

### Location

All migration files are managed by Prisma Migrate and live under:

```
packages/db/prisma/
├── schema.prisma        # Source of truth for the schema
└── migrations/
    ├── migration_lock.toml
    ├── 20240101120000_init/
    │   └── migration.sql
    └── 20240115093000_add_user_profile_fields/
        └── migration.sql
```

Never create a `migrations/` folder or `.sql` file by hand. Prisma generates them from your schema diff.

### Naming pattern

Prisma names each migration folder automatically:

```
YYYYMMDDHHMMSS_<snake_case_description>
```

Examples:
- `20240101120000_init`
- `20240210084500_add_email_verified_to_user`
- `20240318160000_create_document_table`
- `20240401093000_add_index_user_email`

The description is what you supply when prompted by `prisma migrate dev`. Make it a present-tense verb phrase in snake_case: `add_`, `create_`, `drop_`, `rename_`, `backfill_`.

### How to create a migration

```bash
# From the monorepo root:
bun run db:migrate
# Prisma prompts: "Name your migration: " → type the snake_case description
# Prisma generates migrations/<timestamp>_<name>/migration.sql and applies it locally
```

After the migration is created, run `bun run db:generate` to regenerate the Prisma client.

---

## 3. Up and down structure

### Prisma migrations are forward-only

Unlike Knex or Flyway, Prisma Migrate does not generate a `down.sql`. Each migration folder contains a single `migration.sql` — always the forward (up) change.

**Rolling back a migration means writing a new forward migration that inverts the change.** There is no `migrate rollback` command.

### What every `migration.sql` must include

At minimum, a migration file must be runnable idempotently within a transaction. Prisma wraps each migration in a transaction automatically unless you use `-- prisma-migrate: <option>` directives.

### Documenting the inverse

For any destructive migration (DROP column, DROP table, ALTER column type), add the inverse SQL as a comment block at the top of `migration.sql` so the rollback path is documented at the point of change:

```sql
-- Inverse (rollback): ALTER TABLE "User" ADD COLUMN "legacyField" TEXT;
-- Run this manually if you need to revert before app code is updated.

ALTER TABLE "User" DROP COLUMN "legacyField";
```

### When Prisma warns you about data loss

When `prisma migrate dev` detects a destructive change (DROP column, ALTER type, etc.), it prints:

```
⚠  Warnings for the current datasource:
   • You are about to drop the column `legacyField` on the `User` table...
```

Do not dismiss this warning by default. Verify that no live data depends on the column and that the rollback inverse is documented before proceeding.

### Marking a failed migration as resolved

If a migration partially applies and fails (e.g. at a constraint violation), Prisma marks it as `failed` in the `_prisma_migrations` table. After fixing the underlying issue, resolve with:

```bash
# Mark as rolled back (reverses partial apply, lets you re-run):
bun x prisma migrate resolve --rolled-back <migration-folder-name>

# Mark as applied (skips re-running, treats it as complete):
bun x prisma migrate resolve --applied <migration-folder-name>
```

Only use `--applied` if you manually ran the SQL and are certain the database is in the expected state.

---

## 4. Safe vs unsafe patterns

### Safe — run on a live PostgreSQL 16 database with no downtime

| Operation | Why safe |
|-----------|---------|
| `CREATE TABLE` | New table, no existing rows affected |
| `ADD COLUMN` with a nullable column (`NULL` default) | PostgreSQL adds the column metadata only; no row rewrites |
| `ADD COLUMN` with a constant `DEFAULT` value (non-volatile) | PostgreSQL 11+ stores the default in catalog, no row rewrite |
| `DROP TABLE` (no foreign key dependents) | Exclusive lock brief, table is empty or pre-drained |
| `CREATE INDEX` (non-unique, with `CONCURRENTLY`) | Does not block reads or writes |
| `ALTER TABLE ... ADD CONSTRAINT ... FOREIGN KEY` (on indexed column) | Validates existing rows but does not block DML |
| `ALTER COLUMN ... SET DEFAULT` | Metadata-only change |
| `ALTER COLUMN ... DROP DEFAULT` | Metadata-only change |
| `DROP COLUMN` (nullable, with no active app references) | Requires schema update deployed first |

### Requires care — may block or require special handling

| Operation | Risk | Mitigation |
|-----------|------|------------|
| `ADD COLUMN NOT NULL` without a `DEFAULT` | Full table rewrite on PostgreSQL <11; blocks writes | Always supply a `DEFAULT` or use the expand–contract pattern |
| `ALTER COLUMN TYPE` (e.g. `TEXT` → `VARCHAR(100)`) | Full table rewrite, exclusive lock | For large tables, use a new column + backfill + swap strategy |
| `CREATE UNIQUE INDEX` (non-concurrent) | Locks the table until complete | Use `CONCURRENTLY` — see section 7 |
| `ADD CONSTRAINT UNIQUE` | Equivalent to a unique index build | Generate the index first with `CONCURRENTLY`, then add constraint using `USING INDEX` |
| `DROP COLUMN` that is still read by deployed app code | App crashes with column-not-found errors | Deploy app code that no longer reads the column first, then drop |
| `RENAME COLUMN` | The old name immediately disappears | Never rename — use expand–contract: add new column, backfill, swap app reads, drop old |
| `RENAME TABLE` / `RENAME MODEL` | Same issue as column rename | Use `@@map` / `@map` in Prisma schema instead of a physical rename |

### Never safe on a live database without downtime

| Operation | Why |
|-----------|-----|
| `TRUNCATE` a table with live traffic | Immediately deletes all rows — irreversible without a backup |
| `DROP TABLE` with active FK references | Cascade-drops child rows or fails, depending on constraint definition |
| `ALTER COLUMN ... SET NOT NULL` without a `DEFAULT` and without a backfill | Any existing `NULL` row causes the migration to fail mid-apply |
| Changing a primary key type (e.g. `Int` → `String`) | Rewrites every FK reference; requires a full migration plan with downtime |

---

## 5. Deployment coupling rules

### How migrations run in this project

Migrations are applied automatically by the CI pipeline (`migrate` job in `.github/workflows/ci.yml`) on every push to `dev` and `main`:

```
push → dev branch  →  migrate:deploy (DATABASE_URL = dev RDS)      → Amplify dev build
push → main branch →  migrate:deploy (PROD_DATABASE_URL = prod RDS) → Amplify prod build
```

`prisma migrate deploy` (used in CI) never creates new migration files — it only applies pending ones from the committed `migrations/` folder.

### Ordering contract

**Migrations must always run before the new app code is live.**

The CI `migrate` job runs first. Only after it succeeds does the Amplify build start (Amplify picks up the new commit and starts its own build pipeline). If the migration job fails, the Amplify build will still start with the new code — which means the new app code could hit an incompatible schema. For destructive changes, use the expand–contract pattern (see below) to avoid this.

### Backward compatibility window

During the window between "migration applied" and "new app code live", the old app version is still serving requests. Your new migration must leave the schema in a state that the old app can still operate against:

| Change type | Backward compatible? |
|-------------|---------------------|
| `ADD COLUMN` nullable | ✅ Yes — old app ignores unknown columns |
| `ADD TABLE` | ✅ Yes — old app doesn't query it |
| `DROP COLUMN` still read by old app | ❌ No — old app crashes |
| `RENAME COLUMN` | ❌ No — old app uses old name |
| `ADD NOT NULL` constraint on column with existing NULLs | ❌ No — old app may insert NULLs |

**Expand–contract pattern** for breaking changes:

1. **Expand**: Add the new column/table (nullable, backward-compatible migration)
2. **Deploy new app code** that writes to both old and new locations
3. **Backfill**: Populate the new column for all existing rows
4. **Contract**: Drop the old column in a follow-up migration after the new app is fully deployed
5. **Clean up**: Remove the dual-write from app code

Never combine steps 1 and 4 into a single migration.

---

## 6. Backfill strategy

### The required three-step pattern

Never add a `NOT NULL` constraint and backfill data in the same migration. Always split into three separate migrations:

**Migration 1 — Add nullable column:**
```sql
ALTER TABLE "User" ADD COLUMN "displayName" TEXT;
```

**Deploy app code** that starts populating `displayName` on new writes (but handles NULL for existing rows).

**Migration 2 — Backfill existing rows:**
```sql
-- Backfill displayName from name for existing rows where it is NULL
UPDATE "User"
SET "displayName" = "name"
WHERE "displayName" IS NULL;
```

**Migration 3 — Add the NOT NULL constraint** (only after all rows are populated):
```sql
ALTER TABLE "User"
ALTER COLUMN "displayName" SET NOT NULL;
```

### Batching for large tables

For tables with more than ~50,000 rows, a single `UPDATE ... WHERE` will hold an exclusive row lock for the entire duration and can cause timeouts or replication lag. Use batched updates instead:

```sql
-- Batched backfill: update 1,000 rows at a time using a CTE loop
-- Run this manually or as a separate script, not inside a Prisma migration
DO $$
DECLARE
  batch_size INT := 1000;
  rows_updated INT;
BEGIN
  LOOP
    UPDATE "User"
    SET "displayName" = "name"
    WHERE id IN (
      SELECT id FROM "User"
      WHERE "displayName" IS NULL
      LIMIT batch_size
    );
    GET DIAGNOSTICS rows_updated = ROW_COUNT;
    EXIT WHEN rows_updated = 0;
    PERFORM pg_sleep(0.1);
  END LOOP;
END $$;
```

For tables with millions of rows, run the batched script as a separate manual operation before creating Migration 3. Do not embed long-running loops inside `migration.sql` — Prisma applies it in a single transaction with a query timeout.

### Never combine backfill + constraint

Running both `UPDATE` and `ALTER COLUMN SET NOT NULL` in one migration risks:
- Transaction timeout on large tables
- Leaving the table in a partially-constrained state on failure
- No way to resume without manually resolving the migration state

---

## 7. Index creation rules

### Always use CONCURRENTLY for new indexes on live tables

Creating an index without `CONCURRENTLY` takes an exclusive lock that blocks all reads and writes for the duration of the build. On any table with live traffic, always use:

```sql
CREATE INDEX CONCURRENTLY "idx_user_email" ON "User" ("email");
```

**Prisma limitation**: `prisma migrate dev` generates standard `CREATE INDEX` (without `CONCURRENTLY`) when you add `@@index` to the schema. For any live table, manually edit the generated `migration.sql` to add `CONCURRENTLY` before committing.

**Important**: `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block. Prisma wraps all migrations in transactions by default. To use `CONCURRENTLY`, add the following directive at the top of `migration.sql`:

```sql
-- This migration creates an index concurrently and must run outside a transaction.
-- prisma-migrate: disable-transactions

CREATE INDEX CONCURRENTLY "idx_user_email" ON "User" ("email");
```

### Unique indexes

Never create a unique index and immediately add a `UNIQUE` constraint in the same migration. Preferred pattern:

```sql
-- prisma-migrate: disable-transactions

-- Step 1: build the index (non-blocking)
CREATE UNIQUE INDEX CONCURRENTLY "idx_user_email_unique" ON "User" ("email");

-- Step 2: add the constraint using the pre-built index (instant, no lock)
ALTER TABLE "User"
ADD CONSTRAINT "User_email_key" UNIQUE USING INDEX "idx_user_email_unique";
```

### Index naming convention

Follow the pattern Prisma uses for auto-generated indexes:

| Index type | Pattern | Example |
|-----------|---------|---------|
| Single-column index | `<Model>_<field>_idx` | `User_email_idx` |
| Multi-column index | `<Model>_<field1>_<field2>_idx` | `User_provider_providerAccountId_idx` |
| Unique constraint | `<Model>_<field>_key` | `User_email_key` |
| Primary key | `<Model>_pkey` | `User_pkey` |

Use these names exactly when writing raw SQL indexes so they match what Prisma would generate and does not produce a diff on the next `migrate dev` run.

---

## 8. Rollback procedure

### Standard rollback (write a new migration)

Prisma has no `rollback` command. To undo a migration:

1. **Update `schema.prisma`** to revert the change (remove the new column/table/index)
2. **Run `bun run db:migrate`** from the monorepo root — Prisma diffs the schema and generates an inverse migration
3. **Name it clearly**: e.g. `revert_add_display_name_to_user`
4. **Review the generated `migration.sql`** — confirm it contains only the expected inverse operations
5. **Commit and push** — CI will apply it on the next push to `dev` or `main`

### Emergency rollback (production failure)

If a migration has been applied to production and the app is down:

1. **Do not attempt to revert state manually by editing `_prisma_migrations`.**
2. Run the inverse SQL manually against the database using a direct `psql` or RDS connection:
   ```bash
   psql "$DATABASE_URL" -c "ALTER TABLE \"User\" DROP COLUMN \"displayName\";"
   ```
3. Mark the failed migration as rolled back in Prisma's tracking table:
   ```bash
   bun x prisma migrate resolve --rolled-back <migration-folder-name>
   ```
4. Add the inverse migration file to `migrations/` (by running `prisma migrate dev` locally against a copy of the prod schema), then push it so the migration history stays consistent.
5. **Notify the team** immediately — production schema divergence must be tracked.

### Verifying state after rollback

```bash
# Confirm no pending migrations remain
bun x prisma migrate status

# Confirm the database matches the schema (no drift detected)
bun x prisma migrate diff \
  --from-schema-datamodel packages/db/prisma/schema.prisma \
  --to-database-url "$DATABASE_URL"
# Expected output: "No difference detected." — any output means schema drift remains
```

If `migrate status` shows any migration as `failed` or `not yet applied`, resolve it before deploying further code.

---

## 9. Staging-first rule

### `dev` branch = staging; `main` branch = production

In this project, the `dev` branch targets the dev RDS database (`DATABASE_URL` secret) and the `main` branch targets the prod RDS database (`PROD_DATABASE_URL` secret). Always merge and validate on `dev` first.

### What "validated on staging" means

A migration is considered validated only when all three conditions are met:

1. **Ran cleanly**: The `migrate` CI job on the `dev` branch completed with exit code 0. Check the GitHub Actions run for the `dev` push.
2. **App still boots**: The Amplify dev build succeeded and the app responds to requests (no `DATABASE_URL` errors, no Prisma query errors in CloudWatch).
3. **Smoke test passes**: Manually exercise the affected feature (create a user, load a page that reads the changed table, etc.) on the dev Amplify URL.

Only after all three pass should you open a PR to `main`.

### Local dev — use `prisma migrate dev` only against local PostgreSQL

Run `bun run db:migrate` locally against a local PostgreSQL instance, not against the shared RDS dev database. The local connection string should be in `.env` pointing to `localhost:5432`. The dev RDS instance is shared — running `migrate dev` against it can shadow-reset it (dropping and recreating the database) if there is schema drift.

To reset a local dev database intentionally:
```bash
bun x prisma migrate reset   # drops + recreates local DB, applies all migrations, runs seed
```

Never run `prisma migrate reset` against a URL pointing to any RDS instance.

---

## 10. Do not

| Antipattern | Why |
|-------------|-----|
| Run `prisma migrate dev` or `prisma migrate reset` against a shared RDS URL | `migrate dev` can shadow-reset the database, destroying all data. Only point it at a local PostgreSQL. |
| Run `prisma db push` against dev or prod RDS | `db push` bypasses the migration system entirely — schema changes are applied without a tracked file, causing state drift and failing the next `migrate deploy` |
| Add a `NOT NULL` column without a `DEFAULT` or backfill on a live table | The migration will fail on any row that lacks a value for the new column |
| Drop a column that is still referenced in deployed app code | The old app version will crash with a column-not-found error during the deployment transition window |
| Rename a column or table using a SQL `RENAME` | The old name disappears immediately; use the expand–contract pattern or Prisma `@map` / `@@map` instead |
| Edit `migration.sql` files that have already been applied to dev or prod | Changing a committed migration that Prisma has already tracked causes a checksum mismatch error on the next `migrate deploy`, breaking CI |
| Delete a migration folder that has been applied anywhere | Same checksum issue — Prisma cannot reconcile missing history |
| Combine a data backfill `UPDATE` with a constraint `ALTER` in one migration | Risk of transaction timeout on large tables and no safe resume point on failure |
| Create an index without `CONCURRENTLY` on a live table | Full table lock blocks all reads and writes for the build duration |
| Skip staging validation and push directly to `main` | Production schema changes that break the app have no fast undo — the rollback requires a new migration and a new deploy cycle |
| Store `DATABASE_URL` or `DIRECT_URL` in `terraform.tfvars` or any committed file | These contain the RDS password and must only exist in `.env` (local), `.tf-secrets` (Terraform), and GitHub Actions secrets |

---

## 11. New migration checklist

Follow these steps every time you make a schema change:

- [ ] **Edit `schema.prisma` only** — never write `migration.sql` by hand
- [ ] **Run `bun run db:migrate` locally** (pointed at a local PostgreSQL, not RDS) to generate the migration file
- [ ] **Inspect the generated `migration.sql`** — confirm it contains exactly what you intended and nothing else
- [ ] **Check for unsafe operations**: if the SQL contains `DROP COLUMN`, `ALTER TYPE`, `RENAME`, or `SET NOT NULL`, re-read sections 4 and 5 before proceeding
- [ ] **Add `CONCURRENTLY`** to any `CREATE INDEX` statement; add the `-- prisma-migrate: disable-transactions` directive if needed (section 7)
- [ ] **Add the inverse SQL as a comment** at the top of `migration.sql` for any destructive operation (section 3)
- [ ] **Run `bun run db:generate`** after the migration to regenerate the Prisma client
- [ ] **Run `bun run check-types`** from the monorepo root — confirms the new schema is type-safe
- [ ] **Test locally**: start the app with `bun run dev` and exercise the affected model
- [ ] **Commit both `schema.prisma` and `migrations/<timestamp>_<name>/migration.sql`** in the same commit
- [ ] **Push to `dev`** and confirm the `migrate` CI job passes (GitHub Actions → `migrate` job → green)
- [ ] **Confirm the Amplify dev build succeeds** and the app boots on the dev URL
- [ ] **Run a smoke test** on the dev Amplify URL against the changed feature
- [ ] **Only then open a PR to `main`** — never skip staging validation
