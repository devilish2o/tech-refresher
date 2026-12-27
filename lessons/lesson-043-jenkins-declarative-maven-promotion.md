# Lesson 043 — Jenkins Declarative Pipeline: build, approve and promote a Maven WAR

**Domain:** Jenkins, Declarative Pipeline, Maven, Java release engineering and CI/CD  
**Duration:** 30 minutes  
**Status:** Delivered; learner completion pending

## Objective

Turn the Maven WAR workflow from Lesson 042 into a Jenkins Pipeline-as-Code workflow. Build and test once, archive the exact WAR, pause at an approval gate, and promote that same artifact to a disposable TEST directory. Practise the distinction between Declarative Pipeline syntax and Scripted Pipeline syntax, agent-specific shell steps, bounded execution and rollback.

This is a local/test exercise only. It does not deploy to Tomcat, contact AWS or change production.

## Version and environment assumptions

- Jenkins with Pipeline and Pipeline: Declarative plugins installed (use a currently supported Jenkins LTS).
- Java 21 and Maven 3.9.x installed on the selected agent.
- Configure Jenkins global tools with names matching the example: JDK tool `JDK21`, Maven tool `M3`. Change these names to match your installation.
- Agent has either a POSIX shell or Windows PowerShell.
- A Git repository contains the Lesson 042 Maven WAR project and this `Jenkinsfile`.
- The Jenkins job is a Pipeline defined from SCM, or a Multibranch Pipeline.
- No credentials are required.

If Jenkins is not available, complete the static review and run the Maven build locally; do not claim that a Jenkins execution occurred.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Confirm Jenkins tools and Pipeline job model |
| 4–9 min | Review Declarative structure and execution controls |
| 9–17 min | Add/run the Jenkinsfile build and test stages |
| 17–22 min | Inspect archived artifact and fingerprint |
| 22–26 min | Exercise TEST approval gate and local promotion |
| 26–30 min | Review rollback and self-check |

## 1. Pipeline model: Declarative, not Scripted

This lesson uses **Declarative Pipeline**: the Jenkinsfile has a top-level `pipeline { }` block, with `agent`, `stages`, `steps`, `options` and `post` sections. Scripted Pipeline instead uses Groovy control flow, commonly beginning with `node { }`; do not mix the two syntaxes casually.

A Jenkins **agent** is the worker/executor where commands run. A **stage** is a visible phase of the delivery process. An **artifact** is the built WAR that is passed forward; environment configuration remains external.

## 2. Add this Jenkinsfile

Place this file at the repository root beside `pom.xml`. Update the configured tool names if your Jenkins installation uses different names.

```groovy
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'M3'
    }

    options {
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        skipStagesAfterUnstable()
    }

    environment {
        TEST_ROOT = 'deployment-sim/test'
    }

    stages {
        stage('Build and verify') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'java -version'
                        sh 'mvn -B clean verify'
                    } else {
                        bat 'java -version'
                        bat 'mvn -B clean verify'
                    }
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'target/*.war',
                                     fingerprint: true,
                                     allowEmptyArchive: false
                }
            }
        }

        stage('Artifact sanity check') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'test -s target/release-demo.war'
                        sh 'sha256sum target/release-demo.war'
                    } else {
                        powershell '''
                            if (-not (Test-Path target/release-demo.war)) {
                                throw "WAR artifact is missing"
                            }
                            if ((Get-Item target/release-demo.war).Length -le 0) {
                                throw "WAR artifact is empty"
                            }
                            Get-FileHash target/release-demo.war -Algorithm SHA256
                        '''
                    }
                }
            }
        }

        stage('Approve TEST promotion') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Promote this build to the disposable local TEST directory?',
                          ok: 'Approve TEST',
                          submitter: 'jenkins-admin'
                }
            }
        }

        stage('Promote to simulated TEST') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            set -eu
                            mkdir -p "$TEST_ROOT"
                            cp target/release-demo.war "$TEST_ROOT/current.war.tmp"
                            test -s "$TEST_ROOT/current.war.tmp"
                            mv "$TEST_ROOT/current.war.tmp" "$TEST_ROOT/current.war"
                            sha256sum "$TEST_ROOT/current.war"
                        '''
                    } else {
                        powershell '''
                            $root = $env:TEST_ROOT
                            New-Item -ItemType Directory -Force $root | Out-Null
                            $tmp = Join-Path $root 'current.war.tmp'
                            $dest = Join-Path $root 'current.war'
                            Copy-Item 'target/release-demo.war' $tmp -Force
                            if ((Get-Item $tmp).Length -le 0) {
                                throw "Staged WAR is empty"
                            }
                            Move-Item $tmp $dest -Force
                            Get-FileHash $dest -Algorithm SHA256
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Build, verification and approved TEST simulation completed.'
        }
        failure {
            echo 'Pipeline failed. Review the first failing stage and its logs.'
        }
        aborted {
            echo 'Pipeline was aborted or its approval timed out.'
        }
        cleanup {
            echo 'Pipeline execution finished.'
        }
    }
}
```

