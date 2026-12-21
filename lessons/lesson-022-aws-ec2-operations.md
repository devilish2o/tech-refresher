# Lesson 022 — AWS EC2: inventory, health checks and lifecycle decisions

**Domain:** AWS compute / operations / troubleshooting  
**Duration:** 30 minutes  
**Version assumptions:** AWS CLI v2; EC2 current API. Commands are identical in Windows PowerShell 5.1+ and Linux Bash.

> <small>**Key terms (quick reference):** AWS (Amazon Web Services); EC2 (Elastic Compute Cloud, virtual-machine service); AMI (Amazon Machine Image, launch template); EBS (Elastic Block Store, persistent block storage); AZ (Availability Zone); IAM (Identity and Access Management); SSM (Systems Manager, fleet management); status check (AWS instance/platform health signal).</small>

## AWS account and CLI profile — read before running commands

Use the existing **AWS learning account**, never an employer or production account.

Your local AWS CLI profiles are already configured:

- `ashvin-cli` is the browser-authenticated source identity (IAM user). Use it only to refresh the login when needed.
- `ashvin-admin` is the working profile. It automatically assumes the existing `AccountFullAccessRole` through `ashvin-cli`. **Use this profile for the AWS commands in this lesson.**
- The AWS Region for this learning environment is `us-east-2`.

You do not need to sign in again at the start of every lesson. If the browser login has expired, refresh it:

**Windows PowerShell**
```powershell
aws login --profile ashvin-cli --region us-east-2
$env:AWS_PROFILE = "ashvin-admin"
$env:AWS_DEFAULT_REGION = "us-east-2"
aws sts get-caller-identity
```

**Linux Bash**
```bash
aws login --profile ashvin-cli --region us-east-2
export AWS_PROFILE=ashvin-admin
export AWS_DEFAULT_REGION=us-east-2
aws sts get-caller-identity
```

If the login is still valid, skip `aws login` and set the working profile/Region, then run the identity check. The returned ARN should identify an assumed-role session for `AccountFullAccessRole`, not the source IAM user. If the identity check fails, stop and resolve authentication before continuing.

Setting `AWS_PROFILE` means subsequent AWS CLI commands automatically use `ashvin-admin`; you do not have to add `--profile` to every command. A permissions error can still occur because organisation SCPs or other policy controls may restrict an action. Never paste account IDs, ARNs, session IDs, credentials, MFA codes or private configuration into GitHub or chat.

## Objective

Perform a safe operational review of EC2 without launching, stopping, starting or terminating anything. Build an instance inventory, inspect EC2 status checks and EBS attachments, and decide which lifecycle action is appropriate for common incidents.

You will practise:
- AMI, instance type, subnet/AZ, network interfaces and EBS root/data mappings.
- EC2 instance state versus instance/system status checks.
- Reboot versus stop/start versus hibernate versus terminate.
- The operational consequences of public IPv4 reassignment, instance-store loss and persistent EBS charges.
- Why Systems Manager Session Manager and instance profiles are preferable to broad inbound SSH and embedded access keys.

**Safety and cost:** Read-only API calls only. Do not launch an instance or change its state. No cloud resources are created. Running EC2 instances incur compute charges; stopped instances can still incur EBS storage and Elastic IP charges. The user's existing small budget is not a spending cap.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Review EC2 components and lifecycle states |
| 5–12 min | Confirm identity/Region and inventory instances |
| 12–18 min | Inspect status checks and attached EBS volumes |
| 18–24 min | Work through three incident scenarios |
| 24–28 min | Review access and cost controls |
| 28–30 min | Self-check and checkpoint |

## Official documentation

1. [EC2 instance lifecycle and billing by state](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html) — state transitions, stop/start effects and billing.
2. [AWS CLI v2: describe-instances](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html) — read-only instance inventory, filters and pagination.

## 1. EC2 operational model

Keep these concepts separate:

- **AMI:** the image/template used to create the instance.
- **Instance type:** CPU, memory, network and storage capability profile.
- **Instance:** the virtual machine resource and its lifecycle.
- **EBS:** persistent block storage; volumes may remain billable while an instance is stopped.
- **Instance store:** host-attached ephemeral storage; data is lost when the instance stops or terminates.
- **Instance profile:** the container through which an IAM role is attached to an EC2 instance.
- **Status checks:** AWS system reachability and instance/guest reachability signals. A state of `running` does not mean the OS or application is healthy.

