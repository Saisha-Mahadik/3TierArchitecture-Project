#3-Tier Architecture on AWS

This project implements a 3-Tier Architecture in AWS with scalability, availability, and security.

#Tier 1 – Presentation Layer

EC2 (Auto Scaling Group) with IAM Role

Application Load Balancer

#Tier 2 – Application Layer

EC2 (Auto Scaling Group) with Node.js, Nginx, PM2

AMIs & Launch Templates for scaling

Elastic Load Balancer

S3 for storing code

#Tier 3 – Data Layer

Amazon RDS (MySQL)

S3 for backups & object storage
