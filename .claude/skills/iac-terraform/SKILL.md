---
name: iac-terraform
description: Use this skill whenever creating, editing, or running Terraform files — including adding a new module, provisioning a new AWS resource, changing environment-specific variables, managing remote state, or running plan/apply workflows. Read this before writing any .tf file or running any terraform command.
---

# Skill: Infrastructure as Code (Terraform)

## 1. When to use

Read this skill before acting on any of the following:

- Creating or editing any `.tf` or `.tf.tmpl` file
- Adding a new AWS resource (S3 bucket, IAM role, EventBridge rule, etc.)
- Adding a new Terraform module or calling an existing module from a new env
- Running `terraform plan`, `terraform apply`, or `terraform init`
- Changing a module variable or output
- Debugging a Terraform state or apply error
- Rotating a secret that flows through Terraform (db_password, auth_secret, cron_secret)
- Adding a new environment (beyond shared/dev/prod)
- Configuring CloudWatch alarms or log metric filters

Do not use this skill for application-layer code changes (Next.js, Prisma, etc.).

---

## 2. Directory structure

```
terraform/
├── envs/
│   ├── shared/                  # Layer 1 — VPC + RDS (applied first)
│   │   ├── backend.tf.tmpl      # S3 state key: shared/terraform.tfstate
│   │   ├── provider.tf          # AWS ~>5.0 + backup_region alias
│   │   ├── main.tf.tmpl         # Calls: module.vpc, module.rds
│   │   ├── variables.tf.tmpl    # RDS sizing, db_password, region
│   │   └── outputs.tf           # db_endpoint, db_username, vpc_id, *_database_name
│   ├── dev/                     # Layer 2 — App infra, dev branch
│   │   ├── backend.tf.tmpl      # S3 state key: dev/terraform.tfstate
│   │   ├── provider.tf
│   │   ├── remote_state.tf.tmpl # Reads shared state outputs
│   │   ├── main.tf.tmpl         # Calls: s3, route53, amplify, eventbridge, iam
│   │   ├── variables.tf.tmpl    # App URLs, secrets, github config
│   │   └── outputs.tf           # amplify_app_id, app_url, s3_bucket_name
│   └── prod/                    # Layer 3 — identical to dev, prod branch
│       └── ...
└── modules/
    ├── amplify/    # Amplify SSR app + branch env sync + CloudWatch alarms
    ├── eventbridge/ # Scheduled cron → /api/cron via API Destination
    ├── iam/        # GitHub Actions IAM policy attachment
    ├── rds/        # PostgreSQL 16 on db.t4g.small
    ├── route53/    # Hosted zone + A/ALIAS record
    ├── s3/         # Documents bucket (versioned, AES256, private)
    ├── ses/        # Domain identity + DKIM + SMTP IAM user
    └── vpc/        # VPC, 2×public + 2×private subnets, IGW, EIC endpoint
```

**Rule:** Environments call modules; modules never call other modules. All resource definitions live in `modules/`. Environments (`envs/`) are orchestration only — locals, module calls, and variable pass-throughs.

---

## 3. State management

### Backend configuration

Each environment has its own S3 backend with a separate state key:

| Environment | State key |
|-------------|-----------|
| `shared` | `shared/terraform.tfstate` |
| `dev` | `dev/terraform.tfstate` |
| `prod` | `prod/terraform.tfstate` |

All three environments share the same S3 bucket and DynamoDB table:

- **Bucket**: `{project-slug}-tf-state-{aws-account-id}` — account ID suffix ensures global uniqueness
- **Table**: `{project-slug}-terraform-locks`
- **Encryption**: `encrypt = true` on every backend block

`aws-setup.sh` creates the bucket and table idempotently (Step 2/10) before running `terraform init`. Never pre-create them manually — the script owns this.

### Lock files

`.terraform.lock.hcl` is **committed to git**. It is intentionally excluded from the generated project's `.gitignore`. The lock file pins provider versions so that CI and other developers use exactly the same providers as the person who ran `aws-setup.sh`.

After running `terraform init` in each environment, `aws-setup.sh` (Step 9/10) commits all three lock files:
```bash
git add terraform/envs/shared/.terraform.lock.hcl \
        terraform/envs/dev/.terraform.lock.hcl    \
        terraform/envs/prod/.terraform.lock.hcl
git commit -m "chore: pin terraform provider versions"
```

Never delete or regenerate lock files without re-running `terraform init -upgrade` and committing the result.

### Reading cross-env outputs