Lifecycle distinctions:

| Action | Main effect | Operational consequence |
|---|---|---|
| Reboot | Restarts the OS on the same host | Usually retains addresses and instance-store data |
| Stop/start | Powers off, then starts on EC2 infrastructure | EBS-backed only; public IPv4 can change; instance-store data is lost |
| Hibernate | Saves RAM to EBS, then stops | Requires supported configuration; EBS storage (including hibernation data) remains billable |
| Terminate | Permanently deletes the instance | Not recoverable; root EBS deletion depends on DeleteOnTermination |

Do not use stop/start as a casual first response: it can change the public IPv4 address, lose instance-store data, interrupt workloads and affect attached services. Termination is irreversible.

## 2. Read-only inventory

Prerequisites: AWS CLI v2 and an authenticated learning-account profile. Use the Region where you expect EC2 resources; Lesson 016 previously showed a default CLI Region of `us-east-2`, but explicitly verify the intended Region before querying. The examples use `us-east-2`; change it consistently if required.

### PowerShell (RANGER) and Bash (Linux)

The commands below are identical in both shells.

Confirm caller identity and CLI configuration:

```bash
aws --version
aws sts get-caller-identity --no-cli-pager
aws configure get region
```

Set an explicit region variable to avoid accidentally inspecting a different Region.

**PowerShell**
```powershell
$AWS_REGION = "us-east-2"
```

**Bash**
```bash
AWS_REGION="us-east-2"
```

Inventory instances (including stopped instances, excluding terminated ones):

```bash
aws ec2 describe-instances --region "$AWS_REGION" --filters "Name=instance-state-name,Values=pending,running,stopping,stopped" --query "Reservations[].Instances[].{Id:InstanceId,State:State.Name,Type:InstanceType,AZ:Placement.AvailabilityZone,AMI:ImageId,Subnet:SubnetId,PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress,LaunchTime:LaunchTime}" --output table --no-cli-pager
```

For PowerShell, use the same command but replace `"$AWS_REGION"` with `$AWS_REGION`:

```powershell
aws ec2 describe-instances --region $AWS_REGION --filters "Name=instance-state-name,Values=pending,running,stopping,stopped" --query "Reservations[].Instances[].{Id:InstanceId,State:State.Name,Type:InstanceType,AZ:Placement.AvailabilityZone,AMI:ImageId,Subnet:SubnetId,PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress,LaunchTime:LaunchTime}" --output table --no-cli-pager
```

If no instances appear, that is a valid result. Do not create one just to populate the table.

## 3. Inspect health and storage

Check EC2 status for all instances, including stopped ones:

```bash
aws ec2 describe-instance-status --region "$AWS_REGION" --include-all-instances --query "InstanceStatuses[].{Id:InstanceId,State:InstanceState.Name,System:SystemStatus.Status,Instance:InstanceStatus.Status,Reachability:SystemStatus.Details[0].Status}" --output table --no-cli-pager
```

PowerShell equivalent:

```powershell
aws ec2 describe-instance-status --region $AWS_REGION --include-all-instances --query "InstanceStatuses[].{Id:InstanceId,State:InstanceState.Name,System:SystemStatus.Status,Instance:InstanceStatus.Status,Reachability:SystemStatus.Details[0].Status}" --output table --no-cli-pager
```

Interpretation:
- **System status check:** AWS infrastructure/underlying host and network reachability.
- **Instance status check:** guest OS/network configuration reachability.
- **Attached EBS status:** a separate storage signal; do not infer volume health solely from instance status.

Inspect EBS volumes and their attachments:

```bash
aws ec2 describe-volumes --region "$AWS_REGION" --query "Volumes[].{VolumeId:VolumeId,State:State,SizeGiB:Size,Type:VolumeType,Encrypted:Encrypted,AZ:AvailabilityZone,Attachments:Attachments[].{InstanceId:InstanceId,Device:Device,DeleteOnTermination:DeleteOnTermination,State:State}}" --output json --no-cli-pager
```

PowerShell equivalent:

