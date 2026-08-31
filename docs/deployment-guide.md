# Deployment Guide

## Overview

This project deploys the vProfile Java application on AWS using a highly available architecture with Application Load Balancer, Auto Scaling, and private backend services.

## AWS Services Used

- EC2
- Application Load Balancer
- Auto Scaling
- Route 53
- S3
- ACM
- Security Groups

## Deployment Steps

### Step 1 — Launch Backend Instances

Launch EC2 instances for:

- MySQL
- RabbitMQ
- Memcached

Configure Security Groups so only application servers can access them.

---

### Step 2 — Configure Route 53

Create:

- Public Hosted Zone
- Private Hosted Zone

Configure internal DNS for backend services.

---

### Step 3 — Configure Application Load Balancer

- Create an ALB.
- Request an ACM certificate.
- Enable HTTPS.
- Attach listeners and target groups.

---

### Step 4 — Launch Tomcat EC2

Use EC2 User Data scripts to automatically:

- Install Java
- Install Tomcat
- Deploy the application
- Configure application services

Store deployment artifacts in Amazon S3.

---

### Step 5 — Configure Auto Scaling

Create:

- Launch Template
- Auto Scaling Group
- Health Checks
- Target Group Attachment

Verify automatic instance replacement.

---

### Step 6 — Connect Custom Domain

Configure GoDaddy DNS to point to Route 53 and verify secure HTTPS access.

## Validation

Confirm:

- HTTPS works.
- ALB distributes traffic.
- Auto Scaling launches healthy instances.
- Application connects to MySQL.
- RabbitMQ messaging works.
- Memcached improves performance.

## Skills Demonstrated

- AWS Networking
- High Availability
- Auto Scaling
- Infrastructure Automation
- DNS Management
- Secure Cloud Architecture
