# Lesson 018 — AWS VPC networking: trace a packet through the VPC

**Domain:** AWS networking / infrastructure operations  
**Duration:** 30 minutes  
**Status:** Delivered 2026-11-29; completion checkpoint pending  
**Version assumptions:** AWS VPC current model; AWS CLI v2. Commands use the standard EC2 API and are equivalent in Windows PowerShell 5.1+ and Linux Bash.

> <small>**Key terms (quick reference):** VPC (Virtual Private Cloud, isolated AWS network); CIDR (Classless Inter-Domain Routing, IP-range notation); subnet (address range inside VPC); AZ (Availability Zone); IGW (Internet Gateway); NAT (Network Address Translation); SG (Security Group, stateful resource firewall); NACL (Network Access Control List, stateless subnet firewall); route table (traffic next-hop rules).</small>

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

Trace the network path for a hypothetical workload in an existing VPC. Practise reading VPC CIDRs, subnet placement, route-table associations, Internet Gateway/NAT targets, security-group rules and network ACLs. By the end, explain why a subnet is public, private or isolated, and identify which layer could block a connection.

**Safety:** This is read-only inspection plus a paper design. It creates, modifies and deletes no AWS resources. Use a learning account/profile only. No NAT Gateway, EC2 instance, VPC Flow Log, Reachability Analyzer analysis or other paid resource is created.

## 30-minute plan

| Time | Activity |
|---|---|
| 0–5 min | Refresh the VPC packet path and subnet types |
| 5–10 min | Confirm account/Region and inspect VPCs/subnets |
| 10–18 min | Inspect route tables and gateway targets |
| 18–24 min | Inspect security groups and network ACLs |
| 24–28 min | Sketch a two-AZ design and trace one flow |
| 28–30 min | Self-check and record the checkpoint |

## Official documentation

