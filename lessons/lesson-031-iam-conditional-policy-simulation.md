# Lesson 031 — AWS IAM: test condition-based permissions with the policy simulator

> <small>**Key terms (quick reference):** IAM (Identity and Access Management, AWS access-control service); policy condition (a rule that makes an Allow or Deny depend on request context); context key (a value used by a condition); ARN (Amazon Resource Name, a resource identifier); implicit deny (no matching Allow); explicit deny (a matching Deny that overrides an Allow).</small>

**Domain:** AWS security / IAM  
**Duration:** 30 minutes  
**Assumptions:** AWS CLI v2; PowerShell 5.1+ on Windows or Bash on Linux; no resources need to exist. This lab uses only the IAM policy simulator and synthetic identifiers.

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

Extend the previous custom-policy simulation by testing **conditions**, not just action-level Allow/Deny. Prove that starting an example EC2 instance is allowed only when both the requested Region and the instance's Environment tag match.

You will practise:
- writing a least-privilege condition using `aws:RequestedRegion` and `ec2:ResourceTag/Environment`;
- supplying context values to `iam simulate-custom-policy`;
- comparing a matching request with a mismatched tag;
- distinguishing a simulator result from proof of live authorization.

## For Dummies 🧸

An AWS IAM policy is like an access rule for a building: it says which actions are allowed and sometimes under what conditions.
- Action = what someone wants to do, such as start an EC2 instance.
- Resource = the exact thing they want to act on.
- Condition = extra requirements, such as “only in this Region” and “only if the Environment tag is dev.”
- Context key = the value AWS checks when evaluating a condition.
- Allow = a matching rule grants the action, unless another applicable control blocks it.
- Implicit deny = no Allow rule matched.
- Explicit deny = a Deny rule matched; it overrides an Allow.

The policy simulator is a practice room: supply a policy and pretend request details, and it tells you how that policy evaluates. It does not start a real server or prove every control in a live AWS account would permit the action.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Review the condition and expected decisions |
| 5–12 min | Create the policy and CLI input wrapper |
| 12–20 min | Run matching and mismatching simulations |
| 20–25 min | Inspect the evaluation details and missing context |
| 25–30 min | Record the result and operational caveats |

## 1. Create the test policy

The policy grants `ec2:StartInstances` only for one synthetic instance ARN, and only when the request is for `us-east-1` and the resource tag `Environment=dev`.

Save as `ec2-start-dev-conditional.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "StartOnlyDevInstanceInApprovedRegion",
      "Effect": "Allow",
      "Action": "ec2:StartInstances",
      "Resource": "arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1",
          "ec2:ResourceTag/Environment": "dev"
        }
      }
    }
  ]
}
```

The account and instance identifiers are placeholders. The simulator does not require the instance to exist.

## 2. Prepare the CLI input

As in the previous lab, `--policy-input-list` expects a JSON list of policy-document strings, not a raw policy object.

**Windows PowerShell:**

```powershell
$policy = Get-Content .\ec2-start-dev-conditional.json -Raw | ConvertFrom-Json
$policyString = ConvertTo-Json -InputObject $policy -Depth 20 -Compress
ConvertTo-Json -InputObject @($policyString) -Depth 5 |
    Set-Content .\conditional-policy-input.json -Encoding ascii
```

**Linux Bash** (requires `jq`):

```bash
jq -Rs '[.]' ec2-start-dev-conditional.json > conditional-policy-input.json
```

## 3. Simulate a matching request

**PowerShell:**

```powershell
aws iam simulate-custom-policy `
  --policy-input-list file://conditional-policy-input.json `
  --action-names ec2:StartInstances `
  --resource-arns "arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0" `
  --context-entries ContextKeyName=aws:RequestedRegion,ContextKeyValues=us-east-1,ContextKeyType=string ContextKeyName=ec2:ResourceTag/Environment,ContextKeyValues=dev,ContextKeyType=string `
  --query "EvaluationResults[0].[EvalDecision,MissingContextValues]" `
  --output json --region us-east-1 --no-cli-pager
```

**Linux Bash:**

```bash
aws iam simulate-custom-policy \
  --policy-input-list file://conditional-policy-input.json \
  --action-names ec2:StartInstances \
  --resource-arns "arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef0" \
  --context-entries ContextKeyName=aws:RequestedRegion,ContextKeyValues=us-east-1,ContextKeyType=string ContextKeyName=ec2:ResourceTag/Environment,ContextKeyValues=dev,ContextKeyType=string \
  --query 'EvaluationResults[0].[EvalDecision,MissingContextValues]' \
  --output json --region us-east-1 --no-cli-pager
```

**Expected:** `allowed`, with no missing context values.

## 4. Change only the tag value

Repeat the same command, but replace `ContextKeyValues=dev` for `ec2:ResourceTag/Environment` with `ContextKeyValues=prod`.

**Expected:** `implicitDeny`. The Allow statement's condition no longer matches.

Optionally change `aws:RequestedRegion` to `us-west-2`; the result should also be `implicitDeny`. Keep the resource ARN unchanged so you isolate the condition being tested.

## 5. Inspect the full decision

Remove the JMESPath `--query` option and use `--output json` to inspect fields such as `EvalDecision`, `MatchedStatements`, and `MissingContextValues`. The simulator can identify a missing context value; a condition that cannot be satisfied does not become an Allow.

## Quick self-check

1. Why does the matching request return Allow?
2. Why does changing only the Environment value to `prod` deny the request?
3. Does `allowed` prove the real caller can start the real instance?

**Answers:** Both supplied context values satisfy the policy condition; the tag condition no longer matches for `prod`; no. The simulator evaluates the supplied policies and inputs, not every control in the live request path.

## Production relevance

Condition keys help constrain broad service actions by Region, resource tags, network context or other request attributes. In production, verify that the service supports the chosen condition key for the action and resource type, that tags are governed against tampering, and that SCPs, permissions boundaries, resource policies and other controls are accounted for. The simulator is a policy test, not a complete substitute for validating the real environment.

## Completion checkpoint

Report:
- matching Region + `Environment=dev` decision;
- mismatched `Environment=prod` decision;
- whether `MissingContextValues` was empty.

Do not attach this policy to an identity or run any EC2 lifecycle action as part of this exercise.

## References

- [AWS IAM policy testing with the policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
- [AWS CLI v2 — simulate-custom-policy](https://docs.aws.amazon.com/cli/latest/reference/iam/simulate-custom-policy.html)
