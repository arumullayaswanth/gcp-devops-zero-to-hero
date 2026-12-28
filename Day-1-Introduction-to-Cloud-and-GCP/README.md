# Day 1: Introduction to Cloud and GCP

## Topics

- What is Cloud Computing? Cloud vs Traditional IT
- Why GCP? GCP vs AWS vs Azure (with an honest comparison)
- Set up a GCP account and understand individual and company organizations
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
| **Region** | A geographic location of GCP data centers (e.g. East US) |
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

## 4. Set Up a GCP Free Account and Organization

Before creating a virtual machine, database or any other cloud resource, you need access to Google Cloud.

There are two common ways to get started:

```mermaid
flowchart TD
    GCP[Google Cloud] --> Personal[Individual account]
    GCP --> Company[Company account]
    Personal --> Gmail[Personal Google account]
    Gmail --> Standalone[Standalone organization or No organization]
    Standalone --> P1[Projects]
    Company --> Identity[Google Workspace or Cloud Identity]
    Identity --> Org[Organization]
    Org --> Folder[Folders - optional]
    Folder --> P2[Projects]
    Org --> P2
```

### 4.1 Individual account

If you are a student, developer or someone learning DevOps, you can start with a personal Google account.

**Steps to get started:**

1. Open [Google Cloud Free](https://cloud.google.com/free).
2. Click **Get started for free** and sign in with your Google account.
3. Select your country and review the terms.
4. Complete the account and payment verification process, if required.
5. Activate the Free Trial if you are eligible.
6. Open the [Google Cloud Console](https://console.cloud.google.com/).

Your projects may appear under a standalone organization or **No organization**, depending on your account setup.

Check the [official Free Trial and Free Tier information](https://docs.cloud.google.com/free/docs/free-cloud-features) for current credit amounts, duration, eligibility and limits. Do not upgrade to paid billing unless you understand the costs.

### 4.2 Company account

Suppose a company has development, testing, production and security teams. Each team needs its own resources, and the company needs to control who can access them.

Companies can use Google Workspace or Cloud Identity with a verified company domain to manage users and their Google Cloud organization centrally.

For example, consider a company called Tagent.

```text
Organization: tagent.cfd
│
├── Folder: Development
│   ├── Project: tagent-dev
│   └── Project: tagent-testing
│
├── Folder: Production
│   ├── Project: tagent-prod
│   └── Project: tagent-database
│
└── Folder: Security
    └── Project: tagent-monitoring
```

This is an example of how a company might organize its cloud resources, not a description of an existing deployment.

- **Organization:** The top-level resource for central administration, where applicable.
- **Folder:** An optional grouping of related projects.
- **Project:** A container for cloud resources such as virtual machines, databases and networks.
- **Resource:** An actual cloud service instance, such as a VM or storage bucket.
- **Billing account:** The account linked to projects to pay for billable usage.

Folders are optional. A company can also place projects directly under its organization.

### 4.3 Individual account vs company account

| Feature | Individual account | Company account |
|---------|--------------------|-----------------|
| Purpose | Learning and personal projects | Business applications |
| Identity | Personal Google account | Managed Google account |
| Users | Individual or small team | Multiple employees |
| Organization | Standalone organization or No organization, as applicable | Managed organization |
| Folders | Optional, where supported | Optional |
| Permissions | Project-level IAM and organization-level IAM where applicable | Centralized and project-level IAM |
| Example | GCP practice labs | Production infrastructure |

### 4.4 Verify your account using Cloud Shell

Open the Google Cloud Console and click the Cloud Shell terminal icon.

Check which account you are signed in with:

```bash
gcloud auth list
```

Check which organizations you can access:

```bash
gcloud organizations list
```

Check which projects you can access:

```bash
gcloud projects list
```

Check the currently selected project:

```bash
gcloud config get-value project
```

(Optional) Check the parent of an existing project:

```bash
gcloud projects describe PROJECT_ID --format="yaml(projectId,parent)"
```

Replace `PROJECT_ID` with your actual project ID. You may see empty results if you have no accessible organizations or projects. These commands do not create cloud resources.

### 4.5 Which account will we use in this course?

We will use a personal Google account for our practice labs. You do not need to purchase a domain or a Google Workspace subscription.

If you already have a company or university account, use it only if you have permission.

In Day 2, we will configure a learning project, understand billing and set a budget alert before creating billable resources. Remember that budget alerts notify you about spending but do not automatically stop charges.

**Official references:**

- [Google Cloud Free Trial and Free Tier](https://docs.cloud.google.com/free/docs/free-cloud-features)
- [Google Cloud organization resource](https://docs.cloud.google.com/resource-manager/docs/creating-managing-organization)
- [Standalone organizations](https://docs.cloud.google.com/resource-manager/docs/standalone-organization-overview)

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
