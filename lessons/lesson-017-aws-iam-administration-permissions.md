# Lesson 017 — AWS IAM administration: identities, role trust and permission simulation

**Domain:** AWS identity and access management  
**Duration:** 30 minutes  
**Status:** In progress from 2026-11-30; completion checkpoint pending

> <small>**Key terms (quick reference):** IAM (Identity and Access Management); Identity Center (central AWS workforce access); trust policy (who may assume a role); permissions policy (actions a role may perform); role (temporary permissions assumed by a user/service); MFA (Multi-Factor Authentication); SCP (Service Control Policy); KMS (Key Management Service); ARN (Amazon Resource Name).</small>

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

Be able to explain and safely inspect how a person or workload gets AWS access, distinguish **who may assume a role** from **what that role may do**, and test a proposed permission policy before attaching it.

You will practise:

- IAM Identity Center users/groups and permission sets versus legacy IAM users.
- IAM roles, temporary credentials, trust policies and permission policies.
- Managed versus inline policies, permissions boundaries, session policies and Organizations SCPs.
- The difference between an implicit deny and an explicit deny.
- A read-only custom-policy simulation using AWS CLI v2.

**Safety:** This is an inspection and simulation lab. It creates no AWS resources, changes no identities or policies, and does not start, stop or terminate an EC2 instance. Use a signed-in learning account/profile, not an employer or production account.

## 30-minute plan

| Time | Work |
|---|---|
| 0–5 min | Review the identity and access model |
| 5–10 min | Inspect your existing access path and permission set (read-only) |
| 10–15 min | Create and validate a local EC2 operations policy |
| 15–25 min | Simulate four actions and interpret the decisions |
| 25–30 min | Complete the self-check and checkpoint |

## Official documentation

