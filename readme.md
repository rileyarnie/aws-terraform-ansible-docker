
# AWS Infrastructure Automation with Terraform, Ansible & Docker

A hands-on DevOps project focused on automating AWS infrastructure provisioning and application deployment.

The project uses **Terraform** to provision AWS resources, including a VPC, subnet, internet gateway, route table, security group, and EC2 instance. **Ansible** is then used to connect to the EC2 instance over SSH, install and configure Docker, and deploy containerized applications using Docker Compose.

The deployment includes Nginx and Redis running in separate containers, communicating through a custom Docker network.

## Technologies Used

- **AWS:** Cloud infrastructure (EC2, VPC, Subnets, Security Groups, Internet Gateway)
- **Terraform:** Infrastructure as Code (IaC)
- **Ansible:** Configuration management and automation
- **Docker:** Containerization
- **Docker Compose:** Multi-container application deployment
- **Nginx:** Web server
- **Redis:** In-memory data store
- **Linux:** Server administration and configuration

## Project Objectives

- Automate AWS infrastructure provisioning using Terraform.
- Configure and manage EC2 instances using Ansible.
- Automate Docker installation and configuration.
- Deploy and manage multiple containers using Docker Compose.
- Establish communication between containers using Docker networking.
- Practice infrastructure automation and repeatable deployment workflows.

The goal is to build a simple but practical deployment workflow that brings together infrastructure provisioning, configuration management, and container orchestration.
