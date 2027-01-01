# Progress log

Update this file after each session. Keep entries brief and record concrete evidence, not just a topic name.

## Current status

- Start date: 2026-11-12
- Daily target: 30 minutes
- Lessons 001–008: completed (user-reported; see table below).
- Lesson 009: not completed; Control-M is not installed. Hands-on lessons paused.
- Lesson 010: not completed; Axway SecureTransport is not installed. Hands-on lessons paused.
- Lessons 011–012: completed (user-reported, 2026-11-24).
- Lesson 013: delivered (2026-11-24); completion checkpoint pending.
- Lesson 014: delivered (2026-11-25); completion checkpoint pending. AWS supplementary lesson: IAM policy evaluation; supports AWS course Lesson 017.
- Lesson 015: delivered (2026-11-26); completion checkpoint pending. AWS supplementary lesson: CloudTrail triage; supports AWS course Lesson 025.
- AWS infrastructure course: Lessons 016–024 completed by learner confirmation (Lessons 017–022 confirmed 2026-12-21; Lessons 023–024 confirmed 2026-12-21). Root-account MFA and IAM Identity Center MFA enforcement remain unverified follow-up security checks. Lesson 025 was refreshed and redelivered on 2026-12-22 with a reproducible local synthetic incident lab; learner checkpoint pending. Lesson 026 follows after Lesson 025.
- Lessons 019–021 have been restored as numbered curriculum lessons (AWS IAM Identity Center SSO, Python subprocess automation and Terraform drift detection). All three are completed by learner confirmation (2026-12-21).

## Completed session — Lesson 016

**AWS account access, console, CLI and cost guardrails — completed by learner confirmation (2026-11-30).**

Evidence collected:
- Browser-based AWS CLI sign-in succeeded; STS returned an assumed-role identity.
- Default CLI Region is `us-east-2`; EC2 regional discovery succeeded.
- Read-only IAM inspection found the account-access role and AWS-managed AdministratorAccess attachment.
- AWS Organizations is enabled with SCPs; one account-management API call was explicitly denied by an SCP.
- Cost Explorer reported estimated November cost of USD 0.00 at the time checked.
- Created a USD 5 monthly budget; verified actual thresholds at 50%, 80%, 100%, forecast threshold at 100%, and an email subscriber.
- Two Builder ID MFA devices are registered. IAM Identity Center MFA enforcement and root MFA remain unverified; retain these as security follow-up checks.
- Do not record account IDs, ARNs, session IDs, organization identifiers, SCP identifiers or personal email addresses in this public repository.
- Learner explicitly confirmed Lesson 016 completion on 2026-11-30.

## AWS course completion update — Lessons 017–022 (2026-12-21)

The learner confirms Lessons 017, 018, 019, 020, 021 and 022 are completed. Update their curriculum statuses accordingly. Lesson 023 is the next AWS course lesson. Do not infer completion of other delivered lessons.

## Completed sessions

| Date | Topic | Practical result | Confidence (1–5) | Next step |
|---|---|---|---:|---|
| 2026-11-14 | Lesson 001 — Maven WAR packaging | User reported lesson completed | — | Continue curriculum |
| 2026-11-15 | Lesson 002 — Jenkins Freestyle versus Declarative Pipeline | User reported lesson completed | — | Continue curriculum |
| 2026-11-15 | Lesson 003 — Linux systemd service diagnostics | User reported lesson completed | — | Continue curriculum |
| 2026-11-16 | Lesson 004 — Python HTTP health checker | User reported lesson completed | — | Continue curriculum |
| 2026-11-18 | Lesson 005 — Terraform saved plans and local state safety | User reported lesson completed | — | Continue curriculum |
| 2026-11-18 | Lesson 006 — Docker multi-stage Java image and runtime hardening | User confirmed restricted container run and Maven-absence check; lesson completed | — | Continue curriculum |
| 2026-11-24 | Lesson 007 — Kubernetes readiness probes, rolling updates and rollback | User reported lesson completed | — | Continue curriculum |
| 2026-11-20 | Lesson 008 — Windows service and Event Log incident triage | User reported lesson completed; unrelated SCM events were identified and ruled out for the DNS Client service | — | Continue curriculum |
| 2026-11-24 | Lesson 011 — Networking/TLS diagnostics | User reported lesson completed | — | Continue curriculum |
| 2026-11-24 | Lesson 012 — MATLAB telemetry anomaly detection | User reported lesson completed | — | Continue curriculum |

