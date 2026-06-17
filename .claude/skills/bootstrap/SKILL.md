---
name: bootstrap
description: Use this skill to set up this project from scratch on a new machine, provision AWS infrastructure for the first time, or onboard a new team member. Invoke /bootstrap at the start of any new environment setup. This skill is executable — Claude will walk through each step and run the commands.
---

# Skill: Project Bootstrap

## What this skill does

This skill takes the project from a fresh clone to a fully operational environment:
local dev running → AWS infrastructure provisioned → GitHub Actions configured →
first Amplify deployment live.

Work through the steps in order. Each step has a verification gate — do not proceed
to the next step until the current one passes.

---

## Step 1 — Prerequisites

Verify these tools are installed before touching anything else:

```bash
bun --version         # must be ≥ 1.3.12
aws --version         # must be aws-cli/2.x
terraform --version   # must be ≥ 1.7
git --version
```

Verify AWS credentials are configured and working:

```bash
aws sts get-caller-identity
# Must return: Account, UserId, Arn — no error
```

Also needed: a **GitHub Personal Access Token** (classic PAT) with `repo` + `workflow` scopes.

If any prerequisite is missing, stop here and install it. Continuing without valid AWS credentials
will produce cryptic errors inside Terraform that are hard to distinguish from real infrastructure failures.

---

## Step 2 — Clone and install

```bash
git clone https://github.com/<org>/<repo>.git
cd <repo>
bun install --linker=hoisted
```

The `--linker=hoisted` flag is critical here too, not just in Amplify — it ensures node_modules
are laid out the same way locally as they will be in the Amplify SSR Lambda.

**Verify:**
```bash
ls node_modules/next/package.json   # must exist, not a dangling symlink
```

---

## Step 3 — Local environment file

```bash
cp .env.example .env
```

Open `.env` and fill in the minimum required for local work:

```env
SEED_ADMIN_EMAIL=admin@example.com
SEED_ADMIN_PASSWORD=a-strong-password-here

# The remaining vars (DATABASE_URL, AUTH_SECRET, S3_*, etc.)
# will be filled in by the Terraform step below.
# For now, point DATABASE_URL at a local PostgreSQL if you have one:
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/<project>_dev?sslmode=disable
DIRECT_URL=postgresql://postgres:postgres@localhost:5432/<project>_dev?sslmode=disable
```

See [[env-config]] section 3 for the full required-key registry.

---

## Step 4 — Verify the codebase locally

Before touching AWS, confirm the codebase is in a working state:

```bash
bun run db:generate    # generates Prisma client — no DB connection needed
bun run check-types    # must pass with zero errors
bun run lint           # must pass with zero warnings
```

If either command fails, fix the errors before proceeding. Debugging a broken codebase
while simultaneously standing up AWS infrastructure makes everything take three times longer.

If you have a local PostgreSQL running:
```bash
bun run db:migrate     # creates the schema locally
bun run db:seed        # seeds the admin user
bun run dev            # apps/web on :3000 — verify login works
```

---

## Step 5 — Bootstrap Terraform state backend

Before running Terraform, create the S3 state bucket and DynamoDB locks table.
These must exist before `terraform init` can initialise the S3 backend.

```bash
# Get your AWS account ID
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
PROJECT_SLUG="<project-slug>"   # kebab-case project name, e.g. "my-app"
REGION="eu-west-1"
BUCKET_NAME="${PROJECT_SLUG}-tf-state-${ACCOUNT_ID}"
TABLE_NAME="${PROJECT_SLUG}-terraform-locks"

# Create state bucket (idempotent)
aws s3api create-bucket \
  --bucket "$BUCKET_NAME" \
  --region "$REGION" \
  --create-bucket-configuration LocationConstraint="$REGION"

aws s3api put-bucket-versioning \
  --bucket "$BUCKET_NAME" \
  --versioning-configuration Status=Enabled

# Create DynamoDB locks table (idempotent)
aws dynamodb create-table \
  --table-name "$TABLE_NAME" \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region "$REGION" 2>/dev/null || echo "Table already exists"
```

