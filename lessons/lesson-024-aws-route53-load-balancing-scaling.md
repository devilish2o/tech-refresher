# Lesson 024 — AWS application delivery: Route 53, load balancing and scaling

 > **Status:** Completed by learner confirmation (2026-12-21).
> **Duration:** 30 minutes
> **Domain:** AWS application delivery, resilience and operations
> **Assumptions:** AWS CLI v2; PowerShell 5.1+ on Windows; Bash on Linux. Read-only inspection only. No resources created or modified.

> <small>**Key terms (quick reference):** Route 53 (AWS DNS and traffic-routing service); DNS (Domain Name System); ELB (Elastic Load Balancing); ALB (Application Load Balancer, HTTP-aware distribution); NLB (Network Load Balancer, transport-level distribution); ASG (Auto Scaling Group, maintains EC2 capacity); TTL (Time To Live, DNS cache duration); TLS (Transport Layer Security).</small>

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

Trace a web request from DNS to a load balancer and application target, understand the different health-check layers, and inspect how an Auto Scaling Group (ASG) is attached to a target group. Identify likely failure points without provisioning billable infrastructure.

## Exact skills

- Route 53 alias records versus ordinary DNS records; weighted, latency and failover routing.
- Application Load Balancer (ALB, HTTP/HTTPS and Layer 7 routing) versus Network Load Balancer (NLB, Layer 4 TCP/UDP/TLS use cases).
- Listener → listener rule → target group → registered target.
- Target-group health checks versus EC2 status checks versus application-level health.
- ASG launch template, desired/min/max capacity, Availability Zones and target-group integration.
- DNS caching/TTL and why DNS failover is not instantaneous for every client.

## For Dummies 🧸

Follow what happens when someone opens your website:
1. DNS / Route 53 is the internet's address book. It helps a browser find the service's network address.
2. A load balancer is a traffic director. It receives requests and chooses a backend server.
3. A listener is the port/protocol where the load balancer accepts traffic, such as HTTPS on port 443.
4. A target group is the list of backend destinations, plus rules for checking whether they are healthy.
5. An EC2 instance is one virtual machine running the application.
6. An Auto Scaling Group maintains a desired number of instances and can replace unhealthy ones.

An ALB understands HTTP and can route by hostname or URL path. An NLB works lower in the network stack and handles connections such as TCP. AWS may consider a VM reachable while its application is broken: identify which health layer is failing before restarting servers.

## Timed plan

| Time | Task |
|---:|---|
| 0–5 min | Sketch request path and choose ALB/NLB |
| 5–12 min | Read-only inventory of load balancers and target groups |
| 12–18 min | Inspect target health and health-check settings |
| 18–23 min | Inspect ASGs and target-group attachment |
| 23–27 min | Diagnose two synthetic incidents |
| 27–30 min | Self-check and checkpoint |

## Official documentation

1. [ALB target-group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) — health-check settings, reason codes and fail-open behavior.
2. [Route 53 weighted routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-weighted.html) — traffic weights, record groups and health-check interactions.

## Practical exercise — read-only AWS inventory

First verify that the active identity and Region are appropriate. Use the same Region as your existing AWS lab; the sample uses `us-east-2`.

### 1. Set the Region

**PowerShell**
```powershell
$AWS_REGION = "us-east-2"
```

**Bash**
```bash
AWS_REGION="us-east-2"
```

### 2. List load balancers

**PowerShell**
```powershell
aws elbv2 describe-load-balancers --region $AWS_REGION --query "LoadBalancers[].{Name:LoadBalancerName,Type:Type,Scheme:Scheme,State:State.Code,VPC:VpcId,AZs:AvailabilityZones[].ZoneName,DNS:DNSName}" --output table --no-cli-pager
```

**Bash**
```bash
aws elbv2 describe-load-balancers --region "$AWS_REGION" --query "LoadBalancers[].{Name:LoadBalancerName,Type:Type,Scheme:Scheme,State:State.Code,VPC:VpcId,AZs:AvailabilityZones[].ZoneName,DNS:DNSName}" --output table --no-cli-pager
```

Expected: a table of ALB/NLB resources, or an empty result if none exist.

### 3. List target groups and health

**PowerShell**
```powershell
aws elbv2 describe-target-groups --region $AWS_REGION --query "TargetGroups[].{Name:TargetGroupName,Protocol:Protocol,Port:Port,Type:TargetType,HealthPath:HealthCheckPath,VPC:VpcId,ARN:TargetGroupArn}" --output table --no-cli-pager
```

**Bash**
```bash
aws elbv2 describe-target-groups --region "$AWS_REGION" --query "TargetGroups[].{Name:TargetGroupName,Protocol:Protocol,Port:Port,Type:TargetType,HealthPath:HealthCheckPath,VPC:VpcId,ARN:TargetGroupArn}" --output table --no-cli-pager
```

If you find a target group, copy its ARN locally (do not paste sensitive account identifiers into public notes) and inspect its target health:

