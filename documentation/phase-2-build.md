# Phase 2: Build in the AWS Console

Phase 1 was the design ([phase-1-architecture-design.md](phase-1-architecture-design.md), [architecture.png](../architecture.png)). Phase 2 builds that design by hand in the AWS web console, so I understand every piece before automating it with Terraform in Phase 3.

- **Region:** ca-central-1 (Canada Central), two Availability Zones (1a, 1b)
- **Tag on everything:** `Project=anycompany-three-tier`
- **Account:** AWS free plan (credit-based). No paid upgrade.
- **Build dates:** foundation on Dec 7, 2026. Compute, database and tests on Dec 9, 2026 (about 3 hours), then everything billable was torn down.

> Account IDs and email addresses are blacked out in all screenshots.

## Architecture in one paragraph

Internet traffic hits an Application Load Balancer in the public subnets. The ALB forwards to EC2 instances in an Auto Scaling group in private app subnets. The instances reach the internet for updates through a NAT Gateway in each AZ, and reach a MySQL database in isolated private DB subnets. Security groups chain together: internet to ALB, ALB to app, app to DB.

## 1. Network foundation

### 1.1 VPC
`anycompany-vpc`, CIDR `10.0.0.0/16`, DNS hostnames enabled.

![VPC details](../screenshots/01-vpc-details.png)

### 1.2 Subnets
Six subnets, two per tier, one per AZ.

| Tier | AZ 1a | AZ 1b |
|---|---|---|
| Public | public-a | public-b |
| App (private) | app-a | app-b |
| DB (private) | db-a | db-b |

![Subnet names](../screenshots/02-subnets-names.png)
![Subnet CIDRs](../screenshots/03-subnets-cidrs.png)
![Subnet AZs and route tables](../screenshots/04-subnets-az-routes.png)

### 1.3 Internet Gateway and public route table
An Internet Gateway is attached to the VPC. `public-rt` sends `0.0.0.0/0` to it and is associated with both public subnets only.

![Internet gateway](../screenshots/05-internet-gateway.png)
![Public route table](../screenshots/06-public-rt-associated.png)
![Public routes](../screenshots/07-public-rt-routes.png)
![Public associations](../screenshots/08-public-rt-associations.png)
![Resource map, public (left)](../screenshots/09-resource-map-public-left.png)
![Resource map, public (right)](../screenshots/10-resource-map-public-right.png)

### 1.4 Security groups
Rules reference other security groups instead of IP ranges, so only the intended tier can talk to the next one.

| SG | Inbound |
|---|---|
| `alb-sg` | HTTP 80 from `0.0.0.0/0` |
| `app-sg` | HTTP 80 from `alb-sg` only |
| `db-sg` | MySQL 3306 from `app-sg` only |

![ALB SG created](../screenshots/11-alb-sg-created.png)
![ALB SG inbound](../screenshots/12-alb-sg-inbound.png)
![App SG created](../screenshots/13-app-sg-created.png)
![App SG inbound](../screenshots/14-app-sg-inbound.png)
![DB SG](../screenshots/15-db-sg.png)
![Security group list](../screenshots/16-sg-list.png)
![Security group descriptions](../screenshots/17-sg-descriptions.png)

### 1.5 Private route tables
One route table per app subnet (so each AZ can have its own NAT Gateway) and one for the DB subnets with **no internet route at all**.

![Private RT A](../screenshots/18-private-rt-a-created.png)
![Private RT A associated](../screenshots/19-private-rt-a-associated.png)
![Private RT B associated](../screenshots/20-private-rt-b-associated.png)
![DB RT associated](../screenshots/21-db-rt-associated.png)
![Route tables list](../screenshots/22-route-tables-list.png)
![Resource map, final (left)](../screenshots/23-resource-map-final-left.png)
![Resource map, final (right)](../screenshots/24-resource-map-final-right.png)

## 2. NAT Gateways and private routes
One NAT Gateway per AZ, each in its public subnet with its own Elastic IP. Each private app route table sends `0.0.0.0/0` to the NAT Gateway in the same AZ, so losing one AZ does not cut off the other.

![NAT gateways](../screenshots/25-nat-gateways.png)
![NAT A details](../screenshots/25b-nat-a-details.png)
![NAT B details](../screenshots/25c-nat-b-details.png)
![Private RT A NAT route](../screenshots/26-private-rt-a-nat-route.png)
![Private RT B NAT route](../screenshots/27-private-rt-b-nat-route.png)
![Resource map with NAT (left)](../screenshots/28-resource-map-nat-left.png)
![Resource map with NAT (right)](../screenshots/28b-resource-map-nat-right.png)

## 3. Database (RDS MySQL)
A DB subnet group (`anycompany-db-subnet-group`) spans db-a and db-b. The instance is MySQL Community 8.4, `db.t4g.micro`, in the custom VPC, with `db-sg` attached, no public access, and an initial database `appdb`.

**Free-plan constraint:** the Production and Dev/Test templates and the Multi-AZ option were greyed out, and Easy create ignores the custom VPC. I used Full configuration with the Free tier template, which forces **Single-AZ** (placed in 1a). Because the subnet group already spans both AZs, converting to Multi-AZ later on a paid plan is a single Modify.