## Unavailable software — do not schedule hands-on lessons

| Lesson | Product | Status | Future handling |
|---:|---|---|---|
| 009 | Control-M | Not completed; product not installed | Pause hands-on tutorials. Resume only if user confirms access or requests a conceptual simulation. |
| 010 | Axway SecureTransport | Not completed; product not installed | Pause hands-on tutorials. Resume only if user confirms access or requests a conceptual simulation. |

## Delivered and planned numbered lessons

| Lesson | Domain / topic | Status |
|---:|---|---|
| 001 | Maven WAR packaging | Completed (user-reported) |
| 002 | Jenkins Freestyle versus Declarative Pipeline | Completed (user-reported, 2026-11-15) |
| 003 | Linux systemd service diagnostics | Completed (user-reported, 2026-11-15) |
| 004 | Python HTTP health checker | Completed (user-reported) |
| 005 | Terraform saved plans and local state safety | Completed (user-reported, 2026-11-18) |
| 006 | Docker multi-stage Java image and runtime hardening | Completed (user-reported, 2026-11-18) |
| 007 | Kubernetes readiness probes, rolling updates and rollback | Completed (user-reported, 2026-11-24) |
| 008 | Windows PowerShell service and Event Log incident triage | Completed (user-reported, 2026-11-20) |
| 009 | Control-M dependency-driven batch flow | Not completed — product unavailable; hands-on tutorials paused |
| 010 | Axway SecureTransport transfer triage | Not completed — product unavailable; hands-on tutorials paused |
| 011 | Networking/TLS diagnostics | Completed (user-reported, 2026-11-24) |
| 012 | MATLAB telemetry anomaly detection | Completed (user-reported, 2026-11-24) |
| 013 | Apache Ant Java WAR packaging | Delivered (2026-11-24); completion pending |
| 014 | AWS IAM policy evaluation and least-privilege S3 access | Delivered (2026-11-25); completion pending; supplementary to AWS course Lesson 017 |
| 015 | AWS CloudTrail S3 data-event triage and AccessDenied diagnosis | Delivered (2026-11-26); completion pending; supplementary to AWS course Lesson 025 |
| 016 | AWS account access, console, CLI and cost guardrails | Completed by learner confirmation (2026-11-30); CLI/STS, IAM and Organizations read-only discovery, Cost Explorer, USD 5 budget and four alert rules verified; root MFA and Identity Center MFA remain security follow-up items |
| 017 | AWS IAM administration: identities, role trust and permission simulation | Completed (learner-confirmed, 2026-12-21) |
| 018 | AWS VPC networking: trace a packet through the VPC | Completed (learner-confirmed, 2026-12-21) |
| 019 | AWS IAM Identity Center: configure CLI SSO | Completed (learner-confirmed, 2026-12-21) |
| 020 | Python automation: reliable subprocess execution | Completed (learner-confirmed, 2026-12-21) |
| 021 | Terraform: detect and reconcile infrastructure drift | Completed (learner-confirmed, 2026-12-21) |
| 022 | AWS EC2: inventory, health checks and lifecycle decisions | Completed (learner-confirmed, 2026-12-21) |
| 023 | AWS storage: S3, EBS and EFS | Completed (learner-confirmed, 2026-12-21); read-only inventory found no S3 buckets, EBS volumes/snapshots or EFS file systems in us-east-2; knowledge check 5/5 |
| 024 | AWS application delivery: Route 53, load balancing and scaling | Completed (learner-confirmed, 2026-12-21); live inventory returned no load balancers, target groups or Auto Scaling Groups; practical work was limited by absence of resources |
| 025 | AWS CloudWatch Logs Insights: incident investigation | Delivered (2026-12-09); GitHub lesson and README link published; completion pending |
| 026 | Terraform: end-to-end AWS infrastructure operations | Delivered (2026-12-09); completion pending |
| 027 | Warewulf v4: node registry, profiles and image provisioning | Delivered (2026-12-09); completion pending; file needs verification/restoration |\n| 028 | Slurm: submit, monitor and troubleshoot a batch workload | Delivered (2026-12-10); completion pending |
| 028 | Slurm workload manager: partitions, batch scripts, queue monitoring, accounting and operational troubleshooting | Delivered (2026-12-10); completion pending |\n| 029 | Jenkins Declarative Pipeline: resilience, failure handling and artifact promotion | Delivered and published (2026-12-12); completion pending |
| 030 | JS7 JobScheduler: reliable file-processing workflow design and recovery | Delivered and published (2026-12-12); completion pending |
| 031 | AWS IAM condition-based policy simulation | Delivered and published (2026-12-13); completion pending |
| 032 | Python resilient external-command runner | Delivered in chat; GitHub files published (2026-12-15); completion pending |
| 033 | Terraform plan review and local drift/change detection | Delivered in chat; GitHub files published (2026-12-15); completion pending |
| 034 | Docker runtime hardening | Delivered and published (2026-12-16); completion pending |
| 035 | Kubernetes startup, liveness and readiness probes | Delivered and published (2026-12-17); completion pending |
| 036 | Windows service incident triage | Delivered and published (2026-12-18); completion pending |
| 037 | Linux systemd service sandboxing | Delivered and published (2026-12-19); completion pending |
| 038 | DNS incident triage | Delivered and published (2026-12-20); completion pending |
| 039 | Jenkins Scripted Pipeline: controlled failure, cleanup and safe retries | Delivered and published (2026-12-21); completion pending |

