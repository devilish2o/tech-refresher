# Lesson 026 — Terraform: End-to-End AWS Infrastructure Operations

**Duration:** 30 minutes  
**Domain:** AWS / Terraform / Infrastructure as Code / CI/CD  
**Status:** Delivered; learner completion pending  
**Assumptions:** Terraform CLI 1.4+ (for built-in terraform_data), AWS CLI v2, PowerShell 5.1+ or Bash. Pin the AWS provider version tested by your team.  
**Safety:** The executable lab is local-only and creates no AWS resources. AWS deployment snippets are review examples only. Do not run apply against AWS in this lesson. The learner's small AWS budget is not permission to create billable resources.

> <small>**Key terms (quick reference):** Terraform (Infrastructure as Code tool); AWS (Amazon Web Services); CI/CD (Continuous Integration and Continuous Delivery/Deployment); environment (Dev/Test/Prod context); module (reusable Terraform configuration); remote state (state stored in shared backend); locking (prevents simultaneous state writes); drift (difference between declared and real infrastructure).</small>

## AWS account and CLI profile — read before running commands

Use the existing **AWS learning account**, never an employer or production account.

Your local AWS CLI profiles are already configured:

- `ashvin-cli` is the browser-authenticated source identity (IAM user). Use it only to refresh the login when needed.
- `ashvin-admin` is the working profile. It automatically assumes the existing `AccountFullAccessRole` through `ashvin-cli`. **Use this profile for the AWS commands in this lesson.**
- The AWS Region for this learning environment is `us-east-2`.

You do not need to sign in again at the start of every lesson. If the browser login has expired, refresh it:

**Windows PowerShell**
```powershell
aws login --profile ashvin-cli --region us-east-2
$env:AWS_PROFILE = "ashvin-admin"
$env:AWS_DEFAULT_REGION = "us-east-2"
aws sts get-caller-identity
```

**Linux Bash**
```bash
aws login --profile ashvin-cli --region us-east-2
export AWS_PROFILE=ashvin-admin
export AWS_DEFAULT_REGION=us-east-2
aws sts get-caller-identity
```

If the login is still valid, skip `aws login` and set the working profile/Region, then run the identity check. The returned ARN should identify an assumed-role session for `AccountFullAccessRole`, not the source IAM user. If the identity check fails, stop and resolve authentication before continuing.

Setting `AWS_PROFILE` means subsequent AWS CLI commands automatically use `ashvin-admin`; you do not have to add `--profile` to every command. A permissions error can still occur because organisation SCPs or other policy controls may restrict an action. Never paste account IDs, ARNs, session IDs, credentials, MFA codes or private configuration into GitHub or chat.

## Objective

Connect Terraform configuration, modules, state, planning, change approval, drift response and CI/CD into one operational workflow. Practise without risking the AWS learning account.

## Exact skills

- Organise reusable modules and environment-specific root configurations.
- Pin Terraform/provider versions and commit the dependency lock file.
- Separate DEV/TEST/PROD state and permissions.
- Understand remote S3 state, versioning and native S3 lockfiles.
- Review saved plans and identify replacement/destruction.
- Detect drift and choose whether to reconcile state or restore desired configuration.
- Define CI checks, approval gates, post-deployment validation and recovery.

## For Dummies 🧸

Terraform describes infrastructure in text files and compares that description with what exists.
- Infrastructure as Code means infrastructure is described and reviewed like software.
- A module is a reusable building block, similar to a function in a program.
- An environment is a separate place to run the same design, such as Dev, Test or Prod, with different settings and permissions.
- State is Terraform's record of which real resources belong to the configuration.
- Remote state stores that record somewhere shared rather than only on one engineer's laptop.
- State locking is a “one person editing at a time” mechanism that prevents two pipelines corrupting the same state.
- A plan is the proposed change list; apply carries out the reviewed changes.
- Drift means infrastructure changed outside the normal Terraform workflow.

A safe delivery is: change code → validate → create a plan → review → approve → apply that exact plan → check the service. A successful apply does not prove the application works; post-deployment health checks remain essential.

## Timed plan

| Time | Activity |
|---:|---|
| 0–5 min | Review end-to-end architecture and environment boundaries |
| 5–10 min | Inspect a realistic repository/module layout |
| 10–20 min | Run a local Terraform lifecycle simulation |
| 20–25 min | Review remote state, drift and destructive-plan controls |
| 25–28 min | Map the workflow to CI/CD |
| 28–30 min | Self-check and completion checkpoint |