```powershell
aws ec2 describe-volumes --region $AWS_REGION --query "Volumes[].{VolumeId:VolumeId,State:State,SizeGiB:Size,Type:VolumeType,Encrypted:Encrypted,AZ:AvailabilityZone,Attachments:Attachments[].{InstanceId:InstanceId,Device:Device,DeleteOnTermination:DeleteOnTermination,State:State}}" --output json --no-cli-pager
```

If the account contains instances, correlate each instance's block-device mapping with the EBS volume and note `DeleteOnTermination`. Do not print or share full user data; it can contain sensitive bootstrap configuration or secrets.

## 4. Incident decision exercise

For each scenario, state the next safe diagnostic step before choosing an action.

**A. Instance is `running`, system status is `ok`, instance status is `impaired`.**
- Investigate guest OS boot, networking, filesystem pressure and kernel/agent issues using authorised access.
- If supported and appropriate, Session Manager provides access without opening inbound SSH; verify the instance is managed by Systems Manager and has the required IAM permissions and connectivity.
- Do not reboot until you understand workload impact and have a recovery plan.

**B. Instance is `running`, system status is `impaired`.**
- Suspect underlying AWS host/platform or network impairment.
- Review AWS Health and status-check details; follow AWS recovery guidance. Reboot/stop-start may be a remediation option, but it is not a substitute for checking data persistence and address changes.

**C. Application is unhealthy, but both EC2 status checks are `ok`.**
- EC2 checks do not test application correctness. Check service state, listener, logs, load-balancer target health, security groups, DNS and dependencies.

**D. Instance is stopped but costs continue.**
- Inspect EBS volumes/snapshots and Elastic IP allocations. Stopping removes instance compute usage charges, not all related resource charges.

Do not execute lifecycle actions during this exercise.

## 5. Access and cost controls

- Prefer Systems Manager Session Manager over exposing TCP/22 to the internet. It requires a supported SSM Agent, instance permissions (or supported default host management), and network access to Systems Manager endpoints.
- Attach workload permissions through an IAM role/instance profile. Never bake IAM access keys into AMIs, user data, scripts or files.
- Use IMDSv2 where compatible; review metadata options and avoid exposing instance metadata to untrusted processes.
- Use tags such as `Environment`, `Owner`, `Application` and `CostCentre` for ownership and cost allocation.
- Check EBS volume type, size, encryption, snapshots and delete-on-termination behaviour before any change.
- A stopped instance may still incur storage charges; public IPv4 addresses and other associated resources may have separate charges. Verify current regional pricing before provisioning.

## Quick self-check

1. Does `running` mean the guest OS and application are healthy? **No.** Inspect both status checks and the application.
2. What data is lost on stop/start? **Instance-store data** on the previous host.
3. Does an EBS-backed stopped instance retain its root volume? **Yes**, and storage charges continue.
4. Can the public IPv4 address change after stop/start? **Yes**, unless address assignment is retained through an Elastic IP or relevant network-interface configuration.
5. Is termination reversible? **No.** Treat it as permanent deletion.
6. Does EC2 status checking validate HTTP health? **No.** Use application/load-balancer health checks too.

## Production / interview relevance

This is the foundation of EC2 incident triage and lifecycle management. In an interview, distinguish infrastructure impairment from guest impairment, explain the data/address/billing consequences of stop/start, and show that you check EBS persistence and application health before taking action.

## Completion checkpoint

Report **“Lesson 022 completed”** when you have:
- Confirmed AWS identity and Region.
- Run the read-only instance inventory, or recorded that no instances exist in the selected Region.
- Inspected EC2 status and EBS attachment information, or recorded any missing read permissions.
- Correctly resolved scenarios A–D and answered the self-check.

Do not claim an inspection succeeded if the CLI call was denied or unavailable. No instance lifecycle action or resource creation is required.

## For Dummies 🧸

An EC2 instance is a rented computer:
- **AMI** = its installation image.
- **Instance type** = its hardware size.
- **EBS** = its persistent disk.
- **Instance store** = temporary disk attached to the physical host.
- **Reboot** = restart the computer.
- **Stop/start** = power it off and bring it up on EC2 infrastructure again.
- **Terminate** = permanently dispose of the rented computer.
- **Status checks** = AWS checks whether the host and guest are reachable; they do not prove your application works.
