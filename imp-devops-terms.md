
# 🌐 DevOps & Cloud Glossary with Architecture Overview

## ✅ High-Level DevOps & Cloud Glossary

| # | Term | High-Level Definition |
|---|------|------------------------|
| 1 | **VPC (Virtual Private Cloud)** | Your private network in the cloud. You control IP ranges, subnets, route tables, and gateways. Think of it as a virtual data center. |
| 2 | **Subnet** | Logical subdivisions of your VPC. Public subnets have internet access; private ones do not. |
| 3 | **AMI (Amazon Machine Image)** | A snapshot that contains OS, application server, and apps. Used to launch identical EC2 instances. |
| 4 | **EC2 (Elastic Compute Cloud)** | Virtual machines in AWS. You can install software, configure settings, and host applications. |
| 5 | **Jump Server / Bastion Host** | A secure entry point to SSH into private resources in your VPC. Placed in a public subnet. |
| 6 | **Route Table** | Controls where traffic from your subnet or gateway is directed. |
| 7 | **NAT Gateway** | Lets private instances access the internet without exposing them to it. |
| 8 | **Security Group** | Acts as a virtual firewall to control inbound and outbound traffic for EC2 instances. |
| 9 | **IAM (Identity and Access Management)** | Manages users, groups, and permissions securely in AWS. |
| 10 | **Load Balancer (ALB/NLB)** | Distributes incoming requests to multiple backend servers, ensuring availability and performance. |
| 11 | **Auto Scaling Group (ASG)** | Automatically adjusts the number of instances based on demand or metrics. |
| 12 | **CloudWatch** | Monitoring tool for AWS resources. Captures metrics, logs, and alarms. |
| 13 | **S3 (Simple Storage Service)** | Scalable object storage for files, logs, backups, and static sites. |
| 14 | **EBS (Elastic Block Store)** | Persistent disk storage for EC2. Similar to a hard drive. |
| 15 | **ECS / EKS** | ECS is AWS’s container service. EKS runs Kubernetes clusters. |
| 16 | **Terraform** | Lets you manage and provision infrastructure using code (Infrastructure as Code). |
| 17 | **CI/CD** | Automates the steps of code integration, testing, and deployment. |
| 18 | **Jenkins** | A tool to build and automate CI/CD pipelines using plugins and jobs. |
| 19 | **Docker** | Packages software into containers that are lightweight, portable, and consistent. |
| 20 | **Kubernetes** | An orchestration system for automating app deployment, scaling, and management in containers. |
| 21 | **Artifact / Artifactory** | A compiled version of your app (like a JAR or Docker image). Artifactory stores and manages these. |
| 22 | **YAML** | Human-readable config file format used in DevOps tools (Docker, K8s, CI/CD pipelines). |
| 23 | **Ansible** | Used to automate configuration, software installation, and app deployment across machines. |
| 24 | **Prometheus + Grafana** | Prometheus scrapes metrics from services; Grafana visualizes the data. |
| 25 | **Reverse Proxy** | Routes client requests to appropriate backend servers, handles SSL, caching (e.g., NGINX). |

---

## 🧱 AWS-Based DevOps Architecture

## 🧱 Basic AWS-Based DevOps Architecture

```
Internet
   |
[ Load Balancer (ALB) ]
   |
   |-------> [Public Subnet]
   |             |
   |         [Jump Server] ---> SSH to Private Instances
   |
   |-------> [Private Subnet]
                 |
       [ EC2 Instances / Docker Containers ]
                 |
        [Database (RDS / MongoDB / etc.)]
                 |
         [ CloudWatch, Logging, Alerts ]
```

### 🔸 Diagram: High-Level DevOps Architecture

```plaintext
                        +----------------+
                        |    Developer   |
                        +-------+--------+
                                |
                                v
                          +-----------+
                          |   GitHub  |
                          +-----------+
                                |
                                v
                        +---------------+
                        |    Jenkins     |
                        | CI/CD Pipelines|
                        +---------------+
                                |
                                v
                   +--------------------------+
                   | Docker Build + Push to ECR|
                   +--------------------------+
                                |
                                v
                      +--------------------+
                      |   AWS Deployment   |
                      +--------------------+
                               |
                +--------------+---------------+
                |                              |
         +-------------+               +---------------+
         | Load Balancer|              |  Bastion Host |
         +------+-------+              +-------+-------+
                |                               |
        +-------+--------+              +-------+--------+
        | Public Subnet  |              | Private Subnet |
        +----------------+              +----------------+
                |                               |
      +-------------------+         +--------------------------+
      |  EC2 / Containers | <-----→ | Databases / Services     |
      +-------------------+         +--------------------------+

```

---

### 🔸 Explanation

- **GitHub**: Developers push code to version control.
- **Jenkins**: Pulls latest code, runs tests, builds Docker images, and pushes to AWS ECR (Elastic Container Registry).
- **Load Balancer (ALB/NLB)**: Distributes user traffic across instances.
- **Public Subnet**: Hosts Load Balancers and Bastion Hosts.
- **Private Subnet**: Hosts EC2 instances or containers.
- **Database Layer**: Amazon RDS, MongoDB Atlas, or EC2-hosted DB.
- **CloudWatch**: Collects metrics, logs, and sets up alerts.
- **Prometheus + Grafana**: Monitors metrics from infrastructure/services.
- **Terraform / Ansible**: Provisions and configures infrastructure.
- **S3**: Stores logs, backups, static site content.

---

## 🚀 Learning Roadmap

1. **Learn AWS Core Services**: EC2, VPC, IAM, S3, RDS
2. **Understand Networking**: VPC, Subnets, NAT, Route Tables, Security Groups
3. **Build CI/CD Pipelines**: GitHub → Jenkins → EC2/Docker Deployments
4. **Practice Docker and Kubernetes**
5. **Learn Terraform and Ansible** for Infrastructure as Code
6. **Monitor with Prometheus and Grafana**
7. **Use AWS CloudWatch** for logging and alerts

---

✅ This document is a living guide to help you follow DevOps conversations and understand architectures.
