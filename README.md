# Technology Refresher

A practical, rolling refresher for an experienced DevOps / infrastructure engineer. This is not a beginner certification course: each session reconnects concepts to real operational work, modern practices, troubleshooting, and technical interviews.

## Learning rhythm

- **Daily — 30 minutes:** one focused lesson, a small hands-on task, and a short self-check.
- **Progression:** lessons build on previous work. Record what you completed and what needs revisiting in `PROGRESS.md`.
- **Environment:** use disposable VMs, local containers, kind/minikube, AWS Free Tier where eligible, or isolated test directories. Avoid unexpected cloud charges; never experiment on production services or systems.

## Coverage and priorities

**AWS receives increased emphasis** and is a high-priority recurring subject alongside Terraform, Kubernetes, Docker and CI/CD. Cover AWS practically across IAM, EC2, VPC/subnets/route tables, security groups and NACLs, S3, RDS, Elastic Load Balancing, Auto Scaling, CloudWatch, CloudTrail, Systems Manager, ECR and EKS. Prefer local simulations or read-only console/CLI inspection when a lab could incur charges. Any resource-creation exercise must identify possible costs, use disposable resources, and include cleanup.

Core rotation: Jenkins and CI/CD; Java WAR builds with Maven/Ant; Python automation; Terraform; Docker; Kubernetes; Linux; Windows and PowerShell; networking; defensive security; MATLAB; Git; observability and troubleshooting. **Queued workload automation topics:** JS7 JobScheduler (workflows, calendars, agents, resources, dependencies, monitoring and recovery) and Slurm (HPC partitions, resource requests, job arrays and queue operations). **Queued managed file-transfer topic:** SFTPGo (SFTP/FTP/WebDAV, users and virtual folders, storage backends, permissions, events/hooks, auditing and operational security). **HPC provisioning:** Warewulf (images, node registry, profiles and overlays).

**Paused for hands-on lessons:** Control-M and Axway SecureTransport, because neither product is installed in the current practice environment. Do not schedule further hands-on tutorials for these products unless the user later confirms an appropriate environment or explicitly requests a conceptual simulation.

## Numbered curriculum