`dev` and `prod` read shared state via `data "terraform_remote_state" "shared"`:

```hcl
data "terraform_remote_state" "shared" {
  backend = "s3"
  config = {
    bucket = "{project-slug}-tf-state-{account-id}"
    key    = "shared/terraform.tfstate"
    region = var.aws_region
  }
}
```

Access outputs as `data.terraform_remote_state.shared.outputs.db_endpoint`, etc.

---

## 4. Resource naming conventions

### `name_suffix` pattern

Every module call receives a `name_suffix` constructed as:

```hcl
locals {
  name_suffix = "${local.project_name}-${local.environment}"
}
```

Examples: `myapp-shared`, `myapp-dev`, `myapp-prod`.

Resources inside modules suffix their names further:
- VPC: `${var.name_suffix}-vpc`
- RDS: `${var.name_suffix}-db-v2`
- S3 documents bucket: `${var.name_suffix}-docs-${var.account_id}-${data.aws_region.current.name}`
- Amplify app: `${var.name_suffix}`
- EventBridge rule: `${var.name_suffix}-cron-job`
- IAM policy: `${var.name_suffix}-github-actions-policy`
- CloudWatch log group: `/aws/amplify/${aws_amplify_app.main.id}`
- CloudWatch metric namespace: `Forge/${var.name_suffix}`

### `common_tags`

All resources that accept `tags` receive `common_tags` via `merge()`:

```hcl
common_tags = {
  Project     = local.project_name   # Scaffold-time substitution {{PROJECT_NAME}}
  Environment = local.environment    # "shared", "dev", or "prod"
  ManagedBy   = "Terraform"
}
```

Add resource-specific tags inside the module with `merge(var.common_tags, { Name = "..." })`. Never override `Project`, `Environment`, or `ManagedBy` at the resource level.

### Globally unique names

Any resource that requires a globally unique name (S3 buckets) must include `account_id` and/or `region` in its name. The S3 documents bucket uses both:
```
{name_suffix}-docs-{account_id}-{aws_region}
```

---

## 5. Approved resource catalogue

Only resources from these modules exist in the generated project. Add new resources by extending an existing module or creating a new one — never by adding `resource` blocks directly to `envs/*/main.tf`.

### `vpc` module
| Resource | Purpose |
|----------|---------|
| `aws_vpc` | CIDR from `var.vpc_cidr`; DNS hostnames + support enabled |
| `aws_subnet` (×2 public, ×2 private) | Across 2 AZs from `var.availability_zones` |
| `aws_internet_gateway` | Public subnet internet access |
| `aws_route_table` (public + private) | Public table has `0.0.0.0/0` → IGW; private has no internet route |
| `aws_route_table_association` (×4) | Associates subnets to route tables |
| `aws_ec2_instance_connect_endpoint` | SSH to private instances without bastion |
| `aws_security_group` (EIC endpoint) | Egress to port 22 within VPC CIDR only |

### `rds` module
| Resource | Purpose |
|----------|---------|
| `aws_db_subnet_group` | Spans `var.subnet_ids` (public subnets for dev; override for prod) |
| `aws_security_group` (RDS) | Ingress port 5432 from `var.allowed_security_groups` or `var.allowed_cidr_blocks` |
| `aws_db_instance` | PostgreSQL 16, `db.t4g.small`, 50 GB initial (autoscale to 200 GB), `storage_encrypted = true`, `auto_minor_version_upgrade = true`, backup window `03:00–04:00`, maintenance `Mon 04:00–05:00` |
| `aws_db_instance_automated_backups_replication` | Cross-region backup when `enable_cross_region_backup = true` |

Default shared env RDS config: `skip_final_snapshot = false`, `deletion_protection = true`, `backup_retention_period = 14`, `multi_az = false`.

### `s3` module
| Resource | Purpose |
|----------|---------|
| `aws_s3_bucket` | Documents bucket, globally unique name |
| `aws_s3_bucket_versioning` | Enabled |
| `aws_s3_bucket_server_side_encryption_configuration` | AES256 SSE |
| `aws_s3_bucket_public_access_block` | All four block_public_* = true |
| `aws_s3_bucket_cors_configuration` | Allows all methods from `var.app_base_url` only |

