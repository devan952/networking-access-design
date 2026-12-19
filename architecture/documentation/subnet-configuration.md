
# AWS Subnet Configuration

## 1. VPC Configuration

A Virtual Private Cloud (VPC) provides an isolated network environment for the application.

Example:
- VPC CIDR: 10.0.0.0/16

## 2. Public Subnet

The public subnet contains internet-facing resources.

Example:
- Subnet CIDR: 10.0.1.0/24
- Availability Zone: us-east-1a
- Resource: Application Load Balancer
- Internet access: Through Internet Gateway

## 3. Private Subnet

The private subnet contains internal application resources.

Example:
- Subnet CIDR: 10.0.2.0/24
- Availability Zone: us-east-1a
- Resources: Application Server and Database
- Direct internet access: Not allowed

## 4. Network Traffic

1. Users access the application through HTTPS.
2. The public Load Balancer receives requests.
3. Requests are forwarded to the private Application Server.
4. The Application Server communicates with the Database.
5. Private resources use NAT Gateway only when outbound internet access is required.

## 5. Security Measures

- Database is not exposed to the public internet.
- Only the Load Balancer can access the application server.
- Only the application server can access the database.
- Network traffic is controlled using Security Groups.

## 6. Conclusion

Public and private subnet separation improves network security and protects internal application resources.
