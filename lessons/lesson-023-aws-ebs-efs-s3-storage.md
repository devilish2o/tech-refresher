# Lesson 023 — AWS Storage: S3, EBS and EFS

**Duration:** 30 minutes  
**Domain:** AWS infrastructure / storage / resilience  
**Status:** Completed by learner confirmation (2026-12-21)  
**Assumptions:** AWS CLI v2, PowerShell 5.1+ or Bash; example Region `us-east-2`. Read-only inspection only; no resources created or modified.

> <small>**Key terms (quick reference):** S3 (Simple Storage Service, object storage); EBS (Elastic Block Store, EC2 block volumes); EFS (Elastic File System, shared managed file storage); NFS (Network File System protocol); AZ (Availability Zone); RTO (Recovery Time Objective, target restore time); RPO (Recovery Point Objective, acceptable data-loss interval); snapshot (point-in-time storage backup).</small>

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

Select the appropriate AWS storage service and inspect protection, attachment and recovery configuration. Practise distinguishing backup from replication and storage durability from application-level recoverability.

## Exact skills

- S3 object storage, versioning, public-access block, encryption and lifecycle.
- EBS persistent block storage, AZ scope, volume types, snapshots and restore.
- EFS shared managed NFS filesystem, mount targets and network controls.
- Recovery objectives, application consistency and storage-cost pitfalls.

## For Dummies 🧸

AWS offers three storage types for different jobs:
- S3 is a warehouse for objects: files such as backups, images, logs and build artifacts. You access objects through an API, not as an ordinary disk mounted inside a server.
- EBS is a hard disk for an EC2 virtual machine. It provides block storage, like attaching a disk to a computer. An EBS volume belongs to one Availability Zone at a time.
- EFS is a shared network folder. Multiple Linux servers can mount the same managed filesystem using NFS.

A snapshot is a point-in-time backup copy of a volume, but it does not automatically guarantee that a running database can be restored consistently. RPO asks how much data you can afford to lose; RTO asks how long recovery may take. Choose storage based on access pattern, sharing, recovery and cost.

## Timed plan

| Time | Activity |
|---:|---|
| 0–5 min | Storage selection and architecture |
| 5–12 min | Inspect S3 protection settings |
| 12–19 min | Inspect EBS volumes and snapshots |
| 19–24 min | Inspect EFS and mount targets |
| 24–28 min | Recovery and security scenarios |
| 28–30 min | Self-check and checkpoint |

## Documentation

- [AWS storage service decision guide](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/choosing-aws-storage-service.html)
- [Amazon EBS features and snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/EBSFeatures.html)

## Exercise — read-only inventory

### A. Set Region

PowerShell:
```powershell
$AWS_REGION = "us-east-2"
```

Bash:
```bash
AWS_REGION="us-east-2"
```

### B. List S3 buckets

Both shells:
```bash
aws s3api list-buckets --query "Buckets[].{Name:Name,Created:CreationDate}" --output table --no-cli-pager
```

For an authorised test bucket, inspect:

PowerShell:
```powershell
$BUCKET = "YOUR_TEST_BUCKET"
aws s3api get-bucket-versioning --bucket $BUCKET --no-cli-pager
aws s3api get-public-access-block --bucket $BUCKET --no-cli-pager
aws s3api get-bucket-encryption --bucket $BUCKET --no-cli-pager
aws s3api get-bucket-lifecycle-configuration --bucket $BUCKET --no-cli-pager
```

Bash:
```bash
BUCKET="YOUR_TEST_BUCKET"
aws s3api get-bucket-versioning --bucket "$BUCKET" --no-cli-pager
aws s3api get-public-access-block --bucket "$BUCKET" --no-cli-pager
aws s3api get-bucket-encryption --bucket "$BUCKET" --no-cli-pager
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET" --no-cli-pager
```

Missing explicit configuration may return an error; it does not alone prove a bucket is public or unencrypted. Assess effective access, account-level controls and default encryption separately.

### C. Inspect EBS

