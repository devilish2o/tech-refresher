# Lesson 019 — AWS IAM Identity Center: configure CLI SSO

> **Status:** Delivered; learner completion pending.
>

> <small>**Key terms (quick reference):** AWS IAM Identity Center (central workforce access/sign-in); SSO (Single Sign-On); AWS CLI (AWS Command-Line Interface); profile (named CLI configuration/credential context); MFA (Multi-Factor Authentication); STS (Security Token Service, temporary role credentials); ARN (Amazon Resource Name).</small>

## Objective

Configure a dedicated AWS CLI SSO profile, authenticate interactively, and verify the resulting temporary role identity without creating users, access keys, policies, or cloud resources.

## For Dummies 🧸

Think of AWS access like entering an office building:
- IAM Identity Center is the central reception desk that checks who you are and which rooms you may enter.
- SSO (Single Sign-On) lets you sign in through one organisation sign-in page instead of maintaining a separate password for every AWS account.
- The access portal URL is the building's front door; the Identity Center Region is where that sign-in service is hosted. They are different settings.
- An account assignment says which AWS account you may enter; a permission set says what you may do there.
- An AWS CLI profile is a named set of instructions telling the CLI which sign-in setup and account context to use.
- STS temporary credentials are like a time-limited visitor pass. They expire, unlike long-lived access keys.
- get-caller-identity asks AWS, “Who am I currently acting as?” It verifies identity; it does not change anything.

The flow is: sign in → choose an assigned account and permission set → receive temporary credentials → run authorised CLI commands.

## Timed plan

| Time | Activity |
|---:|---|
| 0–5 min | Locate and distinguish the access portal URL, Identity Center region and CLI default region |
| 5–15 min | Configure a dedicated named SSO profile |
| 15–23 min | Authenticate and verify the caller identity |
| 23–27 min | Inspect the local CLI profile configuration |
| 27–30 min | Review logout behavior and complete the checkpoint |

## 1. Locate the correct SSO details

In the AWS console, open **IAM Identity Center → Settings → Identity source / AWS access portal URL** (console labels may vary). Record locally:

- The exact AWS access portal URL / SSO start URL.
- The Identity Center region in which the instance is hosted.
- An account and permission set already assigned to your identity.

Do not construct a URL or infer the Identity Center region from the CLI default region. The Identity Center region and the region used by subsequent AWS service commands can differ.

**Identity distinction:** AWS Builder ID is not the same identity system as an IAM Identity Center workforce identity. Registered Builder ID MFA devices do not prove that IAM Identity Center MFA enforcement or account permission assignments are configured.

## 2. Configure a dedicated profile

Run:

**PowerShell**
```powershell
aws --version
aws configure sso
```

**Linux / Bash**
```bash
aws --version
aws configure sso
```

Use a distinct session name such as `lab-sso`, enter the actual start URL and Identity Center region, and accept the requested `sso:account:access` scope. Select only an account and permission set already assigned to you. Prefer a read-only permission set for this exercise. Give the resulting CLI profile a clear name such as `lab-sso-readonly`.

The wizard may open a browser for authentication. Complete the interactive sign-in yourself; never paste credentials, MFA codes, tokens or private configuration into chat or Git.

## 3. Authenticate and verify

**PowerShell**
```powershell
aws sso login --profile lab-sso-readonly
aws sts get-caller-identity --profile lab-sso-readonly
```

**Linux / Bash**
```bash
aws sso login --profile lab-sso-readonly
aws sts get-caller-identity --profile lab-sso-readonly
```

Expected outcome: STS returns JSON with an account identifier and an ARN representing the assumed role/session used by the selected permission set. Do not publish the account ID, ARN, or user/session identifier.

If login succeeds but STS fails, check profile selection, permission-set assignment, account access, region settings and session expiry before changing IAM configuration.

## 4. Inspect the configuration

The AWS CLI configuration is normally stored in:

- Windows: `%UserProfile%\.aws\config`
- Linux: `~/.aws/config`

Modern SSO configuration separates the profile from its SSO session. A profile references an SSO session; the session contains the start URL, Identity Center region and registration scopes. Avoid copying the local config into a public repository because it may disclose account and organization metadata even though it should not contain long-lived access keys.

Useful read-only check:

```bash
aws configure list --profile lab-sso-readonly
aws configure list-profiles
```

## 5. Logout carefully

```bash
aws sso logout
```

This clears cached SSO credentials for all profiles, not just the lab profile. Skip it if another active CLI session must remain available.

## Quick self-check

- Can you distinguish the SSO start URL from the Identity Center region?
- Does `get-caller-identity` show an assumed-role session rather than a long-lived IAM user access key?
- Can you explain why Builder ID MFA registration is not proof of workforce Identity Center MFA enforcement?
- Did you avoid creating resources or changing IAM?

## Production / interview relevance

Federated SSO and short-lived credentials reduce the need for long-lived IAM user access keys. Senior engineers should distinguish identity authentication, account assignment, permission-set authorization, role assumption and the AWS service region targeted by CLI commands.

## Completion checkpoint

Report `supplementary SSO lab complete` or `blocked: <sanitized error>`. Do not share credentials, MFA codes, access tokens, account IDs or unredacted ARNs.

## Official documentation

- [AWS CLI — Configure IAM Identity Center authentication](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [IAM Identity Center — AWS access portal URL](https://docs.aws.amazon.com/singlesignon/latest/userguide/using-the-portal.html)
