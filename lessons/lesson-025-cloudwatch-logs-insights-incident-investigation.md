# Lesson 025 — AWS CloudWatch Logs Insights: Incident Investigation

**Duration:** 30 minutes  
**Domain:** AWS observability / incident response / log analytics  
**Status:** Delivered; learner completion pending  
**Assumptions:** Python 3.10+ for the reproducible local lab; current CloudWatch Logs Insights Query Language (Logs Insights QL) for optional AWS query mapping. The core exercise runs locally against synthetic records. No AWS resources or charges are required.

> **Key terms:** CloudWatch is AWS's monitoring and logging service. Logs Insights is its interactive log-query engine. A correlation/request ID follows one request across components. Latency is response time. Synthetic records are invented test data.

## AWS account and CLI profile — read before running commands

Use the existing **AWS learning account**, never an employer or production account.

- `ashvin-cli` is the browser-authenticated source identity (IAM user); use it only to refresh login when required.
- `ashvin-admin` is the working AWS CLI profile; it assumes the existing `AccountFullAccessRole` through `ashvin-cli`.
- Learning Region: `us-east-2`.

The main exercise is local and does not require AWS authentication. If you optionally query an authorised non-production CloudWatch log group, use the AWS console in the learning account or the `ashvin-admin` CLI profile. Do not use `default` or `ashvin-cli` for administration commands.

If browser login has expired:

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

The identity check should show an assumed-role session for `AccountFullAccessRole`. If authentication fails, stop; the local lab can still be completed without AWS. Never paste account IDs, ARNs, session identifiers, credentials, MFA codes or private configuration into GitHub or chat.

## Objective

Investigate a short payment API incident using reproducible synthetic JSON logs, then translate the same investigation into Logs Insights QL. Separate symptoms from root cause, preserve correlation IDs and produce an evidence-based incident summary.

## Exact items to learn and practise

- Filter error and slow-request events without losing timestamps or request IDs.
- Aggregate failures by HTTP status and latency by time bucket.
- Map local analysis to Logs Insights QL: `fields`, `filter`, `sort`, `limit`, `stats` and `bin()`.
- State what evidence proves, suggests and leaves unknown.
- Scope real CloudWatch queries to the smallest relevant log group and time window.

## For Dummies 🧸

Think of logs as the service's event diary. Each line says what happened, when it happened and often which request was involved.

- `filter` keeps only the events you want.
- `sort` orders matching events.
- `limit` caps displayed rows.
- `stats` calculates totals or averages.
- `bin(1m)` groups events into one-minute buckets.
- A request ID is a tracking number. Search for it in gateway, application and dependency logs to follow one transaction.

A 504 means a gateway or proxy timed out; it does not prove which component was slow. Logs are evidence, not an automatic root-cause verdict.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Review the incident and evidence boundaries |
| 4–12 min | Run the local synthetic-log analysis |
| 12–20 min | Translate the analysis into Logs Insights QL |
| 20–26 min | Write the incident summary and correlation plan |
| 26–30 min | Self-check and checkpoint |

## Official documentation

1. [CloudWatch Logs Insights query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html) — operators and query language.
2. [CloudWatch Logs Insights sample queries](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html) — application and operational examples.

## Exercise A — run a deterministic local incident analysis (8 minutes)

This replaces an empty-account inventory with a dataset that always produces meaningful results. It uses only Python's standard library.

Create `lesson025.py`:

```python
from collections import Counter
from datetime import datetime

events = [
    {"timestamp": "2026-12-22T13:00:00Z", "level": "INFO",  "service": "payment-api", "requestId": "r-201", "status": 200, "latencyMs": 85,   "message": "payment accepted"},
    {"timestamp": "2026-12-22T13:01:00Z", "level": "ERROR", "service": "payment-api", "requestId": "r-202", "status": 503, "latencyMs": 1200, "message": "inventory dependency timeout"},
    {"timestamp": "2026-12-22T13:02:00Z", "level": "ERROR", "service": "payment-api", "requestId": "r-203", "status": 503, "latencyMs": 1850, "message": "inventory dependency timeout"},
    {"timestamp": "2026-12-22T13:03:00Z", "level": "WARN",  "service": "payment-api", "requestId": "r-204", "status": 504, "latencyMs": 3100, "message": "gateway timeout"},
    {"timestamp": "2026-12-22T13:04:00Z", "level": "INFO",  "service": "payment-api", "requestId": "r-205", "status": 200, "latencyMs": 95,   "message": "payment accepted"},
    {"timestamp": "2026-12-22T13:05:00Z", "level": "WARN",  "service": "payment-api", "requestId": "r-206", "status": 429, "latencyMs": 450,  "message": "rate limit applied"},
]

print("ERROR EVENTS")
for e in events:
    if e["level"] == "ERROR":
        print(e["timestamp"], e["requestId"], e["status"], e["latencyMs"], e["message"])

print("\nSLOW REQUESTS (> 1000 ms)")
for e in sorted((x for x in events if x["latencyMs"] > 1000),
                key=lambda x: x["latencyMs"], reverse=True):
    print(e["requestId"], e["status"], e["latencyMs"])

print("\nFAILURES BY HTTP STATUS (status >= 400)")
counts = Counter(str(e["status"]) for e in events if e["status"] >= 400)
for status, count in sorted(counts.items()):
    print(f"{status}: {count}")

print("\nAVERAGE LATENCY BY MINUTE")
buckets = {}
for e in events:
    minute = datetime.fromisoformat(e["timestamp"].replace("Z", "+00:00")).strftime("%H:%M")
    buckets.setdefault(minute, []).append(e["latencyMs"])
for minute, values in sorted(buckets.items()):
    print(f"{minute}: avg={sum(values) / len(values):.0f} ms, peak={max(values)} ms")
```