### `eventbridge` module
| Resource | Purpose |
|----------|---------|
| `aws_iam_role` + `aws_iam_role_policy` | EventBridge execution role with `events:InvokeApiDestination` |
| `aws_cloudwatch_event_connection` | API_KEY auth with `Authorization: Bearer {cron_secret}` |
| `aws_cloudwatch_event_api_destination` | POST to `{cron_endpoint_url}/api/cron`, rate ≤ 10/s |
| `aws_cloudwatch_event_rule` | Default schedule: `rate(2 minutes)` |
| `aws_cloudwatch_event_target` | Connects rule → API destination |

### `iam` module
| Resource | Purpose |
|----------|---------|
| `aws_iam_policy` | GitHub Actions CI/CD policy — events, route53, amplify, logs, s3, ses, iam, and optionally ec2+rds |
| `aws_iam_user_policy_attachment` | Attaches policy to `var.github_actions_username` |

### `amplify` module
| Resource | Purpose |
|----------|---------|
| `aws_amplify_app` | `platform = "WEB_COMPUTE"`, `AMPLIFY_MONOREPO_APP_ROOT = apps/web` |
| `local_sensitive_file` | Branch env JSON files (kept off env vars to avoid masking) |
| `null_resource` (branch_env_sync) | Runs `aws amplify update-branch` to push env vars to each branch |
| `aws_amplify_branch` | Only when `manage_git_repository = true` |
| `aws_iam_role` (amplify_role) | SSR compute role — SSM read, Secrets Manager, VPC, CloudWatch logs |
| `aws_iam_role` (amplify_domain) | `AWSAmplifyDomainRole-{zone_id}` — required for Route53 custom domains |
| `aws_amplify_domain_association` | When `custom_domain != null` |
| `aws_route53_record` | Apex A-alias to CloudFront target from Amplify |
| `aws_cloudwatch_log_group` | `/aws/amplify/{app_id}`, 14-day retention |
| `aws_cloudwatch_log_metric_filter` (×2) | `"level":"error"` → AppErrorCount; `"statusCode":5` → Http5xxCount |
| `aws_cloudwatch_metric_alarm` (×2) | Fires when count > threshold in 5 min; `treat_missing_data = "notBreaching"` |
| `aws_security_group` (amplify_sg) | Egress-only, created only when `vpc_id != null` |

### `route53` module
| Resource | Purpose |
|----------|---------|
| `aws_route53_zone` | When `create_zone = true` |
| `aws_route53_record` | A record — ALIAS (ALB) or IP; not created when both `alb_dns_name` and `ip_address` are null |

### `ses` module
| Resource | Purpose |
|----------|---------|
| `aws_ses_domain_identity` | SES domain verification |
| `aws_ses_domain_dkim` | DKIM keys (outputs `dkim_tokens` for DNS) |
| `aws_iam_user` + `aws_iam_access_key` | SMTP credentials user |
| `aws_iam_user_policy` | `ses:SendRawEmail` only |

---

## 6. Variable and output standards

### Sensitivity

Mark as `sensitive = true` any variable that holds a secret. Mandatory sensitive variables:

| Variable | Used in |
|----------|---------|
| `db_password` | shared, dev, prod, rds module |
| `auth_secret` | dev, prod |
| `cron_secret` | dev, prod, eventbridge module |
| `s3_access_key_id` | dev, prod |
| `s3_secret_access_key` | dev, prod |
| `github_access_token` | dev, prod |

Sensitive vars are passed to Terraform via `TF_VAR_*` sourced from `.tf-secrets` in `aws-setup.sh`. Never put them in `terraform.tfvars` (which is gitignored) or pass them on the command line.

### `db_password` validation

Apply this validation block to every `db_password` variable at every level (env + module):

```hcl
validation {
  condition     = length(var.db_password) >= 8 && !can(regex("[/@\" ]", var.db_password))
  error_message = "db_password must be at least 8 characters and must not contain '/', '@', '\"', or spaces (RDS restriction)."
}
```

### Required module inputs

Every module **must** receive `name_suffix` and `common_tags`. No exceptions.

### Outputs

All inter-environment data flows through `outputs.tf` → `data "terraform_remote_state"`. Never hardcode a resource ID from one env's apply into another env's variables.

Standard outputs to include in every app env:

```hcl
output "amplify_app_id"      { value = module.amplify.app_id }
output "amplify_default_domain" { value = module.amplify.default_domain }
output "app_url"             { value = module.amplify.default_domain_url }
output "s3_bucket_name"      { value = module.s3.bucket_name }
```

---

## 7. Safe apply workflow

### First-time setup (`aws-setup.sh`)

`aws-setup.sh` performs these steps in order — do not reorder them:

