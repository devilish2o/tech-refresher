# Lesson 016 — AWS account access, console, CLI and cost guardrails

**Domain:** AWS foundations  
**Duration:** 30 minutes  
**Audience:** Senior DevOps / infrastructure engineer refreshing AWS administration.  
**Status:** Completed by learner confirmation on 2026-11-30. Root-account MFA and IAM Identity Center MFA enforcement remain separate security follow-up checks.  
**Safety:** Existing account only. This lesson is read-only; do not create cloud resources or access keys.

> <small>**Key terms (quick reference):** AWS (Amazon Web Services); CLI (Command-Line Interface); MFA (Multi-Factor Authentication); IAM (Identity and Access Management); STS (Security Token Service, temporary credentials/identity checks); SSO (Single Sign-On); EC2 (Elastic Compute Cloud, virtual machines); VPC (Virtual Private Cloud, isolated network); EBS (Elastic Block Store, persistent block storage); SCP (Service Control Policy).</small>

## Objective

Safely access the user's existing AWS account, identify the active identity and Region, verify AWS CLI v2, authenticate using an approved method, call STS to confirm identity, and inspect billing/cost controls.

## Prerequisites

- An existing AWS account and an authorised sign-in method.
- Windows 11 PowerShell and/or a Debian/Ubuntu Bash shell.
- Browser access to the AWS Management Console.
- Do not use an employer or production account for experiments.
- Never paste account IDs, ARNs, credentials, MFA codes, private keys or tokens into chat or Git.

## Timed plan

| Time | Activity |
|---|---|
| 00–04 | Sign in and identify account identity |
| 04–09 | Check root security and MFA |
| 09–14 | Explore console and Regions |
| 14–20 | Verify/install AWS CLI v2 |
| 20–26 | Authenticate and verify STS identity |
| 26–30 | Inspect billing and cost controls |

## 1. Sign in and identify the account (4 minutes)