Then patch the backend files with the real bucket and table names:
```bash
# The backend.tf files contain the real bucket/table names
# Update them if they still contain placeholder values:
grep -r "BUCKET_NAME\|PLACEHOLDER" terraform/envs/*/backend.tf && echo "Needs patching"
```

---

## Step 6 — Apply Terraform (shared → dev → prod)

Always apply in this order. `dev` and `prod` read state from `shared` — applying them first fails.

### 6a. Shared (VPC + RDS)

```bash
cd terraform/envs/shared
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

Expected: VPC, subnets, RDS instance, security groups. RDS creation takes ~10 minutes.

Save the outputs:
```bash
terraform output
# Note: db_endpoint, db_username, vpc_id, dev_database_name, prod_database_name
```

### 6b. Dev

```bash
cd ../dev
export TF_VAR_db_password="<your-db-password>"
export TF_VAR_auth_secret="$(openssl rand -base64 32)"
export TF_VAR_cron_secret="$(openssl rand -base64 32)"
export TF_VAR_s3_access_key_id="<aws-access-key-id>"
export TF_VAR_s3_secret_access_key="<aws-secret-access-key>"
export TF_VAR_github_access_token="<github-pat>"
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

Save the secrets you generated — you'll need them for `.env` and GitHub Actions.

### 6c. Prod

```bash
cd ../prod
# Use same TF_VAR_* exports as dev
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

**Verify after all three apply:**
```bash
# From terraform/envs/shared:
terraform output db_endpoint   # must be an RDS hostname, not empty
# From terraform/envs/dev:
terraform output app_url       # must be an Amplify URL
terraform output s3_bucket_name  # must be a bucket name
```

---

## Step 7 — Update `.env` with real values

Update your `.env` with the values from Terraform outputs and the secrets you generated:

```env
DATABASE_URL=postgresql://<db_username>:<db_password>@<db_endpoint>:5432/<dev_db_name>?sslmode=require
DIRECT_URL=postgresql://<db_username>:<db_password>@<db_endpoint>:5432/<dev_db_name>?sslmode=require

AUTH_SECRET=<the value you set for TF_VAR_auth_secret>
NEXTAUTH_SECRET=<same value as AUTH_SECRET>
AUTH_TRUST_HOST=true
NEXTAUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000

S3_ACCESS_KEY_ID=<aws-access-key-id>
S3_SECRET_ACCESS_KEY=<aws-secret-access-key>
S3_REGION=eu-west-1
S3_BUCKET_NAME=<value from terraform output s3_bucket_name>
S3_PUBLIC_URL=

AWS_REGION=eu-west-1

CRON_SECRET=<the value you set for TF_VAR_cron_secret>
```

Note: URL-encode any special characters (`@`, `:`) in `<db_password>` inside `DATABASE_URL`.
See [[env-config]] section 3 for the full key reference.

---

## Step 8 — Run migrations and seed

```bash
# From monorepo root
bun run db:migrate:deploy   # applies all pending migrations to the dev RDS
bun run db:seed             # creates the admin user
```

**Verify:**
```bash
# Health check hits the DB — if it returns "healthy", the connection and schema are good
curl http://localhost:3000/api/health   # after bun run dev
```

---

## Step 9 — Set GitHub Actions secrets

Go to **Settings → Secrets and variables → Actions** on the GitHub repo and add these:

| Secret | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` | Your AWS access key |
| `AWS_SECRET_ACCESS_KEY` | Your AWS secret key |
| `DB_PASSWORD` | The DB password used in TF_VAR_db_password |
| `AUTH_SECRET` | The value from `.env` AUTH_SECRET |
| `CRON_SECRET` | The value from `.env` CRON_SECRET |
| `S3_ACCESS_KEY_ID` | Same as AWS_ACCESS_KEY_ID (or a separate S3-only IAM key) |
| `S3_SECRET_ACCESS_KEY` | Same as AWS_SECRET_ACCESS_KEY |
| `DATABASE_URL` | Dev RDS connection string (same as in `.env`) |
| `PROD_DATABASE_URL` | Same format, with prod database name instead of dev |
| `GITHUB_ACCESS_TOKEN` | The GitHub PAT with `repo` + `workflow` scopes — same PAT used in Step 6b as `TF_VAR_github_access_token` |

