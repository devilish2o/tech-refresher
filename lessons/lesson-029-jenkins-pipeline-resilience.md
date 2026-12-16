# Lesson 029 — Jenkins Declarative Pipeline: resilience, failure handling and artifact promotion

**Domain:** Jenkins / CI/CD / release operations  
**Duration:** 30 minutes  
**Assumptions:** Jenkins 2.x, Pipeline: Declarative plugin, Linux agent. On Windows agents, use `bat` instead of `sh`. Run only in a disposable repository/agent.

> <small>**Key terms (quick reference):** Jenkins (automation server); Declarative Pipeline (pipeline-as-code in Jenkinsfile); CI/CD (Continuous Integration and Continuous Delivery/Deployment); stage (named pipeline section); agent (executor where steps run); retry (bounded repetition); timeout (stop after time limit); artifact promotion (move same tested build across environments); rollback (restore prior known-good version).</small>

## Objective

Harden a build-and-test pipeline, retain diagnostic evidence after failure, and ensure deployment cannot proceed unless validation succeeds.

## Practise

- Declarative Pipeline `options`, `post`, `timeout` and `retry`
- Stage-level vs. global timeouts
- Safe retry boundaries
- `archiveArtifacts`, `stash` and `unstash`
- Failure handling and promotion gates
- Build artifacts vs. environment-specific deployment configuration

## For Dummies 🧸

A Jenkins pipeline is an automated recipe for building, testing and delivering software.
- A Jenkinsfile is that recipe written as code and stored with the project.
- A stage is a major phase, such as Build, Test or Deploy.
- An agent is the machine that performs the work.
- Declarative Pipeline uses a structured pipeline block with defined sections. Scripted Pipeline gives more direct Groovy control and a more flexible programming style.
- A timeout is a maximum duration. A retry repeats a block, so only use it for operations safe to repeat.
- An artifact is build output, such as a WAR, JAR or container image.
- Promotion means taking the same tested artifact to the next environment, not rebuilding a different artifact for each environment.
- Rollback means returning the deployed application to a known-good version. Deleting a Jenkins workspace is not rollback.

The safe sequence is build once → test → keep the artifact → approve promotion → deploy → validate. If tests fail, deployment must not run.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Review Declarative vs. Scripted Pipeline |
| 5–13 min | Create a resilient Jenkinsfile |
| 13–20 min | Run or locally simulate success and failure paths |
| 20–26 min | Inject a controlled test failure and inspect evidence |
| 26–30 min | Self-check and checkpoint |

## Official documentation

- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/) — `options`, `post`, timeout and retry.
- [Jenkins Pipeline: Getting Started](https://www.jenkins.io/doc/book/pipeline/getting-started/) — Pipeline-as-code and Declarative vs. Scripted syntax.

## Exercise — Harden a pipeline

In a disposable repository, create this `Jenkinsfile`. It simulates build and deployment to a local directory, not a real server.

```groovy
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        skipStagesAfterUnstable()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Build') {
            steps {
                sh 'mkdir -p dist reports'
                sh 'printf "demo artifact\\n" > dist/app.txt'
                stash name: 'build-output', includes: 'dist/**'
            }
        }

        stage('Test') {
            options {
                timeout(time: 3, unit: 'MINUTES')
            }
            steps {
                retry(2) {
                    sh 'test -s dist/app.txt'
                    sh 'echo "test evidence: PASS" > reports/test-summary.txt'
                }
            }
        }

        stage('Deploy to disposable dev') {
            steps {
                unstash 'build-output'
                sh 'mkdir -p deploy-dev'
                sh 'cp dist/app.txt deploy-dev/'
                sh 'test -s deploy-dev/app.txt'
                sh 'cmp dist/app.txt deploy-dev/app.txt'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/**,dist/**',
                             allowEmptyArchive: true
            echo "Build result: ${currentBuild.currentResult}"
        }
        failure {
            echo 'Failure: inspect stage logs and archived reports.'
        }
        cleanup {
            deleteDir()
        }
    }
}
```

### Failure injection

Temporarily replace the test command with:

```bash
test -s missing-file.txt
```

Run once. Expected: Build succeeds, Test fails, deployment is skipped, result is `FAILURE`, and `post { always }` attempts to archive evidence and prints the result. Restore the passing command afterward.

**Pitfall:** `deleteDir()` removes the workspace after archiving. It is acceptable in this disposable lab, but workspace cleanup is not application rollback. A production release needs a separate deployment validation and rollback strategy.

## Quick self-check

1. Why is a stage-level timeout useful when a global timeout already exists?
2. Which operations are usually safe to retry? Why is deployment retry riskier?
3. What does `post { always }` guarantee, and what does it not guarantee about artifact archival?
4. Why must deployment be gated on test success?
5. Why is workspace cleanup not the same as application rollback?

**Production/interview relevance:** A robust pipeline bounds execution time, retries only safe transient work, retains evidence after failure, and prevents promotion of unvalidated artifacts. Production deployments additionally need immutable artifact identity, environment-specific configuration, approvals, health checks and a target-specific rollback procedure.

## Completion checkpoint

Report **“Lesson 029 complete”** if you ran the lab in disposable Jenkins, or **“Jenkinsfile reviewed/simulated”** if Jenkins was unavailable. Do not claim the exercise was performed until you have done it.

**Safety:** no production deployments. Use only disposable workspace and local/test targets.
