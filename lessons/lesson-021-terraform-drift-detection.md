# Lesson 021 — Terraform: detect and reconcile infrastructure drift

> **Status:** Delivered; learner completion pending.
>

> <small>**Key terms (quick reference):** Terraform (Infrastructure as Code tool); drift (difference between expected and actual infrastructure); refresh (update Terraform's view of real resources); plan (proposed changes); state (configuration-to-resource mapping); out-of-band change (manual change outside Terraform); reconciliation (restore intended configuration).</small>

## Objective

Use refresh-only planning to inspect out-of-band changes, distinguish remote drift from configuration changes, and choose whether to reconcile state or restore the declared configuration. No cloud provider or real infrastructure is required.

## For Dummies 🧸

Imagine Terraform is managing a server room using three sources of information:
- Configuration is the instruction sheet: what you want the infrastructure to look like.
- State is Terraform's notebook: what Terraform last recorded about the resources it manages.
- Real infrastructure is what actually exists right now.

Drift happens when someone changes real infrastructure outside Terraform, so it no longer matches the instruction sheet or Terraform's recorded view. A normal plan checks what exists and proposes how to bring it towards configuration. A refresh-only plan asks, “Should I update my notebook to reflect what is already there?” It does not repair the real resource. Investigate who changed it and why before accepting the difference.

## Timed plan

| Time | Activity |
|---:|---|
| 0–5 min | Review configuration, state and remote-object roles |
| 5–15 min | Create a disposable local resource |
| 15–23 min | Modify it outside Terraform and inspect refresh-only planning |
| 23–27 min | Choose a safe reconciliation path |
| 27–30 min | Self-check and destroy the lab resource |

## 1. The reconciliation model

Terraform reasons across:

- **Configuration:** declared desired attributes in `.tf` files.
- **State:** Terraform's recorded resource identities and attributes.
- **Remote objects:** actual objects queried through the provider.

A normal `terraform plan` refreshes provider-observed objects and proposes actions to make them match configuration. A refresh-only plan proposes state updates to reflect provider-observed reality; it does not propose changing the remote objects.

Drift can be approved emergency work, accidental manual change, unauthorized change, or a symptom of incorrect provider credentials/region. Do not assume every difference should be accepted.

## 2. Create an isolated local lab

Create an empty directory named `tf-drift-lab` and save this as `main.tf`:

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

resource "local_file" "drift_demo" {
  filename = "${path.module}/managed.txt"
  content  = "managed by terraform\n"
}
```

Initialize and apply:

```bash
terraform init
terraform plan
terraform apply
```

Review the plan before applying. This creates only a file in the lab directory. No cloud resources are involved.

Inspect state:

```bash
terraform state show local_file.drift_demo
```

## 3. Simulate an out-of-band change

**Windows PowerShell**
```powershell
Set-Content -Path .\managed.txt -Value 'changed outside terraform'
```

**Linux / Bash**
```bash
printf 'changed outside terraform\n' > managed.txt
```

Now inspect a refresh-only plan:

```bash
terraform plan -refresh-only
```

Review the provider's proposed state update. The local-file provider may report a content/hash difference; exact plan details depend on provider version and behavior. Do not assume output—inspect what Terraform actually reports.

A refresh-only plan does not write the refreshed state. If the plan is understood and the state update is intended, `terraform apply -refresh-only` can persist that state reconciliation. This lab does not require that step to demonstrate detection.

## 4. Choose the response

| Situation | Response |
|---|---|
| Manual change was approved and should remain | Update configuration if appropriate, then reconcile state |
| Manual change was accidental and configuration is correct | Run a normal plan and review the proposed restoration |
| Drift is unexplained or suspicious | Investigate audit/change records and ownership before applying |
| Provider account, credentials or region may be wrong | Validate provider identity and scope before interpreting apparent deletions |

Never blindly accept a refresh-only plan that appears to remove many resources from state. Wrong provider credentials or region can make real objects appear absent.

## 5. Quick self-check and cleanup

- Does `terraform plan -refresh-only` modify remote infrastructure? No.
- Does `terraform apply -refresh-only` persist refreshed state after approval? Yes.
- Is `terraform refresh` the preferred modern workflow? No; use refresh-only plan/apply.
- Can normal planning detect drift? Yes, through its refresh process.

Destroy only the disposable lab:

```bash
terraform destroy
```

Confirm that the lab file and local state are removed as expected. Do not run these commands outside the dedicated test directory.

## Production / interview relevance

Drift management is central to incident recovery, compliance, change control and safe infrastructure delivery. Senior engineers should explain that state is Terraform's record, not the infrastructure itself; refresh-only reconciliation updates that record, while a normal plan may propose restoring declared configuration.

## Completion checkpoint

Report `supplementary Terraform drift lab complete` or `blocked: <sanitized error>`.

## Official documentation

- [Terraform CLI — plan command and planning modes](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [HashiCorp tutorial — Manage resource drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift)