![RDS create, free tier](../screenshots/30-rds-create-free-tier.png)
![Multi-AZ unavailable](../screenshots/30b-rds-single-az-only.png)
![RDS creating](../screenshots/30c-rds-creating.png)
![RDS available](../screenshots/46-rds-available.png)

## 4. Compute

### 4.1 IAM role for SSM
`anycompany-ec2-ssm-role` with `AmazonSSMManagedInstanceCore`. This lets me open a shell through Session Manager, so there are **no SSH keys and no port 22**.

![IAM role](../screenshots/31-iam-role-ssm.png)

### 4.2 Launch template
Amazon Linux 2023, `t3.micro`, `app-sg`, the SSM instance profile, **IMDSv2 required**, and a user-data script that starts a web server showing the instance ID and AZ.

![Launch template](../screenshots/32-launch-template.png)
![Instance profile](../screenshots/33-launch-template-iam-profile.png)
![IMDSv2 and user data](../screenshots/33b-launch-template-imdsv2-user-data.png)

### 4.3 Target group and ALB
Target group `anycompany-app-tg` (HTTP 80, health check on `/`). Internet-facing ALB `anycompany-alb` across both public subnets with `alb-sg`, listener HTTP 80 forwarding to the target group. Stickiness is off so I can see load balancing across AZs.

![Target group](../screenshots/34-target-group.png)
![ALB active](../screenshots/35-alb-active.png)

### 4.4 Auto Scaling group
`anycompany-app-asg` in app-a and app-b: min 2, desired 2, max 4. ELB health checks, CPU target-tracking policy at 50%.

![ASG capacity](../screenshots/36-asg-capacity.png)
![ASG network](../screenshots/36b-asg-network.png)
![ASG instances healthy](../screenshots/37-asg-instances-healthy.png)
![Targets healthy](../screenshots/38-targets-healthy.png)

## 5. Tests

**Load balancing across AZs.** Refreshing the ALB DNS name alternates between instances in 1a and 1b.

![Website in 1a](../screenshots/39-website-az-1a.png)
![Website in 1b](../screenshots/40-website-az-1b.png)

**Self-healing.** I terminated the instance in 1b. The ASG detected it, launched a replacement, and the target group returned to two healthy targets.

![ASG activity](../screenshots/41-asg-self-healing-activity.png)
![Targets after replacement](../screenshots/44-targets-after-replacement.png)
![ALB resource map](../screenshots/45-alb-resource-map.png)

**App to database.** From an app instance (via Session Manager) I connected with the MySQL client and ran `SHOW DATABASES;`, which listed `appdb` on server version 8.4.11. This confirms the app tier reaches the isolated DB tier through the security group chain.

![DB connection](../screenshots/42-app-to-db-connection.png)

## 6. Monitoring (CloudWatch and SNS)
SNS topic `anycompany-alerts` with a confirmed email subscription. Two alarms:
- `anycompany-unhealthy-hosts`: `UnHealthyHostCount >= 1` on the target group
- `anycompany-db-cpu-high`: RDS CPU above 80%

![Alarms](../screenshots/43-cloudwatch-alarms.png)
![Unhealthy host graph](../screenshots/43b-unhealthy-host-alarm-graph.png)
![SNS subscription confirmed](../screenshots/43c-sns-subscription-confirmed.png)

## Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| MySQL on RDS, not Aurora | Simple, cheap, fits the free plan | Aurora scales and fails over faster |
| One NAT Gateway per AZ | No cross-AZ dependency | Two NATs cost about double |
| SG-to-SG rules | Only the previous tier can connect | Slightly more setup than CIDRs |
| DB route table without internet route | DB can never reach or be reached from the internet | Needs VPC endpoints for AWS APIs later |
| IMDSv2 required | Blocks SSRF-style credential theft | Old tools may need updating |
| SSM instead of SSH | No keys, no open port, auditable | Needs the IAM role and outbound path |
| Single-AZ RDS | Free plan blocks Multi-AZ | No DB failover in this build |
| Self-managed DB password | Quick to build | Phase 3 moves it to Secrets Manager |
| Stickiness off | Shows real load balancing | Stateful apps would need sticky sessions or shared session storage |
| CPU target tracking at 50% | Scales without hand-tuned thresholds | Not tuned to real traffic |

## Lessons learned
- The free plan blocks RDS Multi-AZ and the Production template. Check plan limits before designing.
- RDS Easy create uses the default VPC. Use Full configuration for a custom VPC.
- The `mariadb105` client does not accept `--ssl-mode`. Remove it from the command the console suggests.
- Tags set in a launch template's resource tags did not always reach instances, so my instances had no Name tag. Cosmetic, but Terraform will set it explicitly.
- Creating an SNS subscription from inside the topic page avoids the "TopicArn" error.

## Cost and teardown
Running cost was roughly $0.20 to $0.25 per hour, mostly the two NAT Gateways, the ALB and RDS. The whole session ran under 3 hours and drew on free-plan credits, not cash.

Teardown order: ASG, ALB, target group, RDS (no final snapshot), NAT Gateways, release Elastic IPs, remove blackhole routes, then alarms, SNS topic, launch template, IAM role and DB subnet group. I kept the VPC, subnets, route tables, Internet Gateway and security groups because they are free.

## Next: Phase 3
Rebuild the same stack with Terraform, then add HTTPS with ACM, Secrets Manager for the DB credentials, VPC endpoints, Multi-AZ RDS (if on a paid plan) and a CloudWatch dashboard.
