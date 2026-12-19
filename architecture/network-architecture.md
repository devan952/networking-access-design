
# AWS Two-Tier Network Architecture

## 1. Architecture Overview

This architecture uses an AWS VPC to host a secure two-tier web application.

## 2. Network Components

- VPC: Provides an isolated network environment.
- Internet Gateway: Enables internet connectivity.
- Public Subnet: Hosts the Application Load Balancer.
- Private Subnet: Hosts application servers and database.
- NAT Gateway: Provides controlled outbound internet access.
- Security Groups: Control inbound and outbound traffic.
- AWS Secrets Manager: Stores application credentials securely.

## 3. Network Flow

1. Users access the application through HTTPS.
2. Internet Gateway receives internet traffic.
3. Application Load Balancer forwards requests to the application server.
4. Application server communicates with the database privately.
5. Application server retrieves credentials from AWS Secrets Manager.

## 4. Security Design

- Database is not publicly accessible.
- HTTPS is used for application traffic.
- Application and database use separate security groups.
- Only authorized services can access private resources.

## 5. Conclusion

This design provides secure communication, subnet isolation, and controlled access for a two-tier application.