## Official documentation

1. [Terraform style and module structure](https://developer.hashicorp.com/terraform/language/style) — file layout, modules, environment directories, formatting, validation and Git hygiene.
2. [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) — remote state, versioning and native S3 state locking with use_lockfile. DynamoDB-based locking is deprecated for this backend.

Additional references:
- [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Terraform state locking](https://developer.hashicorp.com/terraform/language/state/locking)
- [Terraform drift tutorial](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift)

## 1. End-to-end operating model (5 min)

A safe infrastructure change follows this sequence:

1. Engineer changes version-controlled Terraform code.
2. Pull request runs formatting, validation, static/security checks and tests.
3. CI creates a plan using the intended account, Region and environment.
4. Reviewer inspects additions, updates, replacements, deletions and cost/security impact.
5. An authorised approver permits the exact plan for the target environment.
6. Deployment applies that reviewed plan; it must not silently generate a different plan.
7. Pipeline validates service health and records outputs/change evidence.
8. Drift monitoring and operational telemetry continue after deployment.

Terraform is declarative: describe desired infrastructure and Terraform calculates reconciliation actions. A successful apply does not prove the application is healthy.

## 2. Repository and environment design (5 min)

Keep reusable modules separate from environment root configurations:

```text
aws-platform/
├── modules/
│   ├── network/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── application/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── providers.tf
│   │   └── backend.hcl
│   ├── test/
│   └── prod/
├── .gitignore
└── README.md
```

Each environment root calls the same modules with different inputs. Keep independent state per environment and use separate AWS accounts/roles where possible. Workspaces can be useful, but are not a substitute for access-control boundaries between production and non-production.

Example module call:

```hcl
module "network" {
  source      = "../../modules/network"
  environment = "dev"
  vpc_cidr    = "10.40.0.0/16"
  common_tags = {
    Environment = "dev"
    ManagedBy   = "terraform"
    Owner       = "platform"
  }
}
```

Use typed variables, descriptions and validation. Keep environment values in reviewed non-secret tfvars files or approved secret/identity mechanisms. Never hard-code credentials or private values.

## 3. Local end-to-end Terraform simulation (10 min)

This lab uses `terraform_data`, built into Terraform 1.4+, so no provider download, AWS credentials or cloud resources are required.

### A. Create the lab

Create an empty directory named `lesson-026-local` and save as `main.tf`:

```hcl
terraform {
  required_version = ">= 1.4.0"
}

variable "environment" {
  type        = string
  description = "Disposable lab environment"
  default     = "dev"

  validation {
    condition     = contains(["dev", "test"], var.environment)
    error_message = "This simulation permits only dev or test."
  }
}

variable "release" {
  type        = string
  description = "Synthetic application release identifier"
  default     = "1.0.0"
}

resource "terraform_data" "deployment" {
  input = {
    environment = var.environment
    release     = var.release
  }
}

output "deployment_summary" {
  description = "Synthetic deployment details"
  value       = terraform_data.deployment.output
}
```

### B. Run the lifecycle

Run from that directory and review the plan before applying.

**Windows PowerShell**

```powershell
terraform version
terraform fmt -check
terraform init
terraform validate
terraform plan -out=dev.tfplan
terraform show dev.tfplan
```

**Linux / Bash**

```bash
terraform version
terraform fmt -check
terraform init
terraform validate
terraform plan -out=dev.tfplan
terraform show dev.tfplan
```

Expected: validation succeeds and the plan proposes creating one `terraform_data.deployment` resource. This is local Terraform state only; no AWS API calls occur.

Apply the exact reviewed plan:

```bash
terraform apply dev.tfplan
terraform output
terraform state list
terraform state show terraform_data.deployment
```

PowerShell uses the same Terraform commands. Expected output includes environment `dev` and release `1.0.0`.

### C. Simulate a controlled release

Change the release default in `main.tf` from `1.0.0` to `1.0.1`, then:

```bash
terraform plan -out=release.tfplan
terraform show release.tfplan
```

Review the proposed in-place update to terraform_data input, then apply only after review:

```bash
terraform apply release.tfplan
terraform output
```

Expected: output now reports release `1.0.1`. This simulates a desired-state update; it is not an application deployment.

### D. Cleanup

From this lab directory only:

```bash
terraform destroy
```

Confirm the destroy plan and type `yes` when prompted. Verify the resource is gone with `terraform state list`. The local state and plan files are disposable; remove the directory after retaining any notes you need.

Do not use `-auto-approve` in production merely to simplify a pipeline. Enforce review/approval and apply the exact reviewed plan.

## 4. Remote state, locking and drift (5 min)

For a team AWS deployment, use a dedicated, access-controlled S3 bucket for remote state. Enable S3 bucket versioning and encryption, restrict access, and enable native S3 lockfiles:

```hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE_WITH_APPROVED_STATE_BUCKET"
    key          = "platform/dev/terraform.tfstate"
    region       = "us-east-2"
    encrypt      = true
    use_lockfile = true
  }
}
```

Reference configuration only; it will not work until an approved bucket exists and the caller has required permissions. Keep backend bootstrap separate from the infrastructure it manages. Do not put credentials in backend configuration. State can contain sensitive values even when outputs are marked sensitive.

Operational rules:
- Never commit terraform.tfstate, backups, .terraform/, saved plan files or secret-bearing tfvars.
- Commit .terraform.lock.hcl to make provider selections reproducible.
- Use separate state keys and tightly scoped roles for dev/test/prod.
- Locking prevents concurrent state writers; do not bypass it with -lock=false.
- Do not use terraform state push or force-unlock as routine repair commands.

For drift, start with a normal plan and investigate unexpected differences. `terraform plan -refresh-only` previews state reconciliation; `terraform apply -refresh-only` writes refreshed state but does not change remote infrastructure. If an out-of-band change is not desired, a normal reviewed plan may propose restoring configuration. Never blindly accept mass drift or apparent resource deletion: verify account, role and Region first.

## 5. CI/CD and production controls (3 min)

A sensible Jenkins/GitHub Actions pipeline is:

```text
Checkout
  → terraform fmt -check
  → terraform init -backend=false (static validation stage)
  → terraform validate
  → lint / security / policy checks
  → terraform plan (environment-specific identity)
  → publish protected plan + review
  → approval gate (especially production)
  → apply the exact saved plan
  → smoke tests / health checks
  → publish deployment evidence
```

The deployment stage must use the same configuration, provider lock file, environment and reviewed plan that passed approval. Protect production credentials with short-lived federated identities/roles, not static access keys. Restrict who can approve and apply production changes. Treat plan artifacts as sensitive and short-lived.

If a change fails:
- Stop further promotion.
- Capture failed plan/apply output and deployment evidence.
- Determine whether Terraform changed infrastructure and whether application rollback is separate.
- Prefer a new reviewed corrective configuration/plan over editing state manually.
- Restore application versions or infrastructure settings using the documented recovery path.
- Re-run health checks and reconcile state only after confirming actual infrastructure.

## Production / interview relevance

Senior engineers should explain how they prevent concurrent pipelines corrupting shared state, how production changes are reviewed, why state files are sensitive, how provider/account mistakes can look like mass drift, and why infrastructure rollback is not always application rollback. Strong answers connect IaC with identity, change management, observability, cost control and service validation.

## Quick self-check

1. Why keep dev and prod state separate? **To isolate ownership, blast radius, access and lifecycle.**
2. Why commit .terraform.lock.hcl? **To make provider selections reproducible.**
3. What protects concurrent remote-state writes? **Backend state locking; for S3, enable use_lockfile = true.**
4. Does terraform plan -refresh-only repair the remote resource? **No; it previews state reconciliation.**
5. Should a pipeline create a fresh plan after approval and apply that instead? **No; apply the exact reviewed saved plan, with the same inputs and context.**
6. Does a successful apply prove application health? **No; run post-deployment smoke/health checks.**
7. Is infrastructure rollback always terraform destroy? **No; use a reviewed corrective change or documented recovery strategy.**

## Completion checkpoint

Report **Lesson 026 completed** when you have:

- [ ] Reviewed the module/environment layout and explained state separation.
- [ ] Run terraform fmt, init, validate and plan in the local lab.
- [ ] Applied the saved local plan and inspected output/state.
- [ ] Changed the synthetic release, reviewed and applied the update.
- [ ] Destroyed the local lab resource.
- [ ] Explained S3 state versioning/locking, drift response and CI approval controls.
- [ ] Passed the self-check.

If Terraform is unavailable, complete the repository/state design and walk through commands and expected plan; report the tooling blocker rather than claiming execution.

**Safety:** This lesson does not authorise AWS resource creation. Do not run the sample S3 backend or any AWS resource configuration against an account without a separately approved, costed, disposable lab and explicit permission.