1. Verify AWS credentials (`aws sts get-caller-identity`)
2. Bootstrap state backend: create S3 bucket (with versioning) + DynamoDB table idempotently
3. Patch `backend.tf` files with the real bucket name and table name using `sed`
4. Run `terraform init` → `terraform apply -auto-approve` in `envs/shared/`
5. Run `terraform init` → `terraform apply -auto-approve` in `envs/dev/`
6. Run `terraform init` → `terraform apply -auto-approve` in `envs/prod/`
7. Read Terraform outputs to construct `.env` and Amplify URLs
8. Write `.env` for local dev
9. Commit all three `.terraform.lock.hcl` files
10. Print next steps

### Manual apply (post-setup)

```bash
cd terraform/envs/<env>
terraform plan -out=tfplan
terraform apply tfplan
```

Always run `plan` first and read the diff. Only use `-auto-approve` in scripted setup contexts.

### Apply order

Always apply in dependency order: `shared` → `dev` → `prod`. Never apply `dev` or `prod` before `shared` — they read `shared`'s state.

### Secret handling during apply

Source secrets as environment variables, not CLI flags:

```bash
export TF_VAR_db_password="$(grep DB_PASSWORD .tf-secrets | cut -d= -f2)"
export TF_VAR_auth_secret="$(grep AUTH_SECRET .tf-secrets | cut -d= -f2)"
# ...
terraform apply
```

`aws-setup.sh` handles this automatically. For manual applies, source `.tf-secrets` before running Terraform.

### Rotating a secret

1. Update `.env` and `.tf-secrets` locally
2. `cd terraform/envs/dev && terraform apply`
3. `cd terraform/envs/prod && terraform apply`
4. Update the corresponding GitHub Actions secrets manually
5. Trigger a new Amplify build in the Console to pick up the new values

---

## 8. IAM rules

### Least-privilege by layer

| IAM surface | Scope | How |
|-------------|-------|-----|
| GitHub Actions IAM user | CI/CD only | `iam` module attaches a scoped policy; no `*:*` Resource wildcards except where AWS requires it |
| Amplify SSR role | Build + runtime compute | SSM read-only, Secrets Manager read/write, VPC interface creation, CloudWatch logs write |
| EventBridge execution role | Invoke API destinations only | `events:InvokeApiDestination` on the specific API destination ARN |
| SES SMTP user | Send email only | `ses:SendRawEmail` only |

### GitHub Actions policy contents

The `iam` module policy grants the following by default (`enable_shared_infra = true`):

- `iam:Get*`, `iam:List*`, and specific mutating iam actions (role/policy lifecycle)
- `events:*` — EventBridge rules and targets
- `route53:*` — DNS management
- `amplify:*` — app and branch management
- `logs:*` — CloudWatch Logs
- `s3:Get*`, `s3:List*`, `s3:Put*`, `s3:DeleteObject` — state and artifact access
- `ses:*` — email domain identity management
- `ec2:*` + `rds:*` — VPC and RDS (when `enable_shared_infra = true`)

ECR/ECS permissions are opt-in via `enable_ecr = true` — not enabled in the standard scaffold.

### Amplify custom domain role

When Route53 is used for a custom domain, create `AWSAmplifyDomainRole-{zone_id}` with `AmazonRoute53FullAccess`. The `amplify` module does this automatically when `amplify_domain_route53_zone_id` is set. Amplify Hosting looks up this exact IAM role name — do not rename it.

### `iam:PassRole`

The GitHub Actions policy includes `iam:PassRole` (Resource: `"*"`) because Terraform needs to pass the Amplify SSR role ARN when creating the Amplify app. Scope this to specific resource ARNs if your security posture requires it.

---

## 9. Environment promotion

### Layer dependency

```
envs/shared  (VPC + RDS, PostgreSQL 16)
     │
     ├─► envs/dev   (Amplify dev branch, dev S3, EventBridge, IAM)
     │        reads: db_endpoint, db_username, vpc_id
     │
     └─► envs/prod  (Amplify main branch, prod S3, EventBridge, IAM)
              reads: db_endpoint, db_username, vpc_id
```

### Environment differences

| Setting | `dev` | `prod` |
|---------|-------|--------|
| Amplify git branch | `dev` | `main` |
| Amplify stage | `DEVELOPMENT` | `PRODUCTION` |
| `manage_amplify_git` | `false` | `false` |
| `enable_amplify_custom_domain` | `false` | `false` (opt-in) |
| `create_dns_zone` | `false` | `false` (opt-in) |
| `NODE_ENV` (Amplify env var) | `"production"` | `"production"` |
| S3 bucket name suffix | `...-dev-docs-...` | `...-prod-docs-...` |
| PostgreSQL logical DB | `{{DEV_DB_NAME}}` | `{{PROD_DB_NAME}}` |

