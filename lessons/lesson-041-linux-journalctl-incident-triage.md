# Lesson 041 — Linux: systemd journal incident triage

**Domain:** Linux operations, systemd, observability and incident response  
**Duration:** 30 minutes  
**Level:** Experienced DevOps / infrastructure engineer  
**Version assumptions:** systemd with journalctl; examples use options available in widely deployed systemd releases. Verify local `journalctl --version`. Commands are read-only except for writing disposable test messages with `logger`.

## Objective

Investigate a bounded service incident using structured journal filters rather than dumping the entire system log. Practise:
- scoping by unit, boot and time window;
- filtering by severity and message text;
- extracting machine-readable fields;
- distinguishing a service failure from a host-wide or dependency failure;
- checking whether logs survive reboot and understanding journal retention.

## Machine, account and starting point

- **Machine:** disposable Linux VM or Linux workstation running systemd.
- **OS account:** ordinary user; use `sudo` only if access to system-unit logs is denied and you are authorised.
- **AWS account/profile/Region:** not applicable.
- **Starting point:** terminal; no service changes, restarts or configuration edits.
- **Safety:** do not paste private hostnames, IPs, usernames, tokens or customer data into public notes.

## Timed plan

| Time | Activity |
|---:|---|
| 0–4 min | Check systemd/journal availability and identify boot |
| 4–10 min | Generate disposable tagged messages |
| 10–18 min | Query by identifier, priority and time |
| 18–24 min | Inspect structured fields and service context |
| 24–27 min | Assess persistence and evidence gaps |
| 27–30 min | Self-check and cleanup/close-out |

## 1. Establish the evidence scope

Run:

```bash
journalctl --version
journalctl --list-boots
journalctl -b -p err..alert -n 30 --no-pager
```

Interpretation:
- `-b` scopes to the current boot.
- `-p err..alert` selects priorities 3 through 1.
- `-n 30` bounds the output.
- No results does not prove that no incident occurred: permissions, retention, rate limiting, volatile storage or forwarding gaps may apply.

## 2. Create a disposable, identifiable test signal

Write three harmless messages to the local journal using a unique identifier:

```bash
logger -p user.info -t lesson041-demo "request=demo-001 event=started"
logger -p user.warning -t lesson041-demo "request=demo-001 event=retry dependency=inventory"
logger -p user.err -t lesson041-demo "request=demo-001 event=failed reason=timeout"
```

These are test records, not real service events. If `logger` is unavailable or journald is not active, continue with the read-only commands against an existing authorised unit.

## 3. Query narrowly

```bash
journalctl -t lesson041-demo --since "10 minutes ago" --no-pager
journalctl -t lesson041-demo -p warning..err --since "10 minutes ago" --no-pager
journalctl -t lesson041-demo -o json-pretty -n 5 --no-pager
```

Compare human-readable output with JSON fields such as `MESSAGE`, `PRIORITY`, `SYSLOG_IDENTIFIER` and timestamps. Journal fields beginning with an underscore are trusted metadata added by journald; application-supplied fields are not equivalent proof of origin.

## 4. Apply the same method to an authorised service

Choose a known, non-critical unit present on the lab machine. Discover candidates:

```bash
systemctl --type=service --state=running --no-pager
```

Set a placeholder locally, for example:

```bash
UNIT=ssh.service
systemctl status "$UNIT" --no-pager
journalctl -u "$UNIT" -b --since "30 minutes ago" -p warning..emerg --no-pager
journalctl -u "$UNIT" -b -n 50 -o short-iso --no-pager
```

Replace `ssh.service` with a unit that actually exists. Do not restart or alter it. On some distributions the unit may be named `sshd.service`, and user services require `--user-unit` or `--user` context.

For a previous boot, use `journalctl -b -1` only if that boot is retained. For a specific invocation of a service, check whether the installed systemd supports `journalctl -u "$UNIT" -I`; `-I` was added in systemd 257, so do not assume it exists on older hosts.

## 5. Incident reasoning

For each suspicious record, capture:
- time and timezone;
- unit/process and invocation/boot context where available;
- severity and exact message;
- preceding dependency or resource warnings;
- whether the message is a symptom, a trigger, or confirmed cause.

Do not infer root cause from one error line. Correlate application logs with kernel, network, storage and dependency evidence. Check clock synchronisation before correlating timestamps across hosts.

## 6. Persistence and retention checks

```bash
journalctl --disk-usage
test -d /var/log/journal && echo "persistent journal directory exists" || echo "no persistent journal directory"
```

The directory check is only an indication, not proof that the relevant records are retained or forwarded. Journald may use volatile storage under `/run/log/journal`; reboot can remove those records. Do not change journald configuration in this lesson.

## 7. Windows comparison

On Windows, the comparable first-line workflow is usually:
- identify the provider and log with `Get-WinEvent -ListLog *`;
- query a bounded time range with `Get-WinEvent -FilterHashtable`;
- correlate Event ID, provider, timestamp and service state.

Do not assume Linux journal priorities map one-to-one to Windows Event IDs or levels.

## Self-check

1. What does `journalctl -u` select, and how is it different from `-t`?
2. What does `-b -1` mean?
3. Why is `-p warning..err` useful during triage?
4. Why should JSON journal fields be preferred over parsing free-form message text?
5. Does the existence of `/var/log/journal` prove that all incident logs are retained?
6. Why is a single timeout message insufficient to declare root cause?

**Quick answers:** `-u` matches a systemd unit and related manager/coredump records; `-t` matches syslog identifier. `-b -1` selects the previous boot. The priority range bounds warnings and errors. Structured fields are easier to filter and correlate, while `MESSAGE` is human-readable text. Directory existence does not prove retention/forwarding completeness. A timeout may be a symptom of a downstream, network, host or application issue.

## Production / interview relevance

A senior infrastructure engineer should be able to bound a journal query quickly, distinguish unit-scoped evidence from host-wide evidence, correlate boot and invocation context, and state what the logs do not prove. Avoid unbounded log dumps during incidents; preserve timestamps, scope and provenance.

## Completion checkpoint

Report:
- systemd version and whether journald was available;
- whether the three tagged test messages were visible;
- the result of the warning/error filter;
- one useful structured field you inspected;
- whether the chosen service unit existed;
- your answers to the six self-check questions.

Do not include sensitive host output in public notes.