| 041 | Linux: systemd journal incident triage | Delivered and published (2026-12-25); completion pending |
| 042 | Maven: build, verify and safely promote a Java WAR | Delivered and published (2026-12-26); Java 21 WAR build, archive inspection, checksum verification, local TEST promotion and rollback simulation; completion pending |

## Lessons 023–024 — restored to the repository

- Lesson 023 storage lesson file created on 2026-12-09 and linked in README; delivered, learner completion pending.
- Lesson 024 application-delivery lesson file was present on GitHub; its README link and delivered/pending status were checked on 2026-12-09.

## Lessons 019–021 — recovered and numbered

These lessons were previously delivered in chat under conflicting numbers. They now occupy the next three curriculum numbers and are completed by learner confirmation.

| Lesson | Topic | Status |
|---:|---|---|
| [019](lessons/lesson-019-aws-iam-identity-center-sso.md) | AWS IAM Identity Center — configure CLI SSO | Completed (learner-confirmed, 2026-12-21) |
| [020](lessons/lesson-020-python-subprocess-runner.md) | Python — reliable subprocess execution | Completed (learner-confirmed, 2026-12-21) |
| [021](lessons/lesson-021-terraform-drift-detection.md) | Terraform — detect and reconcile infrastructure drift | Completed (learner-confirmed, 2026-12-21) |

## Topics to revisit

- [ ] AWS infrastructure course Lessons 016–026 (Lessons 016–024 completed; Lessons 025–026 delivered, completion pending; redesign labs to avoid empty inventories)
- [ ] Jenkins pipelines and shared libraries
- [ ] Java WAR build and environment promotion
- [ ] Python automation and API resilience
- [ ] Terraform state, modules, drift and AWS provider workflows
- [ ] Docker image and runtime security
- [ ] Kubernetes operations and troubleshooting
- [ ] Linux and Windows diagnostics
- [ ] Networking, TLS and defensive security
- [ ] MATLAB refresh
- [ ] Git, observability and incident response (Grafana and OpenTelemetry added to rotation; dedicated lessons and integrated labs planned)
- [ ] JS7 JobScheduler — Lesson 030 delivered (workflow design, calendars, agents, resources, dependencies, retries and recovery); completion pending
- [ ] SFTPGo — SFTP/FTP/WebDAV services, users, virtual folders, storage backends, permissions, event hooks, auditing and hardening
- [ ] Warewulf HPC cluster provisioning
- [ ] Slurm workload scheduling and operations (Lesson 028 delivered; completion pending)

## Scheduling guidance

