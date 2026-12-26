# Lesson 042 — Maven: Build, verify and safely promote a Java WAR

**Domain:** Java build engineering, Maven, artifact promotion and release rollback  
**Duration:** 30 minutes  
**Status:** Delivered; learner completion pending

## Objective

Build a reproducible Java 21 WAR, inspect its contents and SHA-256 digest, then simulate promotion to a disposable TEST release directory while keeping environment configuration outside the artifact. Practise a simple rollback by switching the active artifact back to the previous release.

This is a local filesystem deployment simulation, not a real application-server deployment.

## Environment and assumptions

- Java 21 (Temurin is suitable).
- Apache Maven 3.9.x or compatible Maven 3.x.
- PowerShell 5.1+ on Windows, or Bash on Linux.
- No AWS account, Jenkins server, credentials or production host required.
- Maven WAR Plugin 3.5.1 is pinned in the POM.
- No paid resources and no production changes.

Check tools:

**PowerShell**
```powershell
java -version
mvn -version
```

**Linux**
```bash
java -version
mvn -version
```

If Maven is unavailable, stop at the tool check rather than installing software during this short lesson; use the Maven Wrapper if the repository already provides one.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Verify Java/Maven versions and create the lab |
| 4–10 min | Create minimal WAR project and build |
| 10–15 min | Inspect WAR contents and artifact checksum |
| 15–23 min | Promote two immutable releases to a local TEST target |
| 23–27 min | Simulate rollback and validate |
| 27–30 min | Self-check and record evidence |

## 1. Create the project

Create a new disposable directory named `lesson-042` and this structure:

```text
lesson-042/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── ca/kairos/training/BuildInfo.java
        └── webapp/
            ├── index.html
            └── config/
                └── environment.properties.example
```

**pom.xml**

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>ca.kairos.training</groupId>
  <artifactId>release-demo</artifactId>
  <version>1.0.0</version>
  <packaging>war</packaging>

  <properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <build>
    <finalName>release-demo</finalName>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.14.1</version>
        <configuration><release>21</release></configuration>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-war-plugin</artifactId>
        <version>3.5.1</version>
      </plugin>
    </plugins>
  </build>
</project>
```

**src/main/java/ca/kairos/training/BuildInfo.java**

\`\`\`java
package ca.kairos.training;

public final class BuildInfo {
    private BuildInfo() {}
    public static String version() { return "1.0.0"; }
}
\`\`\`

**src/main/webapp/index.html**

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Release demo</title></head>
<body>
  <h1>Java WAR release demo</h1>
  <p>Build: 1.0.0</p>
</body>
</html>
```

**src/main/webapp/config/environment.properties.example**

```properties
# Template only. Real environment values are supplied at deployment.
service.name=release-demo
environment=REPLACE_AT_DEPLOYMENT
```

## 2. Build and verify

Run in the project directory:

```bash
mvn -B clean verify
```

The WAR should be created at `target/release-demo.war`. The `verify` lifecycle phase includes the earlier package phase; it builds the archive and runs any configured verification checks.

Inspect the archive:

**PowerShell**
```powershell
jar tf .\target\release-demo.war
Get-FileHash .\target\release-demo.war -Algorithm SHA256
```

**Linux**
```bash
jar tf target/release-demo.war
sha256sum target/release-demo.war
```

Confirm that `index.html` and the example properties file are present. The example is a template, not a secret store.

## 3. Simulate TEST promotion and rollback

Use an isolated local directory. Do not copy to an actual application server.

**PowerShell**

