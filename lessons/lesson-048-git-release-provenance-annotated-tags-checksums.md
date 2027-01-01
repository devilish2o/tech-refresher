# Lesson 048 — Git release provenance: annotated tags, immutable refs and artifact checksums

**Duration:** 30 minutes  
**Domain:** Git, release engineering, CI/CD and software supply-chain integrity  
**Level:** Senior infrastructure / DevOps  
**Version assumptions:** Git 2.40+; commands work on Windows PowerShell and Linux Bash. No GitHub credentials, remote service, signing key or external dependency is required.

## Objective

Create a reproducible local release record for a small application: identify the exact source commit, create an annotated release tag, verify the tag points to that commit, calculate an artifact checksum, and demonstrate why published release tags should not be silently moved.

Practise:
- clean working-tree and commit identity checks;
- annotated versus lightweight tags;
- tag inspection and commit resolution;
- SHA-256 artifact manifest generation and verification;
- a local bare remote to simulate publishing and fetching a release tag;
- safe correction of an already-published tag.

## 30-minute plan

| Time | Task |
|---:|---|
| 0–4 min | Check Git and create an isolated repository |
| 4–10 min | Commit a deterministic release payload |
| 10–16 min | Create and inspect an annotated tag |
| 16–22 min | Generate and verify an artifact checksum |
| 22–26 min | Push/fetch the tag through a local bare remote |
| 26–30 min | Review release integrity and self-check |

## Exercise

Use a new disposable directory named `lesson048`. Do not run these commands inside an existing project.

### 1. Initialise a local repository

**PowerShell**
```powershell
git --version
New-Item -ItemType Directory -Force lesson048 | Out-Null
Set-Location lesson048
git init
git config user.name "Training User"
git config user.email "training@example.invalid"
```

**Linux Bash**
```bash
git --version
mkdir -p lesson048
cd lesson048
git init
git config user.name "Training User"
git config user.email "training@example.invalid"
```

The identity is repository-local and synthetic; it does not change your global Git identity.

### 2. Create and commit a release payload

**PowerShell**
```powershell
@'
release=1.0.0
component=demo-api
'@ | Set-Content -Encoding ascii release.txt

git add release.txt
git commit -m "Create demo release 1.0.0"
git status --short
git rev-parse HEAD
```

**Linux Bash**
```bash
printf 'release=1.0.0\ncomponent=demo-api\n' > release.txt
git add release.txt
git commit -m "Create demo release 1.0.0"
git status --short
git rev-parse HEAD
```

Expected: one commit and a clean working tree.

### 3. Create and inspect an annotated release tag

```bash
git tag -a v1.0.0 -m "Release 1.0.0"
git show --no-patch --decorate v1.0.0
git cat-file -t v1.0.0
git rev-parse v1.0.0^{}
git rev-parse HEAD
```

Expected:
- `git cat-file -t v1.0.0` prints `tag` (an annotated tag object).
- `git rev-parse v1.0.0^{}` equals `git rev-parse HEAD` (the tag ultimately resolves to the release commit).

A lightweight tag is only a ref directly pointing to an object. An annotated tag is a separate Git object containing tagger metadata, date and message. An annotated tag is not automatically cryptographically signed.

### 4. Create and verify a checksum manifest

**PowerShell**
```powershell
(Get-FileHash .\release.txt -Algorithm SHA256).Hash |
    Set-Content -Encoding ascii release.txt.sha256
Get-FileHash .\release.txt -Algorithm SHA256
Get-Content .\release.txt.sha256
```

**Linux Bash**
```bash
sha256sum release.txt | awk '{print $1}' > release.txt.sha256
sha256sum release.txt
cat release.txt.sha256
```

Compare the displayed SHA-256 digest with the contents of `release.txt.sha256`. Then commit the manifest and tag the final release commit (the tag must identify the complete release record):

```bash
git add release.txt.sha256
git commit -m "Record release payload checksum"
git tag -d v1.0.0
git tag -a v1.0.0 -m "Release 1.0.0 with SHA-256 manifest"
git rev-parse v1.0.0^{}
git log -1 --oneline v1.0.0
```

This tag deletion/recreation is safe only because the tag has not been published. Never normalise this into a force-retagging practice for shared releases.

### 5. Simulate publishing and fetching a release tag

Create a local bare repository (a Git repository without a working tree):

**PowerShell**
```powershell
Set-Location ..
git init --bare lesson048-remote.git
Set-Location lesson048
git remote add origin ..\lesson048-remote.git
git push origin HEAD
git push origin refs/tags/v1.0.0
git ls-remote --tags origin
```

**Linux Bash**
```bash
cd ..
git init --bare lesson048-remote.git
cd lesson048
git remote add origin ../lesson048-remote.git
git push origin HEAD
git push origin refs/tags/v1.0.0
git ls-remote --tags origin
```

Optional consumer-side verification: clone the local bare repository into a second disposable directory and inspect the tag:

```bash
git clone <path-to-lesson048-remote.git> lesson048-consumer
cd lesson048-consumer
git fetch --tags
git show --no-patch v1.0.0
git rev-parse v1.0.0^{}
```

Replace the placeholder with the actual local path. The fetched commit must match the source repository's tagged commit.

### 6. Cleanup

After recording the results, remove both disposable directories from their parent directory:

**PowerShell**
```powershell
Set-Location ..
Remove-Item -Recurse -Force .\lesson048, .\lesson048-remote.git, .\lesson048-consumer -ErrorAction SilentlyContinue
```

**Linux Bash**
```bash
cd ..
rm -rf -- lesson048 lesson048-remote.git lesson048-consumer
```

Only remove these exact directories after confirming you are in the parent directory created for this lab.

## Expected outcome

- A clean, isolated Git repository with one release commit and a SHA-256 manifest.
- An annotated tag `v1.0.0` resolving to the final release commit.
- A matching checksum for the payload.
- The tag pushed to and visible from a local bare remote.
- No credentials, hosted remote, cloud resource or signing key used.

## Operational pitfalls

- A Git tag is a source-control reference; it does not prove that a separately built binary came from that commit. CI should record the source commit, build ID, artifact digest and build environment together.
- SHA-256 detects content changes only when the expected digest is obtained through a trusted channel. A checksum file stored beside a compromised artifact is not an authenticity guarantee.
- Annotated tags carry metadata but are not signed unless created with a signing option such as `git tag -s` and a configured signing backend/key.
- For a tag already pushed or consumed by others, do not silently move it. Publish a corrected version (for example, `v1.0.1`) and communicate the correction. Force-updating a public release tag creates ambiguity for consumers.
- Protect release tags in the hosting platform and restrict who can create or update them. Verify signed tags against trusted keys where signing is part of the release policy.

## Quick self-check

1. What additional information does an annotated tag contain compared with a lightweight tag?
2. What does `git rev-parse v1.0.0^{}` resolve?
3. Why is a matching SHA-256 digest not, by itself, proof of artifact authenticity?
4. Why should a published release tag not be silently moved?
5. What evidence should CI associate with a built artifact?
6. Does creating an annotated tag automatically sign it?

## Completion checkpoint

Report:
- Git version and operating system/shell;
- whether the working tree was clean after the commit;
- output of `git cat-file -t v1.0.0`;
- whether the tag's peeled commit matched the final release commit;
- whether the checksum matched;
- whether the tag appeared in `git ls-remote --tags origin`;
- answers to the six self-check questions.

Do not report completion until you have run the exercise.