- Lessons 016–024 are completed. Lesson 025 is next in the AWS infrastructure course. Keep root MFA and IAM Identity Center MFA enforcement as explicit security follow-up checks. Do not restart at account registration: the user already has an AWS account. Every AWS CLI lesson must identify the learning account, the source login profile (`ashvin-cli`), the working assumed-role profile (`ashvin-admin`), and the Region (`us-east-2`) before commands.
- Keep the curriculum numbering continuous. Lessons 019–021 are numbered practice lessons; AWS capstone Lesson 026 is delivered, Lesson 027 is Warewulf, Lesson 028 is Slurm, Lesson 029 is Jenkins resilience, and Lesson 030 is JS7 workflow design.
- Give AWS increased weight across the rotation, pairing lessons with Terraform, IAM/security, networking, observability and CI/CD where useful. Warewulf and Slurm are now queued as HPC topics in the broader rotation.
- Every AWS command-based lesson must include aligned PowerShell and Linux Bash commands, prerequisites, expected output and platform-specific differences.
- Prefer free/local simulations or read-only inspection. Identify cost-bearing AWS resources and cleanup steps. Do not create paid resources without explicit user approval.
- Do not schedule new hands-on Control-M or Axway SecureTransport tutorials while the products are unavailable. A conceptual/simulated lesson requires the user's explicit request.
- Every daily lesson remains independently achievable in 30 minutes. Longer labs are optional and must not be created automatically from a daily lesson.


## Lesson 031 — AWS IAM condition-based policy simulation

- Delivered and published (2026-12-13); learner completion pending.
- Builds on the custom-policy simulator lab: tests `aws:RequestedRegion` and `ec2:ResourceTag/Environment` conditions with synthetic values; no live EC2 operations.

## Lessons 032–033 — published to GitHub (2026-12-15)

- Lesson 032 Python command runner: subprocess argument-list execution, stdout/stderr capture, exit-code handling, timeout and launch-error tests. Published as `lessons/lesson-032-python-resilient-command-runner.md`; delivered, learner completion pending.
- Lesson 033 Terraform plan review: Terraform 1.4+ built-in `terraform_data`, local-only apply/state inspection, in-place release change and `-detailed-exitcode` values. Published as `lessons/lesson-033-terraform-plan-drift.md`; delivered, learner completion pending.
- Both lesson files and the curriculum/progress references were committed. No learner exercise is marked complete without reported results.
\n## Lesson 034 — Docker runtime hardening (2026-12-16)\n\n- Delivered and published `lessons/lesson-034-docker-runtime-hardening.md`; completion pending learner results.\n- Local-only Python 3.12-slim image; non-root UID/GID 10001; `.dockerignore`; loopback-only port publishing; inspect runtime identity; cleanup.\n

## Lesson 035 — Kubernetes health probes (2026-12-17)

- Published `lessons/lesson-035-kubernetes-health-probes.md` and added the README curriculum link.
- Disposable namespace, nginx Deployment and Service; intentionally failing `/readyz` readiness probe; inspect Pod events and EndpointSlice readiness; repair probe, verify rollout and clean up.
- Learner completion pending. No cluster actions are claimed as performed.


## Lesson 036 — Windows service incident triage (2026-12-18)

- Delivered and published `lessons/lesson-036-windows-service-incident-triage.md`; learner completion pending.
- Read-only PowerShell workflow: inspect a service through Get-Service/CIM, query a bounded System log window with Get-WinEvent, correlate SCM events, inspect dependencies and produce a redaction-aware JSON evidence report.
- No service start/stop/reconfiguration or production changes. Exercise is local inspection only.


## Lesson 037 — Linux systemd service sandboxing

- Delivered and published (2026-12-19); learner completion pending.
- Exercise: create a disposable systemd unit, apply service-level sandboxing directives, validate with `systemd-analyze verify`, inject and repair a misspelled directive, optionally review offline security analysis on systemd 250+, then delete the temporary lab. No live unit is installed, reloaded or started.


## Lesson 038 — DNS incident triage (2026-12-20)

- Delivered and published `lessons/lesson-038-dns-incident-triage.md`; learner completion pending.
- Cross-platform Windows PowerShell and Linux `dig` workflow: inspect resolver configuration, query common record types, compare configured and public recursive resolvers, inspect client cache evidence where supported, and classify DNS response codes.
- Read-only public test-domain queries only; no cache flush, resolver reconfiguration, scanning or production changes.


## Lesson 039 — Jenkins Scripted Pipeline failure handling (2026-12-21)

- Published `lessons/lesson-039-jenkins-scripted-pipeline-failure-handling.md` and added the numbered curriculum link to README.
- Focus: Scripted Pipeline `node`/workspace semantics, cross-platform `sh`/`bat`, controlled failure, `try/catch/finally`, rethrowing exceptions, bounded `retry` and `timeout`.
- Disposable test job only; no deployment, credentials or external target. Learner execution and completion remain pending.