PowerShell and Bash:
```bash
aws ec2 describe-volumes --region "$AWS_REGION" --query "Volumes[].{Id:VolumeId,State:State,GiB:Size,Type:VolumeType,Encrypted:Encrypted,AZ:AvailabilityZone,AttachedTo:Attachments[].InstanceId}" --output table --no-cli-pager
aws ec2 describe-snapshots --region "$AWS_REGION" --owner-ids self --query "Snapshots[].{Id:SnapshotId,State:State,Volume:VolumeId,GiB:VolumeSize,Started:StartTime,Encrypted:Encrypted}" --output table --no-cli-pager
```

PowerShell uses `$AWS_REGION` instead of `"$AWS_REGION"`. Identify unattached volumes, volume types, encryption and available recovery points. Snapshots are incremental, but not automatically application-consistent.

### D. Inspect EFS

PowerShell:
```powershell
aws efs describe-file-systems --region $AWS_REGION --query "FileSystems[].{Id:FileSystemId,State:LifeCycleState,Bytes:SizeInBytes.Value,Encrypted:Encrypted,Performance:PerformanceMode,Throughput:ThroughputMode}" --output table --no-cli-pager
```

Bash:
```bash
aws efs describe-file-systems --region "$AWS_REGION" --query "FileSystems[].{Id:FileSystemId,State:LifeCycleState,Bytes:SizeInBytes.Value,Encrypted:Encrypted,Performance:PerformanceMode,Throughput:ThroughputMode}" --output table --no-cli-pager
```

For a filesystem you are authorised to inspect:

PowerShell:
```powershell
$EFS_ID = "fs-YOUR_TEST_ID"
aws efs describe-mount-targets --region $AWS_REGION --file-system-id $EFS_ID --query "MountTargets[].{AZ:AvailabilityZoneName,State:LifeCycleState,Subnet:SubnetId,IP:IpAddress}" --output table --no-cli-pager
```

Bash:
```bash
EFS_ID="fs-YOUR_TEST_ID"
aws efs describe-mount-targets --region "$AWS_REGION" --file-system-id "$EFS_ID" --query "MountTargets[].{AZ:AvailabilityZoneName,State:LifeCycleState,Subnet:SubnetId,IP:IpAddress}" --output table --no-cli-pager
```

## Selection quick reference

| Requirement | Service |
|---|---|
| Object repository, backups, data lake | S3 |
| EC2 boot/data block device | EBS |
| Shared POSIX filesystem across Linux hosts | EFS |
| Restore a deleted EBS data volume | Snapshot → new volume → validation |
| Recover overwritten S3 object | Versioning, if enabled and versions protected |

## Incident scenarios

1. **S3 artifact overwritten:** check versioning, access evidence and protection against deleting old versions; restore only through a controlled test.
2. **EC2 disk lost:** find a suitable EBS recovery point, restore to a new volume and validate OS/data consistency before reconnecting workloads.
3. **Two EC2 nodes need shared files:** consider EFS; verify mount targets, NFS security-group rules, filesystem policy and client permissions.
4. **Backups exist but recovery is slow:** review RTO/RPO, restore throughput, consistency and whether restore tests have been performed.

## Production / interview relevance

Explain storage selection using access semantics, latency, durability, recovery objectives, security and cost. Distinguish S3 object storage, EBS block storage and EFS shared filesystem. A backup that has never been restored is an unverified recovery plan.

## Self-check

1. Can an ordinary EBS volume be attached directly across AZs? **No; EBS volumes are AZ-scoped.**
2. Does an EBS snapshot guarantee database application consistency? **No.**
3. Does S3 versioning prevent every possible deletion? **No.**
4. Is EFS designed for shared filesystem access? **Yes.**
5. Is lifecycle expiration the same as a tested backup/recovery plan? **No.**

## Completion checkpoint

**Completion record (2026-12-21):** Learner completed the read-only inventory. No S3 buckets, EBS volumes, owned EBS snapshots or EFS file systems were present in `us-east-2`; therefore, individual bucket protection settings and EFS mount targets were not applicable. The learner correctly answered all five knowledge-check questions (5/5). No AWS resources were created or modified.

**Safety:** Read-only CLI inspection only. Never paste account-specific output, bucket names, ARNs or private configuration into public Git.