```powershell
$root = Join-Path $PWD "deployment-sim"
$releases = Join-Path $root "releases"
New-Item -ItemType Directory -Force $releases | Out-Null

# Promote release 1.0.0 as an immutable artifact.
Copy-Item .\target\release-demo.war "$releases\release-1.0.0.war"

# Build a second version by changing the version in pom.xml to 1.0.1,
# then rebuild with: mvn -B clean verify
# Promote the second artifact:
Copy-Item .\target\release-demo.war "$releases\release-1.0.1.war"

# Simulate active release selection with a copied pointer file.
Copy-Item "$releases\release-1.0.0.war" "$root\active.war" -Force
Get-FileHash "$root\active.war" -Algorithm SHA256

# Promote 1.0.1, then validate its hash:
Copy-Item "$releases\release-1.0.1.war" "$root\active.war" -Force
Get-FileHash "$root\active.war" -Algorithm SHA256

# Roll back to the known-good 1.0.0 artifact:
Copy-Item "$releases\release-1.0.0.war" "$root\active.war" -Force
Get-FileHash "$root\active.war" -Algorithm SHA256
```

**Linux Bash equivalent**

```bash
mkdir -p deployment-sim/releases
cp target/release-demo.war deployment-sim/releases/release-1.0.0.war

# Change pom.xml version to 1.0.1, rebuild, then:
cp target/release-demo.war deployment-sim/releases/release-1.0.1.war

cp deployment-sim/releases/release-1.0.0.war deployment-sim/active.war
sha256sum deployment-sim/active.war

cp deployment-sim/releases/release-1.0.1.war deployment-sim/active.war
sha256sum deployment-sim/active.war

# Rollback:
cp deployment-sim/releases/release-1.0.0.war deployment-sim/active.war
sha256sum deployment-sim/active.war
```

The two releases must have different hashes if the WAR contents differ. The rollback hash must match the original 1.0.0 hash. This simulates artifact selection only; a real servlet-container deployment also requires application-server compatibility, deployment health checks, session/data compatibility and an operational rollback procedure.

## 4. Operational design points

- Build once and promote the same immutable artifact; do not rebuild separately for TEST and PROD.
- Keep environment-specific values outside the WAR. Inject configuration at deployment/runtime.
- Never package credentials, private keys or customer data.
- Record artifact version, SHA-256 digest, source commit and build provenance.
- A checksum detects accidental or unauthorised changes only when compared with a trusted reference; it does not prove publisher identity.
- Rollback of a WAR does not roll back database schema or external state. Use backward-compatible migrations and explicit recovery plans.
- Maven `package` creates the artifact; Maven `deploy` publishes it to a remote artifact repository. Neither command by itself deploys the WAR to Tomcat or another servlet container.

## 5. Optional Jenkins connection

The same build can be run in a Jenkins Declarative Pipeline. This is a conceptual snippet; use an agent that has Java 21 and Maven configured:

```groovy
pipeline {
    agent any
    stages {
        stage('Build and verify') {
            steps {
                sh 'mvn -B clean verify'
            }
        }
        stage('Archive immutable artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.war', fingerprint: true
            }
        }
    }
}
```

On a Windows agent, use `bat 'mvn -B clean verify'` instead of `sh`. This is Declarative Pipeline, not Scripted Pipeline. Artifact publication and environment deployment should be separate controlled stages.

## Official documentation

1. [Apache Maven — Introduction to the Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
2. [Apache Maven WAR Plugin 3.5.1 — war:war](https://maven.apache.org/plugins/maven-war-plugin/war-mojo.html)
3. [Jenkins — Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)

## Quick self-check

1. Why does `packaging=war` matter to Maven's default lifecycle?
2. What does `mvn clean verify` do that `mvn package` alone does not?
3. Why should TEST and PROD receive the same built WAR?
4. Why must environment configuration and secrets remain outside the artifact?
5. What does a matching SHA-256 hash establish, and what does it not establish?
6. Why might rolling back the WAR fail to restore service after an incompatible database migration?

## Completion checkpoint

Report:
- Java and Maven versions.
- Whether `mvn -B clean verify` succeeded.
- Whether the expected files appeared inside the WAR.
- SHA-256 values for releases 1.0.0 and 1.0.1 (hashes only; no sensitive output).
- Whether rollback restored the original 1.0.0 hash.
- Answers to the six self-check questions.

Do not report the lesson complete until the exercise has actually been performed.
