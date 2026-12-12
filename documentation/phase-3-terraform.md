# Phase 3: Terraform, HTTPS and Secrets Manager

Phase 2 built the architecture by hand in the console ([phase-2-build.md](phase-2-build.md)). Phase 3 rebuilds the same three-tier design as code with Terraform, then adds what the console build did not have: HTTPS with an ACM certificate, an HTTP-to-HTTPS redirect, and database credentials managed by Secrets Manager.

- **Region:** ca-central-1 (Canada Central), two Availability Zones (1a, 1b)
- **Tool:** Terraform v1.17.3, AWS provider 6.x, run from AWS CloudShell
- **Tag on everything:** `Project=anycompany-three-tier` (set once with `default_tags`)
- **Account:** AWS free plan (credit-based). No paid upgrade.
- **Test runs:** Dec 11 (core stack) and Dec 12, 2026 (HTTPS), each destroyed right after testing.
- **Code:** [`terraform/`](../terraform/)

> Account IDs and email addresses are blacked out in all screenshots.

## What changed from Phase 2

| Area | Phase 2 (console) | Phase 3 (Terraform) |
|---|---|---|
| How it was built | Clicked through the console | 7 `.tf` files, `terraform apply` |
| Rebuild | Manual and slow to repeat | One command, same result every time |
| DB password | Self-managed | RDS-managed secret in Secrets Manager, never in code |
| Traffic | HTTP only | HTTPS with ACM certificate, HTTP redirects to HTTPS |
| S3 access | Through NAT | Free S3 gateway endpoint |
| Naming | `anycompany-*` | `anycompany-tf-*`, so both builds can exist side by side |

The Terraform build uses a second VPC (`10.1.0.0/16`) so it never touches the Phase 2 resources.

## 1. Code layout

| File | What it defines |
|---|---|
| `providers.tf` | Terraform and provider versions, region, default tags |
| `network.tf` | VPC, 6 subnets, internet gateway, 2 NAT gateways with Elastic IPs, route tables (22 resources) |
| `security.tf` | `alb-sg`, `app-sg`, `db-sg` and their SG-to-SG rules (8 resources) |
| `compute.tf` | IAM role and instance profile (SSM), launch template, target group, ALB, HTTP listener, Auto Scaling group with CPU target tracking (9 resources) |
| `database.tf` | DB subnet group, RDS MySQL with a managed secret (2 resources) |
| `monitoring.tf` | SNS topic and email subscription, 2 CloudWatch alarms, S3 gateway endpoint (5 resources) |
| `https.tf` | Certificate lookup, port 443 rule, HTTPS listener (2 resources plus a data source) |
| `userdata.sh` | Small web page that shows the instance ID and Availability Zone |

The build grew in steps: network (22 resources), then security (30), compute (39), database (41), monitoring (46). Running `plan` after each step meant every error was small. HTTPS added 2 more, for 48 in total.

![First apply: 46 resources](../screenshots/phase-3/phase3-01-first-apply-46.jpg)

`terraform.tfvars` holds the alert email address and is in `.gitignore`, together with state files, so nothing personal reaches GitHub.

## 2. Network

Same design as Phase 2, now in code. Six subnets, two per tier:

| Tier | AZ 1a | AZ 1b |
|---|---|---|
| Public | 10.1.1.0/24 | 10.1.2.0/24 |
| App (private) | 10.1.11.0/24 | 10.1.12.0/24 |
| DB (private) | 10.1.21.0/24 | 10.1.22.0/24 |

The subnet CIDRs come from `cidrsubnet()` instead of being typed by hand. Only the public subnets auto-assign public IPs.

![VPC](../screenshots/phase-3/phase3-02-vpc.jpg)
![Subnets](../screenshots/phase-3/phase3-03-subnets.jpg)

Each private app subnet routes `0.0.0.0/0` to the NAT gateway in its own AZ, and the public subnets route to the internet gateway. The DB subnets share their own route table with no internet route.

![Private route table through NAT](../screenshots/phase-3/phase3-04-private-route-table-nat.jpg)
![Public route table through the internet gateway](../screenshots/phase-3/phase3-05-public-route-table-igw.jpg)

An S3 **gateway endpoint** is attached to both private route tables. It is free and keeps S3 traffic (package repositories, for example) off the NAT gateways.

![S3 gateway endpoint](../screenshots/phase-3/phase3-06-s3-gateway-endpoint.jpg)

### Security groups
Rules reference other security groups, not IP ranges. `db-sg` has no outbound rules at all.

| SG | Inbound |
|---|---|
| `alb-sg` | HTTP 80 and HTTPS 443 from `0.0.0.0/0` |
| `app-sg` | HTTP 80 from `alb-sg` only |
| `db-sg` | MySQL 3306 from `app-sg` only |

![Security groups](../screenshots/phase-3/phase3-07-security-groups.jpg)

