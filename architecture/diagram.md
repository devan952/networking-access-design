
# Network Architecture Diagram

```mermaid
flowchart TD
    U[Internet Users] --> IGW[Internet Gateway]
    IGW --> ALB[Public Load Balancer]
    ALB --> APP[Private Application Server]
    APP --> DB[(Private Database)]
    APP --> SM[AWS Secrets Manager]
    APP --> NAT[NAT Gateway]
    NAT --> IGW
```

