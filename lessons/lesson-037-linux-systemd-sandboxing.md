# Lesson 037 — Linux systemd service sandboxing: harden and validate a unit offline

**Domain:** Linux / systemd / defensive security  
**Duration:** 30 minutes  
**Assumptions:** Debian 12 / systemd 252 or a reasonably recent systemd release; Bash. The exercise creates files only in a temporary directory. It does not install, reload, enable, start, stop, or modify any live service.

## Objective

Review a service unit's execution boundaries, add practical systemd sandboxing controls, validate the unit offline, deliberately introduce and catch a configuration typo, then remove the lab. Focus on reducing service privilege and filesystem exposure without blindly applying directives that can break an application.

## For Dummies 🧸

A systemd **unit** is a configuration file describing a service and how systemd should manage it. **Sandboxing** means restricting what the service process can access or change: for example, making most of the operating system read-only from the service's point of view.

Think of it as giving an application only the keys it needs. A setting that is too strict can also lock the application out of files or kernel features it legitimately needs, so validate and test before rollout.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Check systemd version and create an isolated lab directory. |
| 5–13 min | Review a minimal unit and add layered sandboxing controls. |
| 13–20 min | Validate the unit and inspect any warnings. |
| 20–25 min | Inject a typo, prove validation catches it, then repair it. |
| 25–30 min | Review trade-offs, record the result and clean up. |

## 1. Check prerequisites and create a disposable lab (5 minutes)

Run on a Linux test machine or a disposable VM. Do not use a production host for this exercise.

```bash
systemd --version
command -v systemd-analyze
command -v sleep

LAB_DIR="$(mktemp -d)"
printf 'Lab directory: %s\n' "$LAB_DIR"
```

If systemd or `systemd-analyze` is unavailable (for example, inside some containers or WSL configurations), stop here and use a disposable Debian 12 VM instead. Do not install packages or change the host just for this exercise.

## 2. Create a hardened example unit (8 minutes)

Create a unit file in the temporary directory. This file is only an artefact for validation; it is not copied into `/etc/systemd/system`.

```bash
cat > "$LAB_DIR/sample-hardening.service" <<'EOF'
[Unit]
Description=Disposable systemd sandbox review example
Documentation=man:systemd.exec(5)

[Service]
Type=simple
ExecStart=/usr/bin/sleep 30
Restart=on-failure
RestartSec=5

# Run with a dynamically allocated, unprivileged identity.
DynamicUser=yes
StateDirectory=sample-hardening

# Reduce privilege and isolate common resources.
NoNewPrivileges=yes
PrivateTmp=yes
ProtectHome=read-only
ProtectSystem=strict
ProtectKernelTunables=yes
ProtectControlGroups=yes
RestrictSUIDSGID=yes
LockPersonality=yes

[Install]
WantedBy=multi-user.target
EOF
```

What the important directives do:

- `DynamicUser=yes`: asks systemd to allocate a transient unprivileged identity for the service.
- `StateDirectory=`: creates a managed writable state directory for that service at runtime.
- `NoNewPrivileges=yes`: prevents the process and its children from gaining additional privilege through exec.
- `PrivateTmp=yes`: gives the service private temporary directories.
- `ProtectHome=read-only`: makes home directories inaccessible for writes (the exact access restriction is systemd-defined).
- `ProtectSystem=strict`: makes the filesystem hierarchy read-only to the service, apart from explicitly writable paths and managed directories.
- `ProtectKernelTunables=yes` and `ProtectControlGroups=yes`: restrict writes to sensitive kernel and cgroup interfaces.
- `RestrictSUIDSGID=yes`: blocks creation of set-user-ID/set-group-ID files.
- `LockPersonality=yes`: restricts changing the process execution domain/personality.

These are examples, not a universal hardening profile. Real services may need network access, device access, writable paths, capabilities, IPC, or kernel interfaces that this sample does not grant.

## 3. Validate without loading or starting the service (7 minutes)

`systemd-analyze verify` parses unit files and reports unknown directives, missing dependencies and invalid executable paths. It does not start the service.

```bash
systemd-analyze verify "$LAB_DIR/sample-hardening.service"
printf 'verify exit code: %s\n' "$?"
```

A clean result should produce no unit syntax or executable-path errors. Some warnings may depend on the host's installed systemd version and local environment; investigate rather than dismiss them.

Optional, if your systemd version supports offline security analysis (systemd 250+), build a tiny alternate root and review the file without querying the running service manager:

```bash
mkdir -p "$LAB_DIR/root/etc/systemd/system"
cp "$LAB_DIR/sample-hardening.service" \
   "$LAB_DIR/root/etc/systemd/system/sample-hardening.service"

systemd-analyze security --offline=yes \
  --root="$LAB_DIR/root" sample-hardening.service
```

The exposure score is a heuristic about systemd sandbox settings, not a vulnerability score, compliance certification, or proof that the application is secure. A lower score is not automatically better if the restrictions break required functionality.

## 4. Prove the validator catches a typo (5 minutes)

Make one deliberate typo in the disposable file:

```bash
sed -i 's/ProtectHome=/ProtectHmoe=/' \
  "$LAB_DIR/sample-hardening.service"

systemd-analyze verify "$LAB_DIR/sample-hardening.service"
```

Look for an unknown-key/directive warning mentioning `ProtectHmoe`. Restore the correct directive and verify again:

```bash
sed -i 's/ProtectHmoe=/ProtectHome=/' \
  "$LAB_DIR/sample-hardening.service"

systemd-analyze verify "$LAB_DIR/sample-hardening.service"
```

If your `sed` implementation differs, edit the temporary file with your preferred editor. Do not alter a file under `/etc/systemd/system`.

## 5. Review and clean up (5 minutes)

Before considering a real service change, answer:

- Which directories must the application write to? Can they be expressed using `StateDirectory=`, `CacheDirectory=`, `LogsDirectory=` or a narrow `ReadWritePaths=`?
- Does it need network sockets, devices, capabilities, D-Bus or access to a home directory?
- Which restrictions are already enforced by the container, kernel, MAC policy (such as SELinux/AppArmor) or service account?
- How will you test startup, health, logs and normal workload in a disposable environment, and how will you revert the unit drop-in if the service fails?

Remove only the temporary lab directory:

```bash
rm -rf -- "$LAB_DIR"
unset LAB_DIR
```

No daemon reload or service action is required because the unit was never installed or loaded.

## Exercise outcome and self-check

**Expected outcome:** a temporary service unit containing multiple sandboxing controls; a clean validation after correction; a captured validator warning for the deliberate typo; and no changes to any live service.

1. What is the difference between `ProtectSystem=strict` and `ReadWritePaths=`?
2. Why can `NoNewPrivileges=yes` be useful even when the service already runs as an unprivileged user?
3. Why is the `systemd-analyze security` exposure score not a vulnerability score?
4. Why should you validate application write paths and required capabilities before deploying hardening?

## Production and interview relevance

Service-level sandboxing is defence in depth for Linux workloads, including daemons outside containers. In an interview, explain how you would inventory required access, apply least privilege incrementally, validate the unit, exercise the real workload in test, monitor failures, and roll back a drop-in. Never apply a generic hardening block to a production service without testing its dependencies.

## Completion checkpoint

Report the systemd version, whether `verify` was clean after repair, which warning appeared for the deliberate typo, and one directive you would validate carefully for a real application. Do not paste hostnames, service configuration or sensitive paths.

## References

- [Freedesktop — systemd.exec: execution environment and sandboxing directives](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec)
- [Freedesktop — systemd-analyze: verify and security analysis](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze)