## 3. Compute and tests

Instances come from a launch template: Amazon Linux 2023 (AMI looked up from the public SSM parameter, so it is never hard-coded), `t3.micro`, IMDSv2 required, and an instance profile for Session Manager, so there is no SSH and no open port 22. The Auto Scaling group keeps 2 instances (min 2, max 4), uses ELB health checks and scales on CPU at 50%.

**Load balancing.** Refreshing the load balancer address alternated between an instance in 1a and one in 1b. This run was before HTTPS was added, so the browser shows "Not secure".

![Served from AZ 1a](../screenshots/phase-3/phase3-08-app-http-az-a.jpg)
![Served from AZ 1b](../screenshots/phase-3/phase3-09-app-http-az-b.jpg)

**Healthy group.** Two instances, one per AZ, both `InService` and `Healthy`.

![Auto Scaling group healthy](../screenshots/phase-3/phase3-10-asg-two-healthy.jpg)

**Self-healing.** I terminated one instance. The Auto Scaling group recorded the termination, launched a replacement, and the group returned to two `InService`, `Healthy` instances, one per AZ, with no action from me.

![Terminate one instance](../screenshots/phase-3/phase3-11-self-healing-terminate.jpg)
![Replacement is in service](../screenshots/phase-3/phase3-12-self-healing-replaced.jpg)

## 4. Database and Secrets Manager

RDS MySQL 8.4 on `db.t4g.micro`, in the DB subnets, **not publicly accessible**, Single-AZ (the free plan blocks Multi-AZ).

![RDS: private, Single-AZ](../screenshots/phase-3/phase3-13-rds-private-single-az.jpg)

The database uses `manage_master_user_password = true`. RDS creates the master password itself, stores it in Secrets Manager and can rotate it. The password never appears in my Terraform code, in the state file, in a variable or in this repo. Terraform only outputs the secret's ARN. The screenshot shows the secret is `active` and both instances are reachable through Session Manager.

![Managed secret is active, SSM instances online](../screenshots/phase-3/phase3-14-rds-managed-secret-ssm.jpg)
![The secret in Secrets Manager](../screenshots/phase-3/phase3-28-secrets-manager-secret.jpg)

I did not open the secret value. An application would read it at runtime through an IAM role with `secretsmanager:GetSecretValue` on that one ARN.

## 5. Monitoring

An SNS topic with a confirmed email subscription and two alarms: unhealthy hosts on the target group and database CPU. Both read `OK`. A test message published to the topic arrived in my inbox, so the alert path works end to end.

![Alarms and SNS topic](../screenshots/phase-3/phase3-15-alarms-and-sns-topic.jpg)
![Subscription and test publish](../screenshots/phase-3/phase3-16-sns-subscription-publish.jpg)
![Subscription confirmed](../screenshots/phase-3/phase3-18-sns-subscription-confirmed.jpg)
![Test email received](../screenshots/phase-3/phase3-17-sns-test-email.jpg)

## 6. HTTPS with ACM

### The plan
1. Get a public certificate from ACM (it must be in the same region as the load balancer).
2. Prove I control the domain with a DNS validation record.
3. Allow port 443 on `alb-sg`.
4. Add an HTTPS listener with the certificate.
5. Change the port 80 listener from "forward" to a permanent redirect to HTTPS.

`https.tf` looks the certificate up with a `data` source (newest `ISSUED` certificate for the domain), so Terraform fails early if the certificate is not ready instead of building a broken listener.

### DNS: ACLClouds, not Route 53
I did not buy a domain. I used a free subdomain from ACLClouds, so DNS for `anycompany.aclclouds.online` is hosted at ACLClouds and **not** in Route 53. Route 53 is what I would use in production, because an alias record follows the load balancer automatically. Here, the load balancer address changes on every rebuild, so I add the CNAME by hand each time.

### Troubleshooting the validation
I requested the certificate and added ACM's validation CNAME at ACLClouds. After a long wait it was still `PENDING_VALIDATION`. I compared the value ACM expected with what public DNS actually returned:

```
_d88ba9309eb9ef7b03050e99a229f971.wzccmgtwzk.acm-validations.aws.   (ACM wants)
_d88ba9309eb9ef7b03050e99a229f971.wzcemgtwzk.acm-validations.aws.   (DNS had)
```

One letter was wrong (`c` typed as `e`) when I copied the value. I corrected the record, the check printed `MATCH`, and the certificate went to `ISSUED`.

![Certificate request and validation record](../screenshots/phase-3/phase3-19-acm-request-validation-record.jpg)
![MISMATCH, then MATCH, then ISSUED](../screenshots/phase-3/phase3-20-acm-mismatch-match-issued.jpg)

