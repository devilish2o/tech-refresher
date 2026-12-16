# Lesson 028 — Slurm: submit, monitor and troubleshoot a batch workload

**Domain:** HPC / Linux workload scheduling / operations  
**Duration:** 30 minutes  
**Assumption:** Slurm 23.x+ command concepts; current SchedMD docs are 26.11. Commands may vary slightly by cluster policy. No Slurm cluster is required for the script-design portion. Submit only to an authorised test partition on a real cluster.

> <small>**Key terms (quick reference):** Slurm (cluster workload/resource scheduler); HPC (High-Performance Computing); `sbatch` (submit a batch script); job array (one submission for indexed repeated tasks); partition (scheduler queue/resource grouping); QoS (Quality of Service, priority/limits policy); pending (waiting for resources or policy); accounting (record of job usage/outcome); resource request (CPU, memory, time or GPU allocation).</small>

## Objective

Turn a simple compute task into a properly resource-bounded Slurm batch job, then inspect its lifecycle and diagnose common pending/failure conditions.

## Practise

- Distinguish **partition** (policy/queue), **job allocation** (resources reserved), and **job step** (tasks launched inside allocation).
- Write an `sbatch` script with explicit CPU, memory, wall-clock, log paths and exit behavior.
- Use `sbatch`, `squeue`, `sinfo`, `scontrol show job`, `sacct`, and `scancel` for the lifecycle.
- Read pending reasons and completed-job exit codes before changing a request.
- Keep output reproducible and logs tied to the job ID.

## For Dummies 🧸

Slurm is a traffic controller for computing work on a cluster. Instead of every user starting jobs whenever they like, Slurm decides when and where each job can run.
- A partition is a queue or pool of machines with particular rules.
- A job is the work you want the cluster to perform.
- An allocation is the CPU, memory, time and possibly GPU capacity reserved for the job.
- A job step is a command or group of tasks running inside the allocation.
- sbatch submits a batch script; it does not mean the work has already started.
- squeue shows jobs waiting or running; sinfo shows cluster/partition availability; sacct shows recorded outcomes and usage.
- PENDING means waiting, often because of resources, priority or policy. It is not automatically an error.
- TIMEOUT means the job exceeded its requested wall-clock limit.

Think of booking a room for a meeting: Slurm allocates the room and time slot, while your script is the agenda. A booking confirmation is not proof the meeting completed—check the final state and logs.

## 30-minute plan

| Time | Task |
|---|---|
| 0–5 min | Review Slurm architecture and the difference between partition, allocation and step. |
| 5–12 min | Create and review the batch script below; check directives and resource bounds. |
| 12–20 min | On an authorised test cluster, submit and inspect the job; otherwise do the local static review and command walk-through. |
| 20–26 min | Practise pending/failure triage with the command checklist and scenario prompts. |
| 26–30 min | Run the self-check and record the checkpoint. |

## Official references

- [SchedMD Quick Start User Guide](https://slurm.schedmd.com/quickstart.html) — architecture and command roles.
- [SchedMD sbatch manual](https://slurm.schedmd.com/sbatch.html) — script directives, submission and output behavior.

## Exercise: bounded, observable batch job

Create `hello_batch.sh`:

```bash
#!/usr/bin/env bash
#SBATCH --job-name=refresher-check
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=256M
#SBATCH --time=00:02:00
#SBATCH --output=logs/%x-%j.out
#SBATCH --error=logs/%x-%j.err

set -euo pipefail

echo "job_id=${SLURM_JOB_ID:-local}"
echo "job_name=${SLURM_JOB_NAME:-local}"
echo "host=$(hostname)"
echo "start=$(date --iso-8601=seconds)"
python3 - <<'PY'
import os, time
print("allocated CPUs:", os.environ.get("SLURM_CPUS_PER_TASK", "not set"))
print("simple checksum:", sum(range(100_000)))
PY
echo "end=$(date --iso-8601=seconds)"
```

Before submitting, create the log directory on the cluster working directory:
```bash
mkdir -p logs
sbatch hello_batch.sh
```

**Important:** `#SBATCH` directives are parsed by Slurm, not by Bash. They must appear before the first executable line. Shell variables or command substitutions inside directives are not evaluated as shell expressions. The log directory should exist before submission.

## Lifecycle and troubleshooting drill

Use your own job ID (placeholder `<JOBID>` below):

```bash
sinfo -o "%P %a %l %D %C"
squeue -u "$USER" -o "%.18i %.9T %.10M %.20R %j"
scontrol show job <JOBID>
sacct -j <JOBID> --format=JobID,JobName,State,ExitCode,Elapsed,ReqMem,MaxRSS
```

If the job is pending, inspect the **reason** first (for example, unavailable resources, partition limits, dependency, account/QOS or priority); don't blindly increase resources. If completed unsuccessfully, inspect `State`, `ExitCode`, elapsed time, output/error files and accounting data. Cancel only your own disposable test job:

```bash
scancel <JOBID>
```

### Scenario prompts

1. **PENDING / Resources:** requested memory or CPU footprint may exceed currently available capacity; check partition limits and `scontrol show job`.
2. **TIMEOUT:** elapsed time reached requested wall clock; profile runtime and set a justified limit, not an arbitrary huge one.
3. **OUT_OF_MEMORY:** compare requested memory with `MaxRSS` (where accounting supports it); reduce data footprint or request appropriate memory.
4. **FAILED, ExitCode 1:0:** inspect application logs and environment/module setup; scheduler submission success does not mean application success.

## Local fallback (no Slurm installed)

- Validate the script manually: directives precede executable statements; requested resources and runtime are finite; logs include job ID; shell uses strict mode; application returns a meaningful exit code.
- Walk through the lifecycle commands above and state what each answers. Do not install or configure a controller/compute cluster just for this 30-minute lesson.

## Expected outcome and quick self-check

You should be able to explain:
- Why `sbatch` returning a job ID means accepted for scheduling, not that the workload has started or succeeded.
- Which command shows queue status, node/partition capacity, job details and final accounting.
- How to investigate a pending reason and distinguish scheduler/resource issues from application failures.
- Why resource requests should be realistic and logs should be unique per job.

**Interview/production relevance:** HPC and batch platforms need the same operational discipline as enterprise schedulers: explicit resource contracts, queue-aware troubleshooting, auditable logs, exit-code handling and controlled cancellation. Slurm terminology is distinct from Control-M job flows; don't conflate partitions, allocations or job steps with enterprise scheduler folders/jobs.

## Completion checkpoint

Report: **“Lesson 028 complete”** and optionally include one finding from the pending/failure drill. If no Slurm cluster is available, report **“script reviewed; Slurm commands simulated”**—that is a valid completion for this session.

**Safety:** use only an authorised test cluster/partition and disposable workloads. Never submit test jobs to production queues or cancel another user's job.