1. [AWS VPC — Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html) — route-table associations, main route table and route selection.
2. [AWS VPC — Compare security groups and network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html#VPC_Security) — stateful versus stateless filtering and control layers.


## 1. The packet path — the operational model

For a typical IPv4 flow from an internet client to an EC2 network interface, reason in this order:

1. **Addressing and subnet:** Is the destination address in the VPC/subnet you expect? Which Availability Zone contains the subnet?
2. **Route table:** Which route table is associated with the subnet? An explicit subnet association wins; otherwise the subnet uses the VPC's main route table.
3. **Route selection:** AWS uses the most specific matching destination (longest-prefix match). A more-specific route can beat `0.0.0.0/0`.
4. **Gateway/target:** Is the relevant Internet Gateway attached? Does the route target exist and show an active state? For outbound IPv4 from a private subnet, is there a route to a NAT Gateway or another intended egress path?
5. **Network ACL:** The subnet's NACL evaluates inbound and outbound traffic. It is stateless, ordered by ascending rule number, and supports allow and deny.
6. **Security group:** The network interface's security groups evaluate allow rules. They are stateful; return traffic for an allowed connection is automatically permitted.
7. **Host/application:** The OS firewall, listener address/port, process health, TLS and application configuration can still reject the connection.

Do not collapse these into “the subnet is public, therefore the instance is reachable.” A public subnet has a route to an attached Internet Gateway, but an internet-reachable IPv4 instance also needs a public IPv4 address or Elastic IP and permissive-enough NACL, security-group, host and application configuration.

### Subnet classifications

| Type | Typical IPv4 route | Meaning |
|---|---|---|
| Public | `0.0.0.0/0 → igw-...` | Direct route to an attached Internet Gateway |
| Private with egress | `0.0.0.0/0 → nat-...` | No direct IGW route; outbound internet can use NAT |
| Isolated | VPC local route only | No route to destinations outside the VPC |
| VPN/transit-connected | Route to VGW/TGW/VPN target | Private connectivity to another network |

For IPv6, inspect IPv6 routes separately: `::/0` to an Internet Gateway is not the same as an egress-only Internet Gateway route. IPv4 and IPv6 are separate route families.

### Security Group versus NACL

| Property | Security Group | Network ACL |
|---|---|---|
| Applied at | Network interface/resource | Subnet |
| Rules | Allow only | Allow and deny |
| Evaluation | All applicable rules are considered | Lowest rule number first; first match wins |
| State | Stateful | Stateless |
| Return traffic | Automatically allowed for tracked flows | Must be allowed in the opposite direction |

Use security groups as the primary workload-level control. NACLs are a coarse subnet-level guardrail or additional defence layer. A restrictive NACL can break return traffic even when the security group is correct.

## 2. Read-only AWS inventory (PowerShell and Bash)

**Prerequisites:** AWS CLI v2 and an already authenticated learning-account profile. The inspection calls require suitable `ec2:Describe...` permissions. They do not provision resources. Choose the Region used in Lesson 016; the examples use `us-east-1`. Change that Region consistently if your VPC is elsewhere.

First confirm which account and Region you are about to inspect.

### Windows — PowerShell 5.1+

~~~powershell
aws --version
aws sts get-caller-identity --no-cli-pager
aws ec2 describe-vpcs --region us-east-1 --query 'Vpcs[].{VpcId:VpcId,CIDR:CidrBlock,Default:IsDefault,State:State}' --output table --no-cli-pager
~~~

### Linux — Bash

~~~bash
aws --version
aws sts get-caller-identity --no-cli-pager
aws ec2 describe-vpcs --region us-east-1 --query 'Vpcs[].{VpcId:VpcId,CIDR:CidrBlock,Default:IsDefault,State:State}' --output table --no-cli-pager
~~~

If you use a named AWS CLI profile, either set it for this shell or add `--profile YOUR_PROFILE` to each command. Do not paste credentials into a command or script. If the selected Region has no VPCs, check the Region selection; do not create one for this exercise.

### Inspect subnets

Run the equivalent block for your platform:

**PowerShell**
~~~powershell
aws ec2 describe-subnets --region us-east-1 --query 'Subnets[].{SubnetId:SubnetId,VpcId:VpcId,CIDR:CidrBlock,AZ:AvailabilityZone,AutoPublicIPv4:MapPublicIpOnLaunch,State:State}' --output table --no-cli-pager
~~~

**Bash**
~~~bash
aws ec2 describe-subnets --region us-east-1 --query 'Subnets[].{SubnetId:SubnetId,VpcId:VpcId,CIDR:CidrBlock,AZ:AvailabilityZone,AutoPublicIPv4:MapPublicIpOnLaunch,State:State}' --output table --no-cli-pager
~~~

Record the VPC ID, subnet CIDRs and AZs. `MapPublicIpOnLaunch` is only an address-assignment setting; it does not, by itself, make a subnet public.

### Inspect route tables and gateways

**PowerShell**
~~~powershell
aws ec2 describe-route-tables --region us-east-1 --query 'RouteTables[].{RouteTableId:RouteTableId,VpcId:VpcId,Associations:Associations,Routes:Routes}' --output json --no-cli-pager
aws ec2 describe-internet-gateways --region us-east-1 --query 'InternetGateways[].{InternetGatewayId:InternetGatewayId,Attachments:Attachments}' --output json --no-cli-pager
aws ec2 describe-nat-gateways --region us-east-1 --query 'NatGateways[].{NatGatewayId:NatGatewayId,VpcId:VpcId,SubnetId:SubnetId,State:State}' --output table --no-cli-pager
~~~

**Bash**
~~~bash
aws ec2 describe-route-tables --region us-east-1 --query 'RouteTables[].{RouteTableId:RouteTableId,VpcId:VpcId,Associations:Associations,Routes:Routes}' --output json --no-cli-pager
aws ec2 describe-internet-gateways --region us-east-1 --query 'InternetGateways[].{InternetGatewayId:InternetGatewayId,Attachments:Attachments}' --output json --no-cli-pager
aws ec2 describe-nat-gateways --region us-east-1 --query 'NatGateways[].{NatGatewayId:NatGatewayId,VpcId:VpcId,SubnetId:SubnetId,State:State}' --output table --no-cli-pager
~~~

Correlate each subnet with its explicit route-table association. If it has no explicit subnet association in the route table output, find the route table whose association has `Main: true` for that VPC. Inspect each route's destination, target and state. A `blackhole` route is not a working path.

### Inspect workload and subnet filtering

**PowerShell**
~~~powershell
aws ec2 describe-security-groups --region us-east-1 --query 'SecurityGroups[].{GroupId:GroupId,Name:GroupName,VpcId:VpcId,Ingress:IpPermissions,Egress:IpPermissionsEgress}' --output json --no-cli-pager
aws ec2 describe-network-acls --region us-east-1 --query 'NetworkAcls[].{NetworkAclId:NetworkAclId,VpcId:VpcId,Associations:Associations,Entries:Entries}' --output json --no-cli-pager
~~~

**Bash**
~~~bash
aws ec2 describe-security-groups --region us-east-1 --query 'SecurityGroups[].{GroupId:GroupId,Name:GroupName,VpcId:VpcId,Ingress:IpPermissions,Egress:IpPermissionsEgress}' --output json --no-cli-pager
aws ec2 describe-network-acls --region us-east-1 --query 'NetworkAcls[].{NetworkAclId:NetworkAclId,VpcId:VpcId,Associations:Associations,Entries:Entries}' --output json --no-cli-pager
~~~

For the chosen subnet, identify its associated NACL and inspect the inbound and outbound entries. For a chosen workload, inspect the security groups attached to its network interface or instance if you have read access. Do not infer the workload's groups from a subnet: security groups attach to network interfaces/resources, not subnets.

**Expected outcome:** You should be able to produce a small inventory containing one VPC CIDR, its subnets/AZs, each subnet's effective route table, the default-route target (if any), and the relevant SG/NACL controls. Counts and IDs are account-specific; an empty result is not a failure if the Region has no matching resources.

## 3. Design exercise — two Availability Zones, no deployment

On paper, sketch this example VPC. These are documentation-only CIDRs; do not create anything.

- VPC: `10.40.0.0/16`
- AZ-a: public `10.40.0.0/24`, private application `10.40.10.0/24`, isolated database `10.40.20.0/24`
- AZ-b: public `10.40.1.0/24`, private application `10.40.11.0/24`, isolated database `10.40.21.0/24`

Draw and label:

- Public route tables: local route plus `0.0.0.0/0 → IGW`.
- Private application route tables: local route plus a default route to the intended NAT egress path, or explicitly designed VPC endpoints where appropriate.
- Database route tables: local route only unless a specific private dependency requires another route.
- Application security group: allow the application port only from the load-balancer security group, not from `0.0.0.0/0`.
- Database security group: allow the database port only from the application security group.
- NACLs: retain a clear, deliberate rule set; remember that stateless return traffic and ephemeral ports matter.

For resilient outbound internet access, a common design uses a NAT Gateway per AZ and routes each private subnet through its same-AZ NAT Gateway. This has cost implications. A single shared NAT Gateway may reduce hourly cost but introduces an AZ dependency and cross-AZ data path. VPC endpoints can avoid NAT for supported AWS service traffic. Do not create any of these resources in this lesson.

## 4. Trace one flow

Trace an HTTPS request from an internet client to an application target in a public subnet:

- Does the subnet's effective route table have an active `0.0.0.0/0 → igw-...` route?
- Is that Internet Gateway attached to the same VPC?
- Does the target have a public IPv4 address or Elastic IP?
- Does the NACL allow inbound TCP/443 and the required return traffic outbound?
- Does the target's security group allow inbound TCP/443 from the intended client range or, preferably for an ALB target, from the ALB security group?
- Is the application actually listening on the expected interface and port?

Then trace an application instance in a private subnet initiating an outbound HTTPS request. The private subnet's route should use the intended NAT egress path (or another designed egress mechanism); the NAT Gateway itself must be in a public subnet with a working IGW route. NAT provides outbound initiation, not unsolicited inbound reachability.

## 5. Quick self-check

1. What makes a subnet public: `MapPublicIpOnLaunch=true`, or a route to an attached Internet Gateway?
2. A route table contains both `0.0.0.0/0 → igw-...` and `10.40.20.0/24 → tgw-...`. Which route wins for `10.40.20.15`, and why?
3. Why can an inbound NACL rule allow TCP/443 while the connection still fails on the response path?
4. Where are security groups attached, and are they stateful or stateless?
5. Does a private subnet with a NAT Gateway route become publicly reachable from the internet?

**Answers:** (1) The route to the attached IGW defines the subnet as public; public address assignment is a separate requirement for direct IPv4 reachability. (2) The /24 Transit Gateway route wins because it is more specific. (3) NACLs are stateless, so the return direction needs its own matching allow. (4) Security groups are associated with network interfaces/resources and are stateful. (5) No; NAT supports outbound initiation, not unsolicited inbound access.

## Production and interview relevance

This is the foundation for diagnosing timeouts between load balancers, application tiers, databases, on-premises networks and AWS services. In an interview, describe the path in layers: **subnet association → longest-prefix route → gateway/target → NACL → security group → host/application**. For an intermittent or one-way failure, explicitly consider stateless NACL return traffic, asymmetric routing, DNS and IPv4/IPv6 differences.

## Completion checkpoint

Report **“Lesson 018 completed”** when you have:

- Confirmed the account and Region before inspection.
- Identified one VPC, its subnet CIDRs/AZs and each subnet's effective route table, or recorded that the selected Region had no VPCs.
- Identified the relevant IGW/NAT route targets and one SG/NACL control.
- Sketched the two-AZ design and correctly traced the HTTPS flow.
- Answered the five self-check questions.

Do not report resources as inspected if the API calls were unavailable. No AWS resources should have been created or changed.

## For Dummies 🧸

Think of a VPC as a private office building:

- **VPC CIDR:** the building's address range.
- **Subnet:** a floor or department.
- **Route table:** the signs telling packets which exit to use.
- **Internet Gateway:** the building's direct street entrance.
- **NAT Gateway:** a receptionist who can send parcels out for an internal team, but does not let strangers walk straight in.
- **Security Group:** the door rules for one room.
- **Network ACL:** the checkpoint at the floor entrance. It checks both directions separately.
