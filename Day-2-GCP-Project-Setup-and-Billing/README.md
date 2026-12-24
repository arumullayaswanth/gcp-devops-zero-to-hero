# Day 2: GCP Project Setup and Billing

## Topics

- Projects, billing accounts, and quotas
- Creating and linking projects to billing
- Budget alerts and cost visibility
- Enabling essential APIs (Compute, Storage, etc.)

---

## 1. Projects, Billing Accounts, and Quotas

### Resource hierarchy

```
Organization (optional, needs Google Workspace / Cloud Identity)
 └── Folders (optional)
      └── Projects
           └── Resources (VMs, buckets, databases, ...)
```

With a personal free account you usually have no organization, so projects sit at the top level.

### Project

A project is the container for your resources, APIs, IAM permissions, and billing. Every resource belongs to exactly one project.

| Identifier | Description | Changeable? |
|-----------|-------------|-------------|
| Project name | Human-friendly label | Yes |
| Project ID | Globally unique string (for example `my-app-123456`), used in commands and APIs | No |
| Project number | Auto-generated numeric ID | No |

Use separate projects for separate environments (dev, staging, prod) or teams. This isolates permissions, quotas, and costs.

### Billing account

- A billing account holds the payment method and pays for usage.
- One billing account can be linked to many projects.
- A project can be linked to only one billing account at a time.
- A project with no billing account can only use free services that don't need billing, and most APIs won't work.

Key billing roles:

| Role | Purpose |
|------|---------|
| Billing Account Administrator | Manage the billing account and link projects |
| Billing Account User | Link projects to the billing account |
| Billing Account Viewer | View costs and reports |

### Quotas

Quotas cap how much of a resource you can use, to protect you from runaway usage and Google from abuse.

- **Rate quotas:** requests per time period (for example API calls per minute).
- **Allocation quotas:** how many resources you can hold (for example CPUs per region).
- New and free-trial accounts start with low limits (for example, a small number of vCPUs per region and no GPUs).
- View them at **IAM & Admin > Quotas & System Limits**. You can request an increase there.

## 2. Creating and Linking Projects to Billing

### Console

1. Click the project selector in the top bar, then **New Project**.
2. Enter a project name. Check the generated project ID (edit it now, because you can't change it later).
3. Choose the organization or folder, if shown.
4. Click **Create**.
5. Go to **Billing > Account management** (or **Billing > Linked billing account** inside the project).
6. Select your billing account and click **Set account** / **Link a billing account**.

### CLI (Cloud Shell)

```bash
# Create a project
gcloud projects create my-gcp-demo-12345 --name="GCP Demo"

# Make it the active project
gcloud config set project my-gcp-demo-12345

# Find your billing account ID
gcloud billing accounts list

# Link the project to billing
gcloud billing projects link my-gcp-demo-12345 \
  --billing-account=XXXXXX-XXXXXX-XXXXXX

# Verify
gcloud billing projects describe my-gcp-demo-12345
```

On older gcloud versions the billing commands live under `gcloud beta billing`.

### Deleting a project

```bash
gcloud projects delete my-gcp-demo-12345
```

Deleted projects enter a pending state for about 30 days and can be restored (`gcloud projects undelete`). After that they are permanently removed, along with all their resources. Billing stops for the project's resources once it is shut down.

## 3. Budget Alerts and Cost Visibility

A budget does **not** stop spending. It only sends notifications (unless you wire up automation).

### Create a budget

1. Go to **Billing > Budgets & alerts > Create budget**.
2. Name it and choose the scope (all projects, or selected projects/services).
3. Set the amount (for example $10 per month), or "last month's spend".
4. Add alert thresholds, for example 50%, 90%, and 100% of actual spend. You can also alert on forecasted spend.
5. Choose notifications: email to billing admins, and optionally a Pub/Sub topic for automation.
6. Click **Finish**.

CLI example:

```bash
gcloud billing budgets create \
  --billing-account=XXXXXX-XXXXXX-XXXXXX \
  --display-name="Monthly learning budget" \
  --budget-amount=10USD \
  --threshold-rule=percent=0.5 \
  --threshold-rule=percent=0.9 \
  --threshold-rule=percent=1.0
```

### Cost visibility tools

| Tool | Where | Use it for |
|------|-------|-----------|
| Billing overview | Billing > Overview | Current month cost and forecast |
| Reports | Billing > Reports | Filter and group costs by project, service, SKU, label |
| Cost table | Billing > Cost table | Line-item detail |
| Cost breakdown | Billing > Cost breakdown | Credits and savings |
| Billing export to BigQuery | Billing > Billing export | Custom queries and dashboards |
| Labels | On resources | Attribute cost to teams, apps, environments |

### Good habits

- Create a budget before you create any resources.
- Label resources (for example `env=dev`, `owner=yaswanth`).
- Check the billing report weekly while learning.
- Delete resources when you finish a lab.

## 4. Enabling Essential APIs

Most GCP services are off by default in a new project. You must enable an API before using it.

### Common APIs

| Service | API name |
|---------|----------|
| Compute Engine | `compute.googleapis.com` |
| Cloud Storage | `storage.googleapis.com` |
| IAM | `iam.googleapis.com` |
| Resource Manager | `cloudresourcemanager.googleapis.com` |
| Cloud Billing | `cloudbilling.googleapis.com` |
| Cloud SQL Admin | `sqladmin.googleapis.com` |
| Artifact Registry | `artifactregistry.googleapis.com` |
| Kubernetes Engine | `container.googleapis.com` |
| Cloud Build | `cloudbuild.googleapis.com` |
| Secret Manager | `secretmanager.googleapis.com` |
| Pub/Sub | `pubsub.googleapis.com` |
| Cloud Run | `run.googleapis.com` |

### Console

**APIs & Services > Library**, search for the API, and click **Enable**.

### CLI

```bash
# Enable several at once
gcloud services enable \
  compute.googleapis.com \
  storage.googleapis.com \
  iam.googleapis.com \
  cloudresourcemanager.googleapis.com

# List enabled APIs
gcloud services list --enabled

# Disable an API
gcloud services disable compute.googleapis.com
```

Enabling an API is free. You pay only for the resources you create with it.

## Hands-On Lab

1. Create a project named `gcp-zero-to-hero` (note the project ID).
2. Link it to your billing account.
3. Create a $10 monthly budget with alerts at 50%, 90%, and 100%.
4. Enable the Compute Engine and Cloud Storage APIs.
5. Open **Quotas & System Limits** and find the CPU quota for your nearest region.
6. Run `gcloud services list --enabled` and confirm the APIs show up.

## Day 2 Checklist

- [ ] Can explain project name vs project ID vs project number
- [ ] Can explain how a billing account relates to projects
- [ ] Created a project and linked billing
- [ ] Set a budget with alert thresholds
- [ ] Enabled the Compute and Storage APIs
- [ ] Found the Quotas page

## Cloud Shell CLI Reference

See [cloud-shell-commands.md](cloud-shell-commands.md) for billing and project check commands.

## Previous / Next

- [Day 1: Introduction to Cloud and GCP](../Day-1-Introduction-to-Cloud-and-GCP/README.md)
- [Day 3: IAM – Roles, Permissions, and Best Practices](../README.md#day-3-iam--roles-permissions-and-best-practices)