Open the [AWS Management Console](https://console.aws.amazon.com/).

Use the existing account's applicable sign-in method:

- **Root user:** the email address used to register the AWS account.
- **IAM user:** account ID or alias, IAM username and password.
- **IAM Identity Center:** the organisation's AWS access portal.

In the account menu, identify the account and current identity/role. Do not share the account ID or ARN.

Root has unrestricted account access and is not equivalent to a normal administrator role. Do not create root access keys; reserve root for tasks that specifically require it.

## 2. Root security and MFA (5 minutes)

If authorised to inspect root security:

1. Open IAM and the root user's security credentials, or use the account menu's security credentials link.
2. Check whether MFA is configured.
3. If not, follow AWS's current MFA setup guidance.
4. Prefer a phishing-resistant passkey or security key where supported; an authenticator app is an alternative.

Target operating model:

- Root: emergency and root-only operations.
- IAM Identity Center: normal human access.
- Temporary credentials: preferred for CLI and SDK access.
- Long-term access keys: avoid unless there is a justified requirement.

Do not create users, keys or change permissions just to complete this lesson. Lesson 017 covers IAM administration.

## 3. Console navigation and Regions (5 minutes)

Explore these console areas without changing anything:

| Area | Operational purpose |
|---|---|
| IAM | Identities, roles and policies |
| EC2 | Virtual machines and related resources |
| VPC | Cloud networking |
| S3 | Object storage |
| CloudWatch | Metrics, logs and alarms |
| Billing and Cost Management | Spending visibility |

For this account, the home/default Region is **US East (Ohio), `us-east-2`**. The learner set the AWS CLI default to `us-east-2`. Do not switch Regions merely because the learner is located in Canada; use the account's home Region unless a service or exercise explicitly requires another Region.

A Region is a geographical AWS location. Many resources are regional; some services and resources are global. Changing the console's Region selector does not move resources or change their Region.

Also identify the account menu, service search and CloudShell entry. CloudShell is a browser-based shell; it is not the same thing as the locally installed AWS CLI.

## 4. Verify or install AWS CLI v2 (6 minutes)

Assumption: AWS CLI v2. Commands below are shown for both Windows PowerShell and Linux Bash.

### Windows 11 — PowerShell

Check installation:

```powershell
Get-Command aws -ErrorAction SilentlyContinue
aws --version
```

If missing, download the official MSI from [AWS CLI v2 for Windows](https://awscli.amazonaws.com/AWSCLIV2.msi), verify that the download is from the official AWS domain, and run the installer. Then open a new PowerShell window:

```powershell
aws --version
```

Expected format: `aws-cli/2.x.x ... Windows ...`.

### Debian/Ubuntu — Bash

Check installation:

```bash
command -v aws
aws --version
```

If missing, use AWS's official Linux installation guide: [Installing or updating the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). Follow its architecture-specific installation and signature-verification steps. Do not run an installer script fetched from an unverified source.

Then verify:

```bash
aws --version
```

Expected format: `aws-cli/2.x.x ... Linux ...`.

## 5. Authenticate and verify identity (6 minutes)

Use the method your account administrator has approved. Do not create long-lived access keys as a workaround for a failed login.

### Option A — IAM Identity Center

In PowerShell or Bash:

```bash
aws configure sso
```

Follow the prompts using values supplied by your organisation:

- SSO session name: `aws-learning`
- SSO start URL: organisation's access portal URL
- SSO Region: the Region where Identity Center is configured
- Select the authorised account and permission set
- CLI default Region: `us-east-2` for this learning account
- Output format: `json`
- Profile name: `aws-learning`

Authenticate:

```bash
aws sso login --profile aws-learning
```

Verify:

```bash
aws sts get-caller-identity --profile aws-learning --region us-east-2
```

### Option B — Browser-based `aws login`

AWS CLI v2.32.0 or later supports browser-based sign-in with supported IAM user or root credentials. Check the installed version first:

```bash
aws --version
```

If the account and CLI version support this method, follow the current [AWS CLI sign-in documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html). The basic flow is:

```bash
aws login
aws sts get-caller-identity --region us-east-2
```

For a root-user session, remember that CLI calls retain root-level authority. Use only for this short read-only identity check, then end the session:

```bash
aws logout
```

For IAM users, required permissions and supported sign-in conditions apply. If access is denied, stop and ask the account administrator to provide the approved access method; do not broaden permissions yourself.

### Inspect local CLI configuration

These commands work in PowerShell and Bash:

```bash
aws configure list
aws configure list-profiles
```

Default file locations:

| Windows | Linux |
|---|---|
| `C:\\Users\\<username>\\.aws\\config` | `~/.aws/config` |
| `C:\\Users\\<username>\\.aws\\credentials` | `~/.aws/credentials` |

Do not display, upload or commit credentials files. They may contain secrets or sensitive authentication material.

### Expected STS result

The response is JSON similar to:

```json
{
  "UserId": "EXAMPLE-USER-ID",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/example-user"
}
```

Interpretation:

- `Account`: AWS account handling the request.
- `Arn`: identity making the API request.
- `UserId`: identifier AWS associates with that identity.

An assumed role or Identity Center session normally produces an assumed-role ARN rather than an IAM user ARN. The command is read-only and creates no infrastructure.

## 6. Billing and cost guardrails (4 minutes)

Open **Billing and Cost Management** and inspect:

1. Billing dashboard.
2. Bills/current charges.
3. Cost Explorer, if enabled and available.
4. Budgets and existing alerts.

Know the common cost-bearing resources before future labs:

| Resource/service | Potential cost |
|---|---|
| EC2 | Compute while running |
| EBS volumes and snapshots | Storage |
| NAT Gateways | Hourly and data-processing charges |
| Load balancers | Hourly and usage charges |
| Public IPv4 addresses | May incur charges |
| Data transfer | Especially outbound transfer |
| CloudWatch | Log ingestion, storage and other usage |

AWS Budgets can alert on actual or forecasted costs, but updates are periodic and an alert is **not** a hard spending cap. If no budget exists, record that as a follow-up; do not assume the Free Tier makes every usage pattern free.

No resources are created in this lesson.

## Exercise and expected outcome

Complete the following using the existing account:

1. Identify the current identity type (root, IAM user or assumed role/Identity Center).
2. Check root MFA status if authorised.
3. Select Canada Central (`ca-central-1`) in the console.
4. Verify AWS CLI v2 locally.
5. Authenticate using the approved method, or record that an administrator must first provide one.
6. Run `aws sts get-caller-identity` and confirm that the returned account/identity matches the intended account.
7. Inspect billing and existing budgets without changing resources.

**Quick self-check:** Can you explain which identity signed the STS request, which account it belongs to, which Region your next CLI command will target, and where you would look for current charges?

## Production and interview relevance

These checks prevent wrong-account/wrong-Region operations, routine use of root, unsafe long-lived credentials and unobserved cloud spend. Be ready to distinguish **authentication** (who you are), **authorization** (what you may do), and **account/Region selection** (where the operation is directed).

## Completion checkpoint

Report only non-sensitive status; never send account IDs, ARNs, credentials, MFA codes or configuration files.

```text
Lesson 016 — AWS foundations

[ ] Existing AWS account accessed
[ ] Root MFA checked (if authorised)
[ ] Account identity identified
[ ] Canada Central (ca-central-1) selected
[ ] AWS CLI v2 verified or installed
[ ] Approved CLI authentication tested, or deferred
[ ] STS caller identity verified
[ ] Billing and existing budgets inspected

CLI version:
Authentication method: SSO / aws login / console only
STS identity check: Passed / Not completed
Root MFA: Enabled / Already enabled / Needs attention
```

**Status:** In progress; account-specific evidence is recorded below. The learner must review the consolidated record and explicitly confirm completion.

## Official references

1. [AWS Management Console](https://console.aws.amazon.com/)
2. [AWS CLI v2 installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
3. [AWS CLI sign-in documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)
4. [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
5. [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

## For Dummies 🧸

Think of AWS as a huge building with thousands of rooms:

- Your AWS account is your building.
- Root is the master key.
- IAM decides which keys other people receive.
- MFA is an extra lock on the door.
- A Region is the geographical location of the resources.
- The Console is the control panel.
- The CLI is a remote control operated from your computer.
- Billing tells you what the building is costing you.

Today we check that you have the right key, know which building you are controlling, and can see what it costs. We do not build anything yet.


## Account-specific practical record — 2026-11-30

The following records the learner's observed results. Account numbers, organization IDs, session identifiers, email addresses and SCP identifiers are intentionally omitted from this public repository.

### Authentication and CLI

- AWS CLI v2 browser-based sign-in using `aws login` completed successfully.
- The CLI prompted to change the default Region from `us-east-1` to the account home Region `us-east-2`; the learner accepted.
- `aws configure get region` returned `us-east-2`.
- `aws sts get-caller-identity` succeeded and returned an assumed-role identity for `AccountFullAccessRole`.
- `aws ec2 describe-regions --region us-east-2` succeeded and returned 17 Regions.
- `aws s3 ls` completed without error and returned no bucket entries.
- Do not publish the raw STS response: it contains account and session identifiers.

### IAM and account structure

- `aws iam get-account-summary` succeeded. It reported 0 IAM users, 0 groups, 10 roles, 0 customer-managed policies, 0 IAM MFA devices in use, `AccountMFAEnabled: 0`, and `AccountPasswordPresent: 0`.
- Important interpretation: IAM account-summary MFA fields do **not** report Builder ID MFA registration. The learner registered two MFA devices for Builder ID; this does not prove IAM Identity Center MFA enforcement or root MFA status.
- `AccountFullAccessRole` has the AWS-managed `AdministratorAccess` policy attached and no inline policies. Its trust policy allows the AWS service principal `account-access.amazonaws.com` to call `sts:AssumeRole` and `sts:SetContext`. Maximum session duration is 12 hours; no permissions boundary was reported.
- The role name and trust details describe the observed account-access arrangement; they do not establish every internal authentication step or prove IAM Identity Center is the sign-in authority.

### AWS Organizations and restrictions

- `aws organizations describe-organization` succeeded. The account is in an AWS Organization with all features enabled and Service Control Policies enabled.
- `aws organizations list-parents` was denied for lack of permission.
- `aws account get-alternate-contact --alternate-contact-type SECURITY` was denied by an explicit Service Control Policy.
- Lesson: an IAM role can have the AWS-managed `AdministratorAccess` policy and still be restricted by an Organizations SCP. An SCP limits maximum available permissions; it does not grant permissions.
- Do not attempt to bypass or remove the SCP. Continue learning using permitted read-only operations and local simulations.

### MFA and Identity Center caveats

- Two MFA devices were registered for AWS Builder ID on 2026-11-30.
- The IAM Identity Center console path prompted the learner to upgrade the account to access advanced features. No upgrade was made.
- No SSO Start URL was obtained; do not invent one or configure `aws configure sso` with the Builder ID URL.
- IAM Identity Center MFA enforcement remains unverified.
- The IAM account-summary result `AccountMFAEnabled: 0` is a reason to verify root-account security through the account's supported root sign-in/security interface, but it is not sufficient on its own to conclude that Builder ID MFA is absent or that the root sign-in path is currently usable.
- Do not activate advanced features or change account controls just to complete this lesson.

### Billing and cost guardrails

- Cost Explorer query for 2026-11-01 through 2026-12-01 returned an estimated November unblended cost of USD 0.00 at the time checked.
- A monthly COST budget named `Learning-Account-Monthly-Limit` was created with a USD 5.00 limit.
- Four notification rules were verified: actual cost at 50%, 80%, and 100%, plus forecasted cost at 100%.
- The email subscriber was verified successfully. The actual email address is intentionally not stored in this public lesson.
- AWS Budgets API calls were made in `us-east-1`; the account's CLI default/home Region remains `us-east-2`. This is a service endpoint/Region distinction, not a change to the account home Region.
- Budget notifications are alerts, not hard spending caps. Billing data can be delayed; check resource usage and clean up after labs.

### Lesson 016 completion evidence

- [x] Existing AWS account accessed.
- [x] AWS CLI v2 sign-in and STS caller identity verified.
- [x] CLI default Region verified as `us-east-2`.
- [x] IAM role and attached policy inspected read-only.
- [x] Organizations and SCP restrictions identified without attempting changes.
- [x] Cost Explorer inspected.
- [x] USD 5 monthly budget created.
- [x] Four budget notification rules and email subscriber verified.
- [ ] Root-account MFA status independently verified through an available root security interface.
- [x] Learner reviewed the consolidated record and explicitly confirmed Lesson 016 completion on 2026-11-30.

**Lesson 016 was marked complete following the learner's explicit confirmation on 2026-11-30. Root-account MFA and IAM Identity Center MFA enforcement remain unverified and should be checked when the account's supported security interface is available. This follow-up does not erase the completed work recorded above. Lesson 017 is the next separate lesson; Lesson 018 remains not started.**



## Follow-up practical record — AWS CLI IAM-user and role profiles (2026-12-21)

This follow-up extends the original Lesson 016 account-access exercise. It records the learner's actual Windows PowerShell results. It does not change the original 2026-11-30 completion record.

### Identity model established

- `ashvin-cli` is the existing IAM user used as the source identity. It is not the root user.
- `ashvin-admin` is a **local AWS CLI profile**, not an IAM user and not an IAM role.
- `AccountFullAccessRole` is the existing IAM role that the source identity can assume.
- The `default` profile still contains a root `login_session` reference. It was left unchanged; routine commands should explicitly select the intended profile.

### Browser-based CLI authentication

AWS CLI v2 browser sign-in succeeded with:

```powershell
aws login --profile ashvin-cli --region us-east-2
```

The CLI updated the `ashvin-cli` profile to use login-based credentials. The first prompt reported that no Region was set; the Region was subsequently configured explicitly:

```powershell
aws configure set region us-east-2 --profile ashvin-cli
aws configure set output json --profile ashvin-cli
```

The learner inspected the local config and confirmed:
- `[default]` has a root login-session reference and Region `us-east-2`.
- `[profile ashvin-cli]` has an IAM-user login-session reference, Region `us-east-2`, and JSON output.
- `~/.aws/credentials` did not exist. The active profile uses the AWS CLI login credential provider; no long-term access key was created.
- MFA settings were not changed during this exercise. Do not infer from this run alone whether an MFA challenge was presented.

### Source identity validation

```powershell
aws sts get-caller-identity --profile ashvin-cli
aws configure list --profile ashvin-cli
```

Observed result: STS returned an IAM user ARN ending in `user/ashvin-cli`; the account matched the existing learning account; the configured Region was `us-east-2`; credential type was reported as `login`.

Do not store the actual account number, ARN, UserId, access-key suffixes or other account-specific identifiers in this public repository.

### Role assumption validation

A direct STS role-assumption test succeeded:

```powershell
aws sts assume-role `
  --role-arn arn:aws:iam::<ACCOUNT_ID>:role/AccountFullAccessRole `
  --role-session-name AshvinLearningSession `
  --profile ashvin-cli `
  --query 'AssumedRoleUser.Arn' `
  --output text
```

The returned ARN identified an assumed-role session for `AccountFullAccessRole` with session name `AshvinLearningSession`. The command displayed only the role-session ARN, not the temporary secret credentials.

### Local administrative profile

The learner created a separate local profile with:

```powershell
aws configure set role_arn arn:aws:iam::<ACCOUNT_ID>:role/AccountFullAccessRole --profile ashvin-admin
aws configure set source_profile ashvin-cli --profile ashvin-admin
aws configure set role_session_name AshvinLearningSession --profile ashvin-admin
aws configure set region us-east-2 --profile ashvin-admin
aws configure set output json --profile ashvin-admin
```

The automatic role-assumption path was then validated:

```powershell
aws sts get-caller-identity --profile ashvin-admin
aws sts get-caller-identity --profile ashvin-cli
```

Both succeeded. The first returned an STS assumed-role ARN for `AccountFullAccessRole`; the second continued to return the IAM user ARN for `ashvin-cli`. This confirms the source and role profiles remain distinct.

### Permission boundary observed

A read-only attempt to inspect attached IAM user policies returned `AccessDenied` for `iam:ListAttachedUserPolicies`, stating that no identity-based policy allowed the action. This is an observed authorization limitation; it is not evidence that the CLI authentication failed.

### Safety and operational notes

- No IAM user, IAM role or AWS resource was created or modified during this follow-up. The IAM user and role already existed; only local CLI profile configuration was added/updated.
- No long-term access keys or credentials file were created.
- Keep using explicit profiles. Use `ashvin-cli` for the source identity and `ashvin-admin` when administrative role access is required.
- Do not use the root-backed `default` profile for routine work.
- Do not paste raw credentials, tokens, MFA codes, account IDs or ARNs into chat or public Git.
- The successful role assumption proves the trust/assumption path works. It does not by itself prove every administrative API action is allowed; Organizations SCPs and other policy layers can still restrict actions.
- The local `ashvin-admin` profile is a convenience configuration. It does not grant permissions independently; AWS evaluates the assumed role and all applicable policy layers.

### Follow-up status

- [x] Browser-based `aws login` for `ashvin-cli` succeeded.
- [x] Source identity verified with STS.
- [x] Region and login-based credential provider verified.
- [x] Direct `sts assume-role` test succeeded.
- [x] Local `ashvin-admin` role profile configured.
- [x] Automatic role assumption and both identities verified.
- [x] `iam:ListAttachedUserPolicies` denial captured for later IAM analysis.
- [ ] Review the role trust policy and effective permissions using an authorised read-only method.
- [ ] Decide whether the root-backed `default` profile should be removed or retained; do not change it without a deliberate review.

This follow-up is a verified practical milestone, not a claim that all Lesson 017 IAM administration exercises are complete.
