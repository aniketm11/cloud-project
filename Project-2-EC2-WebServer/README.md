
# Secure Linux Web Server using Amazon EC2

## Objective
Deploy and secure a Linux web server using EC2.

## AWS Services
- Amazon EC2
- Security Groups

## Configuration
- Region: ap-south-1
- AMI: Amazon Linux 2023
- Instance: t3.micro
- Web Server: Nginx

## Security Group
| Port | Protocol | Purpose |
|------|----------|---------|
| 22   | TCP      | SSH |
| 80   | TCP      | HTTP |
| 443  | TCP      | HTTPS |

SSH is restricted to the administrator's IP address.

## Implementation
1. Launched EC2 instance.
2. Created Security Group.
3. Connected using SSH.
4. Installed Nginx.
5. Created custom HTML website.
6. Configured HTTPS using self-signed certificate.
7. Tested HTTP and HTTPS access.

## Result
Successfully deployed a Linux web server
with restricted SSH and web traffic access.
