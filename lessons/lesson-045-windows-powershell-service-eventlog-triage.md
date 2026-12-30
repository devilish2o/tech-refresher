# Lesson 045 — Windows Server: PowerShell service and Event Log incident triage

**Domain:** Windows Server, PowerShell, service operations and incident response  
**Duration:** 30 minutes  
**Environment:** Windows 10/11 or Windows Server 2019/2022/2025; Windows PowerShell 5.1 or PowerShell 7.x.

## Objective

Investigate service state and Windows Event Log evidence without restarting or modifying services. Practise service inventory, dependency inspection, bounded event queries, Service Control Manager filtering and evidence export.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Verify PowerShell and service inventory |
| 4–10 min | Inspect service dependencies |
| 10–18 min | Query System and Application logs |
| 18–24 min | Correlate service and event evidence |
| 24–27 min | Export an incident report |
| 27–30 min | Self-check |

## 1. Service inventory

Run in PowerShell:

```powershell
$services = Get-Service
$services | Group-Object Status | Select-Object Name, Count
```

Find automatic-start services that are not currently running:

```powershell
Get-CimInstance Win32_Service |
    Where-Object {
        $_.StartMode -eq 'Auto' -and $_.State -ne 'Running'
    } |
    Select-Object Name, DisplayName, State, StartMode, ExitCode
```

A stopped automatic-start service is an investigation candidate, not automatically an incident. Some services are trigger-started or intentionally stopped.

## 2. Inspect dependencies

Use a non-critical service available on the machine:

```powershell
Get-Service -Name 'BITS' |
    Select-Object Name, Status, ServicesDependedOn, DependentServices
```

If BITS is unavailable, select another harmless service. `ServicesDependedOn` lists services required by the selected service; `DependentServices` lists services that rely on it.

## 3. Query recent events

```powershell
$start = (Get-Date).AddHours(-24)

$events = Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    Level     = @(1, 2, 3)
    StartTime = $start
} -MaxEvents 50 -ErrorAction SilentlyContinue

$events |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message |
    Format-List
```

Severity levels: 1 Critical, 2 Error, 3 Warning, 4 Information, 5 Verbose.

Filter specifically for Service Control Manager events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Service Control Manager'
    StartTime    = $start
} -MaxEvents 30 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, LevelDisplayName, Message |
    Format-List
```

Use `-FilterHashtable` to constrain the query at the event-log provider rather than retrieving a large set and filtering it afterwards.

## 4. Export evidence

```powershell
$report = Join-Path $PWD 'lesson045-report.txt'

$events |
    Format-List TimeCreated, Id, LevelDisplayName, ProviderName, Message |
    Out-File $report -Width 240

Get-Item $report | Select-Object FullName, Length, LastWriteTime
```

No events is a valid result. Do not create artificial failures or alter system logs.

## Production incident sequence

1. Establish the service's actual state and startup configuration.
2. Inspect dependencies.
3. Bound event searches by time and log.
4. Correlate timestamps, provider names and Event IDs.
5. Preserve evidence before proposing a recovery action.

Event ID 7034 generally indicates that a service terminated unexpectedly, but it does not by itself establish why. Correlate the event with application logs, service configuration and surrounding events.

## Official documentation

- Microsoft Learn — [Get-WinEvent](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent).
- Microsoft Learn — [Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service).

## Quick self-check

1. What is the difference between `Get-Service` and `Get-CimInstance Win32_Service`?
2. What is the difference between `ServicesDependedOn` and `DependentServices`?
3. Why is `-FilterHashtable` preferable to broad retrieval followed by `Where-Object`?
4. What does Event ID 7034 generally indicate?
5. Does a stopped automatic-start service necessarily indicate failure?
6. Why preserve timestamps and provider names?

## Completion checkpoint

Report the PowerShell version, service inventory result, dependency inspection, event query result, whether the report was exported, and answers to all six questions.

This is a read-only exercise. Do not restart services or modify production configuration. Completion remains pending the learner's report.