**Agent note:** `sh`, `bat` and `powershell` are different Jenkins steps. The example uses `isUnix()` to select commands. The Windows agent needs the Pipeline: PowerShell plugin for the `powershell` step; otherwise use a configured `bat` script. The `submitter` value must be a real Jenkins user/group permitted to approve; change it to your authorised approver or remove the restriction only in an isolated training controller.

**Tool note:** The `tools` names are Jenkins global tool configuration names, not version strings. Jenkins must have those tools configured, and the agent must be able to use them.

## 3. Run and inspect

1. Commit the Lesson 042 project and `Jenkinsfile` to a disposable training branch.
2. Create or use a Pipeline-from-SCM job pointing to that branch.
3. Run the job.
4. Confirm Build and verify succeeds and the WAR is archived.
5. Open the archived artifact/fingerprint in the build page.
6. At the approval stage, inspect the build and approve only if this is the disposable TEST simulation.
7. Confirm `deployment-sim/test/current.war` exists in the agent workspace and compare its SHA-256 with `target/release-demo.war`.

If approval is not granted within five minutes, the stage times out and the run fails/aborts rather than silently promoting.

## 4. Rollback simulation

This pipeline writes only to a workspace directory. For a simple rollback drill, first preserve a known-good WAR in the same disposable TEST directory as `previous.war` before a later promotion. Then restore it:

**PowerShell**
```powershell
Copy-Item .\deployment-sim\test\current.war .\deployment-sim\test\failed.war
Copy-Item .\deployment-sim\test\previous.war .\deployment-sim\test\current.war -Force
Get-FileHash .\deployment-sim\test\current.war -Algorithm SHA256
```

**Linux**
```bash
cp deployment-sim/test/current.war deployment-sim/test/failed.war
cp deployment-sim/test/previous.war deployment-sim/test/current.war
sha256sum deployment-sim/test/current.war
```

Compare the restored checksum with the known-good checksum. This is artifact-file rollback only, not a servlet-container deployment or application health check. A real deployment needs an explicit target, service-specific health validation, access controls, and a rollback procedure that considers database/schema compatibility.

## 5. Operational review

- **Build once, promote many:** do not run Maven again in the promotion stage. Promote the archived artifact or retrieve it from an artifact repository by immutable version/digest.
- **Approval is a control, not a test:** restrict approvers and retain audit evidence. A Jenkins `input` step pauses a Pipeline; it does not prove that TEST is healthy.
- **Timeouts:** global and stage timeouts prevent stuck executors and unattended approval waits.
- **Concurrency:** `disableConcurrentBuilds()` prevents overlapping runs of this job, useful when they share a mutable TEST target. It is not a substitute for deployment locking across different jobs.
- **Artifact retention:** Jenkins archiving is useful for training/basic retention. For production release management, use a managed artifact repository and retention/access controls.
- **Secrets:** do not put credentials in the Jenkinsfile, environment literals, build parameters or console output. Use Jenkins Credentials Binding or an approved secret manager when a later deployment genuinely requires credentials.
- **Configuration:** keep TEST/PROD configuration outside the WAR and inject it at deployment/runtime.
- **Declarative versus Scripted:** Declarative gives a structured model and validation; Scripted offers more general Groovy flow control. Use Scripted only where the complexity justifies it.

## Official documentation

1. [Jenkins — Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/) — Declarative sections, tools, options, input and post conditions.
2. [Jenkins — Using a Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/) — Pipeline-as-Code, shell/platform steps and artifact archiving.

## Quick self-check

1. What syntax marks a Declarative Pipeline, and how does Scripted Pipeline typically begin?
2. Why must the Maven build happen before the approval/promotion stages?
3. What does `fingerprint: true` help Jenkins track?
4. Why is the approval stage wrapped in a timeout?
5. Why is `disableConcurrentBuilds()` useful when writing to one TEST directory?
6. Does a successful copy and checksum prove the application is healthy?
7. Why should a production pipeline promote an immutable artifact rather than rebuild it?

## Completion checkpoint

Report:
- Whether you have a Jenkins training controller/agent available, and its Jenkins LTS version if known.
- Whether the Jenkinsfile passed Pipeline syntax validation.
- Whether Maven build and WAR archive succeeded.
- Whether the TEST approval gate behaved as expected (approved, rejected or timed out).
- Whether the TEST copy checksum matched the build artifact.
- Whether rollback restored the known-good checksum.
- Answers to the seven self-check questions.

If Jenkins is unavailable, report static review and local Maven validation separately; do not mark the Jenkins execution steps complete.
