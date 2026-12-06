# Phase 1: Architecture Design

## 1. Project Background

This project involves designing a highly available, scalable, secure, and cost-conscious three-tier web application architecture using Amazon Web Services (AWS).

The business scenario is based on an e-commerce company called **Anycompany**.

Anycompany wants to improve the reliability, performance, security, and scalability of its online shopping platform.

## 2. Business Problem

The company faces several infrastructure challenges:

- Website performance may degrade during periods of high traffic.
- A failure of a single application server could make the website unavailable.
- Customer and business data need stronger protection.
- The existing infrastructure may not scale efficiently as customer demand increases.
- The company needs better visibility into application and infrastructure performance.

## 3. Project Objectives

The proposed architecture aims to:

- Improve application availability and reliability.
- Support increasing website traffic.
- Separate the presentation, application, and database tiers.
- Protect application servers and database resources from direct public access.
- Distribute incoming traffic across healthy application servers.
- Support automatic scaling based on demand.
- Monitor infrastructure performance and operational health.
- Manage infrastructure costs responsibly.

## 4. Proposed AWS Architecture

The solution uses a custom Amazon Virtual Private Cloud (VPC) deployed across two Availability Zones.

The VPC uses the IP range `10.0.0.0/16` and is divided into six subnets:

| Subnet | Availability Zone A | Availability Zone B |
|---|---|---|
| Public subnet | Public Subnet A (10.0.1.0/24) | Public Subnet B (10.0.2.0/24) |
| Private application subnet | App Subnet A (10.0.11.0/24) | App Subnet B (10.0.12.0/24) |
| Private database subnet | DB Subnet A (10.0.21.0/24) | DB Subnet B (10.0.22.0/24) |

### Architecture Components

**1. Amazon VPC**

Provides an isolated virtual network where the application infrastructure will be deployed.

**2. Public Subnets**

Host the internet-facing Application Load Balancer and NAT Gateway resources.

**3. Private Application Subnets**

Host Amazon EC2 application instances managed by an Auto Scaling Group.

**4. Private Database Subnets**

Host the Amazon RDS database resources. These subnets will not have direct internet access.

**5. Internet Gateway (IGW)**

Allows internet communication for resources that have the appropriate public addressing, routing, and security configuration.

**6. NAT Gateway**

Allows resources in private application subnets to initiate outbound internet connections when required, without allowing unsolicited inbound internet connections.

**7. Application Load Balancer (ALB)**

Receives incoming application traffic and distributes requests across healthy EC2 targets.

**8. Amazon EC2**

Runs the application code and handles application processing.

**9. Auto Scaling Group**

Maintains the desired number of EC2 instances and can increase or decrease capacity according to configured scaling policies.

**10. Amazon RDS**

Provides a managed relational database service for storing application data. The database will use an Amazon RDS Multi-AZ deployment, with a primary database instance and a standby instance in a separate Availability Zone to improve availability and support automatic failover.

**11. Amazon CloudWatch**

Provides monitoring through metrics, logs, and alarms.

## 5. High-Level Architecture Diagram

The following diagram represents the proposed architecture. It is a design diagram, not evidence of deployed AWS resources.
![Anycompany Three-Tier Architecture](../architecture.png)

## 6. How the Architecture Works

The expected application request flow is:

1. A customer accesses the Anycompany website through the internet.
2. The request reaches the Application Load Balancer (ALB).
3. The ALB forwards the request to a healthy EC2 application instance.
4. The application instance processes the request.
5. When database information is required, the application connects to Amazon RDS through the private VPC network.
6. The database returns the requested information to the application.
7. The application sends the response back through the load balancer to the customer.

The NAT Gateway supports outbound internet access from private application resources when required. It is not part of the normal ALB-to-EC2-to-RDS request path.

## 7. Security Design

The architecture follows a layered security approach:

- The ALB is placed in public subnets to receive internet traffic.
- EC2 application instances are placed in private subnets.
- The RDS database is placed in private database subnets.
- Security Groups control communication between the tiers.
- The EC2 Security Group allows application traffic only from the ALB Security Group.
- The RDS Security Group allows database connections only from the EC2 Security Group.
- IAM roles and policies follow the principle of least privilege.

## 8. High Availability and Scalability

The architecture uses two Availability Zones to improve resilience.

- The ALB is deployed across two public subnets.
- EC2 instances are distributed across two private application subnets.
- Auto Scaling maintains the desired number of application instances and can scale capacity based on configured policies.
- Amazon RDS Multi-AZ provides database standby and failover capability.

Deploying resources across two Availability Zones reduces dependence on a single location. Actual availability depends on sufficient healthy capacity and correct configuration across the architecture.

## 9. Monitoring and Cost Considerations

Amazon CloudWatch is used to monitor infrastructure performance and collect metrics and logs.

Monitoring focuses on:

- EC2 CPU utilization.
- Application Load Balancer request and target health metrics.
- Auto Scaling activity.
- RDS database performance.

Cost considerations include:

- EC2 instance usage.
- Application Load Balancer charges.
- RDS database charges.
- NAT Gateway hourly and data processing charges.
- Data transfer costs.

Resources will be monitored and unnecessary resources shut down or deleted when they are no longer required.

## 10. Phase 1 Deliverables

The expected deliverables for Phase 1 are:

- Business problem and requirements definition.
- Proposed three-tier AWS architecture.
- VPC and subnet design.
- Network traffic flow explanation.
- Security design.
- High availability and scalability considerations.
- Monitoring and cost considerations.

## 11. Current Project Status

**Phase 1: Architecture Design — Completed**

The business requirements, proposed AWS architecture, network layout, security approach, availability considerations, and expected application request flow have been documented.

**Phase 2: Network Infrastructure Implementation — Not Started**

The next phase will involve building the VPC and networking components using the AWS Management Console.
