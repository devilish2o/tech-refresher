# Lesson 044 — Python: resilient REST API health checker

**Duration:** 30 minutes  
**Domain:** Python automation, HTTP reliability, observability and operations.

## Objective

Build a dependency-free checker against a local disposable HTTP service. Practise HTTP error classification, bounded retries, request timeouts, exponential backoff with jitter, JSON logs and process exit codes.

**Assumptions:** Python 3.11+; standard library only. No AWS login/profile, external endpoint, credentials or cloud resource is needed.

## Timed plan

| Minutes | Work |
|---:|---|
| 0–4 | Review failure policy and Python version |
| 4–14 | Create the local simulator and checker |
| 14–21 | Run success, transient and persistent failure scenarios |
| 21–26 | Inspect retry/log behaviour |
| 26–30 | Self-check and cleanup |

## 1. Create the lab

Create a clean directory named `lesson-044` and save this as `healthcheck.py`.

```python
import json, logging, random, sys, threading, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.error import HTTPError, URLError
from urllib.request import urlopen

logging.basicConfig(level=logging.INFO, format="%(message)s")
log = logging.getLogger("healthcheck")
counts = {"/flaky": 0}

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/ok":
            code = 200
        elif self.path == "/flaky":
            counts[self.path] += 1
            code = 503 if counts[self.path] <= 2 else 200
        else:
            code = 503
        body = json.dumps({"path": self.path, "status": code}).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *_):
        pass

def emit(level, **fields):
    log.log(level, json.dumps(fields, sort_keys=True))

RETRYABLE = {429, 500, 502, 503, 504}

def check(url, max_attempts=3, timeout=1.5):
    started = time.monotonic()
    for attempt in range(1, max_attempts + 1):
        try:
            with urlopen(url, timeout=timeout) as response:
                status = response.status
                ok = 200 <= status < 300
                emit(logging.INFO, event="check", url=url, attempt=attempt,
                     status=status, ok=ok,
                     elapsed_ms=round((time.monotonic()-started)*1000))
                return ok
        except HTTPError as exc:
            status, retryable, reason = exc.code, exc.code in RETRYABLE, f"http_{exc.code}"
        except (URLError, TimeoutError, OSError) as exc:
            status, retryable, reason = None, True, type(exc).__name__

        if not retryable or attempt == max_attempts:
            emit(logging.ERROR, event="check_failed", url=url,
                 attempt=attempt, status=status, reason=reason)
            return False

        delay = min(0.25 * (2 ** (attempt - 1)), 1.0)
        delay = random.uniform(delay * 0.5, delay)
        emit(logging.WARNING, event="retry", url=url, attempt=attempt,
             status=status, reason=reason, delay_seconds=round(delay, 3))
        time.sleep(delay)
    return False

def main():
    server = ThreadingHTTPServer(("127.0.0.1", 0), Handler)
    threading.Thread(target=server.serve_forever, daemon=True).start()
    base = f"http://127.0.0.1:{server.server_port}"
    try:
        results = {
            "ok": check(base + "/ok"),
            "flaky": check(base + "/flaky"),
            "persistent_failure": check(base + "/down"),
        }
        emit(logging.INFO, event="summary", results=results)
        return 0 if all(results.values()) else 1
    finally:
        server.shutdown()
        server.server_close()

if __name__ == "__main__":
    sys.exit(main())
```

## 2. Run and interpret

PowerShell:
```powershell
python --version
python .\healthcheck.py
$LASTEXITCODE
```

Linux/macOS:
```bash
python3 --version
python3 ./healthcheck.py
echo $?
```

Expected behaviour:
- `/ok` succeeds on attempt 1 with HTTP 200.
- `/flaky` returns HTTP 503 twice, then succeeds on attempt 3 with HTTP 200.
- `/down` returns HTTP 503 for all three attempts and remains unhealthy.
- Overall process exit code is **1**, intentionally, because one endpoint remains unhealthy.

The server binds only to loopback on an ephemeral port and shuts down in `finally`. No persistent files or external network calls are made.

## 3. Operational review

1. Change `max_attempts=3` to 2. The flaky endpoint should fail before recovery.
2. Reduce the timeout to 0.2 seconds. Optionally add a `/slow` handler that sleeps longer than the timeout, then restore the original code.
3. Explain why retrying HTTP 401 or 404 is normally wasteful, while 429 and selected 5xx responses may be transient.
4. In production, respect a valid `Retry-After` header, enforce an overall deadline, cap concurrency, and redact sensitive URL components.
5. Never blindly retry non-idempotent operations such as payment POSTs. This lab uses GET only.

**Important:** `HTTPError` is a subclass of `URLError`, so catch it first when handling HTTP status codes separately. The `urlopen` timeout bounds blocking network operations; it is not a complete end-to-end process deadline.

## 4. Quick self-check

1. Why catch `HTTPError` before `URLError`?
2. Which status codes are retryable here?
3. Why is jitter useful when many agents retry together?
4. What prevents an infinite retry loop?
5. Why is HTTP 401 not retried?
6. Why does the process return 1 although two endpoints succeeded?
7. Why does production code need an overall deadline as well as per-request timeouts?

## Production / interview relevance

This pattern is useful for synthetic monitoring, deployment smoke tests and dependency checks. Be ready to distinguish connection failures, HTTP response failures and application health, and explain retry budgets, idempotency, jitter, deadlines and machine-readable exit status.

## Completion checkpoint

Report:
- Python version and whether the script ran.
- Attempt count and final status for each endpoint.
- Process exit code.
- What changed when attempts were reduced to two.
- Your seven self-check answers.

## Official references

- [Python 3.14 — urllib.request](https://docs.python.org/3.14/library/urllib.request.html)
- [Python HOWTO — HTTPError and URLError](https://docs.python.org/3.14/howto/urllib2.html)
- [Python Logging Cookbook — structured logging](https://docs.python.org/3/howto/logging-cookbook.html)

**Completion status:** delivered; learner execution and checkpoint pending. No task is claimed as performed.
