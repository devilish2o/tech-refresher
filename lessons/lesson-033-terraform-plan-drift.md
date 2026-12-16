# Lesson 033 — Terraform: Review plans and detect infrastructure drift

**Domain:** Terraform, Infrastructure as Code, CI/CD  
**Duration:** 30 minutes  
**Version assumption:** Terraform 1.4+ (built-in `terraform_data` resource).  
**Environment:** Local-only state exercise; no cloud credentials or billable infrastructure.

## Objective

Review a Terraform plan before applying it, distinguish in-place update from replacement, and use detailed exit codes for CI/CD plan detection.

## For Dummies 🧸

Think of Terraform as a building contractor working from an approved blueprint:
- The .tf configuration is the blueprint describing what should exist.
- State is the contractor's notebook recording which real objects are managed.
- The plan is the proposed work list: create, update, replace or destroy.
- Drift means the real building changed outside the approved blueprint/process.
- In-place update modifies an existing object. Replacement removes it and creates another one, which can cause downtime or data loss depending on the resource.
- terraform plan previews; it does not make the proposed infrastructure changes.
- terraform apply performs changes after approval.
- -detailed-exitcode gives automation a clear result: 0 means no changes, 1 means error, 2 means changes are waiting.

A plan is like a quotation, not the work itself. Read it carefully before applying, especially when you see replacement or deletion. A saved plan can contain sensitive information, so protect it like a confidential deployment artifact.

## Timed plan

| Time | Activity |
|---|---|
| 0–5 min | Review plan/state/drift concepts |
| 5–10 min | Create a local Terraform configuration |
| 10–15 min | Initialize, validate and apply a local resource |
| 15–23 min | Change configuration and inspect the plan |
| 23–27 min | Test detailed exit codes |
| 27–30 min | Discuss CI/CD and production pitfalls |

## Key concepts

- **Plan:** Terraform's proposed changes; planning alone does not deploy infrastructure.
- **State:** Terraform's record of managed resources and known attributes.
- **Drift:** difference between declared/recorded infrastructure and actual infrastructure.
- **Replacement:** destroying and recreating a resource instead of modifying it in place.

Plan symbols commonly include `+` create, `~` update in place, `-` destroy and `-/+` replace.

## Exercise

In PowerShell, create a disposable directory:

```powershell
New-Item -ItemType Directory -Force C:\terraform-plan-lab
Set-Location C:\terraform-plan-lab
```

Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.4.0"
}

resource "terraform_data" "deployment_marker" {
  input = {
    application = "payments-api"
    environment = "dev"
    release     = "1.0.0"
  }
}

output "deployment_details" {
  value = terraform_data.deployment_marker.output
}
```

Initialize and inspect:

```powershell
terraform version
terraform init
terraform validate
terraform plan
```

Expected: plan proposes one local resource creation. Apply it:

```powershell
terraform apply -auto-approve
terraform state list
terraform state show terraform_data.deployment_marker
```

This creates a local Terraform state entry only; it provisions no cloud infrastructure.

### Simulate a release change

Edit `release = "1.0.0"` to `release = "1.1.0"`, then run:

```powershell
terraform plan
terraform plan -out=tfplan
terraform show tfplan
```

Expected: an in-place update (`~`), not replacement.

**Security note:** Saved plan files may contain sensitive values, including values hidden in ordinary terminal output. Do not commit or casually share them.

### CI/CD exit-code test

```powershell
terraform plan -detailed-exitcode
$LASTEXITCODE
```

| Exit code | Meaning |
|---|---|
| 0 | Successful plan, no changes |
| 1 | Error |
| 2 | Successful plan, changes detected |

Because the changed release is not applied, expected exit code is 2.

## Quick self-check

1. Does `terraform plan` modify infrastructure? No.
2. Does `terraform apply` without a saved plan generate a fresh plan? Yes.
3. What does `-/+` mean? Replacement.
4. Why use a saved plan in CI/CD? It preserves the reviewed proposal for later application.
5. Why protect the plan file? It can contain sensitive data.

## Production / interview relevance

Explain plan review, replacement risk, state locking, approval gates and why a speculative plan is not a guarantee of the final deployment. Plans can become stale if state or infrastructure changes; validate the final plan before applying.

## Documentation

- [Terraform plan command](https://developer.hashicorp.com/terraform/cli/commands/plan) — plan symbols, saved plans and detailed exit codes.
- [Terraform show command](https://developer.hashicorp.com/terraform/cli/commands/show) — inspect saved plans and state.

## Completion checkpoint

Report `terraform validate`, the resource address from `terraform state list`, whether the release change shows `~` or `-/+`, and the detailed plan exit code. The lesson is delivered, not marked completed until the learner reports results.