Push a trivial commit to `dev` after setting secrets and confirm the `ci` workflow passes.

---

## Step 10 — Connect GitHub to Amplify Console

1. Open [Amplify Console](https://eu-west-1.console.aws.amazon.com/amplify/apps)
2. Find **`<project>-dev`** and **`<project>-prod`** (created by Terraform)
3. For each app: **Hosting → Source** → **Connect repository**
4. Select GitHub → authorise → choose your repo
   - `<project>-dev` app → branch `dev`
   - `<project>-prod` app → branch `main`
5. Leave build settings as-is (`amplify.yml` at the repo root is used automatically)
6. Click **Save and deploy**

**Expected build log (in Amplify Console):**
```
Running: bun install --frozen-lockfile --linker=hoisted   ← must include --linker=hoisted
Running: prisma generate                                   ← or "DATABASE_URL not set, skipping"
Running: bun x turbo run build --filter=@repo/types
Running: bun x turbo run build --filter=web
Shrinking artifact...
```

If the build log does not include `--linker=hoisted`, the app will deploy as a blank page.
See [[ci-cd]] section 5 for the full `amplify.yml` breakdown.

---

## Step 11 — First deployment verification

After the Amplify build completes (~5 minutes):

```bash
# Replace with your actual Amplify URL from terraform output app_url
AMPLIFY_URL="https://dev.d1abc123.amplifyapp.com"

# Health check — database connection
curl "$AMPLIFY_URL/api/health"
# Expected: {"status":"healthy","checks":{"database":{"status":"up","latencyMs":N}}}

# Login page — app is rendering
curl -s "$AMPLIFY_URL/login" | grep -c "Sign in"
# Expected: 1 (page contains "Sign in")
```

Also log in via the browser with the seed credentials from `.env`:
- Email: `SEED_ADMIN_EMAIL`
- Password: `SEED_ADMIN_PASSWORD`

---

## Step 12 — Commit Terraform lock files

```bash
git add terraform/envs/shared/.terraform.lock.hcl \
        terraform/envs/dev/.terraform.lock.hcl \
        terraform/envs/prod/.terraform.lock.hcl
git commit -m "chore: pin terraform provider versions"
git push origin dev
```

Lock files pin provider versions so all developers and CI use exactly the same AWS provider.
Never gitignore them. See [[iac-terraform]] section 3.

---

## Common first-time failures

### Amplify builds successfully but URL shows a blank white page
`--linker=hoisted` is missing from `amplify.yml` or `bunfig.toml`. This is the single most common
first-deploy failure. Check the build log — if `bun install` does not include `--linker=hoisted`,
the Next.js Lambda cannot find its own package. See [[architecture]] section 3 and [[ci-cd]] section 5.

### `terraform apply shared` fails: "DBInstanceIdentifier already exists"
A previous RDS instance with the same name is still in deletion (7-day hold). Append `-v2` to the
`identifier` in `terraform/modules/rds/main.tf` and re-apply. See [[iac-terraform]].

### `bun run check-types` fails with Prisma import errors in Step 4
Run `bun run db:generate` before `check-types`. The Prisma client must be generated before
TypeScript can typecheck imports from `@repo/db`.

### Migrations fail in Step 8 with "password authentication failed"
The password in `DATABASE_URL` contains special characters that must be URL-encoded.
`@` → `%40`, `:` → `%3A`, `#` → `%23`. See [[env-config]] section 3.

### GitHub Actions `migrate` step fails: "DATABASE_URL not set"
The secret was not added or is misnamed. It must be exactly `DATABASE_URL` in GitHub Actions secrets
(not `DEV_DATABASE_URL`). Go to Settings → Secrets → Actions → verify.

### `terraform apply dev` fails: "Error reading remote state"
`shared` must be applied first. `dev` reads VPC and RDS outputs from `shared`'s state — if
`shared/terraform.tfstate` does not exist in S3, the plan fails immediately. See [[iac-terraform]] section 5.