- [Lesson 001 — Build a Java WAR with Maven](lessons/lesson-001-maven-war.md) — install/check the JDK and Maven, create a correctly structured project, build and inspect the WAR.
- [Lesson 002 — Jenkins Freestyle versus Declarative Pipeline](lessons/lesson-002-jenkins-freestyle-vs-pipeline.md) — map the Maven WAR build to both job models and place the Jenkinsfile correctly.
- [Lesson 003 — Diagnose a Linux systemd service safely](lessons/lesson-003-linux-systemd-diagnostics.md) — validate a unit offline and practise read-only service/journal diagnostics.
- [Lesson 004 — Build a resilient Python HTTP health checker](lessons/lesson-004-python-http-healthcheck.md) — practise bounded retries, timeouts, structured output and automation-friendly exit codes.
- [Lesson 005 — Terraform plan and state safety](lessons/lesson-005-terraform-plan-state.md) — use the built-in `terraform_data` resource to review a saved plan, apply it, inspect local state, recognise replacement and clean up without cloud credentials.
- [Lesson 006 — Docker image hardening](lessons/lesson-006-docker-image-hardening.md) — build a multi-stage Java image and apply safer runtime defaults.
- [Lesson 007 — Kubernetes readiness, rolling updates and rollback](lessons/lesson-007-kubernetes-readiness-rollout-rollback.md) — operate a disposable kind cluster and verify a controlled rollout and rollback.
- [Lesson 008 — Windows service and Event Log incident triage](lessons/lesson-008-windows-service-eventlog-triage.md) — inspect service state with CIM and query recent Service Control Manager events using PowerShell.
- [Lesson 009 — Control-M dependency-driven batch flow](lessons/lesson-009-controlm-flow-dependencies.md) — historical delivery; hands-on practice paused because Control-M is unavailable locally.
- [Lesson 010 — Axway SecureTransport transfer triage](lessons/lesson-010-securetransport-transfer-triage.md) — historical delivery; hands-on practice paused because SecureTransport is unavailable locally.
- [Lesson 011 — Layered TLS diagnostics with OpenSSL and curl](lessons/lesson-011-tls-diagnostics-openssl-curl.md) — separate DNS, TCP, SNI, certificate-chain/hostname verification and HTTP response.
- [Lesson 012 — MATLAB telemetry anomaly detection](lessons/lesson-012-matlab-telemetry-anomaly-detection.md) — validate synthetic telemetry, build a timetable and detect spikes with a causal moving-median baseline.
- [Lesson 013 — Apache Ant Java WAR packaging](lessons/lesson-013-ant-java-war-packaging.md) — compile Java 11 code, smoke-test, package a WAR, verify its layout and generate/check a SHA-256 digest; includes an expanded Maven-versus-Ant explanation.
- [Lesson 014 — AWS IAM policy evaluation and least-privilege S3 access](lessons/lesson-014-aws-iam-policy-evaluation.md) — draft a prefix-scoped read-only policy, validate JSON locally and simulate Allow/Deny outcomes without creating AWS resources.
- [Lesson 015 — AWS CloudTrail incident triage](lessons/lesson-015-aws-cloudtrail-incident-triage.md) — parse synthetic S3 data events, correlate assumed-role failures and distinguish Event history from data-event logging.
- [Lesson 016 — AWS account access, console, CLI and cost guardrails](lessons/lesson-016-aws-account-access-console-cli.md) — securely access the existing account, verify AWS CLI v2 and STS identity, and inspect billing without provisioning resources.
- [Lesson 017 — AWS IAM administration: identities, role trust and permission simulation](lessons/lesson-017-aws-iam-administration-permissions.md) — inspect Identity Center access, separate role trust from permissions, and simulate four EC2 authorization outcomes without changing AWS resources.
- [Lesson 018 — AWS VPC networking: trace a packet through the VPC](lessons/lesson-018-aws-vpc-networking.md) — inspect VPCs, subnets, route tables, gateways, security groups and NACLs; trace public/private traffic and sketch a two-AZ design without provisioning resources.
- [Lesson 019 — AWS IAM Identity Center: configure CLI SSO](lessons/lesson-019-aws-iam-identity-center-sso.md) — configure a dedicated AWS CLI SSO profile and verify temporary role credentials.
- [Lesson 020 — Python automation: reliable subprocess execution](lessons/lesson-020-python-subprocess-runner.md) — implement bounded command execution, timeout handling and safe retry decisions.
- [Lesson 021 — Terraform: detect and reconcile infrastructure drift](lessons/lesson-021-terraform-drift-detection.md) — simulate local-file drift and compare normal with refresh-only planning.
- [Lesson 022 — AWS EC2: inventory, health checks and lifecycle decisions](lessons/lesson-022-aws-ec2-operations.md) — inspect instances, status checks and EBS attachments without changing resources.
- [Lesson 023 — AWS storage: S3, EBS and EFS](lessons/lesson-023-aws-ebs-efs-s3-storage.md) — inspect storage protection, volumes, snapshots and shared filesystem configuration; focus on recovery and cost without provisioning.
- [Lesson 024 — AWS application delivery: Route 53, load balancing and scaling](lessons/lesson-024-aws-route53-load-balancing-scaling.md) — read-only inventory and health diagnostics for load balancers, target groups and Auto Scaling Groups.
- [Lesson 025 — AWS CloudWatch Logs Insights: incident investigation](lessons/lesson-025-cloudwatch-logs-insights-incident-investigation.md) — run a reproducible local Python incident simulation, translate findings into Logs Insights QL, and write an evidence-based incident summary without requiring AWS resources.
- [Lesson 026 — Terraform: end-to-end AWS infrastructure operations](lessons/lesson-026-terraform-aws-end-to-end-operations.md) — module/environment structure, local lifecycle simulation, S3 remote state and locking, drift response, CI/CD approval, validation and recovery.
- [Lesson 027 — Warewulf v4: node registry, profiles and image provisioning](lessons/lesson-027-warewulf-v4.md) — HPC cluster provisioning concepts and operations. (File path listed in progress; verify/restore if absent.)
- [Lesson 028 — Slurm: submit, monitor and troubleshoot a batch workload](lessons/lesson-028-slurm-batch-job-operations.md) — resource-bounded sbatch scripts, queue inspection, accounting and pending/failure diagnosis.
- [Lesson 029 — Jenkins Declarative Pipeline: resilience, failure handling and artifact promotion](lessons/lesson-029-jenkins-pipeline-resilience.md) — bounded execution, safe retries, test gates, failure evidence and a disposable local deployment.
- [Lesson 030 — JS7 JobScheduler: model a reliable file-processing workflow](lessons/lesson-030-js7-workflow-design.md) — JOC Cockpit/Controller/Agent responsibilities, Orders, schedules/calendars, dependencies, concurrency and safe recovery.
- [Lesson 031 — AWS IAM: test condition-based permissions with the policy simulator](lessons/lesson-031-iam-conditional-policy-simulation.md) — test Region and resource-tag conditions with synthetic context values; compare matching and mismatching requests.
- [Lesson 032 — Python: build a resilient external-command runner](lessons/lesson-032-python-resilient-command-runner.md) — capture stdout/stderr and exit codes; handle timeouts and launch failures safely.
- [Lesson 033 — Terraform: review plans and detect infrastructure drift](lessons/lesson-033-terraform-plan-drift.md) — use a local terraform_data resource to inspect plan changes and detailed exit codes without cloud infrastructure.