- [Manage AWS accounts with IAM Identity Center permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html) — how permission sets map to IAM roles in target accounts.
- [AWS CLI v2: simulate-custom-policy](https://docs.aws.amazon.com/cli/latest/reference/iam/simulate-custom-policy.html) — parameters, simulator behaviour and returned Allow/Deny decisions.

## 1. The IAM model you need operationally

### Workforce identity: prefer IAM Identity Center

For workforce access in an AWS Organization, the usual pattern is:

1. A person authenticates through the configured identity source and MFA.
2. The person is assigned to a group (prefer groups over one-off user assignments).
3. The group is assigned a **permission set** in one or more AWS accounts.
4. IAM Identity Center provisions and manages a corresponding IAM role in each target account.
5. The person selects the least-privileged permission set needed for the task and receives temporary credentials.

Roles provisioned by Identity Center commonly have names beginning `AWSReservedSSO_`. They are managed by Identity Center: change the permission set or assignment in Identity Center, not the generated role directly.

IAM users still exist and may be appropriate for limited legacy cases, but avoid creating long-lived access keys for human operators. Prefer federated sign-in and short-lived role credentials.

### Role trust is not role permission

An IAM role has two distinct policy concerns:

| Policy | Question answered | Example |
|---|---|---|
| **Trust policy** (role resource-based policy) | Who or what may assume this role? | The EC2 service principal may assume an instance role |
| **Permissions policy** (identity-based policy attached to the role) | What may the assumed role do? | Read objects from one S3 prefix |

A simplified EC2 trust policy looks like this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

That trust policy does **not** grant EC2 access to S3, CloudWatch or any other service. Those permissions belong in a separate policy attached to the role. An EC2 instance normally receives the role through an instance profile.

Also distinguish `iam:PassRole`: it authorizes a caller to pass a role to an AWS service during an operation. It does not itself grant the caller the permissions contained in that role.

### Policy types and guardrails

- **AWS managed policy:** maintained by AWS; convenient, but inspect its scope and changes.
- **Customer managed policy:** reusable policy that you own and can attach to multiple identities.
- **Inline policy:** embedded directly in one identity; useful in narrow cases, but harder to reuse and govern.
- **Permissions boundary:** sets the maximum permissions an IAM user or role can receive from identity-based policies. It does not grant permissions.
- **Session policy:** can further reduce permissions for a particular temporary session.
- **Service control policy (SCP):** an Organizations guardrail that limits what principals in member accounts can do; it does not grant permissions.
- **Explicit `Deny`:** overrides an applicable `Allow`. An action with no matching `Allow` is normally an implicit deny.

Effective access can also depend on resource policies, conditions, session context, KMS key policies and VPC endpoint policies. A simulator is a test aid, not proof that a live request will succeed.

## 2. Read-only account inspection (5 minutes)

If your account uses IAM Identity Center:

1. Open **IAM Identity Center → AWS accounts**.
2. Inspect the account access assigned to your user or group and note the permission set you normally use.
3. Open **Permission sets** and inspect its attached policies, session duration and any permissions boundary. Do not edit or submit changes.
4. In the IAM console, you may see `AWSReservedSSO_...` roles. Treat these as Identity Center-managed roles; do not edit them directly.

If IAM Identity Center is not enabled in your account, skip this inspection rather than creating users or changing the sign-in model.

## 3. Build a local policy for simulation (5 minutes)

The synthetic policy below permits instance inventory, allows starting one example instance, leaves stopping implicitly denied, and explicitly denies termination. The account ID and instance ID are deliberately fictitious; the simulator can evaluate ARNs for resources that do not exist.

### Windows — PowerShell 5.1 or later

```powershell
New-Item -ItemType Directory -Force .\iam-ops-lab | Out-Null
Set-Location .\iam-ops-lab

@'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadInstanceInventory",
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    },
    {
      "Sid": "StartOneExampleInstance",
      "Effect": "Allow",
      "Action": "ec2:StartInstances",
      "Resource": "arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0"
    },
    {
      "Sid": "NeverTerminateInstances",
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*"
    }
  ]
}
'@ | Set-Content -Path .\ec2-ops-policy.json -Encoding ascii

Get-Content -Raw .\ec2-ops-policy.json | ConvertFrom-Json | Out-Null
"Policy JSON valid"
```

### Linux — Bash

```bash
mkdir -p iam-ops-lab
cd iam-ops-lab

cat > ec2-ops-policy.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadInstanceInventory",
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    },
    {
      "Sid": "StartOneExampleInstance",
      "Effect": "Allow",
      "Action": "ec2:StartInstances",
      "Resource": "arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0"
    },
    {
      "Sid": "NeverTerminateInstances",
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*"
    }
  ]
}
JSON

python3 -m json.tool ec2-ops-policy.json >/dev/null && echo "Policy JSON valid"
```

The policy file is identical on both platforms. PowerShell validates it with `ConvertFrom-Json`; Bash uses Python 3's standard-library JSON parser.

### Important: prepare the CLI input-list file

**Do not pass the raw policy object directly to `--policy-input-list`.** This AWS CLI parameter expects a JSON array whose items are policy documents represented as JSON strings. The raw `ec2-ops-policy.json` is a policy object, so passing it directly produces:

```text
InvalidInput: Policy input list item 1 has invalid content
```

Create a second file, `policy-input-list.json`, which wraps the policy document as a one-element array of JSON strings.

**Windows — PowerShell:**

```powershell
$policy = Get-Content .\ec2-ops-policy.json -Raw | ConvertFrom-Json
$policyString = ConvertTo-Json -InputObject $policy -Depth 20 -Compress
ConvertTo-Json -InputObject @($policyString) -Depth 5 |
    Set-Content .\policy-input-list.json -Encoding ascii

Get-Content .\policy-input-list.json -Raw
```

**Linux — Bash:**

```bash
python3 -c 'import json, pathlib; p = pathlib.Path("ec2-ops-policy.json").read_text(); pathlib.Path("policy-input-list.json").write_text(json.dumps([p]))'
```

The generated file should have this structure (the policy JSON is escaped inside the string):

```json
[
  "{\\"Version\\":\\"2012-10-17\\",...}"
]
```

Keep both files in the lab directory. The original file remains the readable policy; the second is the AWS CLI parameter format.

## 4. Simulate permissions — do not run the EC2 actions

**Prerequisites:** AWS CLI v2 installed and signed in to the intended learning account/profile; permission to call `iam:SimulateCustomPolicy`. Check the CLI with `aws --version`. The IAM simulator makes a signed IAM API request, but it does not perform the EC2 operation or create billable resources.

Run each command from the `iam-ops-lab` directory. These commands are identical in PowerShell and Bash:

```sh
aws iam simulate-custom-policy --policy-input-list file://policy-input-list.json --action-names ec2:DescribeInstances --resource-arns "*" --query "EvaluationResults[0].EvalDecision" --output text --region us-east-1 --no-cli-pager

aws iam simulate-custom-policy --policy-input-list file://policy-input-list.json --action-names ec2:StartInstances --resource-arns "arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0" --query "EvaluationResults[0].EvalDecision" --output text --region us-east-1 --no-cli-pager

aws iam simulate-custom-policy --policy-input-list file://policy-input-list.json --action-names ec2:StopInstances --resource-arns "arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0" --query "EvaluationResults[0].EvalDecision" --output text --region us-east-1 --no-cli-pager

aws iam simulate-custom-policy --policy-input-list file://policy-input-list.json --action-names ec2:TerminateInstances --resource-arns "arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0" --query "EvaluationResults[0].EvalDecision" --output text --region us-east-1 --no-cli-pager
```

Expected decisions, in command order:

| Action | Expected decision | Why |
|---|---|---|
| `ec2:DescribeInstances` | `allowed` | Explicit Allow; this describe operation requires `Resource: "*"` |
| `ec2:StartInstances` | `allowed` | Explicit Allow for the one example instance ARN |
| `ec2:StopInstances` | `implicitDeny` | No statement allows this action |
| `ec2:TerminateInstances` | `explicitDeny` | The matching Deny overrides any Allow |

The distinction matters: an implicit deny means no applicable Allow was found; an explicit deny means a Deny statement matched. Both deny the request, but the remediation path is different.

**If you receive `AccessDenied` for `iam:SimulateCustomPolicy`:** do not grant yourself more access or request `AdministratorAccess`. If you already have permission to use it, open **IAM → Policy Simulator**, choose its custom-policy mode, paste the same policy and test the same actions. Otherwise, record the simulator permission as unavailable and complete the reasoning from the table; do not claim that a live simulation ran.

**If the simulator says `allowed` but a real request is denied:** investigate the actual principal and session, resource policy, permissions boundary, SCP, session policy, condition keys, resource ARN and service-specific controls. The simulator may not contain all live context.

## 5. Quick self-check

Without looking back, answer these:

1. Which policy controls who can assume a role: its trust policy or its permissions policy?
2. Does an SCP grant an action that an identity policy does not allow?
3. What is the difference between `implicitDeny` and `explicitDeny`?
4. Why should an `AWSReservedSSO_...` role normally be changed through IAM Identity Center?
5. Why is `iam:PassRole` not equivalent to receiving the role's permissions?

**Cleanup (optional):** after keeping any notes you need, leave the lab directory and remove only the disposable folder (including both JSON files).

PowerShell:
```powershell
Set-Location ..
Remove-Item -Recurse -Force .\iam-ops-lab
```

Bash:
```bash
cd ..
rm -rf ./iam-ops-lab
```

## Production and interview relevance

This is the foundation for access reviews, onboarding/offboarding, cross-account access, workload identity, and diagnosing `AccessDenied`. A common interview scenario is: *“The principal can assume the role, but the API call fails — what do you inspect?”* Start by separating trust from permissions, then evaluate boundaries, SCPs, session and resource policies, conditions and the exact resource ARN.

## Completion checkpoint

Report **“Lesson 017 completed”** when you have:

- Identified the trust-policy versus permissions-policy distinction.
- Inspected your permission set or confirmed Identity Center is not enabled (read-only).
- Validated the local policy JSON.
- Obtained the four expected simulator decisions, or recorded that the simulator permission was unavailable and explained the expected decisions.

Do not report the simulator as run if you only reasoned through the policy. No AWS identities, policies or resources should have been changed.

## For Dummies 🧸

Think of an AWS role as a secure room:

- The **trust policy** is the doorman's list: who is allowed to enter?
- The **permissions policy** is the list of things you may do once inside.
- A **permission boundary** and an **SCP** are extra safety rails: even if your room pass says “yes”, they can still limit you.
- An **explicit Deny** is a big red stop sign. An **implicit Deny** means nobody gave you a “yes”.
- The simulator checks the paper rules without actually starting or stopping a real server.



## Account-specific CLI access observations — 2026-12-21

Before continuing the IAM policy/trust exercises, the learner established and validated a working two-stage AWS CLI identity path:

- Existing IAM source user: `ashvin-cli`; browser authentication through AWS CLI v2 `aws login` succeeded.
- Source profile identity: `aws sts get-caller-identity --profile ashvin-cli` returned the expected IAM user identity.
- The profile uses the CLI login credential provider; `aws configure list` reported credential type `login`. No `~/.aws/credentials` file or long-term access key was created.
- Region and output were explicitly set to `us-east-2` and `json`.
- Direct `aws sts assume-role` into the existing `AccountFullAccessRole` succeeded.
- A separate local CLI profile, `ashvin-admin`, was configured with `role_arn`, `source_profile = ashvin-cli`, a role session name, Region and output format.
- `aws sts get-caller-identity --profile ashvin-admin` returned the expected assumed-role identity; the same command with `--profile ashvin-cli` continued to return the source IAM user identity.
- Read-only `iam:ListAttachedUserPolicies` was denied because no identity-based policy allowed that action. Record this as an observed permission boundary, not an authentication failure.
- The existing `default` profile still references a root login session and was not changed.

**Terminology:** `ashvin-cli` is an IAM user; `ashvin-admin` is only a local CLI profile; `AccountFullAccessRole` is the AWS IAM role. No IAM identities, roles, policies or cloud resources were created or modified in this follow-up. Do not publish account IDs, ARNs, UserIds, credential material or personal identifiers.

Lesson 017 remains in progress. This verified access-path work is supporting evidence, not completion of the separate policy-inspection and policy-simulation exercises.
