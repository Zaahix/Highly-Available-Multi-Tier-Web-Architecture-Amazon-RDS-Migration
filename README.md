# Highly Available Multi-Tier Web Architecture & Amazon RDS Migration

A production-style AWS cloud architecture demonstrating the evolution of a dynamic web application from a single-instance deployment to a **multi-region, decoupled, auto-scaling, and highly available** two-tier system.

---

## Architecture Overview

```text
                        [Internet Users]
                                │
                                ▼
                 [Application Load Balancer (ALB)]
                       ┌────────┴────────┐
                       ▼                 ▼
          [Availability Zone 1]     [Availability Zone 2]
          ┌───────────────────┐     ┌───────────────────┐
          │  Public Subnet    │     │  Public Subnet    │
          │  [EC2 Auto Scaling│     │  [EC2 Auto Scaling│
          │   PHP / Apache]   │     │   PHP / Apache]   │
          └─────────┬─────────┘     └─────────┬─────────┘
                    │ (TCP 3306)              │ (TCP 3306)
                    └───────────┬─────────────┘
                                ▼
                       ┌─────────────────┐
                       │ Private Subnet  │
                       │  [Amazon RDS]   │
                       │    (MariaDB)    │
                       └─────────────────┘

Supporting Services:
• AWS Secrets Manager (Database Credentials)
• AWS Systems Manager Session Manager (Keyless Instance Administration)
• Custom AMI Replication (us-east-1 ──▶ us-west-2)
```

---

## Key Architectural Highlights

1. **Multi-Region Application Deployment & AMI Replication**
   - Deployed a dynamic PHP/Apache online-ordering application on Amazon Linux 2 EC2 in `us-east-1`.
   - Secured database credentials using **AWS Secrets Manager** and least-privilege **IAM Roles** (zero hardcoded secrets).
   - Captured a golden **Amazon Machine Image (AMI)** and replicated the production environment into `us-west-2`.

2. **Database Decoupling & Migration to Amazon RDS**
   - Provisioned a managed **Amazon RDS (MariaDB)** instance inside an isolated private subnet.
   - Exported existing order data from the EC2-hosted MariaDB database using `mysqldump` and migrated it to RDS over **TCP port 3306**.
   - Reconfigured the web application to point to the managed RDS endpoint and administered the EC2 server securely via **AWS Systems Manager Session Manager**.

3. **Multi-AZ High Availability & Auto Scaling**
   - Extended the VPC across **2 Availability Zones** to eliminate single points of failure.
   - Configured an **Application Load Balancer (ALB)**, **EC2 Launch Templates**, and an **Auto Scaling Group (ASG)** with metric-based CloudWatch alarms to automatically scale out during traffic spikes and scale back in during low demand.

---

## AWS Services & Tools Used

- **Compute & Scaling:** Amazon EC2 (Amazon Linux 2), Custom AMIs, EC2 Launch Templates, EC2 Auto Scaling, Application Load Balancer (ELB)
- **Database:** Amazon RDS (MariaDB), `mysqldump`
- **Security & Management:** AWS IAM, AWS Secrets Manager, AWS Systems Manager (Session Manager), Security Groups
- **Application Stack:** Apache HTTP Server, PHP, SQL

---

## Key Takeaways

- Decoupling the database from the web server offloads patching, automated backups, and maintenance to Amazon RDS while keeping sensitive data in a private subnet.
- Pairing Launch Templates, Auto Scaling Groups, and an ALB ensures the web tier remains responsive under sudden load spikes without manual intervention.
