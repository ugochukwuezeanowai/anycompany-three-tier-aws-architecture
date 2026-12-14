# Anycompany – Three-Tier Web Application on AWS

## Project Overview

This project focuses on designing and building a highly available, scalable, secure, and cost-conscious three-tier web application architecture using Amazon Web Services (AWS).

The project uses an e-commerce business called Anycompany as its business scenario.

The goal is to design an AWS infrastructure that can support business growth, improve application availability, protect customer data, and provide a reliable user experience.

## Architecture Diagram

![Anycompany Three-Tier Architecture](architecture.png?v=3)

## Project Documentation

- [Phase 1: Architecture Design](documentation/phase-1-architecture-design.md)
- [Phase 2: Build in the AWS Console](documentation/phase-2-build.md)
- [Phase 3: Terraform, HTTPS and Secrets Manager](documentation/phase-3-terraform.md)
  
## Business Problem

Anycompany wants to improve its existing web application infrastructure because of the following challenges:

- The website experiences performance issues during periods of high traffic.
- A single server failure could make the application unavailable.
- Customer and business data require stronger protection.
- The existing infrastructure has limited scalability.
- The business needs better monitoring and cost management.

## Project Objectives

The objectives are to:

- Build a secure and scalable AWS environment.
- Separate the application into three logical tiers.
- Improve availability across multiple Availability Zones.
- Protect the database within private network subnets.
- Use load balancing and Auto Scaling to handle changing traffic.
- Implement monitoring and operational visibility.
- Apply AWS security best practices.

## Proposed Architecture

The application will use three logical tiers:

1. Presentation Tier: Handles incoming web requests through an Application Load Balancer.
2. Application Tier: Runs the application on Amazon EC2 instances distributed across private subnets.
3. Database Tier: Stores application data using Amazon RDS in private database subnets.

## Planned Network Design

The proposed architecture includes:

- One custom Amazon VPC.
- Two Availability Zones.
- Two public subnets.
- Two private application subnets.
- Two private database subnets.
- An Internet Gateway.
- NAT Gateway connectivity where required.
- An Application Load Balancer.
- An EC2 Auto Scaling Group.
- An Amazon RDS database.

## AWS Services

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Provides an isolated network environment |
| Subnets | Separate resources into network tiers |
| Internet Gateway | Enables internet connectivity for public resources |
| NAT Gateway | Allows private resources to initiate outbound internet connections |
| Application Load Balancer | Distributes incoming application traffic |
| Amazon EC2 | Hosts the application |
| Auto Scaling | Adjusts application capacity |
| Amazon RDS | Provides managed relational database services |
| Security Groups | Controls network traffic |
| AWS IAM | Manages access and permissions |
| Amazon CloudWatch | Provides monitoring, metrics, and logs |
| AWS Certificate Manager (ACM) | Provides the TLS certificate for HTTPS on the load balancer |
| AWS Secrets Manager | Stores the database master password, managed by RDS |
| Amazon SNS | Sends email alerts when CloudWatch alarms trigger |
| AWS Systems Manager | Gives shell access to the servers through Session Manager, so no SSH is needed |
| VPC Gateway Endpoint (S3) | Gives private servers a private route to S3 for package downloads |

## Security Considerations

Security will be implemented using:

- Public and private subnet separation.
- Security Groups with least-privilege traffic rules.
- IAM permissions following the principle of least privilege.
- Private database connectivity.
- Secure application-to-database communication.
- Monitoring and logging.

## Project Implementation Roadmap

1. Business requirements and architecture design.
2. VPC and network infrastructure implementation.
3. Application tier implementation.
4. Database tier implementation.
5. Security, monitoring, and testing.
6. Infrastructure automation using Terraform.
7. Final documentation and portfolio presentation.

## Current Project Status

- [x] Project idea and business scenario defined
- [x] Business requirements identified
- [x] Initial architecture designed (Phase 1)
- [x] AWS network infrastructure implemented (Phase 2)
- [x] Application deployment (ALB, Auto Scaling group, EC2 behind private subnets)
- [x] Database configuration (RDS MySQL, Single-AZ on the free plan)
- [x] Security and monitoring (security group chaining, SSM, IMDSv2, CloudWatch alarms with SNS)
- [x] Terraform implementation, HTTPS and Secrets Manager (Phase 3)
- [x] Final testing and documentation

## Key Design Decisions and Trade-offs

These come from Phases 2 and 3. Each decision has a reason and a cost. Full tables are in the [Phase 2](documentation/phase-2-build.md) and [Phase 3](documentation/phase-3-terraform.md) documents.

