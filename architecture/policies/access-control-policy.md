
# Least Privilege Access Control Policy

## 1. Purpose

This policy defines secure access permissions for the AWS two-tier application.

## 2. Access Control Principles

- Grant minimum permissions required.
- Deny unauthorized access.
- Use IAM roles instead of shared credentials.
- Review permissions regularly.
- Enable multi-factor authentication for privileged accounts.

## 3. Resource Access Policy

### Application Load Balancer
- Allow HTTPS traffic on port 443.
- Do not allow unrestricted administrative access.

### Application Server
- Accept application traffic only from the Load Balancer security group.
- Allow database access only to the required database port.
- Do not expose SSH access publicly.

### Database Server
- Allow database connections only from the Application Server security group.
- Deny direct public internet access.
- Restrict database administration to authorized administrators.

### Developers
- Allow access to required source code and deployment resources.
- Do not grant unnecessary database or infrastructure permissions.

### Administrators
- Grant management access only to authorized administrators.
- Require MFA for privileged access.

## 4. Security Groups

- ALB Security Group: Allow inbound HTTPS (443).
- Application Security Group: Allow inbound application traffic only from ALB.
- Database Security Group: Allow inbound database traffic only from the application security group.

## 5. Monitoring and Review

- Enable AWS CloudTrail.
- Review IAM permissions periodically.
- Remove unused permissions and accounts.
- Monitor unauthorized access attempts.

## 6. Conclusion

Least privilege access reduces security risks and protects application resources from unauthorized access.