## Lesson 024 — AWS application delivery (2026-12-21)

- Learner reports Lesson 024 completed; live inventory checks returned no load balancers, target groups or Auto Scaling Groups in `us-east-2`.
- This confirms the account has no existing application-delivery resources to inspect; it does not provide hands-on operational experience with listeners, target health, scaling events or Route 53 routing.
- Curriculum adjustment: from Lesson 025 onward, do not use empty account inventory as the main practical exercise. Use realistic synthetic incident datasets and executable local simulations by default. Any live AWS provisioning must be optional, costed, time-bounded and explicitly approved in advance.

## Lesson 023 — AWS storage: S3, EBS and EFS (2026-12-21)

- Learner confirmed completion after read-only inspection in `us-east-2`: no S3 buckets, no EBS volumes, no EBS snapshots owned by the account, and no EFS file systems. No resources were created or modified.
- EFS mount-target inventory was not applicable because no file systems existed; the API requires a file-system or mount-target identifier.
- Learner submitted all five storage knowledge-check answers correctly (5/5).
- Lesson 024 is next in the AWS infrastructure sequence.

## AWS CLI identity workflow — 2026-12-21

**Practical milestone verified; Lessons 017–022 are now learner-confirmed complete (2026-12-21).**

- Re-authenticated the existing IAM user `ashvin-cli` using AWS CLI v2 browser-based `aws login`.
- Verified source identity with `aws sts get-caller-identity --profile ashvin-cli`; the returned ARN identified the IAM user.
- Confirmed login-based credential provider, configured Region `us-east-2`, and JSON output. No credentials file or long-term access key was created.
- Successfully tested direct STS assumption of the existing `AccountFullAccessRole`.
- Created the local `ashvin-admin` CLI role profile using `source_profile = ashvin-cli`; automatic role assumption succeeded.
- Verified both profiles separately: `ashvin-cli` returns the IAM user identity; `ashvin-admin` returns the assumed-role identity.
- A read-only `iam:ListAttachedUserPolicies` call was denied by identity-based authorization. This is a permissions finding, not a login failure.
- The root-backed `default` profile was left untouched. No AWS IAM identities, roles, policies or billable resources were created or modified in this session.
- Public documentation omits account IDs, ARNs, UserIds, credential suffixes, tokens and MFA codes.

**Historical note:** the profile workflow above was established during the AWS access/IAM work. Lessons 017–022 are now learner-confirmed complete. Use `ashvin-admin` for normal AWS CLI exercises; use `ashvin-cli` only to refresh the browser login when required.

## Lesson 025 — AWS CloudWatch Logs Insights (2026-12-22)

- Refreshed and redelivered the lesson around a deterministic local Python incident simulation so the exercise produces meaningful results even when the learning AWS account has no CloudWatch log groups.
- Added four Logs Insights QL equivalents: error filtering, slow-request ranking, status aggregation and minute-level latency trend.
- Validated expected sample findings: two HTTP 503 errors, one 504, one 429, and a maximum latency of 3100 ms for request r-204.
- No AWS resources or charges are required. Optional real-log queries must use authorised non-production data and a narrow time range.
- Lesson 025 remains delivered; learner completion is pending. Lesson 026 remains the next lesson after the checkpoint is reported.


## Lesson 042 — Maven WAR build and release promotion (2026-12-26)

- Published `lessons/lesson-042-maven-war-release-promotion.md` and added the numbered README curriculum entry.
- 30-minute local-only lab: Java 21, Maven WAR packaging, pinned Maven WAR Plugin 3.5.1, archive inspection, SHA-256 verification, immutable release copies, TEST promotion simulation and rollback.
- Environment-specific configuration remains outside the WAR. No application server, Jenkins server, AWS account or production system is required. No cloud charges.
- Learner execution and completion remain pending; do not mark complete until the build, checksum and rollback checkpoint is reported.

## Lesson 040 — Docker multi-stage build and runtime verification (2026-12-24)

