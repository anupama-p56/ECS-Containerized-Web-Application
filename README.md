# High Available Containerized Web Application on AWS ECS

## Overview
This project demonstrates a production ready containerized web application deployed on AWS ECS using Infrastructure as Code with Terraform. The solution is designed for high availability, scalability.

The application is packaged as a Docker container, stored in Amazon ECR, and deployed to ECS using the Fargate launch type behind an Application Load Balancer.

## Architecture
- Custom AWS VPC with public subnets
- Amazon ECS Cluster (Fargate)
- Dockerized application stored in Amazon ECR
- Application Load Balancer for traffic distribution
- IAM roles for ECS task execution
- CloudWatch Logs for monitoring and troubleshooting

## Technology Stack
- Terraform
- AWS ECS (Fargate)
- AWS ECR
- Application Load Balancer (ALB)
- Docker
- IAM
- CloudWatch Logs

## Key Features
- Fully automated infrastructure provisioning using Terraform
- Highly available ECS service running across multiple subnets
- Stateless containerized application design
- Centralized logging using CloudWatch
- Scalable and fault-tolerant architecture