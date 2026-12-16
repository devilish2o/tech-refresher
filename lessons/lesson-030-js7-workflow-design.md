# Lesson 030 — JS7 JobScheduler: model a reliable file-processing workflow

**Domain:** Workload automation / batch scheduling  
**Duration:** 30 minutes  
**Level:** Experienced infrastructure engineer  
**Assumptions:** JS7 JobScheduler terminology and architecture as documented by SOS GmbH; this is a design-and-operations lab and does not require JS7 to be installed.

> <small>**Key terms (quick reference):** JS7 JobScheduler (SOS workflow/job scheduling platform); JOC Cockpit (web interface for JS7 operations and monitoring); Controller (coordinates workflow orders and schedules); Agent (executes jobs on managed hosts); Order (runtime instance of a workflow); workflow (jobs connected by dependencies); calendar/schedule (rules for when jobs may start); recovery (safe continuation or rerun after failure); idempotent (repeated action has no unintended additional effect).</small>

## Objective

Design a small, restart-safe JS7 workflow for a daily inbound-file process. By the end, distinguish the JS7 JOC Cockpit, Controller, Agent, Workflow, Job and Order, and define how scheduling, dependencies, concurrency and failure recovery fit together.

## Learn and practise

- **JOC Cockpit:** manage scheduling inventory, monitor/control execution and inspect history.
- **Controller:** orchestrate Agents, deploy scheduling objects and forward Orders.
- **Agent:** execute jobs and return results/log output.
- **Workflow:** the defined sequence/graph of jobs; an **Order** is an execution instance moving through it.
- **Calendar + Schedule:** calendar defines eligible dates; schedule creates and parameterizes Orders at configured times.
- **Job Resource:** parameterize jobs and inject variables; **Resource Lock:** constrain parallel access; **Notice Board:** express dependencies between jobs/workflows.

Do not conflate JS7's Controller/Agent model with a single-host cron daemon. Also, JS7 terminology differs from Control-M: map concepts by behaviour, not by assuming identical object names or state semantics.

## For Dummies 🧸

JS7 schedules and coordinates jobs. Imagine a daily process that receives a partner file, checks it, processes it and publishes the result.
- JOC Cockpit is the operator's control room: view schedules, monitor runs and investigate history.
- The Controller coordinates work and sends it to execution machines.
- An Agent is the machine-side worker that runs the actual job.
- A Workflow is the recipe showing which jobs depend on other jobs.
- A Job is one task in that recipe, such as validating a file.
- An Order is one actual run travelling through the workflow. Workflow = recipe; Order = today's execution.
- A Calendar defines eligible dates; a Schedule defines when and how an order is started.
- A Resource Lock prevents two runs using a shared resource at the same time.
- A Notice Board lets one workflow signal that a condition has been met for another.

Idempotency means that if a job runs again, it does not accidentally publish or transfer the same result twice. Before restarting a failed order, check whether its external action may already have succeeded.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Read the architecture page. Sketch JOC Cockpit → Controller → Agent and annotate what each component owns. |
| 5–10 min | Read the terminology page. Write one-sentence definitions for Workflow, Job, Order, Schedule, Calendar, Job Resource, Resource Lock and Notice Board. |
| 10–20 min | Complete the workflow design exercise below. |
| 20–25 min | Inject two failure scenarios: validation failure and a concurrent second Order. Decide what should stop, retry, wait or alert. |
| 25–30 min | Perform the self-check and record one operational risk and one recovery control. |

## Exercise — daily inbound-file processing

You receive a partner file each business day. Design the following workflow on paper or in a Markdown file; use synthetic names and data only.

1. **Detect/receive:** an inbound file becomes available in a controlled landing area.
2. **Validate:** check filename pattern, non-zero size, checksum and expected business date.
3. **Process:** run an idempotent transformation and write output to a separate staging location.
4. **Publish:** make the validated output available to the downstream consumer.
5. **Audit:** record the Order outcome, source filename, checksum and processing result without logging sensitive file contents.

For each step, record:

| Design question | Your decision |
|---|---|
| What is the Job's responsibility and success condition? | One bounded operation; explicit exit status and useful log evidence. |
| What starts the Order? | A Schedule using a business-day Calendar, or an explicitly controlled file-arrival trigger. |
| How do you prevent duplicate processing? | Idempotency key based on partner + business date + checksum; persist completion state outside transient job memory. |
| How do you avoid two Orders publishing simultaneously? | A Resource Lock around the critical shared output/publish section. |
| How does a downstream workflow wait for completion? | Define the required Notice Board dependency and its producer/consumer contract. |
| What is safe to retry? | Retry transient I/O failures with bounded attempts/backoff; do not blindly retry invalid input or non-idempotent publication. |
| What is the recovery path? | Quarantine invalid input; retain failed Order evidence; make rerun/restart behaviour explicit and auditable. |

**Important design distinction:** a retry is not a substitute for idempotency. Before retrying a job after an ambiguous network failure, establish whether the remote side may already have accepted the operation.

## Failure injection

- **Validation fails:** stop before transformation/publication; preserve evidence and route the input to a quarantine/review path. Do not publish partial output.
- **Second Order arrives while publication is active:** serialize the protected section with a Resource Lock, or design unique per-Order output paths. State which policy you choose and why.
- **Controller/Agent communication is interrupted:** distinguish orchestration visibility from the actual job side effect. On recovery, reconcile execution history and external state before rerunning anything that could duplicate a transfer or publish.

## Expected outcome

A one-page workflow design showing:
- the five jobs and their success/failure boundaries;
- the schedule/calendar or event trigger;
- the concurrency control;
- dependency signalling;
- retry classification, idempotency strategy and operator recovery steps.

No JS7 services, credentials, network endpoints or production systems are required or changed.

## Quick self-check

You should be able to answer all five:

1. Which component provides the UI/history and manages scheduling inventory?
2. Which component dispatches Orders to Agents?
3. Is an Order the same thing as a Workflow?
4. Which JS7 object controls eligible scheduling dates, and which creates Orders?
5. Why can an automatic retry duplicate a side effect even if the job exits as failed?

**Answers:** JOC Cockpit; Controller; no (an Order is an execution instance of a Workflow); Calendar defines eligible dates and Schedule creates Orders; because the remote side effect may have succeeded before the failure became visible to the scheduler.

## Production and interview relevance

Batch incidents often arise from duplicate arrivals, overlapping runs, ambiguous transfer outcomes and retries that repeat side effects. A strong design separates orchestration from execution, uses explicit dependencies and concurrency controls, and makes restart/reconciliation safe. In an interview, explain how you would prove whether a failed Order is safe to rerun before pressing “restart”.

## Completion checkpoint

Report: **“Lesson 030 complete”** and, if possible, your choices for the trigger, concurrency control and retry/idempotency policy. This lesson is delivered, not assumed completed.

## References

1. [JS7 System Architecture — JOC Cockpit, Controller and Agents](https://kb.sos-berlin.com/display/JS7/JS7%2B-%2BSystem%2BArchitecture)
2. [JS7 Terminology — Calendars, Schedules, Resource Locks, Job Resources and Notice Boards](https://kb.sos-berlin.com/display/JS7/JS7%2B-%2BTerminology)
