# Lesson 027 — Warewulf v4: Node Registry, Profiles and Image Provisioning

**Duration:** 30 minutes  
**Domain:** Linux / HPC infrastructure provisioning  
**Status:** Delivered; learner completion pending  
**Assumptions:** Warewulf v4.6–4.7 concepts; Linux shell. This is a safe configuration-design exercise, not a live provisioning lab. Do not run DHCP/TFTP/PXE or change a cluster.

> <small>**Key terms (quick reference):** Warewulf (HPC cluster provisioning and node-management system); HPC (High-Performance Computing); node registry (compute-node inventory); profile (reusable node configuration); image (OS/software template); overlay (configuration files applied to nodes); PXE (Preboot Execution Environment, network boot); DHCP (Dynamic Host Configuration Protocol, assigns network settings); TFTP (Trivial File Transfer Protocol, boot-file delivery); MAC (Media Access Control address).</small>

## Objective

Model how Warewulf centrally provisions repeatable compute-node OS environments, and review a small node/profile/image design for consistency before any node boots.

## Exact skills

- Distinguish Warewulf server, node registry, profiles, OS images and system/runtime overlays.
- Understand PXE/iPXE boot and image/overlay delivery at a high level.
- Use `wwctl` read-only inventory commands and help.
- Review node naming, IP/MAC assignments, image references and shared profile values.
- Identify provisioning-network, DHCP scope and boot-order risks.

## Timed plan

| Time | Activity |
|---:|---|
| 0–5 min | Review architecture and stateless-image model |
| 5–10 min | Trace the provisioning boot sequence |
| 10–18 min | Inspect a sample node/profile design |
| 18–23 min | Run safe `wwctl` inventory/help commands if Warewulf exists |
| 23–27 min | Perform pre-provisioning validation |
| 27–30 min | Self-check and checkpoint |

## Official documentation

1. [Warewulf v4.6 node configuration](https://warewulf.org/docs/v4.6.x/nodes/nodes.html) — node registry, adding nodes, image and network settings.
2. [Warewulf introduction and architecture](https://warewulf.org/docs/main/getting-started/introduction.html) — server, images, profiles, overlays and stateless provisioning.

## Practical exercise — review a small compute-node design

No software installation, network changes or node boots are required.

### 1. Trace the provisioning flow (5 min)

Write this flow from memory, then compare with the docs:

Firmware network boot/PXE → DHCP supplies address and boot information → TFTP retrieves initial bootloader → iPXE obtains node configuration → kernel, OS image and overlays are fetched → node starts its OS.

Warewulf uses a dedicated cluster/provisioning network in many deployments. DHCP scope and PXE settings must be tightly controlled; do not enable a competing DHCP service on a shared LAN.

### 2. Review a sample design (8 min)

| Node | Role | Provisioning IP | OS image | Shared profile |
|---|---|---|---|---|
| c001 | compute | 10.20.0.11 | rocky-9-hpc | compute-base |
| c002 | compute | 10.20.0.12 | rocky-9-hpc | compute-base |
| c003 | gpu | 10.20.0.13 | rocky-9-hpc | gpu-base |

Assume the profiles provide common DNS, time-sync, cluster-network and baseline package/configuration settings. Node-specific settings should remain minimal. OS image defines the base root filesystem; overlays apply node/role configuration. Runtime overlays can refresh selected configuration after boot, while system overlays are applied at provisioning time.

Find at least three checks before provisioning:
- Are IP addresses unique and within the isolated cluster subnet?
- Are hardware MAC addresses known and mapped to the correct physical nodes?
- Do all nodes reference a valid image and appropriate profile/overlay?
- Are role-specific GPU drivers/modules handled in a controlled image/profile strategy?
- Is the provisioning network isolated from user/production DHCP?

### 3. Safe command familiarisation (5 min)

On a Warewulf controller where the CLI is already installed, these are read-only:

```bash
wwctl version
wwctl node list
wwctl profile list
wwctl image list
wwctl overlay list
wwctl node status
wwctl node show c001
wwctl node --help
```

If Warewulf is not installed, inspect the command categories in the docs and map each command to the inventory object it reports. Do not install a controller or activate provisioning services just for this lesson.

### 4. Preflight review (7 min)

Create a short preflight checklist for a hypothetical 3-node rollout:
- Verify registry, profile, image and overlay references.
- Validate IP and MAC uniqueness and confirm management/provisioning NIC mapping.
- Confirm DHCP/TFTP/iPXE services are bound only to the intended provisioning network.
- Confirm the exact image/kernel and node boot mode; preserve local-disk boot settings where appropriate.
- Test with one disposable VM/node first, observe `wwctl node status`, validate OS/network/SSH and scheduler readiness, then expand in batches.
- Define rollback: stop the test node from network boot, restore its prior boot order/config, and revert the registry/profile/image change from a reviewed backup/version.

## Expected outcome

A compact Warewulf architecture sketch plus a preflight checklist that catches duplicate addressing, wrong image/profile references and unsafe PXE/DHCP exposure before nodes are provisioned.

## Production / interview relevance

Warewulf makes large Linux/HPC fleets reproducible through image-driven provisioning and shared profiles. Senior operations work focuses on network isolation, image lifecycle, node identity, staged rollout, and preventing a provisioning change from booting or reimaging unintended machines.

## Quick self-check

1. What is the node registry for? **Node and provisioning configuration, including image/profile references.**
2. What is the OS image versus an overlay? **Image supplies the base root filesystem; overlays customize configuration.**
3. Why isolate DHCP/PXE? **To prevent unintended hosts from receiving cluster boot instructions and to avoid DHCP conflicts.**
4. Does Warewulf itself schedule compute jobs? **No; a workload manager such as Slurm handles scheduling.**
5. What should be tested first? **One disposable node/VM, with boot, network, image and recovery validation.**

## Completion checkpoint

Report **Lesson 027 completed** when you have:
- [ ] Drawn the provisioning flow.
- [ ] Reviewed the sample nodes and identified at least three preflight risks.
- [ ] Mapped the `wwctl` inventory commands to their objects (or reviewed them in docs).
- [ ] Written a safe one-node test and rollback checklist.
- [ ] Passed the self-check.

**Safety:** Do not run provisioning, DHCP, TFTP, PXE or node power commands on a live or shared network. Use an isolated disposable lab only for future hands-on provisioning.
