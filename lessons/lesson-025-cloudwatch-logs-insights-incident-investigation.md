# Lesson 025 — AWS CloudWatch Logs Insights: Incident Investigation

**Duration:** 30 minutes  
**Domain:** AWS observability / incident response / log analytics  
**Status:** Delivered; learner completion pending  
**Assumptions:** Current CloudWatch Logs Insights Query Language (Logs Insights QL), AWS CLI v2. Use a synthetic dataset or an authorised non-production log group. No resources are created or modified.

> <small>**Key terms (quick reference):** CloudWatch (AWS monitoring/logging service); Logs Insights (query engine for log events); API (Application Programming Interface); HTTP status (response code for a web request); latency (response time); synthetic data (invented test records); incident triage (structured evidence gathering to locate failure).</small>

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

Use Logs Insights QL to find application errors, rank slow requests, aggregate failure counts and construct a concise incident timeline. Practise separating observed symptoms from proven root cause and keeping queries scoped to reduce scan cost.

## Exact skills

- `fields`, `filter`, `sort`, `limit`, `stats` and `bin()` in Logs Insights QL.
- Filter by service, severity, status and request/correlation ID.
- Aggregate error counts and latency by time interval.
- Narrow log groups and time windows; understand scanned-data costs.
- Correlate application logs with metrics, deployment events and audit trails.

## For Dummies 🧸

Think of application logs as the event diary of a service. Each entry tells you what happened, when it happened and often which request was involved. CloudWatch Logs Insights is a search/reporting tool for those diaries:
- fields chooses which details to display.
- filter keeps only entries matching a condition, such as errors.
- sort orders entries, for example newest first.
- limit restricts how many entries you see.
- stats groups entries and calculates totals or averages.
- bin(1m) groups events into one-minute time buckets.

A request ID is like a tracking number that helps follow one request across services. Logs show evidence, not necessarily root cause. A 504 tells you a request timed out; it does not prove which service caused the delay. Compare logs with metrics, deployment history and downstream evidence. Narrow the time range and log groups to avoid scanning unnecessary data.

## Timed plan

| Time | Activity |
|---:|---|
| 0–5 min | Review incident log investigation approach |
| 5–10 min | Inspect synthetic JSON log records |
| 10–18 min | Query errors and slow requests |
| 18–23 min | Aggregate status and latency |
| 23–27 min | Write an evidence-based incident summary |
| 27–30 min | Self-check and checkpoint |

## Official documentation

1. [CloudWatch Logs Insights query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html) — fields, filter, parse, sort, stats and query syntax.
2. [CloudWatch Logs Insights sample queries](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html) — practical application, latency and network investigation examples.

## Practical exercise — investigate a synthetic payment API incident

No AWS billable resources are required. The records below are a small illustrative dataset. In the CloudWatch console, Logs Insights queries run against real selected log groups; use an authorised test group if available. Otherwise reason through the sample and practise the query syntax.

### Synthetic records

```json
{"timestamp":"2026-12-08T13:00:00Z","level":"INFO","service":"payment-api","requestId":"r-101","status":200,"latencyMs":85}
{"timestamp":"2026-12-08T13:01:00Z","level":"ERROR","service":"payment-api","requestId":"r-102","status":503,"latencyMs":1200}
{"timestamp":"2026-12-08T13:02:00Z","level":"ERROR","service":"payment-api","requestId":"r-103","status":503,"latencyMs":1850}
{"timestamp":"2026-12-08T13:03:00Z","level":"WARN","service":"payment-api","requestId":"r-104","status":504,"latencyMs":3100}
{"timestamp":"2026-12-08T13:04:00Z","level":"INFO","service":"payment-api","requestId":"r-105","status":200,"latencyMs":95}
```

### A. Find recent errors (5 min)

```sql
fields @timestamp, service, requestId, status, latencyMs, @message
| filter level = "ERROR"
| sort @timestamp desc
| limit 20
```

Expected: two ERROR records, both HTTP 503.

### B. Find slow requests (3 min)

```sql
fields @timestamp, requestId, status, latencyMs
| filter latencyMs > 1000
| sort latencyMs desc
| limit 20
```

Expected: r-104 is the slowest at 3100 ms and returned 504; r-103 is next at 1850 ms.

### C. Aggregate failures by status (5 min)

```sql
filter level = "ERROR"
| stats count(*) as errorCount by status
| sort errorCount desc
```

Expected: status 503 has errorCount 2.

### D. Trend latency by minute (5 min)

```sql
filter service = "payment-api"
| stats avg(latencyMs) as avgLatency, max(latencyMs) as peakLatency by bin(1m)
| sort @timestamp asc
```

For actual Logs Insights results, use the returned time-bin field for ordering if needed; the time range in the console is part of the query context. Expected takeaway from the sample: latency peaks at the 13:03 record. If the log format does not automatically discover fields, use `parse` or ensure JSON is ingested as structured logs.

### E. Incident interpretation (5 min)

Write a short incident note answering:

- What failed, and during which time window?
- Which request IDs should be correlated across services?
- What evidence should be requested from downstream dependencies, metrics and deployment history?
- What can these five records not establish?

Expected interpretation: two 503 errors and a 504 coincide with elevated latency. This suggests a brief service/dependency problem, but the sample alone does not prove root cause. Correlate request IDs with upstream/downstream logs, metrics, deployment events and relevant CloudTrail changes.

## Production / interview relevance

Logs Insights helps investigate high-volume logs without manually opening individual streams. Senior practice is to scope queries, preserve timestamps/request IDs, correlate independent evidence and state uncertainty accurately. Avoid scanning every log group over long periods by default; query cost depends on data scanned.

## Quick self-check

1. Which operator filters events? **`filter`**
2. Which operator aggregates counts and averages? **`stats`**
3. What does `sort @timestamp desc | limit 20` return? **The 20 newest matching events.**
4. Does a 504 alone prove the application itself is defective? **No; it may indicate an upstream timeout or dependency issue.**
5. Should a broad query scan all log groups for a year by default? **No; scope log groups and time range first.**

## Completion checkpoint

Report **Lesson 025 completed** when you have:

- [ ] Worked through the synthetic incident records.
- [ ] Written the error and slow-request queries.
- [ ] Aggregated errors by status and latency by time.
- [ ] Written an evidence-based incident summary.
- [ ] Completed the self-check.

**Safety:** Use synthetic data or authorised non-production logs. Never publish customer data, request identifiers, account-specific log output or sensitive configuration in Git.
