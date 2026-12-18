# Lesson 036 — Windows service incident triage: correlate SCM state with event evidence

**Domain:** Windows / PowerShell / troubleshooting  
**Duration:** 30 minutes  
**Assumptions:** Windows 11 and Windows PowerShell 5.1 (also works in PowerShell 7 on Windows). Read-only local inspection; no service restarts or configuration changes.

## Objective

Build a repeatable first-response workflow for a Windows service that is stopped, stuck starting, or repeatedly failing. Correlate current service configuration/state with recent Service Control Manager (SCM) events, then produce a concise evidence-based incident note.

## For Dummies 🧸

A Windows service is a background program. The Service Control Manager (SCM) is the Windows component that starts and supervises services. `Get-Service` tells you the current state; the System event log gives you a timeline of what Windows recorded. Neither alone proves the root cause: correlate service name, provider, timestamp and message before concluding.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Identify a service safely and inspect its current state/configuration. |
| 5–12 min | Query recent System log events from the Service Control Manager. |
| 12–20 min | Filter and correlate evidence for one service; inspect dependencies. |
| 20–26 min | Build a small reusable read-only triage report. |
| 26–30 min | Self-check and write a short incident summary. |

## 1. Select a service (5 minutes)

Open PowerShell. Choose a familiar, non-critical service that is already running, such as `Dnscache` (DNS Client), or simply inspect without changing anything:

```powershell
$serviceName = 'Dnscache'
$svc = Get-Service -Name $serviceName -ErrorAction Stop
$svc | Format-List Name, DisplayName, Status, ServiceType, StartType
```

If `StartType` is not displayed on your Windows PowerShell build, inspect the service configuration through CIM:

```powershell
Get-CimInstance Win32_Service -Filter "Name='$serviceName'" |
    Select-Object Name, State, StartMode, StartName, PathName, ExitCode, ProcessId
```

**Interpretation:** `State` is the current state; `StartMode` is configured startup behaviour; `StartName` is the service identity; `PathName` is the executable command line. Treat paths and identities as sensitive when sharing output.

## 2. Read the SCM timeline (7 minutes)

The System log commonly contains SCM events. Query a bounded time window and selected provider rather than dumping the entire log:

```powershell
$since = (Get-Date).AddDays(-2)
$events = Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Service Control Manager'
    StartTime    = $since
} -ErrorAction SilentlyContinue

$events |
    Select-Object -First 30 TimeCreated, Id, LevelDisplayName, Message |
    Format-List
```

If the query returns nothing, widen the time window or inspect the System log without assuming the service had a failure. An empty result is not proof that no incident occurred: logs roll over, access can be restricted, and the provider may not have recorded the event you expected.

## 3. Correlate the service (8 minutes)

Filter the message text for the selected service name. This is a practical first pass, not a perfect structured filter:

```powershell
$matching = $events | Where-Object {
    $_.Message -match [regex]::Escape($serviceName)
}

$matching |
    Select-Object TimeCreated, Id, LevelDisplayName, Message |
    Format-List
```

Inspect required and dependent services:

```powershell
Get-Service -Name $serviceName -RequiredServices |
    Select-Object Name, Status, DisplayName

Get-Service -Name $serviceName -DependentServices |
    Select-Object Name, Status, DisplayName
```

Useful operational distinctions:
- A service can be **Stopped** by design; first compare actual state with expected startup policy and workload.
- A dependency failure can prevent startup even when the target service's executable is healthy.
- SCM event IDs are clues, not universal diagnoses. Read the full message and correlate timestamps; do not diagnose from an event ID alone.
- A service may report Running while its application endpoint is unhealthy. Validate the application separately using its authorised health check.

## 4. Produce a compact read-only report (6 minutes)

```powershell
$report = [pscustomobject]@{
    CollectedAt = Get-Date
    Computer    = $env:COMPUTERNAME
    Service     = $serviceName
    State       = (Get-Service -Name $serviceName).Status
    RecentScmEvents = @(
        $matching | Select-Object -First 10 |
            ForEach-Object {
                [pscustomobject]@{
                    Time = $_.TimeCreated
                    Id   = $_.Id
                    Level = $_.LevelDisplayName
                    Message = $_.Message
                }
            }
    )
}

$report | ConvertTo-Json -Depth 4
```

Do not publish the report as-is: event messages, executable paths, hostnames and account names may expose internal details. Redact before sharing.

## 5. Exercise and self-check (4 minutes)

Run the workflow against `Dnscache` or another already-running, non-critical service. Do **not** stop, start, disable or reconfigure it.

Expected outcome:
- You can state the service's current state and configured startup mode.
- You can retrieve a bounded set of SCM events, or explain why none were returned.
- You can list required/dependent services.
- You can produce JSON containing the service state and matching event evidence.

**Self-check**
1. Why is a Stopped service not automatically an incident?
2. Why is an SCM event ID insufficient to prove root cause?
3. What is the difference between service state and application health?
4. Which fields must be redacted before sharing a report?

## Production and interview relevance

This is a safe first-response pattern for Windows service incidents: establish expected state, capture a bounded timeline, inspect dependencies, and preserve evidence before any remediation. In an interview, explain how you would move from read-only diagnosis to an approved change, validation, and rollback—without restarting a production service as an initial diagnostic step.

## Completion checkpoint

Report:
- service name and current state (no host-specific details),
- whether matching SCM events were found,
- one dependency observation,
- your answer to self-check question 3.

Do not paste raw event messages or sensitive configuration.

## References

- [Microsoft Learn — Get-Service](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-service)
- [Microsoft Learn — Get-WinEvent](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-7.6)
- [Microsoft Learn — Service Control Manager](https://learn.microsoft.com/en-us/windows/win32/services/service-control-manager)
