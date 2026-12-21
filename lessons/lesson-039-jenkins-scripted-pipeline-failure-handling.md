# Lesson 039 — Jenkins Scripted Pipeline: controlled failure, cleanup and safe retries

**Domain:** Jenkins / CI/CD / Groovy Pipeline operations  
**Duration:** 30 minutes  
**Assumptions:** Jenkins with the Pipeline plugin (Pipeline plugin 2.5+ supports Declarative and Scripted syntax); a disposable test job or the Pipeline Snippet Generator/Replay feature. Examples support Linux and Windows agents. No deployment target or credentials are required.

## Objective

Use Scripted Pipeline's Groovy control flow to distinguish recoverable from terminal failures, guarantee cleanup/reporting with `finally`, and constrain retries with a timeout. Preserve the failed build result rather than accidentally converting a failure into success.

## For Dummies 🧸

A **Scripted Pipeline** is a Jenkins pipeline written using Groovy-style code. Think of it as a small program that tells Jenkins which steps to run.

- `node { }` asks Jenkins for an agent (the worker machine) and a workspace (the job's working directory).
- `stage('Test') { }` labels a logical phase in the Jenkins UI.
- `try/catch/finally` means: try the work, catch an error if it happens, and always run the final block.
- `retry(2)` repeats a block after failure; it does not know whether the operation is safe to repeat.
- `timeout` places an upper time limit around work.

Unlike Declarative Pipeline, Scripted Pipeline uses Groovy control flow directly. Both syntaxes use the same Jenkins Pipeline steps such as `sh`, `bat`, `echo`, `retry` and `timeout`.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Identify Scripted structure and agent/workspace semantics |
| 5–12 min | Build a minimal cross-platform scripted pipeline |
| 12–21 min | Inject a controlled failure; catch, log and rethrow |
| 21–26 min | Add bounded retry and timeout; assess idempotency |
| 26–30 min | Review build result and operational self-check |

## 1. Establish the execution model — 5 minutes

A Scripted Pipeline commonly starts with `node { }`. The block allocates an executor and workspace. Stages are optional to the syntax but strongly recommended for readable stage-level reporting.

Compare the outer structures:

**Declarative**
```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps { echo 'Build' }
        }
    }
}
```

**Scripted**
```groovy
node {
    stage('Build') {
        echo 'Build'
    }
}
```

Do not confuse a Scripted Pipeline's Groovy `if/try/catch` flow control with Declarative directives such as `when`, `post` and `options`.

## 2. Create a controlled-failure pipeline — 7 minutes

In a **disposable test Pipeline job**, use this Jenkinsfile. It performs no deployment and uses no secrets.

```groovy
node {
    stage('Preflight') {
        echo "Job: ${env.JOB_NAME}, build: ${env.BUILD_NUMBER}"
        echo "Agent: ${env.NODE_NAME}"
        if (!env.BUILD_NUMBER) {
            error('Missing Jenkins build context')
        }
    }

    stage('Test — intentional failure') {
        try {
            if (isUnix()) {
                sh 'echo Running test; exit 7'
            } else {
                bat 'echo Running test & exit /b 7'
            }
        } catch (err) {
            echo "Test failed as expected: ${err}"
            throw err
        } finally {
            echo 'Always-run test cleanup/reporting hook'
        }
    }

    stage('Should not run') {
        echo 'Unexpected: prior failure was swallowed'
    }
}
```

**Expected result:** the Test stage fails; the final message is still printed; the later stage is skipped; the overall build is **FAILURE**.

The `throw err` is intentional. Catching an exception and not rethrowing it can make a failed operation look successful. In production, use the catch block to add context or emit evidence, not to hide the failure.

## 3. Add bounded retry and timeout — 9 minutes

Retry only a transient operation that is safe to repeat. A read-only health query is a better retry candidate than a non-idempotent deployment or payment operation.

Replace the failure stage with this **simulation**:

```groovy
stage('Transient check simulation') {
    timeout(time: 2, unit: 'MINUTES') {
        retry(2) {
            echo 'Attempting a read-only check'
            if (isUnix()) {
                sh 'echo simulated health check; exit 0'
            } else {
                bat 'echo simulated health check & exit /b 0'
            }
        }
    }
}
```

Now make the command fail (exit 7) and observe that Jenkins makes two attempts before the stage fails. Restore exit 0 and confirm success.

**Operational distinction:** `retry(2)` means up to two total executions in Jenkins Pipeline. Keep retries bounded and put a timeout around the overall retry window. Avoid retrying an entire build or deployment without proving idempotency.

## 4. Self-check — 5 minutes

Review the run and answer:

1. Did the `finally` message appear even when the command failed?
2. Did the deliberately failed stage leave the overall build as FAILURE?
3. Did the next stage remain skipped?
4. With `retry(2)`, how many attempts occurred for a persistent failure?
5. Which operation in a real deployment flow would be unsafe to retry without an idempotency key or precondition check?

## Key terms

- **Groovy:** the JVM-based language used by Scripted Pipeline's programming model.
- **Idempotent:** safe to repeat without creating additional unintended effects.
- **Transient failure:** a temporary condition that may succeed on a later attempt.
- **Rethrow:** propagate a caught exception so Jenkins still records the step as failed.
- **Agent / executor:** the worker node / execution slot that runs Pipeline steps.

## Production and interview relevance

This is useful when diagnosing why a pipeline reported SUCCESS after a caught exception, why cleanup did not run, or why retries amplified an outage. In interviews, explain why retry policy must be based on failure classification and idempotency, why timeouts bound resource consumption, and why failure evidence should be preserved.

## Safety and cleanup

Use only a disposable test Pipeline job. The exercise runs local echo/exit commands on the Jenkins agent; it does not change services, deploy artefacts or contact external systems. Delete the temporary job or discard the test Jenkinsfile after practice if it is no longer needed.

## Completion checkpoint

Report the final build result, whether the `finally` message appeared, the number of attempts for a persistent failure, and one example of a non-idempotent operation you would not automatically retry. Do not report the lesson complete until you have run or explicitly reviewed the exercise.
