
# AWS Highly Available Java Web Application

A production-style highly available Java web application deployed on AWS using **Application Load Balancer, Auto Scaling, Route 53, ACM, and private backend services**.

> This repository documents the AWS infrastructure, deployment automation, and architecture built around the public **vProfile** sample application.

---

## Architecture

> Add your architecture diagram here.

<p align="center">
  <img src="architecture/aws-ha-architecture.png" width="100%" alt="AWS Highly Available Architecture">
</p>

---

## Project Overview

This project demonstrates how to deploy a scalable Java web application on AWS using infrastructure components commonly found in production environments.

Traffic flows through a custom domain, Route 53, HTTPS-enabled Application Load Balancer, and Auto Scaling EC2 instances running Apache Tomcat, while backend services communicate securely within a private network.

---

## Architecture Flow

GoDaddy DNS
   ↓
Route 53
   ↓
HTTPS (ACM)
   ↓
Application Load Balancer
   ↓
Auto Scaling EC2 (Tomcat)
   ↓
Private Network
 ├── MySQL
 ├── RabbitMQ
 └── Memcached

---

## Features

- Application Load Balancer with HTTPS using AWS Certificate Manager
- Auto Scaling EC2 instances running Apache Tomcat
- Route 53 public and private hosted zones
- GoDaddy custom domain integration
- Automated EC2 provisioning using User Data scripts
- S3 artifact deployment
- Secure Security Group configuration
- Private communication between application and backend services
- End-to-end validation of production-style traffic flow

---

## Tech Stack

| Category | Technology |
|----------|------------|
| Compute | EC2 |
| Load Balancing | Application Load Balancer |
| Scaling | Auto Scaling |
| DNS | Route 53 |
| Storage | Amazon S3 |
| SSL | AWS Certificate Manager |
| Web Server | Apache Tomcat |
| Database | MySQL |
| Messaging | RabbitMQ |
| Caching | Memcached |
| Automation | Bash User Data |

---

## Repository Structure

```text
architecture/
user-data/
docs/
README.md
```

---

## Deployment Documentation

Detailed deployment instructions are available here:

**→ [Deployment Guide](docs/deployment-guide.md)**

---

## Screenshots

Add screenshots such as:

- ALB
- Auto Scaling Group
- EC2 Instances
- Route 53
- ACM Certificate
- Security Groups
- Tomcat Application

---

## Credits

The sample Java application used in this deployment originated from:

**Original Repository**

https://github.com/hkhcoder/vprofile-project

This repository focuses on the AWS infrastructure, automation, networking, and deployment implementation built around that application.