- Delivered and published lessons/lesson-040-docker-multistage-runtime-verification.md; README curriculum link added.
- 30-minute local-only lab: multi-stage Python 3.12 image, .dockerignore, non-root UID 10001, loopback-only port mapping, Docker health check, runtime inspection and cleanup.
- No AWS account, credentials, cloud resources or registry login required; no cloud charges. Learner execution and completion remain pending.


## Lesson 043 — Jenkins Declarative Pipeline: Maven WAR promotion (2026-12-27)

- Published `lessons/lesson-043-jenkins-declarative-maven-promotion.md` and added the numbered README curriculum entry.
- 30-minute lab: Declarative Pipeline-as-Code, configured JDK/Maven tools, bounded execution, Maven build/verification, WAR archiving and fingerprinting, checksum sanity check, time-limited TEST approval, and local workspace promotion.
- Includes POSIX/Linux `sh` and Windows `bat`/`powershell` distinctions, tool-name prerequisites, restricted approver note, concurrency control, and artifact-only rollback simulation.
- No AWS resources, cloud charges, production deployments or credentials required. Jenkins execution depends on an available training controller/agent; local Maven/static review is the fallback and must not be reported as a Jenkins run.
- Learner execution and completion remain pending. Do not mark complete until the checkpoint is reported.


## Lesson 044 — Python resilient REST API health checker (2026-12-28)

- Published `lessons/lesson-044-python-resilient-rest-health-checker.md` and added its numbered README curriculum entry.
- 30-minute standard-library lab: loopback-only synthetic HTTP service; immediate success, transient 503 recovery, persistent 503 failure; bounded retries, request timeout, exponential backoff with jitter, JSON logs and process exit status.
- No external network calls, credentials, AWS resources or cloud charges. Python 3.11+.
- Expected overall exit code is 1 because the persistent-failure endpoint remains unhealthy; the other two scenarios succeed.
- Learner execution and completion remain pending. Do not mark complete until results are reported.

## Recent delivery status

- Lesson 041 — Linux journal triage: delivered 2026-12-25; completion pending.
- Lesson 042 — Maven WAR build and promotion: delivered 2026-12-26; completion pending.
- Lesson 043 — Jenkins Declarative Pipeline WAR promotion: delivered 2026-12-27; completion pending.
- Lesson 044 — Python resilient REST health checker: delivered 2026-12-28; completion pending.


## Lesson 045 — Windows service and Event Log incident triage (2026-12-29)

- Delivered in chat: read-only PowerShell service inventory, dependency inspection, bounded System and Service Control Manager event queries, and local evidence export.
- Learner execution and completion remain pending. The corresponding Markdown file was not present at the expected repository path during this run; the README entry is provisional and should not be treated as a verified file publication.

## Lesson 046 — MATLAB/Octave robust telemetry anomaly detection (2026-12-30)

- Published `lessons/lesson-046-matlab-octave-robust-telemetry-anomaly-detection.md` with a deterministic local telemetry exercise.
- Implements a causal trailing median/MAD baseline, robust scale factor, threshold floor, comparison with trailing mean/standard deviation, parameter tuning and an assertion for the injected spike at sample 45.
- Designed for GNU Octave 10+ or MATLAB R2022b+; no add-on toolbox, external dataset, AWS resource or cloud charge required.
- Learner execution and completion remain pending. Do not mark complete until the checkpoint is reported.

## Lesson 047 — Kubernetes probes, resources and rollout recovery (2027-01-01)

- Restored the delivered chat lesson as `lessons/lesson-047-kubernetes-probes-resources-rollout-recovery.md` and added its README entry.
- 30-minute local kind/Minikube lab: two replicas, startup/readiness/liveness probes, CPU/memory requests and limits, deliberate nonexistent-image rollout, event diagnosis and `kubectl rollout undo`.
- No production cluster or cloud resource. Learner execution and completion remain pending.

## Lesson 048 — Git release provenance and artifact checksums (2027-01-01)

- Published `lessons/lesson-048-git-release-provenance-annotated-tags-checksums.md` and added its README curriculum entry.
- 30-minute isolated local Git lab: clean-tree/commit checks, annotated release tag inspection, peeled commit comparison, SHA-256 manifest, and push/fetch through a local bare remote.
- Uses a synthetic repository identity and no hosted remote, credentials, signing key or cloud resources. Learner execution and completion remain pending.
- Key release-safety rule: do not silently move a tag after publication; issue a corrected version and communicate the change.
