# Day 2: GCP Resource Hierarchy, Billing and Budget Alerts

Welcome to Day 2 of the **Google Cloud Platform (GCP) Zero to Hero** series.

Today, we will learn how to organize cloud resources, create a GCP project, manage billing, configure budget alerts, and enable the APIs required for upcoming hands-on labs.

## What You Will Learn Today

- Understand the GCP resource hierarchy.
- Understand organizations, folders, projects, and resources.
- Understand billing accounts and how they relate to projects.
- Create a project using the Google Cloud Console.
- Configure budget alerts to monitor cloud expenses.
- Enable core GCP APIs using the Console and Cloud Shell.
- Verify the project configuration.

---

## 1. GCP Resource Hierarchy

GCP uses a hierarchy to organize resources and manage access, security policies, and administration across teams and environments.

![GCP resource hierarchy](images/GCP%20resource%20hierarchy.png)


| Level | Description | Example |
| --- | --- | --- |
| Organization | Top-level container for an organization's cloud resources | example.com |
| Folder | Optional grouping of projects or other folders | Development, Production |
| Project | Main container for cloud services and resources | payments-dev |
| Resource | Individual cloud infrastructure or service | VM, storage bucket, database |

An organization is commonly associated with Google Workspace or Cloud Identity; standalone organizations are also supported. Personal learning projects may appear under **No organization**. Folders are optional and belong within an organization.

### Real-world use case

Imagine an e-commerce company with two teams: Payments and Shipment. Each team needs separate development and production environments. Creating independent projects helps administrators control access, configure policies, and track each team's usage.

---

## 2. Understanding GCP Projects

Resources such as Compute Engine VMs, Cloud Storage buckets, and Cloud SQL instances belong to a project.

A project provides a boundary for:

- Resource management
- IAM permissions (including inherited policies)
- API configuration
- Usage and cost reporting
- Quotas for many services

Multiple projects can share the same Cloud Billing account.

### Project identifiers

| Identifier | Description | Example |
| --- | --- | --- |
| Project name | Human-readable display name | GCP Zero to Hero |
| Project ID | Globally unique identifier used by the CLI and APIs | gcp-zero-to-hero-12345 |
| Project number | Numeric identifier assigned by Google Cloud | 123456789012 |

> The project ID must be globally unique. Choose your own unique ID if the example is unavailable.

---


## 3. Billing Accounts in GCP

![GCP Billing Accounts](images/gcp-billing-accounts.png)

### Important points

- A billing account can pay for multiple projects.
- A project can be linked to only one billing account at a time.
- An active billing account is required for many GCP services.
- Eligible Free Trial users receive a trial billing account. Check your account status and remaining credits in the Billing console.
- If you do not upgrade when your Free Trial ends, the trial billing account closes and trial resources may stop. Paid accounts can incur charges for usage outside remaining credits or applicable Free Tier limits.
- Free Tier does not mean every GCP service is free.

---

## Prerequisites

