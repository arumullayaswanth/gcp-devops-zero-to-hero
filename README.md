# GCP Zero to Hero

A 21-day, hands-on course that takes you from cloud basics to running real DevOps workloads on Google Cloud Platform (GCP).

## Course Outline

| Day | Topic |
|-----|-------|
| 1 | [Introduction to Cloud and GCP](#day-1-introduction-to-cloud-and-gcp) |
| 2 | [GCP Project Setup and Billing](#day-2-gcp-project-setup-and-billing) |
| 3 | [IAM: Roles, Permissions, and Best Practices](#day-3-iam--roles-permissions-and-best-practices) |
| 4 | [Compute Engine](#day-4-compute-engine--vms-ssh-types-of-compute-region-zone-and-much-more) |
| 5 | [Cloud Storage, Datastore, Pub/Sub](#day-5-cloud-storage--buckets-files-datastore-pubsub) |
| 6 | [VPC Networking: Subnets and Firewalls](#day-6-vpc-networking--subnets-and-firewalls) |
| 7 | [Load Balancing + Managed Instance Groups](#day-7-load-balancing--managed-instance-groups) |
| 8 | [Private App on Custom VPC + Regional External HTTP(S) LB + Custom Domain](#day-8-private-app-on-custom-vpc--regional-external-https-lb--custom-domain-godaddy--cloud-dns) |
| 9 | [Google Cloud CLI Deep Dive](#day-9-google-cloud-cli-deep-dive) |
| 10 | [Cloud SQL (PostgreSQL)](#day-10-cloud-sql-postgresql--setup-and-access) |
| 11 | [Docker on GCP](#day-11-docker-on-gcp--containerizing-apps) |
| 12 | [Artifact Registry](#day-12-artifact-registry--secure-image-storage) |
| 13 | [Intro to Kubernetes + GKE](#day-13-intro-to-kubernetes--gke) |
| 14 | [Deploy a Real App on GKE](#day-14-deploy-a-real-app-on-gke) |
| 15 | [Secret Manager](#day-15-secrets-manager--storing-api-keys-safely) |
| 16 | [Pub/Sub Messaging Basics](#day-16-pubsub--messaging-basics) |
| 17 | [Cloud Build CI/CD](#day-17-cloud-build--cicd) |
| 18 | [Terraform: Infrastructure as Code](#day-18-terraform--infrastructure-as-code) |
| 19 | [Real-Time DevOps Project](#day-19-real-time-devops-project) |
| 20 | [Serverless with Cloud Run and Functions](#day-20-serverless-with-cloud-run-and-functions) |
| 21 | [GCP Cost Optimization for DevOps](#day-21-gcp-cost-optimization-for-devops) |

---

## Day 1: Introduction to Cloud and GCP

- What is Cloud Computing? Cloud vs Traditional IT
- Why GCP? GCP vs AWS vs Azure (with an honest comparison)
- Set up a GCP free account
- Understanding the GCP Console and Cloud Shell

## Day 2: GCP Project Setup and Billing

- Projects, billing accounts, and quotas
- Creating and linking projects to billing
- Budget alerts and cost visibility
- Enabling essential APIs (Compute, Storage, etc.)

## Day 3: IAM – Roles, Permissions, and Best Practices

- GCP IAM basics: who can access what?
- Roles: Basic, Predefined, Custom
- Use case: give limited access to a junior teammate
- Principle of least privilege and real-world security tips

## Day 4: Compute Engine – VMs, SSH, Types of Compute, Region, Zone and much more

- Launch VMs and connect via SSH
- Install packages via startup scripts
- Create and use custom images
- Enable firewall rules for external access

## Day 5: Cloud Storage – Buckets, Files, Datastore, Pub/Sub

- Google Cloud storage services
- Comparison and differences between the services
- Focus on GCS: create buckets, upload/download files
- Object versioning, lifecycle policies (Coldline, Nearline)
- Static website hosting with GCS
- Bucket permissions (fine-grained vs uniform)

### Demo: GCS with a Compute Engine VM

- Create a GCS bucket and upload/download files
- Use a service account to give secure, keyless access
- Launch a Compute Engine VM with an attached IAM role
- Access GCS from inside the VM (read/write files)
- Learn project cleanup and what happens when a project is deleted

## Day 6: VPC Networking – Subnets and Firewalls

- Default vs Custom VPC
- IP ranges and subnet planning (CIDRs)
- Configure firewall rules (SSH, HTTP)
- Network tags and internal communication

## Day 7: Load Balancing + Managed Instance Groups

- Create MIGs for autoscaling web servers
- Set up an HTTP(S) Load Balancer with health checks
- Real-world HA example: app across 3 zones
- Add logging to monitor backend status

## Day 8: Private App on Custom VPC + Regional External HTTP(S) LB + Custom Domain (GoDaddy + Cloud DNS)

**What you'll build (end to end):**

- A custom VPC with public and private subnets, plus a proxy-only subnet
- A simple Python Flask app running on private VMs (no external IPs), managed by a Managed Instance Group
- A Regional External HTTP(S) Load Balancer in the public tier
- A public Cloud DNS zone mapped to a GoDaddy domain so the app is reachable via a friendly name
- Outbound internet for private VMs via Cloud NAT

## Day 9: Google Cloud CLI Deep Dive

- Introduction to the gcloud CLI and why DevOps engineers use it
- Configure projects, regions, zones, and authentication
- Create and manage resources (VMs, buckets, firewall rules) via CLI
- Compare UI vs CLI for the same tasks
- Real-world DevOps use case: automation with gcloud scripts

## Day 10: Cloud SQL (PostgreSQL) – Setup and Access

- Create a managed PostgreSQL database
- Secure access from a VM using private IP
- Manage DB users and backups
- Import/export database dumps

## Day 11: Docker on GCP – Containerizing Apps

- Install Docker on Compute Engine
- Write a simple JavaScript app and dockerize it
- Push the image to Docker Hub or Artifact Registry
- Run the container in the background with an exposed port

## Day 12: Artifact Registry – Secure Image Storage

- Set up private container repositories on Google Cloud
- Push/pull from a GCP VM
- Image tagging and versioning strategy (dev, staging, prod)
- Clean-up policies and access control

## Day 13: Intro to Kubernetes + GKE

- Kubernetes basics (pods, deployments, services)
- Understanding GKE
- GKE Autopilot mode
- Self-hosted vs managed Kubernetes clusters

## Day 14: Deploy a Real App on GKE

- Push your custom Docker app to Artifact Registry
- Deploy the app using `Deployment.yaml` and `Service.yaml`
- Expose it using a LoadBalancer service
- Rolling update and rollback demo

## Day 15: Secrets Manager – Storing API Keys Safely

- Why not to hardcode passwords or tokens
- Store and access secrets securely
- IAM-based access control for secrets
- Rotate secrets and audit access logs

## Day 16: Pub/Sub – Messaging Basics

- Use case: async processing in e-commerce
- Create a topic and publish messages
- Push vs Pull subscriptions
- Connect Pub/Sub with Cloud Functions (preview)

## Day 17: Cloud Build – CI/CD

- Set up Cloud Build with a GitHub trigger
- Create a `cloudbuild.yaml` file
- Auto-build a Docker image and push it to the registry
- Bonus: deploy to GKE as part of the pipeline

## Day 18: Terraform – Infrastructure as Code

- Install Terraform and configure it for GCP
- Write `.tf` files to create a VM, bucket, and firewall
- Store the state file in GCS
- Destroy infra with a single command (clean-up demo)

## Day 19: Real-Time DevOps Project

- Use Terraform to provision infrastructure
- Use Docker + Cloud Build for app containerization
- Store secrets securely
- Use GKE for deployment and Pub/Sub for async tasks
- Enable monitoring and alerts

## Day 20: Serverless with Cloud Run and Functions

- Intro to serverless architecture and when to use it
- Deploy a container to Cloud Run with autoscaling
- Create a small API using Cloud Functions
- Compare cost and simplicity vs GKE
- Real-life use cases: background jobs, webhooks

## Day 21: GCP Cost Optimization for DevOps

- Understand the billing breakdown: Compute, Network, Storage
- Tips to reduce cost:
  - Use preemptible (Spot) VMs
  - Use autoscaling for GKE and Cloud Run
  - Delete unused disks, snapshots, and IPs
  - Set up budget alerts and detailed reporting
  - Use Recommender and Policy Analyzer

---

## Prerequisites

- A Google account and a GCP free-tier account
- A basic understanding of Linux commands
- A laptop with a terminal and a browser

## Contributing

Issues and pull requests are welcome.
