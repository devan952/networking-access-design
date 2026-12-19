
# Two-Tier Application – Networking and Access Design

## 1. Project Overview

This project presents a secure network architecture
for a two-tier web application using AWS.

The design separates public-facing services from
private application and database resources.

## 2. Project Objectives

- Design public and private subnets.
- Implement least-privilege access policies.
- Protect application secrets and credentials.
- Improve network security and reliability.

## 3. Network Architecture

The architecture includes:

- Amazon VPC
- Public Subnet
- Private Subnet
- Internet Gateway
- Application Load Balancer
- Application Server
- Database Server
- AWS Secrets Manager

## 4. Network Security

Public resources are separated from private resources.
The database is not directly accessible from the internet.

## 5. Access Control

IAM roles and security groups are used to provide
only the permissions required for each service.

## 6. Secrets Management

Passwords and API keys are stored securely using
AWS Secrets Manager.

Secrets are never hardcoded in application code
or uploaded to GitHub.

## 7. Expected Outcome

A secure two-tier network design with subnet
separation, controlled access, and protected secrets.

## 8. Technologies

- Amazon Web Services (AWS)
- Amazon VPC
- IAM
- Security Groups
- AWS Secrets Manager
- GitHub
