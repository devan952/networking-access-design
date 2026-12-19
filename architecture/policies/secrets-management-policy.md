
# Secrets Management Policy

## 1. Purpose

This policy explains how sensitive information is stored and protected in the AWS two-tier application.

## 2. Types of Secrets

- Database passwords
- API keys
- Application credentials
- Authentication tokens
- Encryption keys

## 3. Secrets Storage

- Use AWS Secrets Manager to store sensitive credentials.
- Never hardcode passwords in application source code.
- Never upload secrets to GitHub.
- Avoid storing credentials in public repositories.

## 4. Access Control

- Use IAM roles for application access.
- Only authorized services can retrieve secrets.
- Apply least-privilege permissions.
- Enable MFA for privileged human accounts.

## 5. Secret Rotation

- Rotate credentials periodically.
- Replace compromised credentials immediately.
- Monitor secret access activities.

## 6. Data Protection

- Use encryption at rest.
- Use HTTPS and TLS for data transmission.
- Restrict access to sensitive information.

## 7. Monitoring

- Monitor access using AWS CloudTrail.
- Review secret access logs.
- Investigate unauthorized access attempts.

## 8. Conclusion

AWS Secrets Manager helps protect sensitive application credentials and prevents accidental exposure of secrets.
