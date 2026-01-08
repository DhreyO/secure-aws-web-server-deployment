# secure-aws-web-server-deployment
## Overview
This project demonstrates the deployment of a secure, monitored web server on AWS using core cloud engineering and security best practices. The solution was designed to reflect real-world operational requirements, including controlled network access, least-privilege permissions, and system monitoring.
The project showcases hands-on experience with AWS infrastructure, security configuration, and cloud operations.

## Architecture
•	Custom AWS VPC
•	Public subnet with controlled internet access
•	EC2 instance (Amazon Linux)
•	Security Groups with restrictive inbound rules
•	IAM role using least-privilege principles
•	Amazon CloudWatch monitoring and alarms

## Key Features
•	Secure EC2 deployment within a custom VPC
•	Network access controlled via Security Groups
•	SSH access restricted to client IP only
•	IAM role attached to EC2 with CloudWatch permissions
•	Apache web server hosting a custom deployment page
•	CloudWatch metrics enabled for CPU and network monitoring
•	CPU utilisation alarm configured for operational visibility
•	Cost-aware resource management and clean-up

## Technologies Used
•	AWS EC2
•	AWS VPC
•	AWS IAM
•	AWS Security Groups
•	Amazon CloudWatch
•	Amazon Linux
•	Apache Web Server

## Screenshots
Screenshots demonstrating deployment, security configuration, monitoring, and alarms are available in the /screenshots directory.

## Outcome
This project demonstrates practical cloud engineering capability, including infrastructure deployment, security configuration, monitoring, and operational awareness. It reflects the skills required for Cloud Engineer and Cloud Operations roles in production environments.

## Author
Dhrey Oyedele
Cloud Engineer | AWS | Cloud Security & Infrastructure