| Decision | Why | Trade-off |
|---|---|---|
| One NAT Gateway per AZ | No cross-AZ dependency, so one AZ failing does not cut the other off | Two NAT gateways cost about double |
| Single-AZ RDS MySQL (not Aurora or Multi-AZ) | The free plan blocks Multi-AZ, and MySQL is simple and cheap | No database failover in this build |
| Security group to security group rules | Only the previous tier can connect (internet, ALB, app, DB) | Slightly more setup than CIDR ranges |
| DB route table with no internet route | The database can never reach or be reached from the internet | Needs VPC endpoints for AWS APIs later |
| IMDSv2 required on EC2 | Blocks SSRF-style credential theft | Old tools may need updating |
| Session Manager (SSM) instead of SSH | No keys, no open port, auditable | Needs the IAM role and an outbound path |
| Managed RDS secret in Secrets Manager (Phase 3) | No password in code, Terraform state or chat | The app needs IAM access to read it |
| S3 gateway endpoint, no interface endpoints | Gateway endpoints are free | Session Manager traffic still goes through the NAT gateways |
| TLS ends at the load balancer | Simple and standard | ALB-to-instance traffic is plain HTTP inside the private subnets |
| ACM certificates created with the CLI | Needed before the HTTPS listener could exist | Not in Terraform, so `apply` does not recreate them |
| Free ACLClouds subdomain instead of Route 53 | No domain cost | Manual CNAME after every rebuild, and `www` instead of the main name |
| Terraform run from CloudShell with local state | No installs, credentials already there | No state locking or history |
| CPU target tracking at 50% | Scales without hand-tuned thresholds | Not tuned to real traffic |

## Learning Objectives

Through this project, I aim to demonstrate practical knowledge of:

- AWS networking and VPC architecture.
- High availability and fault tolerance.
- EC2, Application Load Balancing, and Auto Scaling.
- Amazon RDS and database security.
- AWS IAM and Security Groups.
- CloudWatch monitoring.
- Infrastructure as Code using Terraform.

---

Note: This README describes the architecture and my progress. Phase 2 screenshots and test results are in [documentation/phase-2-build.md](documentation/phase-2-build.md). The Phase 3 Terraform build, HTTPS setup and test results are in [documentation/phase-3-terraform.md](documentation/phase-3-terraform.md).


## Phase 2: Build (AWS Console)

I built the design by hand in the AWS console (ca-central-1) to understand each piece before automating it.

- Custom VPC with public, app and DB subnets across two AZs
- Internet Gateway, one NAT Gateway per AZ, isolated DB route table
- Security groups chained SG-to-SG: internet → ALB → app → DB
- Application Load Balancer, Auto Scaling group (2 to 4, CPU target tracking), launch template with IMDSv2 and SSM access (no SSH)
- RDS MySQL (Single-AZ, because the free plan blocks Multi-AZ)
- CloudWatch alarms with SNS email alerts
- Tested load balancing across AZs, self-healing after terminating an instance, and app-to-database connectivity
- Total cost for the whole test run: under $1. Everything billable was deleted afterwards.

Full walkthrough with screenshots, trade-offs and lessons: [documentation/phase-2-build.md](documentation/phase-2-build.md)



## Phase 3: Terraform, HTTPS and Secrets Manager

I rebuilt the same three-tier design as code with Terraform (run from AWS CloudShell, ca-central-1), then added the pieces the console build did not have.

- 7 Terraform files, 48 resources, one `terraform apply` to build and one `terraform destroy` to remove everything
- Same design as Phase 2: custom VPC, public/app/DB subnets across two AZs, NAT gateway per AZ, ALB, Auto Scaling group (SSM, IMDSv2, no SSH), private RDS MySQL, CloudWatch alarms with SNS email alerts
- **HTTPS:** ACM certificate on the ALB (TLS 1.3 / 1.2 policy), port 443 allowed, and HTTP redirects to HTTPS with a 301
- **Secrets Manager:** RDS generates and stores the master password, so no password appears in code, state or this repo
- Free S3 gateway endpoint on the private route tables
- DNS is hosted at ACLClouds (free subdomain), not Route 53. Route 53 is the production choice, because an alias record follows the load balancer automatically
- Tested: load balancing across both AZs, self-healing after terminating an instance, valid HTTPS certificate, HTTP-to-HTTPS redirect, SNS alert email, private database with an active managed secret
- Cost: about $0.25 to $0.30 per hour while running. The two short test runs of Phase 3 cost about $1.30 in total (covered by free plan credits), and everything was destroyed afterwards
  
Full walkthrough with screenshots, trade-offs and lessons: [documentation/phase-3-terraform.md](documentation/phase-3-terraform.md) · Code: [terraform/](terraform/)