- [Lesson 034 — Docker: harden a small runtime image](lessons/lesson-034-docker-runtime-hardening.md) — build and inspect a local non-root container image with a minimal build context.
- [Lesson 035 — Kubernetes: diagnose startup, liveness and readiness probes](lessons/lesson-035-kubernetes-health-probes.md) — reproduce a Running-but-not-Ready Pod, inspect EndpointSlice readiness, repair the probe and clean up.
- [Lesson 036 — Windows service incident triage](lessons/lesson-036-windows-service-incident-triage.md) — correlate service state/configuration with bounded Service Control Manager events and dependencies using read-only PowerShell.
- [Lesson 037 — Linux systemd service sandboxing](lessons/lesson-037-linux-systemd-sandboxing.md) — harden a disposable unit with least-privilege execution controls and validate it offline using systemd-analyze.
- [Lesson 038 — DNS incident triage: records, resolver path and cache](lessons/lesson-038-dns-incident-triage.md) — compare record types and recursive resolvers, inspect local cache evidence, and distinguish DNS failures from TCP/TLS/application faults using PowerShell and Linux tools.
- [Lesson 039 — Jenkins Scripted Pipeline: controlled failure, cleanup and safe retries](lessons/lesson-039-jenkins-scripted-pipeline-failure-handling.md) — use Groovy try/catch/finally, preserve failed build status, and constrain retries with timeouts.
- [Lesson 040 — Docker: multi-stage build and runtime verification](lessons/lesson-040-docker-multistage-runtime-verification.md) — build a disposable Python HTTP service, verify non-root execution and health, inspect runtime settings, and clean up locally.
- [Lesson 041 — Linux: systemd journal incident triage](lessons/lesson-041-linux-journalctl-incident-triage.md) — scope journal evidence by unit, boot, time and priority; inspect structured fields; assess retention without changing services.
- [Lesson 042 — Maven: build, verify and safely promote a Java WAR](lessons/lesson-042-maven-war-release-promotion.md) — build a Java 21 WAR, inspect archive contents and SHA-256, promote immutable artifacts to a local TEST simulation, and practise rollback while keeping environment configuration external.
- [Lesson 043 — Jenkins Declarative Pipeline: build, approve and promote a Maven WAR](lessons/lesson-043-jenkins-declarative-maven-promotion.md) — build and verify once, archive/fingerprint the WAR, use a bounded TEST approval gate, promote to a disposable workspace target and rehearse artifact rollback; includes Windows/Linux agent distinctions.
- [Lesson 044 — Python: resilient REST API health checker](lessons/lesson-044-python-resilient-rest-health-checker.md) — exercise HTTP status classification, bounded retries, request timeouts, exponential backoff with jitter, JSON logging and meaningful exit codes against a loopback-only synthetic service.
- [Lesson 045 — Windows Server: PowerShell service and Event Log incident triage](lessons/lesson-045-windows-powershell-service-eventlog-triage.md) — read-only service inventory, dependency inspection, bounded System/Event Log queries and evidence export. (Delivered in chat; verify lesson file before treating this link as available.)
- [Lesson 046 — MATLAB/Octave: robust telemetry anomaly detection with a trailing MAD baseline](lessons/lesson-046-matlab-octave-robust-telemetry-anomaly-detection.md) — implement causal trailing median/MAD detection, compare mean/std thresholds and tune sensitivity using deterministic synthetic latency data.
- [Lesson 047 — Kubernetes: probes, resource controls and rollout recovery](lessons/lesson-047-kubernetes-probes-resources-rollout-recovery.md) — configure startup/readiness/liveness probes and CPU/memory requests/limits, diagnose a failed image rollout, and recover with a controlled rollback in a disposable local cluster.
- [Lesson 048 — Git release provenance: annotated tags, immutable refs and artifact checksums](lessons/lesson-048-git-release-provenance-annotated-tags-checksums.md) — create and inspect an annotated release tag, bind it to a commit, verify a SHA-256 manifest, and simulate publishing/fetching the tag through a local bare remote.

