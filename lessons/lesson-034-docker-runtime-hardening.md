# Lesson 034 — Docker: Harden a small runtime image

**Domain:** Docker, container security, software supply chain  
**Duration:** 30 minutes  
**Assumptions:** Docker Engine/Desktop with BuildKit support; examples use Python 3.12 slim. Use a disposable local image only.

## Objective

Build a small container image that runs as a non-root user, excludes local clutter from its build context, and exposes enough metadata to verify its runtime identity. Practise reviewing the resulting image rather than assuming the Dockerfile did what you intended.

## For Dummies 🧸

Docker packages an application and its files into an image. A container is a running instance created from that image—roughly like starting a computer from a prepared template.
- The Dockerfile is the recipe used to build the image.
- The build context is the folder Docker can read while building.
- .dockerignore is the exclusion list for that folder. It helps keep local secrets and development files out of the build.
- A layer is a recorded filesystem/build step that contributes to the image.
- USER 10001:10001 tells the container to run the application as a normal non-root user rather than the all-powerful root account.
- EXPOSE 8080 documents the port the app listens on inside the container; -p actually publishes a port on the host.
- A tag such as python:3.12-slim is a convenient label, but it can point to a different image later. A digest identifies specific image content.

Give the application only the privileges it needs, include as little as possible, and inspect the running container to confirm the settings took effect. Non-root is one protective layer, not a guarantee the container is secure.

## Timed plan

| Time | Activity |
|---|---|
| 0–5 min | Review image layers, build context and runtime identity |
| 5–12 min | Create a minimal application and Dockerfile |
| 12–18 min | Build and run the image |
| 18–24 min | Inspect user, process and image configuration |
| 24–27 min | Review hardening trade-offs |
| 27–30 min | Self-check and cleanup |

## Key terms

- **Image:** immutable template used to create containers.
- **Build context:** files made available to the image builder.
- **Layer:** filesystem change recorded by an image build instruction.
- **Non-root user:** an identity with fewer privileges than the container's root account.
- **Attack surface:** components and interfaces that could be exploited.
- **Digest:** content-addressed image identifier; unlike a tag, it identifies a specific image.
- **BuildKit:** Docker's modern build engine, supporting efficient and advanced build features.

## Exercise

Create a disposable directory:

```powershell
New-Item -ItemType Directory -Force C:\docker-hardening-lab
Set-Location C:\docker-hardening-lab
```

Create `app.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = b"container is running as a restricted user\n"
        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)


HTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
```

Create `Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app app

COPY --chown=10001:10001 app.py /app/app.py

USER 10001:10001

EXPOSE 8080

CMD ["python", "/app/app.py"]
```

Create `.dockerignore`:

```text
.git
.venv
__pycache__
*.pyc
.env
*.pem
*.key
secrets/
```

The ignore file prevents common local-only and sensitive files from entering the build context. It is not a substitute for secret management: never put secrets in the build context or image in the first place.

### Build and run

```powershell
docker build --pull -t hardening-lab:1.0 .
docker run -d --name hardening-lab -p 127.0.0.1:8080:8080 hardening-lab:1.0
```

Binding to `127.0.0.1` keeps the test port on the local machine rather than exposing it on all host interfaces.

Test:

```powershell
Invoke-WebRequest http://127.0.0.1:8080
```

Expected HTTP status: 200 and the application response.

### Verify the runtime identity

```powershell
docker inspect --format '{{.Config.User}}' hardening-lab:1.0
docker exec hardening-lab id
docker image inspect hardening-lab:1.0 --format '{{.Os}}/{{.Architecture}}'
```

Expected configured user: `10001:10001`; the process should not run as UID 0.

### Cleanup

```powershell
docker rm -f hardening-lab
docker image rm hardening-lab:1.0
```

## Quick self-check

1. Does `USER 10001:10001` change the identity used by the application process? Yes.
2. Does `.dockerignore` remove files already copied by an earlier Dockerfile instruction? No; it filters the build context.
3. Does `EXPOSE 8080` publish the port on the host? No; `-p` publishes it.
4. Is `python:3.12-slim` immutable? No. Tags can move; use a reviewed digest when strict reproducibility is required, and deliberately update it to receive fixes.
5. Does non-root alone make a container secure? No. Also review capabilities, writable filesystems, secrets, dependencies, image provenance, patching and runtime policy.

## Production / interview relevance

Be ready to explain why build tools and development dependencies should not be shipped in runtime images, why non-root execution matters, why tags are mutable, and why container hardening is layered. For applications with a compile/package step, use a multi-stage build and copy only runtime artifacts into the final stage.

## Documentation

- [Docker build best practices](https://docs.docker.com/build/building/best-practices/) — trusted base images, non-root USER, .dockerignore, rebuilding and digest pinning.
- [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/) — separate build-time tools from the runtime image.

## Completion checkpoint

Report: image build result; HTTP status; configured user from `docker inspect`; UID shown by `docker exec ... id`; and one additional hardening control you would add before production. The lesson is delivered, not marked completed until the learner reports results.