### The apex problem
A CNAME is not allowed on the zone's main name, and the load balancer can only be reached by a CNAME. So the site is served at **`www.anycompany.aclclouds.online`**, and the first certificate (main name only) would not match that name. I requested a second certificate for the main name plus `*.anycompany.aclclouds.online`. Because it validates through the same DNS record, it was issued without any new DNS work. The data source picks the newest issued one.

### Apply and tests
The apply added the 48 resources, then I added the `www` CNAME to the new load balancer address. A second apply switched the listener to the new certificate (1 changed, 0 added, 0 destroyed).

![Second apply, wildcard certificate issued](../screenshots/phase-3/phase3-21-second-apply-and-wildcard-cert.jpg)

From CloudShell: HTTP answers with `301 Moved Permanently` from the load balancer, HTTPS answers `HTTP/2 200`.

![curl: 301 redirect and 200 over HTTPS](../screenshots/phase-3/phase3-22-https-curl-redirect-and-200.jpg)

In the browser the padlock shows "Connection is secure", and the page still alternates between 1a and 1b over HTTPS.

![HTTPS, AZ 1a](../screenshots/phase-3/phase3-23-https-padlock-az-a.jpg)
![HTTPS, AZ 1b](../screenshots/phase-3/phase3-24-https-az-b.jpg)
![Connection is secure](../screenshots/phase-3/phase3-25-https-connection-secure.jpg)

The load balancer shows both listeners: HTTPS:443 forwards to the target group with a TLS 1.3 / 1.2 policy and my certificate, and HTTP:80 redirects to HTTPS with status 301.

![Listeners](../screenshots/phase-3/phase3-26-alb-listeners.jpg)
![Listener certificate](../screenshots/phase-3/phase3-27-alb-listener-certificate.jpg)

## 7. Teardown and cost

`terraform destroy` removed all 48 resources and `terraform state list` printed `0`.

![Destroy complete](../screenshots/phase-3/phase3-29-destroy-complete.jpg)

- **Running cost:** about $0.25 to $0.30 per hour while the stack is up. The two NAT gateways, the load balancer and the database are most of it. The runs were short, drawn from free-plan credits, and destroyed straight after testing.
- **Left running on purpose:** the two ACM certificates (free) and the DNS records at ACLClouds. A pending or issued certificate costs nothing. Terraform does not manage them, so `destroy` does not touch them.
- **Left from Phase 2:** the console VPC, which is free.

## Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Terraform from CloudShell | No installs on my laptop, credentials already there | State is a local file in CloudShell, with no locking or history |
| Second VPC, `anycompany-tf-*` names | Phase 2 stays untouched | Two VPCs in the account |
| Managed RDS secret | No password in code, state or chat | The app needs IAM access to read it |
| S3 gateway endpoint, no interface endpoints | Gateway endpoints are free | Session Manager traffic still goes through the NAT gateways (interface endpoints cost about $0.06 per hour extra) |
| ACM certificates created with the CLI | Needed before the HTTPS listener could exist | Not in Terraform, so not rebuilt by `apply` |
| Free ACLClouds subdomain | No domain cost | Manual CNAME after every rebuild, and `www` instead of the main name |
| TLS ends at the load balancer | Simple and standard | Traffic from the ALB to instances is HTTP inside the private subnets |
| `most_recent` certificate lookup | Terraform picks up a renewed certificate | Two certificates exist for the same name |
| Single-AZ RDS | Free plan blocks Multi-AZ | No database failover |

## Lessons learned
- Build and `plan` in small steps. Resource counts that match what you expect (22, 30, 39, 41, 46, 48) are a cheap correctness check. `data` sources are not counted, which is why HTTPS added 2, not 3.
- A single wrong letter in a DNS validation record looks exactly like "DNS is slow". Compare the expected and actual values before waiting longer.
- A CNAME cannot sit on the zone's main name. Check this when choosing where the site will live.
- The load balancer address changes with every rebuild, so a manual CNAME does not scale. This is the real argument for Route 53 alias records.
- Security group descriptions are not updated when rules change. `alb-sg` still says "HTTP from the internet" although it now also allows 443.
- GitHub's web folder upload skips dotfiles (`.gitignore`, `.terraform.lock.hcl`), and Windows can drop the leading dot when downloading them.
- CloudShell sessions time out after a while. The home folder survives, so Terraform and its state were still there when I reopened it.

## What the demo does not cover
- The demo page does not query the database. App-to-database connectivity was proven in Phase 2 with a real MySQL login. In Phase 3 I verified that the database is available, private, and has an active managed secret.
- No application reads the secret yet.

## Next
- Remote Terraform state (S3 bucket with locking) so state outlives CloudShell
- Route 53 alias record and a certificate managed in Terraform, if a domain is bought
- Optional interface endpoints behind a variable
- Multi-AZ RDS on a paid plan, and a CloudWatch dashboard
- GitHub Actions with OIDC for `plan` on pull requests
