# Lesson 032 — Python: Build a resilient external-command runner

**Domain:** Python automation, operations reliability  
**Duration:** 30 minutes  
**Assumption:** Python 3.11+; standard library only; examples run on Windows PowerShell or Linux Bash.

## Objective

Build a reusable command runner that captures stdout/stderr, preserves the child process exit code, handles launch failures and timeouts, and avoids shell-string injection risks.

## For Dummies 🧸

This Python script acts like a careful supervisor that asks another program to do a job.
- Subprocess means a separate operating-system program started by Python.
- stdout is ordinary output; stderr is diagnostic/error output.
- The return code is the result when it finishes. Conventionally, 0 means success; other numbers indicate different outcomes.
- A timeout is the maximum time Python will wait.
- Launch failure means the operating system could not start the program at all. That differs from a program that starts and exits with code 7.
- shell=False means Python starts the executable directly instead of asking a command shell to interpret a command string.
- Idempotent means safe to repeat without creating an unwanted duplicate effect.

The return code tells you that something went wrong; stdout/stderr often tell you what and why. A timeout does not prove the command did nothing—it may have changed something before Python stopped waiting.

## Timed plan

| Time | Activity |
|---|---|
| 0–5 min | Review subprocess failure modes |
| 5–12 min | Implement a reusable runner |
| 12–20 min | Test nonzero exit, timeout and launch failure |
| 20–25 min | Review cross-platform and retry pitfalls |
| 25–30 min | Self-check and production hardening |

## Key concepts

- **Subprocess:** an operating-system process launched by your Python program.
- **Exit code:** the child process's result; conventionally zero means success.
- **stdout/stderr:** normal output and diagnostic output streams.
- **Timeout:** a limit on how long the caller waits.
- **Idempotency:** repeating an operation does not create harmful duplicate side effects.

A process starting successfully is not the same as the command completing successfully.

## Exercise

Create `runner.py`:

```python
from dataclasses import dataclass
import subprocess


@dataclass
class CommandResult:
    command: list[str]
    returncode: int
    stdout: str
    stderr: str


def run_command(command: list[str], timeout: int = 10) -> CommandResult:
    try:
        result = subprocess.run(
            command,
            capture_output=True,
            text=True,
            timeout=timeout,
            check=False,
            shell=False,
        )
        return CommandResult(
            command=command,
            returncode=result.returncode,
            stdout=result.stdout,
            stderr=result.stderr,
        )
    except subprocess.TimeoutExpired as exc:
        raise RuntimeError(f"Command timed out after {timeout}s: {command}") from exc
    except OSError as exc:
        raise RuntimeError(f"Could not launch command: {command}") from exc


if __name__ == "__main__":
    result = run_command(["python", "--version"])
    print("Exit code:", result.returncode)
    print("Output:", result.stdout.strip())
```

Run on Windows or Linux:

```shell
python runner.py
```

Expected: exit code 0 and the installed Python version.

### Failure tests

**Nonzero exit:**

```python
result = run_command(["python", "-c", "raise SystemExit(7)"])
print(result.returncode)
```

Expected: `7`, returned as data rather than an unhandled exception.

**Timeout:**

```python
try:
    run_command(["python", "-c", "import time; time.sleep(30)"], timeout=2)
except RuntimeError as exc:
    print(exc)
```

Expected: timeout error after roughly two seconds.

**Launch failure:**

```python
try:
    run_command(["not-a-real-command-name"])
except RuntimeError as exc:
    print(exc)
```

Expected: clear launch-failure message.

## Why these choices matter

- `shell=False` avoids unnecessary shell parsing and reduces command-injection risk.
- A list of arguments avoids manual shell quoting differences.
- `capture_output=True` retains stdout and stderr for diagnostics.
- `check=False` allows explicit exit-code handling.
- A bounded timeout avoids waiting forever.

## Quick self-check

1. Does exit code 7 mean the process failed to launch? No; it launched and returned 7.
2. Can Python launch PowerShell or Bash with `shell=False`? Yes, by explicitly naming the executable and supplying arguments.
3. Does timeout guarantee every descendant process is terminated? Not always; process-tree cleanup requires platform-aware handling.
4. Should a timed-out command be retried automatically? Only after assessing idempotency and possible partial side effects.

## Production / interview relevance

Useful for Jenkins helpers, AWS CLI automation, Linux administration, PowerShell orchestration and configuration tooling. Production extensions include structured logging, output limits, explicit working directories, process-tree cleanup and retry policies based on idempotency.

## Documentation

- [Python 3.11 subprocess](https://docs.python.org/3.11/library/subprocess.html) — `run()`, timeouts, return codes and exceptions.
- [Current Python subprocess documentation](https://docs.python.org/3/library/subprocess.html)

## Completion checkpoint

Report the version-runner output, Test A exit code, timeout behaviour and launch-failure behaviour. Delivery of this lesson does not mean the learner ran it.