Both environments set `NODE_ENV = "production"` — Amplify always runs in production mode regardless of the logical environment.

### Amplify branch env sync

`sync_branches` defaults to `["main"]` on both dev and prod Amplify apps. This ensures the `main` branch in each app receives the correct env vars via `aws amplify update-branch`. Add feature branch names to this list when preview environments are needed.

The `null_resource.branch_env_sync` provisioner is idempotent — it checks whether the branch exists before attempting to sync. A missing branch prints a warning and exits 0 (does not fail apply).

### Promoting a change to prod

1. Apply and verify in `dev` first
2. Run `terraform plan` in `prod` to confirm the diff is expected
3. Apply `prod` with the same variable values (except prod-specific URLs and DB names)
4. Trigger a prod Amplify build in the Console

---

## 10. Do not

| Antipattern | Why |
|-------------|-----|
| Add `resource` blocks directly to `envs/*/main.tf` | Environments are orchestration only; all resource definitions belong in `modules/` |
| Commit `.terraform/` directories | These are provider caches and ephemeral state — they are gitignored |
| Delete or regenerate `.terraform.lock.hcl` without running `terraform init -upgrade` | Lock files pin provider versions; destroying them causes version drift between developers |
| Run `terraform apply` in `dev` or `prod` before `shared` has been applied | Both env states consume shared outputs via `data "terraform_remote_state"` — missing state causes plan failure |
| Use `terraform.tfvars` for secrets | `terraform.tfvars` is gitignored but still plaintext on disk; use `TF_VAR_*` environment variables sourced from `.tf-secrets` |
| Use `prevent_destroy = true` in module resources | Lifecycle meta-arguments belong in the calling env, not the module — modules cannot know whether the caller wants protection |
| Change the S3 state bucket or DynamoDB table name after first init | This orphans existing state; the only safe recovery is `terraform state push` from a backup |
| Apply `prod` with a `db_password` different from `shared` | `shared` owns the RDS instance; `dev` and `prod` must use the same master password |
| Put secrets in `outputs.tf` without `sensitive = true` | Sensitive output values are redacted in plan/apply output; unsensitized secrets appear in plaintext |
| Use `count` inside modules for resources that already use `for_each` | Mixing count and for_each on the same resource causes index churn when items are added or removed |
| Set `skip_final_snapshot = true` on the shared RDS instance | The shared instance holds both dev and prod databases; losing it without a snapshot is unrecoverable |
| Use `aws_region` other than `eu-west-1` as the default | All generated projects default to `eu-west-1`; the scaffold substitutes `{{AWS_REGION}}` at generation time |

---

## 11. Adding a new resource checklist

Follow these steps to add a new AWS resource that has no existing module:

- [ ] **Decide if a new module is needed**: if the resource is reusable across dev/prod, create `terraform/modules/<topic>/`. If it is one-off, extend an existing related module.
- [ ] **Create `main.tf`** in the module with the resource block. Name the resource using `${var.name_suffix}-<suffix>`.
- [ ] **Create `variables.tf`** — include `name_suffix (string)` and `common_tags (map(string))` as required inputs. Mark any credential or secret variable `sensitive = true`.
- [ ] **Create `outputs.tf`** — expose IDs, ARNs, and names that calling environments will need. Add `sensitive = true` to any output that holds a secret value.
- [ ] **Call the module from `envs/dev/main.tf` and `envs/prod/main.tf`** passing `name_suffix = local.name_suffix` and `common_tags = local.common_tags`.
- [ ] **Add IAM permissions** for the new service to `terraform/modules/iam/main.tf` so GitHub Actions can manage it.
- [ ] **Add any new env vars** the app needs to `local.amplify_env` in `envs/dev/main.tf` and `envs/prod/main.tf`. Cross-reference the [[env-config]] skill for the full checklist.
- [ ] **Run `terraform fmt -recursive`** on the module directory before committing.
- [ ] **Run `terraform validate`** in each affected env to catch syntax errors without hitting AWS.
- [ ] **Run `terraform plan`** in `dev` and read the diff — confirm only the expected resources are added.
- [ ] **Apply `dev` first, verify, then apply `prod`.**
- [ ] **Commit `.terraform.lock.hcl`** if `terraform init` was re-run (new provider added).
