# Lesson 020 — Python automation: reliable subprocess execution

> **Status:** Delivered; learner completion pending.
>

> <small>**Key terms (quick reference):** Python `subprocess` (module for launching external programs); process (running program); exit code (command result, often zero means success); timeout (maximum run duration); retry (repeat after transient error, not every failure); stdout (standard output); stderr (standard error); CLI (Command-Line Interface).</small>

## Objective

Implement a reusable command runner that executes external tools without a shell, enforces a timeout, captures diagnostics, distinguishes execution failures and demonstrates why retry policy must account for idempotency.

## For Dummies 🧸

Python is the supervisor; a subprocess is a separate program that Python asks the operating system to start. For example, Python can launch Git, AWS CLI, Terraform or PowerShell.
- The argument list is the program name plus its separate inputs. It is safer than building one long command string for a shell to interpret.
- stdout is normal output; stderr is diagnostic/error output.
- The exit code is the program's final status. Conventionally, 0 means success and non-zero means failure.
- A timeout is a stopwatch: Python stops waiting when the allowed time is exceeded.
- A retry means trying again. It is only safe when repeating the operation cannot create an unwanted side effect.

Starting a program successfully does not mean the program itself succeeded. Check its exit code, output and failure type.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Review subprocess failure modes and safe argument handling |
| 4–12 min | Implement the reusable runner |
| 12–22 min | Execute success, non-zero exit and timeout tests |
| 22–27 min | Review operational hardening |
| 27–30 min | Self-check and cleanup |

## 1. Failure modes

- Success returns a `CompletedProcess`.
- `check=True` raises `CalledProcessError` for a non-zero exit status.
- A deadline exceeded raises `TimeoutExpired`.
- Failure to start the executable raises `OSError`.

Use an argument list and `shell=False` by default. Avoid building shell command strings from untrusted input.

## 2. Implement the runner

Save as `safe_runner.py`:

```python
import logging
import subprocess
import sys
import time

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
)


def run_command(label, argv, timeout=5, attempts=1):
    """Run a command with bounded retries for timeouts only."""
    if not argv or attempts < 1:
        raise ValueError("argv must be non-empty and attempts >= 1")

    for attempt in range(1, attempts + 1):
        try:
            result = subprocess.run(
                argv,
                shell=False,
                check=True,
                capture_output=True,
                text=True,
                timeout=timeout,
            )
            logging.info("%s succeeded (attempt %d)", label, attempt)
            return result.stdout.strip()

        except subprocess.TimeoutExpired:
            logging.warning(
                "%s timed out (attempt %d/%d)",
                label, attempt, attempts,
            )
            if attempt == attempts:
                raise
            time.sleep(min(2 ** (attempt - 1), 4))

        except subprocess.CalledProcessError as exc:
            logging.error(
                "%s failed: exit=%d stderr=%s",
                label, exc.returncode, (exc.stderr or "").strip(),
            )
            raise

        except OSError:
            logging.exception("%s could not be started", label)
            raise


def main():
    output = run_command(
        "health-check",
        [sys.executable, "-c", "print('healthy')"],
    )
    print("SUCCESS:", output)

    try:
        run_command(
            "failure-test",
            [
                sys.executable, "-c",
                "import sys; print('simulated failure', "
                "file=sys.stderr); sys.exit(7)",
            ],
        )
    except subprocess.CalledProcessError as exc:
        print("EXPECTED FAILURE: exit code", exc.returncode)

    try:
        run_command(
            "timeout-test",
            [sys.executable, "-c", "import time; time.sleep(3)"],
            timeout=1,
            attempts=2,
        )
    except subprocess.TimeoutExpired:
        print("EXPECTED TIMEOUT: retries exhausted")


if __name__ == "__main__":
    main()
```

## 3. Execute the tests

**Windows PowerShell**
```powershell
py -3 .\safe_runner.py
```

**Linux / Bash**
```bash
python3 safe_runner.py
```

Expected outcomes:

1. Success prints `SUCCESS: healthy`.
2. The deliberate exit status 7 is caught and reported; it is not retried.
3. The deliberate three-second sleep exceeds the one-second timeout, is retried once, then reports that retries were exhausted.

The exact log timestamps and formatting will vary.

## 4. Operational hardening

- **Idempotency:** A timed-out operation may have completed its side effect before the caller timed out. Retrying a deployment, transfer or payment-like action blindly can duplicate or compound effects.
- **Output volume:** `capture_output=True` buffers stdout and stderr in memory. For large/continuous output, stream to files or consume pipes incrementally.
- **Timeout semantics:** `subprocess.run` handles the direct child timeout, but tools that create detached or complex child-process trees may need explicit process-group/job-object management.
- **Secrets:** Do not place credentials or tokens in command-line arguments; process listings and logs can expose them.
- **Exit codes:** Preserve and interpret tool-specific exit codes rather than collapsing all failures into a generic retry.
- **Backoff:** Add jitter and an overall deadline in distributed automation to avoid synchronized retry storms.

## Quick self-check

- Why does `check=True` help?
- Which exception indicates a timeout?
- Why is retrying a timed-out deployment potentially unsafe?
- What is the difference between stdout and stderr?
- Why is an argument list safer than concatenating a shell command?

## Production / interview relevance

This pattern is useful when Python orchestrates AWS CLI, Git, Terraform, FFmpeg, system utilities or deployment tools. Senior engineers should explain failure classification, idempotency, bounded retries, process lifecycle and output-volume controls.

## Completion checkpoint

Report `supplementary Python subprocess lab complete` or `blocked: <sanitized error>`. Do not include secrets or sensitive command output.

## Official documentation

- [Python 3.11 — subprocess](https://docs.python.org/3.11/library/subprocess.html)
- [Python — Logging HOWTO](https://docs.python.org/3.13/howto/logging.html)