Run:

**Windows PowerShell**
```powershell
python .\lesson025.py
```

**Linux Bash**
```bash
python3 ./lesson025.py
```

Expected key results:

- ERROR events: `r-202` and `r-203`, both HTTP 503.
- Slow requests: `r-204` (3100 ms), `r-203` (1850 ms), `r-202` (1200 ms).
- Failures: 429 = 1, 503 = 2, 504 = 1.
- Peak latency: 3100 ms at 13:03.

If output differs, check that the code was copied completely and that you ran the intended file. No AWS resources are involved.

## Exercise B — translate the investigation to Logs Insights QL (8 minutes)

These queries are for an authorised CloudWatch log group whose events expose the fields shown above. They are query examples; the local Python exercise is the executable lab and does not require a CloudWatch log group.

**1. Show application errors**
```sql
fields @timestamp, service, requestId, status, latencyMs, message
| filter service = "payment-api" and level = "ERROR"
| sort @timestamp asc
| limit 20
```
Expected: two records, `r-202` and `r-203`.

**2. Rank slow requests**
```sql
fields @timestamp, requestId, status, latencyMs
| filter service = "payment-api" and latencyMs > 1000
| sort latencyMs desc
| limit 20
```
Expected order: `r-204`, `r-203`, `r-202`.

**3. Count failures by status**
```sql
filter service = "payment-api" and status >= 400
| stats count(*) as failures by status
| sort status asc
```
Expected: 429 = 1, 503 = 2, 504 = 1.

**4. Trend latency by minute**
```sql
filter service = "payment-api"
| stats avg(latencyMs) as avgLatency, max(latencyMs) as peakLatency by bin(1m) as minute
| sort minute asc
```
Expected: the highest one-minute peak is 3100 ms in the 13:03 bucket. In the console, select the correct absolute time range; `bin(1m)` groups events but does not select the time range.

If JSON fields are not discovered automatically in a real log group, inspect the event format and use `parse` or structured JSON ingestion rather than assuming these field names exist.

## Exercise C — write an evidence-based incident note (6 minutes)

Write 4–6 lines answering:

1. What symptoms occurred, and in what time window?
2. Which request IDs should be correlated across the gateway, payment API and inventory dependency?
3. What evidence would you request from dependency metrics, deployment history and network telemetry?
4. What is not proven by this dataset?

A sound interpretation: between 13:01 and 13:03, the payment API recorded two 503 errors and one 504 alongside elevated latency. The two 503 messages point toward an inventory dependency timeout, but the sample does not prove whether the dependency, network, connection pool or application caused it. Correlate `r-202`, `r-203` and `r-204` with upstream/downstream logs and independent metrics before assigning root cause.

## Production / interview relevance

Logs Insights reduces large event streams to a time-bounded incident narrative. Senior-level practice is to scope queries, retain correlation IDs, distinguish correlation from causation, and state uncertainty explicitly. Broad time ranges and many log groups increase scanned data and can increase query cost.

## Quick self-check

1. Which operator filters events? **`filter`**
2. Which operator aggregates counts and averages? **`stats`**
3. Which request is slowest? **`r-204`, at 3100 ms.**
4. Does HTTP 504 alone prove the payment API is the root cause? **No.**
5. Why preserve request IDs? **To correlate the same transaction across service boundaries.**

## Completion checkpoint

Report Lesson 025 complete when you have:

- [ ] Run `lesson025.py` and obtained the expected counts and slow-request order.
- [ ] Reviewed or written all four Logs Insights QL queries.
- [ ] Written a 4–6 line incident summary that distinguishes evidence from hypothesis.
- [ ] Answered the five self-check questions.

No need to access AWS or create a log group. Do not paste real customer logs, account-specific output, request IDs or sensitive configuration into public GitHub or chat.