- A Google account with access to Google Cloud.
- Permission to create GCP projects and enable APIs.
- An active Cloud Billing account with appropriate permissions if billing is needed.
- Access to [Google Cloud Console](https://console.cloud.google.com/).
- Cloud Shell (available directly from the Console).

---

## Task 1: Create a New GCP Project

### Using Google Cloud Console

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Click the project selector in the top navigation bar.
3. Click **New Project**.
4. Enter the following details:

   | Field | Example |
   | --- | --- |
   | Project name | GCP Zero to Hero |
   | Project ID | gcp-zero-to-hero-12345 |
   | Organization / location | No organization, or your authorized organization/folder |

5. Click **Create**.
6. Select the newly created project.
7. Open **Billing** and confirm that the project is linked to the intended active billing account. If required, use **Link a billing account** and select an account you are authorized to use.

This project will be used for the upcoming labs.

### Using Cloud Shell (alternative)

Open Cloud Shell using the terminal icon in the Console.

Replace the example project ID with your own unique value.

```bash
export PROJECT_ID="gcp-zero-to-hero-12345"

gcloud projects create "$PROJECT_ID" --name="GCP Zero to Hero"
gcloud config set project "$PROJECT_ID"
```

If an organization or folder is required, supply the appropriate parent when creating the project.

### Verify the project

```bash
gcloud config get-value project
gcloud projects describe "$PROJECT_ID"
gcloud billing projects describe "$PROJECT_ID"
```

Check the billing status before provisioning paid resources.

---

## Task 2: Set Budget Alerts

Budget alerts help track spending and notify you when costs reach a specified threshold.

### Create a monthly budget

1. Open **Billing** in Google Cloud Console.
2. Select the billing account linked to your project.
3. Navigate to **Budgets & alerts**.
4. Click **Create budget**.
5. Enter the budget name: `gcp-learning-budget`.
6. Set the scope to your learning project and select the relevant services.
7. Set the budget period to monthly.
8. Set the budget amount to ₹1,000 (if your billing account uses INR; otherwise choose an appropriate amount in its currency).
9. Add actual-spend alert thresholds at **50%, 90%, and 100%**.
10. Enable email notifications for the appropriate billing recipients.
11. Save the budget.

### Example alert thresholds

| Threshold | Amount | Purpose |
| --- | ---: | --- |
| 50% | ₹500 | Early warning |
| 90% | ₹900 | Review spending |
| 100% | ₹1,000 | Budget amount reached |

> [!IMPORTANT]
> Ordinary budget alerts are notifications, not hard spending limits. They do not automatically stop VMs, disable billing, or prevent additional charges. Cost reporting and alerts can also be delayed. Monitor your resources and delete anything you no longer need.

---

## Task 3: Enable APIs for Core GCP Services

Many GCP services require their APIs to be enabled before you can use them in a project.

### Recommended APIs

| API | Service identifier | Purpose |
| --- | --- | --- |
| Compute Engine API | `compute.googleapis.com` | Virtual machine management |
| Cloud Storage API | `storage.googleapis.com` | Object storage management |
| Cloud Logging API | `logging.googleapis.com` | Log collection and analysis |
| Cloud Monitoring API | `monitoring.googleapis.com` | Metrics and alerting |
| Cloud Resource Manager API | `cloudresourcemanager.googleapis.com` | Project and resource hierarchy management |
| IAM Service Account Credentials API | `iamcredentials.googleapis.com` | Short-lived service account credentials |

### Method 1: Google Cloud Console

1. Select the learning project.
2. Navigate to **APIs & Services > Library**.
3. Search for each API listed above.
4. Open the API and click **Enable**.
5. Confirm the enabled APIs in **APIs & Services > Enabled APIs & services**.

### Method 2: Cloud Shell

Set your project ID if you have not already done so.

```bash
export PROJECT_ID="gcp-zero-to-hero-12345"

gcloud config set project "$PROJECT_ID"

gcloud services enable \
    compute.googleapis.com \
    storage.googleapis.com \
    monitoring.googleapis.com \
    logging.googleapis.com \
    cloudresourcemanager.googleapis.com \
    iamcredentials.googleapis.com \
    --project="$PROJECT_ID"
```

### Verify enabled APIs

```bash
gcloud services list --enabled --project="$PROJECT_ID"
```

Enabling APIs does not itself deploy a VM, database, or storage bucket. Charges may occur when you use billable services.

---

## Task 4: Create a Billing Account

A Cloud Billing account holds the payment method that pays for your projects. If you signed up for the Free Trial, a trial billing account was created for you. Create a new one only if you need an additional account or your trial account has closed.

### Using Google Cloud Console

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Open the navigation menu and select **Billing**.
3. Click **Manage billing accounts**.
4. Click **Create account**.
5. Enter the following details:

   | Field | Example |
   | --- | --- |
   | Account name | `gcp-learning-billing` |
   | Country | Your country of residence |
   | Currency | Your local currency (for example INR) |

6. Click **Continue**.
7. Enter or select your payment profile and payment method (credit/debit card or another method available in your country).
8. Click **Submit and enable billing**.

> [!IMPORTANT]
> The currency cannot be changed after the billing account is created. Choose carefully.

### Link the billing account to your project

1. Open **Billing** and select the new billing account.
2. Open **Account management**.
3. Click **Add projects** (or open the project's **Billing** page and click **Link a billing account**).
4. Select your learning project and confirm.

### Verify in Cloud Shell

```bash
# List billing accounts you can access
gcloud billing accounts list

# Confirm the project is linked to a billing account
gcloud billing projects describe "$PROJECT_ID"
```

The output of the second command should show `billingEnabled: true` and the new billing account in `billingAccountName`.

### Notes

- The person who creates the account becomes its **Billing Account Administrator**.
- One billing account can pay for many projects, but each project uses only one billing account at a time.
- Self-serve billing accounts are created in the Console. This course does not use a CLI command for this step.
- Set the budget alerts from Task 2 on the billing account you actually use.

---

## AWS vs GCP: Quick Comparison

| AWS | GCP |
| --- | --- |
| AWS Organizations | Google Cloud Organization |
| Organizational Unit (OU) | Folder |
| AWS Account | Project (rough equivalent) |
| Amazon EC2 | Compute Engine |
| Amazon S3 | Cloud Storage |
| Amazon EKS | Google Kubernetes Engine (GKE) |
| Amazon RDS | Cloud SQL |
| Amazon CloudWatch | Cloud Monitoring and Cloud Logging |
| AWS Budgets | Cloud Billing Budgets |

---

## Lab Completion Checklist

- [ ] Understand the GCP resource hierarchy.
- [ ] Create and select a new GCP project.
- [ ] Verify the linked billing account.
- [ ] Configure a monthly budget.
- [ ] Configure alerts at 50%, 90%, and 100%.
- [ ] Enable all six core APIs.
- [ ] Verify the enabled API list.

### Expected outcome

At the end of Day 2, you should have a configured GCP project with the required APIs enabled and budget notifications in place, ready for future hands-on experiments. No compute instances or databases are required for this lab.

## Interview Questions

1. What is the resource hierarchy in GCP?
2. What is the difference between a folder and a project?
3. What is the difference between a project name, ID, and number?
4. Can a billing account be linked to multiple projects?
5. Can one project use two billing accounts at the same time?
6. Does setting a budget automatically stop cloud resources?
7. Why do we need to enable APIs before using GCP services?
8. How would you separate development and production infrastructure in GCP?

## References

- [GCP Resource Hierarchy](https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)
- [Create and Manage Projects](https://cloud.google.com/resource-manager/docs/creating-managing-projects)
- [Google Cloud Free Program](https://cloud.google.com/free/docs/free-cloud-features)
- [Create Budgets and Budget Alerts](https://cloud.google.com/billing/docs/how-to/budgets)
- [gcloud services enable](https://cloud.google.com/sdk/gcloud/reference/services/enable)
- [Supplementary video lesson by Abhishek Veeramalla](https://www.youtube.com/watch?v=G9nGNBOPO88)

---

**Prepared by:** [Yaswanth Reddy Arumulla](https://github.com/arumullayaswanth)

**Next topic:** Day 3 — Identity and Access Management (IAM).
