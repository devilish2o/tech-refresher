# Lesson 040 — Docker: build a minimal, non-root Python runtime image

**Domain:** Docker, image construction and runtime hardening  
**Duration:** 30 minutes  
**Level:** Experienced DevOps / infrastructure engineer  
**Version assumptions:** Docker Engine/Desktop with BuildKit; Dockerfile frontend 1; Python 3.12-slim. Pin a reviewed image digest for production rather than relying indefinitely on a mutable tag.

## Objective

Build a small Python HTTP service with a multi-stage Dockerfile, then prove that the final image runs as a non-root identity, has a health check and exposes only the intended application files. Extend earlier image-hardening work by inspecting the resulting runtime rather than relying on Dockerfile appearance.

## Machine, account and starting point

- **Machine:** practice workstation (RANGER or another machine with Docker).
- **Terminal / OS:** Windows PowerShell 5.1+ or Linux Bash.
- **OS account:** ordinary local user with Docker daemon access; do not elevate the shell solely for this exercise.
- **AWS account / identity / profile / Region:** not applicable; no AWS calls.
- **Permissions:** Docker CLI and daemon access; no registry login, cloud credentials or privileged container required.
- **Starting directory:** create a new disposable directory named lesson-040.
- **Cost:** no cloud charges; image download uses local disk and network bandwidth.
- **Cleanup:** remove the test container and local image.

Check Docker:

PowerShell:
~~~powershell
docker version
docker info --format '{{.Driver}}'
New-Item -ItemType Directory -Force lesson-040 | Out-Null
Set-Location lesson-040
~~~

Linux:
~~~bash
docker version
docker info --format '{{.Driver}}'
mkdir -p lesson-040
cd lesson-040
~~~

If the daemon is unavailable, do not change host security settings. Review the files and documentation instead.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Verify Docker and create the workspace |
| 4–10 min | Create the application, Dockerfile and ignore rules |
| 10–17 min | Build the multi-stage image |
| 17–24 min | Run and inspect identity, health and configuration |
| 24–27 min | Review production trade-offs |
| 27–30 min | Cleanup and self-check |

## 1. Create app.py

~~~python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json
import os

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path not in ("/", "/health"):
            self.send_error(404)
            return
        body = json.dumps({
            "status": "ok",
            "path": self.path,
            "uid": os.getuid()
        }).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

HTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
~~~

This uses only Python's standard library. The health endpoint reports the process UID.

## 2. Create Dockerfile

~~~dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS build
WORKDIR /src
COPY app.py .
RUN python -m py_compile app.py

FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
COPY --from=build --chown=10001:10001 /src/app.py ./app.py
USER 10001:10001
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)" || exit 1
CMD ["python", "/app/app.py"]
~~~

The build stage compiles the source as a validation step. The runtime stage starts from a clean base and copies only app.py; build-stage files do not automatically carry over. USER selects a non-root numeric identity. HEALTHCHECK tests application responsiveness, not merely process existence.

Create .dockerignore:

~~~text
.git
.venv
__pycache__
*.pyc
.env
*.pem
*.key
~~~

This limits accidental build-context exposure; it is not a secret-management system.

## 3. Build and inspect

~~~sh
docker build --pull -t lesson-040:local .
docker image inspect lesson-040:local --format '{{.Config.User}}'
docker image inspect lesson-040:local --format '{{json .Config.Healthcheck}}'
~~~

Expected: successful build, configured user 10001:10001 and a health-check command.

## 4. Run and validate

Publish only on host loopback:

~~~sh
docker run -d --name lesson-040-test -p 127.0.0.1:18080:8080 lesson-040:local
~~~

Wait several seconds, then inspect:

~~~sh
docker ps --filter name=lesson-040-test
docker inspect lesson-040-test --format '{{.State.Health.Status}}'
docker inspect lesson-040-test --format 'User={{.Config.User}} Privileged={{.HostConfig.Privileged}} CapAdd={{json .HostConfig.CapAdd}}'
docker logs lesson-040-test
~~~

PowerShell HTTP test:
~~~powershell
Invoke-RestMethod http://127.0.0.1:18080/health
~~~

Linux HTTP test:
~~~bash
curl --fail http://127.0.0.1:18080/health
~~~

Expected JSON includes status ok and UID 10001. Health should become healthy after a successful probe. If the first check is too early, wait and inspect again. Expected runtime settings: user 10001:10001, Privileged=false, no added capabilities. This is not a complete security profile: default capabilities and host/runtime controls still matter.

## 5. Operational review

- **Multi-stage build:** separates build-time tooling from runtime content; it does not automatically make an image secure.
- **Non-root:** reduces impact if the app is compromised; it does not replace least privilege, read-only filesystems, seccomp or AppArmor/SELinux.
- **Health check:** Docker records health status. Docker alone does not automatically restart a container merely because it becomes unhealthy; an orchestrator or supervisor must act.
- **Base image:** python:3.12-slim is a moving tag. Production builds should pin a reviewed digest for repeatability and rebuild regularly to consume security updates.
- **Secrets:** never pass credentials through Dockerfile ARG or ENV. Use BuildKit secret mounts if a build genuinely requires a secret. This lab needs none.
- **Configuration:** keep environment-specific settings outside the immutable image.

## 6. Cleanup

~~~sh
docker rm -f lesson-040-test
docker image rm lesson-040:local
docker ps -a --filter name=lesson-040-test
docker image ls lesson-040
~~~

The final two commands should show no matching test container or image.

## Self-check

1. Why does the final stage not contain the build stage filesystem?
2. What does USER 10001:10001 establish, and what does it not establish?
3. Why publish on 127.0.0.1 rather than all host interfaces?
4. Does Docker marking a container unhealthy automatically restart it?
5. Why pin a reviewed base-image digest and still rebuild for updates?
6. Why are Dockerfile ARG and ENV inappropriate for secrets?

**Quick answers:** stages have separate filesystems and only explicit copies cross stages; USER selects process identity but is not a full sandbox; loopback limits host exposure; health status alone does not restart a container; digest pinning improves repeatability while refreshes deliver patches; build secrets should use temporary BuildKit secret mounts.

## Production / interview relevance

Senior engineers should explain the boundary between build and runtime, prove non-root execution, minimise build context, handle secrets correctly and distinguish process liveness from application health. A small image is not automatically a secure image.

## Completion checkpoint

Report:
- Docker version and whether the daemon was available.
- Whether the image built successfully.
- Configured runtime UID.
- HTTP health response and container health status.
- Whether the container and image were removed.
- Answers to the six self-check questions.

Do not paste credentials, private configuration or sensitive host output into the public repository.
