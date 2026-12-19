
# AWS Two-Tier Application – Networking and Access Design

## 1. Project Overview

This project demonstrates a secure network architecture for a two-tier web application using Amazon Web Services (AWS).

The architecture separates public-facing resources from private application and database resources.

## 2. Project Objectives

- Design public and private subnets.
- Configure secure network communication.
- Apply least-privilege access policies.
- Protect sensitive credentials.
- Improve application security and reliability.

## 3. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Public Subnet | Hosts public-facing resources |
| Private Subnet | Hosts internal application resources |
| Internet Gateway | Internet connectivity |
| NAT Gateway | Controlled outbound connectivity |
| Application Load Balancer | Distributes application traffic |
| Security Groups | Controls network traffic |
| IAM | Manages permissions |
| AWS Secrets Manager | Stores sensitive credentials |
| CloudTrail | Records AWS account activity |

## 4. Architecture Diagram

See: architecture/diagram.md

## 5. Network Configuration

See: documentation/subnet-configuration.md

## 6. Access Control Policy

See: policies/access-control-policy.md

## 7. Secrets Management Policy

See: policies/secrets-management-policy.md

## 8. Security Best Practices

- Separate public and private resources.
- Do not expose databases to the public internet.
- Use HTTPS for secure communication.
- Apply least-privilege permissions.
- Store credentials securely.
- Monitor AWS activities.

## 9. Expected Outcome

The proposed architecture provides secure communication, controlled resource access, subnet isolation and protection of sensitive information.

## 10. Conclusion

This project demonstrates how AWS networking and security services can be used to design a secure and reliable two-tier web application.

## 11. Technologies

- Amazon Web Services (AWS)
- Amazon VPC
- IAM
- Security Groups
- AWS Secrets Manager
- GitHub
- Markdown
- Mermaid