**PowerShell**
```powershell
$TG_ARN = "arn:aws:elasticloadbalancing:REGION:ACCOUNT:targetgroup/NAME/ID"
aws elbv2 describe-target-health --region $AWS_REGION --target-group-arn $TG_ARN --query "TargetHealthDescriptions[].{Target:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason,Description:TargetHealth.Description}" --output table --no-cli-pager
```

**Bash**
```bash
TG_ARN="arn:aws:elasticloadbalancing:REGION:ACCOUNT:targetgroup/NAME/ID"
aws elbv2 describe-target-health --region "$AWS_REGION" --target-group-arn "$TG_ARN" --query "TargetHealthDescriptions[].{Target:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason,Description:TargetHealth.Description}" --output table --no-cli-pager
```

Replace the ARN placeholder only with a target group you are authorised to inspect. If no target group exists, review the output schema and complete the incident scenarios below as a simulation.

### 4. Inspect Auto Scaling Groups

**PowerShell**
```powershell
aws autoscaling describe-auto-scaling-groups --region $AWS_REGION --query "AutoScalingGroups[].{Name:AutoScalingGroupName,Desired:DesiredCapacity,Min:MinSize,Max:MaxSize,AZs:AvailabilityZones[].ZoneName,TargetGroups:TargetGroupARNs,HealthCheckType:HealthCheckType,Grace:HealthCheckGracePeriod}" --output json --no-cli-pager
```

**Bash**
```bash
aws autoscaling describe-auto-scaling-groups --region "$AWS_REGION" --query "AutoScalingGroups[].{Name:AutoScalingGroupName,Desired:DesiredCapacity,Min:MinSize,Max:MaxSize,AZs:AvailabilityZones[].ZoneName,TargetGroups:TargetGroupARNs,HealthCheckType:HealthCheckType,Grace:HealthCheckGracePeriod}" --output json --no-cli-pager
```

No changes are made. These calls may return empty arrays or AccessDenied; record that limitation and continue with the simulation.

## Architecture sketch

```text
Client
  |
  | DNS lookup
  v
Route 53 record / alias
  |
  v
ALB listener (HTTPS :443)
  | listener rule: host/path
  v
Target group (HTTP :8080, health path /ready)
  |
  +---- EC2 target in AZ-a
  +---- EC2 target in AZ-b
           ^
           |
     Auto Scaling Group
     launch template + desired/min/max
```

ALB is generally the fit for HTTP routing by host/path, redirects and HTTP-aware features. NLB fits connection-level delivery, high throughput, static IP requirements and protocols not handled by ALB. Selection still depends on requirements and cost.

## Troubleshooting scenarios

**Scenario A: ALB returns 503; target group has zero healthy targets.**
Check target registration, enabled AZs, health-check protocol/port/path, response matcher, app listener binding, target security-group ingress from the ALB security group, startup time and target health reason. If every registered target is unhealthy, ALB can fail open and route to all targets anyway—do not treat health status as a guaranteed traffic-blocking safety boundary.

**Scenario B: EC2 instance is healthy but target is unhealthy.**
EC2 status checks validate infrastructure/instance reachability, not the application's target-group endpoint. Verify process state, port, path, app response, network rules and health-check timeout/matcher.

**Scenario C: ASG replaces instances repeatedly.**
Inspect ASG activity history, launch-template version, bootstrap/user-data logs, instance health-check type, ELB target health and health-check grace period. If ELB health checks are enabled for the ASG, failing load-balancer checks can cause replacement. Avoid merely increasing grace period without finding why readiness is late or failing.

## Quick self-check

1. ALB is primarily Layer 7; NLB is primarily Layer 4.
2. A Route 53 alias to an ALB can use Evaluate Target Health; ELB target health is not the same as a separately created Route 53 endpoint health check.
3. EC2 status `ok` does not prove an application is ready to receive traffic.
4. A target group's health check path and success matcher must match the application's actual readiness behavior.
5. ASG desired capacity and load-balancer target health are separate concepts; their integration can influence replacement behavior.

## Production / interview relevance

For a senior engineer, explain the full request path and the health signals at each hop. In an incident, correlate DNS resolution, listener/rule selection, target registration and target health, EC2/ASG events, application logs and network controls. Don't jump to scaling or instance replacement before identifying which layer is failing.

## Completion checkpoint

**Completion record (2026-12-21):** Learner reports completion. Live inventory returned no load balancers, target groups or Auto Scaling Groups in `us-east-2`. No AWS resources were created or modified. Because the account contained no application-delivery resources, live target-health and scaling-event operations could not be practised; these must be taught with a realistic simulation in a future lesson.



- [ ] Drawn the Route 53 → load balancer → target group → application path.
- [ ] Run read-only load balancer and target-group inventory, or recorded that no resources/permissions were available.
- [ ] Inspected target health and ASG integration, or completed the simulation.
- [ ] Diagnosed scenarios A–C.
- [ ] Completed the self-check and noted one operational pitfall.

No AWS resources were created or modified by this lesson.
