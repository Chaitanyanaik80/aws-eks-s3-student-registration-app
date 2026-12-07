# 3-Tier Student Registration App on AWS (Hybrid EKS + S3 Architecture)

A production-style 3-tier web application (**React + Vite**, **Java Spring Boot**, **MariaDB 10.11**) deployed on **AWS (`ap-south-1`)**. Initially deployed end-to-end on **Amazon EKS (v1.37)** to practice container orchestration, then evolved into a cost-optimized **Hybrid Cloud architecture** by migrating the static frontend to **Amazon S3** while keeping the API and stateful database on EKS.

![AWS Hybrid EKS and S3 Architecture](docs/architecture-diagram.png)

## Tech Stack
* **Cloud:** AWS (EKS v1.37, EC2 `m7i-flex.large`, S3, ECR, EBS `gp3`, ELB, Route 53, IAM OIDC)
* **Containers & Orchestration:** Docker (`linux/amd64`), Kubernetes, `eksctl`, `kubectl`, AWS EBS CSI Driver
* **Application:** React + Vite (Frontend), Java Spring Boot `:8080` (Backend), MariaDB 10.11 `:3306` (Database)

## Architecture Evolution (Why Hybrid?)
1. **Phase 1 — Full EKS Deployment:** All 3 tiers containerized in private **Amazon ECR** and orchestrated on EKS across 2 worker nodes with Route 53 Alias routing and a 5 GiB `gp3` EBS PVC for MariaDB.
2. **Phase 2 — Hybrid S3 + EKS Migration:** Moved the static React bundle to **Amazon S3 Static Website Hosting** (`www.chaitanyanaik.site`), eliminating the frontend Load Balancer and freeing worker node CPU/RAM for the Spring Boot backend.

## Key Engineering Decisions
| Component | Choice | Why |
| :--- | :--- | :--- |
| **Worker Nodes** | 2x EC2 `m7i-flex.large` | Free Tier eligible in Mumbai, matches `x86_64` images, and gives 8 GiB RAM per node for JVM + MariaDB. |
| **Database Storage** | 5 GiB `gp3` EBS PVC | Persists records across pod restarts at a fraction of RDS cost with 3,000 baseline IOPS. |
| **DNS Routing** | Route 53 `A` Alias | Tracks dynamic AWS ELB/S3 endpoints automatically without hardcoded IPs. |
| **Cost Control (FinOps)** | Full CLI Teardown | Decommissioned EKS, EC2, ELB, EBS, ECR, and S3 right after verification to prevent idle hourly billing. |

## Challenges Faced & Solutions
* **EKS Add-ons & Volume Mounting:** Installed `vpc-cni`, `coredns`, `kube-proxy`, and `aws-ebs-csi-driver` with IAM OIDC (IRSA) so MariaDB could dynamically mount its `gp3` EBS volume.
* **EC2 Capacity & Quota Limits:** `t3.medium` hit account limits in `ap-south-1`; switched node group to `m7i-flex.large` (`x86_64`) for Free Tier compatibility and sufficient RAM.
* **S3 Bucket Naming & HTTP Endpoints:** Resolved global S3 namespace conflict by configuring `www.chaitanyanaik.site` in S3 and Route 53 and validating over HTTP.

## Proof of Execution
* **Full Project Documentation:** [Deployment & Architecture PDF](docs/aws-eks-s3-project-documentation.pdf)
* **Live Student Registration Application:**
  ![Live Web Application](screenshots/01-live-app-browser.jpg)
* **Amazon EKS Services (`frontend`, `backend`, `mariadb`):**
  ![EKS Services Running](screenshots/02-eks-services-running.png)
* **Amazon EKS Worker Nodes (`2x m7i-flex.large`):**
  ![EKS Worker Nodes](screenshots/03-eks-worker-nodes.png)

> **Note on Live URL:** All AWS resources (EKS cluster, EC2 nodes, ELB, EBS, ECR, and S3) have been decommissioned after verification to follow Cloud FinOps best practices and avoid idle hourly charges.
