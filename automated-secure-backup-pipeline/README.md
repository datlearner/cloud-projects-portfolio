# Automated Secure AWS Backup Pipeline

## Project Overview

Designed and implemented an automated, secure backup pipeline on Amazon Web Services (AWS) for a company operating a private application server.

The solution ensures that application data is automatically backed up to Amazon S3 without exposing the application server to the public internet. It also applies least-privilege IAM permissions to restrict backup operations and uses AWS CloudTrail to provide an audit trail of AWS activity.

The primary objective was to improve backup reliability, reduce manual intervention, and protect backup data against accidental or unauthorized deletion.

## Business Problem

A company requires a reliable backup solution for its private application server. The environment has several security and operational requirements:

- The application server must not have a public IP address.
- Backups must run automatically without human intervention.
- The application server must be able to upload backups to Amazon S3.
- The application server must not have permission to delete existing backups.
- Backup activity must be auditable.

A traditional backup process involving manual uploads introduces operational overhead and increases the risk of human error.

## Solution Architecture

The solution uses AWS networking, compute, storage, identity and access management, and auditing services to create an automated backup workflow.

### Architecture Diagram

![AWS Backup Pipeline Architecture](architecture/architecture.png)

### Architecture Components

| AWS Service | Responsibility |
|---|---|
| Amazon VPC | Provides an isolated network environment. |
| Public Subnet | Hosts the bastion server. |
| Private Subnet | Hosts the application server without public internet exposure. |
| Internet Gateway | Provides internet connectivity for the public subnet. |
| Bastion Host | Provides controlled SSH access to the private server. |
| Amazon EC2 | Runs the application server and backup process. |
| Amazon S3 | Stores backup objects. |
| AWS IAM | Controls access to backup resources through an IAM role. |
| S3 Gateway Endpoint | Enables private connectivity between the VPC and S3. |
| AWS CloudTrail | Records AWS API activity for auditing. |
| Bash and AWS CLI | Automate backup creation and uploads. |
| systemd | Schedules and manages the backup process. |

## How the Pipeline Works

1. The application server runs inside a private subnet with no public IP address.
2. An administrator connects to the private server through the bastion host using SSH.
3. A Bash script handles the backup process.
4. The AWS CLI uploads backup objects to the designated Amazon S3 bucket.
5. An IAM instance role provides the required S3 permissions without storing long-lived AWS access keys on the server.
6. An S3 Gateway Endpoint provides private connectivity to Amazon S3.
7. systemd manages the automated backup execution.
8. AWS CloudTrail provides an audit trail of relevant AWS API activity.

## Security Implementation

Security was a core consideration throughout the architecture.

### 1. Network Isolation

The application server was deployed in a private subnet without a public IP address.

Administrative access was provided through a bastion host in the public subnet, with SSH access restricted to the administrator's permitted source IP.

### 2. IAM Least Privilege

An IAM role was attached to the EC2 instance to provide temporary AWS credentials.

The permissions were scoped to the required S3 bucket and backup object prefix. The role allowed backup uploads without granting the application server permission to delete existing backup objects.

### 3. Private S3 Connectivity

An S3 Gateway VPC Endpoint was configured to allow the private EC2 instance to communicate with Amazon S3 through the AWS network without requiring a public internet route for S3 traffic.

### 4. Auditability

AWS CloudTrail was used to capture relevant AWS API activity, providing visibility into operations performed within the environment.

## Implementation Evidence

Screenshots documenting the implementation are available below.

| Evidence | Description |
|---|---|
| [VPC Architecture](screenshots/01-vpc-architecture.png) | Network architecture |
| [Subnet Configuration](screenshots/02-public-private-subnets.png) | Public and private subnet setup |
| [Bastion Host](screenshots/04-bastion-host-ec2.png) | Administrative access server |
| [Private EC2](screenshots/05-private-application-server.png) | Private application server |
| [S3 Bucket](screenshots/06-s3-backup-bucket.png) | Backup storage |
| [IAM Role](screenshots/08-iam-backup-role.png) | EC2 execution role |
| [IAM Policy](screenshots/09-iam-permissions-policy.png) | Restricted S3 permissions |
| [S3 Endpoint](screenshots/10-s3-gateway-endpoint.png) | Private S3 connectivity |
| [Backup Script](screenshots/12-backup-script.png) | Automation script |
| [systemd Timer](screenshots/14-systemd-timer.png) | Scheduled execution |
| [Backup Execution](screenshots/15-automated-backup-execution.png) | Backup execution evidence |
| [S3 Backup Objects](screenshots/16-s3-backup-objects.png) | Uploaded backup objects |
| [CloudTrail Events](screenshots/17-cloudtrail-audit-events.png) | Audit evidence |

## Challenges and Lessons Learned

Building this solution involved troubleshooting several practical AWS networking and Linux administration challenges.

- **SSH connectivity:** Encountered SSH connection timeouts when attempting to access the private EC2 instance. Resolved the access configuration using SSH agent forwarding and ProxyCommand.
- **Private connectivity:** Learned how S3 Gateway Endpoints and route table associations enable private access to AWS services.
- **IAM permissions:** Worked with IAM roles and resource-scoped permissions to restrict access to backup objects.
- **Linux automation:** Used Bash, AWS CLI, and systemd to automate recurring backup operations.

These challenges reinforced the importance of understanding networking, IAM, and Linux administration when designing secure cloud infrastructure.

## Cost Considerations

The solution uses managed AWS services and a lightweight EC2-based architecture.

Cost considerations include:

- EC2 instance runtime.
- Amazon S3 storage consumption.
- S3 request charges.
- CloudTrail data and management event pricing where applicable.
- Public IPv4 address charges where applicable.

The environment was designed with cost awareness in mind, including the use of an S3 Gateway Endpoint instead of a NAT Gateway for S3 traffic.

## Skills Demonstrated

- AWS Networking (VPC, Subnets, Internet Gateway, Route Tables)
- Amazon EC2
- Amazon S3
- AWS IAM and Least-Privilege Access
- VPC Gateway Endpoints
- AWS CloudTrail
- Linux Administration
- Bash Scripting
- AWS CLI
- systemd Service and Timer Management
- Cloud Security and Backup Automation

## Key Takeaway

This project demonstrates how AWS networking, identity management, storage, and Linux automation can work together to deliver a secure and reliable backup solution.

It strengthened my understanding of designing cloud infrastructure around real business requirements rather than simply deploying individual AWS services.

---

**Author:** Kundai Muchemwa

**Focus:** Cloud Engineering | AWS | Infrastructure Security | Automation
