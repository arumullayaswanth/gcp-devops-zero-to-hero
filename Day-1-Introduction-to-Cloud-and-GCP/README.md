# Day 1: Introduction to Cloud and GCP

## Topics

- What is Cloud Computing? Cloud vs Traditional IT
- Why GCP? GCP vs AWS vs Azure (with an honest comparison)
- Set up a GCP free account
- Understanding the GCP Console and Cloud Shell

---

## 1. What is Cloud Computing?

Cloud computing means renting computing resources (servers, storage, databases, networking, software) over the internet from a provider and paying only for what you use. You don't buy or maintain the hardware.

### Service models

| Model | You manage | Provider manages | GCP example |
|-------|-----------|------------------|-------------|
| IaaS | OS, runtime, app, data | Hardware, virtualization, network | Compute Engine |
| PaaS | App and data | Everything below the app | App Engine, Cloud Run |
| SaaS | Just use it | Everything | Google Workspace |

### Deployment models

- **Public cloud:** shared provider infrastructure (GCP, AWS, Azure).
- **Private cloud:** infrastructure dedicated to one organization.
- **Hybrid cloud:** on-premises plus public cloud together.
- **Multi-cloud:** more than one public cloud provider.

## 2. Cloud vs Traditional IT

| Area | Traditional IT | Cloud |
|------|---------------|-------|
| Upfront cost | High (buy servers, racks, licenses) | Low (pay as you go) |
| Provisioning time | Weeks to months | Minutes |
| Scaling | Buy for peak load, often idle | Scale up/down on demand |
| Maintenance | Your team patches and replaces hardware | Provider handles the hardware |
| Availability | You build redundancy and DR | Multiple zones and regions built in |
| Cost model | CapEx | OpEx |
| Risk | Over- or under-provisioning | Bill surprises if unmanaged |

Cloud is not always cheaper. Steady, predictable workloads can cost less on owned hardware, and there are data residency or latency cases that favor on-premises.


## Key Vocabulary

| Term | Simple Meaning |
|------|----------------|
| **Virtualization** | One physical server split into many virtual computers |
| **Virtual Machine (VM)** | A computer made by software, not hardware |
| **API** | A way for one software to talk to another |
| **Region** | A geographic location of Azure data centers (e.g. East US) |
| **Availability Zone** | Physically separate data centers inside a region |
| **Scalability** | Add/remove resources as workload changes |
| **Elasticity** | Resources adjust automatically with demand |
| **Agility** | Create and change infrastructure in minutes |
| **High Availability** | Keep the app running with little downtime |
| **Fault Tolerance** | One part fails, the system keeps working |
| **Disaster Recovery** | Recover the app after a major outage |
| **Load Balancing** | Spread traffic evenly across servers |

---

## 3. Why GCP? GCP vs AWS vs Azure

### Where each stands

| Area | GCP | AWS | Azure |
|------|-----|-----|-------|
| Market share | Third | First | Second |
| Service breadth | Smaller catalog | Largest | Large, strong enterprise tie-ins |
| Strengths | Kubernetes (GKE), data/analytics (BigQuery), AI/ML, global network | Maturity, ecosystem, most services and regions | Microsoft integration (Active Directory, Office, Windows Server) |
| Networking | Global VPC (one VPC spans regions) | VPC is regional | VNet is regional |
| Billing | Per-second billing, sustained/committed use discounts | Per-second for most compute, Savings Plans | Per-second for most compute, Reservations |
| Learning curve | Simpler, consistent console and IAM | Steep, many overlapping services | Moderate, familiar to Windows admins |
| Job market | Smaller, growing | Largest | Large, enterprise-heavy |

### Honest take

- **Choose GCP** for Kubernetes, data analytics, and ML workloads, or when you want a clean, simple platform.
- **Choose AWS** when you need the widest service choice, the biggest community, or the most job openings.
- **Choose Azure** when your company already runs on Microsoft products.
- GCP has fewer regions and services than AWS, and a smaller third-party ecosystem and hiring pool.
- The core concepts (compute, storage, networking, IAM) carry over between all three. Learning one makes the others easier.

### Service name mapping

| Concept | GCP | AWS | Azure |
|---------|-----|-----|-------|
| Virtual machines | Compute Engine | EC2 | Virtual Machines |
| Object storage | Cloud Storage | S3 | Blob Storage |
| Managed Kubernetes | GKE | EKS | AKS |
| Serverless functions | Cloud Functions | Lambda | Functions |
| Managed SQL | Cloud SQL | RDS | Azure SQL |
| Data warehouse | BigQuery | Redshift | Synapse |
| IAM | Cloud IAM | IAM | Entra ID / RBAC |

## 4. Set Up a GCP Free Account

Check the current offer at <https://cloud.google.com/free>, since terms change.

At the time of writing, you get:

- A **free trial credit** (historically $300, valid for 90 days) for new customers.
- **Always Free** usage limits on some products (for example, one e2-micro VM per month in certain US regions, 5 GB of Cloud Storage, and a monthly free tier of BigQuery queries).

### Steps

1. Go to <https://cloud.google.com/free> and click **Get started for free**.
2. Sign in with a Google account.
3. Choose your country and accept the terms.
4. Enter account type, address, and a payment method (credit/debit card). Google uses it for identity verification. You are not charged unless you manually upgrade to a paid account.
5. Complete the sign-up. You land in the Cloud Console with a default project.

### Tips

- Use a personal Google account for learning, not your employer's.
- Set a budget alert on Day 2 before you create resources.
- The free trial ends when the credit runs out or the time expires, whichever comes first. Resources stop until you upgrade.

## 5. Understanding the GCP Console and Cloud Shell

### Cloud Console

Web UI at <https://console.cloud.google.com>.

Key parts:

- **Project selector** (top bar): the project you are working in.
- **Navigation menu** (top left): all products grouped by category.
- **Search bar**: fastest way to find any service or resource.
- **Cloud Shell button** (top right): opens a terminal.
- **Notifications and Activity**: status of operations.
- **Billing and IAM & Admin**: costs, users, and permissions.

### Cloud Shell

A free, browser-based Linux terminal with a temporary VM behind it.

- Comes with `gcloud`, `kubectl`, `terraform`, `git`, `docker`, and editors preinstalled.
- Already authenticated as your logged-in user.
- Includes the **Cloud Shell Editor** (a VS Code-style editor) and a web preview for ports.
- 5 GB persistent `$HOME` directory. Anything outside `$HOME` is lost when the VM recycles.
- Sessions time out after inactivity.

### Try it

Open Cloud Shell and run:

```bash
# Who am I logged in as?
gcloud auth list

# Which project is active?
gcloud config list project

# List projects you can access
gcloud projects list

# Check the OS and tools
cat /etc/os-release
gcloud version
terraform version
```

## Day 1 Checklist

- [ ] Can explain IaaS, PaaS, and SaaS
- [ ] Can name three differences between cloud and traditional IT
- [ ] Created a GCP free account
- [ ] Opened the Console and found the navigation menu and search bar
- [ ] Opened Cloud Shell and ran `gcloud auth list`

## Next

[Day 2: GCP Project Setup and Billing](../README.md#day-2-gcp-project-setup-and-billing)
