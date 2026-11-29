# Cloud Engineering Portfolio

A curated collection of **hands-on projects** demonstrating practical cloud engineering, infrastructure design, security, networking, automation, and serverless architectures.

This portfolio focuses on solving real-world infrastructure challenges using AWS services, applying cloud architecture principles, and developing practical engineering skills.

## Cloud Engineering Portfolio Architecture

The diagram below provides an overview of the different areas covered by the projects in this repository.

```mermaid
flowchart TB
    A["AWS Cloud Engineering Portfolio"]

    A --> B["Networking & Infrastructure"]
    A --> C["Security & Identity"]
    A --> D["Data Protection"]
    A --> E["Automation & Serverless"]

    B --> B1["VPC Peering"]
    B1 --> B2["Subnets & Route Tables"]
    B1 --> B3["VPC Flow Logs"]

    C --> C1["Amazon Cognito"]
    C1 --> C2["Authentication"]
    C1 --> C3["Authorization"]

    D --> D1["Encryption at Rest"]
    D1 --> D2["AWS KMS"]
    D1 --> D3["Amazon S3 & EBS"]
    D1 --> D4["CloudTrail"]

    E --> E1["Automated Backup Pipeline"]
    E1 --> E2["Amazon EC2"]
    E1 --> E3["Amazon S3"]
    E1 --> E4["IAM & systemd"]

    style A fill:#232F3E,color:#fff,stroke:#FF9900,stroke-width:2px
    style B fill:#DCEBFA,color:#172B4D
    style C fill:#E5F3E8,color:#174D2A
    style D fill:#FFF0D9,color:#704000
    style E fill:#F0E5FA,color:#44236B
```

## Projects

### 01. VPC Peering Connection

**Focus:** AWS Networking & Infrastructure

Created a private VPC peering connection between two VPCs, configured route tables, enabled VPC Flow Logs, and analyzed network traffic.

[View Project](https://github.com/datlearner/aws-projects-portfolio/tree/main/vpc-peering-connection)

### 02. Securing Applications with Amazon Cognito

**Focus:** Identity & Access Management

Integrated Amazon Cognito with a Node.js web application to implement secure user authentication and authorization.

[View Project](https://github.com/datlearner/aws-projects-portfolio/tree/main/Securing-Applications-by-Using-Amazon-Cognito)

### 03. AWS Encryption at Rest

**Focus:** Cloud Security & Data Protection

Implemented encryption for Amazon S3 objects and Amazon EBS volumes using AWS Key Management Service (KMS), with CloudTrail monitoring and key management.

[View Project](https://github.com/datlearner/aws-projects-portfolio/tree/main/aws-encryption-at-rest)

### 04. Automated Secure AWS Backup Pipeline

**Focus:** Infrastructure Security & Automation

Designed and implemented an automated backup pipeline for a private EC2 application server. Used IAM roles, Amazon S3, VPC Gateway Endpoints, Bash scripting, and systemd to automate backup operations while restricting deletion permissions.

[View Project](./04-automated-secure-backup-pipeline)

*More projects will be added as I progress on my AWS Solutions Architect journey.*

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | Amazon Web Services (AWS) |
| Networking | VPC, Subnets, Route Tables, VPC Peering, Gateway Endpoints |
| Compute | Amazon EC2, AWS Lambda |
| Storage | Amazon S3, Amazon EBS |
| Security | IAM, Amazon Cognito, AWS KMS |
| Monitoring & Logging | CloudTrail, CloudWatch, VPC Flow Logs |
| Automation | AWS CLI, Bash, systemd, Terraform |
| Databases | Amazon DynamoDB |

## Engineering Approach

Each project aims to demonstrate:

- **Architecture Design:** Understanding business requirements and translating them into cloud solutions.
- **Security:** Applying least-privilege access, network isolation, and encryption.
- **Automation:** Reducing manual operational tasks through scripting and AWS services.
- **Validation:** Testing configurations and documenting implementation results.
- **Cost Awareness:** Considering AWS pricing and designing cost-conscious solutions.

## Purpose

This repository serves as both a practical learning resource and a professional engineering portfolio.

My goal is to develop the ability to design, deploy, secure, automate, and troubleshoot cloud infrastructure while building solutions that address real business and operational requirements.

---

**Author:** Kundai Muchemwa

**Focus:** Cloud Engineering | AWS | Cloud Architecture | DevOps