**Observability added to the rotation:** Grafana (dashboards, Prometheus/PromQL, alerting and SLI/SLO views), OpenTelemetry (instrumentation, traces/metrics/logs, OTLP, Collector pipelines, context propagation and sampling), plus integrated service-instrumentation-to-dashboard troubleshooting labs.

## Repository map

- [AWS Infrastructure Engineering course (Lessons 016–018 and 022–026)](lessons/aws-infrastructure-course-8-part-roadmap.md) — account access through Terraform operations; Lessons 014–015 remain supplementary AWS groundwork.
- [Learning path](curriculum/learning-path.md) — recommended sequence and outcomes, with AWS prioritised.
- [Rotation](curriculum/rotation.md) — how subjects are revisited.
- [Daily lesson template](templates/daily-lesson.md) — consistent 30-minute structure.
- [Progress log](PROGRESS.md) — maintain your own completion notes.
- [Labs](labs/) — practical exercises and checkpoints.

## AWS lesson command parity

Every AWS lesson that includes command-line work must provide **both Windows PowerShell and Linux shell (Bash) equivalents**, either side by side or in clearly labelled subsections. Keep the operations and expected results equivalent. State prerequisites (AWS CLI, Python, jq, etc.), shell/version assumptions and platform-specific differences. If a task is console-only, say so rather than inventing a CLI equivalent. Reuse the same synthetic inputs/placeholders where practical. Keep cloud actions read-only or disposable, cost-aware and explicitly approved.

## Public learning-documentation standard

This repository is public and is intended to help learners as well as experienced practitioners. **Define technical terms and acronyms on first use in each lesson or document**: give the expanded name and a short plain-language explanation when useful. For example, write “AWS (Amazon Web Services, a cloud platform)”, “EC2 (Elastic Compute Cloud, AWS's virtual-machine service)”, and “EBS (Elastic Block Store, persistent block storage for EC2)”. Do not assume readers know product names, abbreviations, command flags or architecture jargon.

- Explain a term briefly where it first matters; avoid dumping a glossary that interrupts the lesson.
- Include a compact glossary or “Key terms” section for lessons with many new concepts.
- Keep explanations accurate and accessible, without oversimplifying important operational distinctions.
- Expand acronyms on first mention in the lesson body, not only in the title or link text.
- When referring to a service such as AWS EC2, EBS, VPC or IAM, briefly say what it does and how it relates to the task.
- Apply the same standard to queue topics, lab instructions, README entries and supporting public documentation.

## Ground rules

1. Prefer official documentation and current versions; check compatibility before using commands.
2. Understand the *why*, not just the syntax. Explain trade-offs and failure modes.
3. Keep secrets out of Git. Use dummy credentials and synthetic data.
4. Security exercises are defensive and authorised only.
5. For deployment exercises, include validation, rollback, and environment-specific configuration.
6. For AWS, call out cost-bearing resources, least-privilege IAM, region assumptions and cleanup. Never create paid resources without explicit user approval.
7. Do not deliver hands-on Control-M or Axway SecureTransport lessons while the required products are unavailable.

The daily lesson can select the next logical topic; this repository is the durable syllabus and lab notebook.
