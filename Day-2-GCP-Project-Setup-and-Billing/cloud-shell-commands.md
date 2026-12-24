# Day 2: Cloud Shell CLI Commands (Billing and Project Checks)

## 1. List all billing accounts

```bash
gcloud billing accounts list
```

Output:

```
ACCOUNT_ID: 0188B3-XXXXXX-XXXXXX
NAME: My Billing Account
OPEN: True
MASTER_ACCOUNT_ID:
```

Only open (active) billing accounts:

```bash
gcloud billing accounts list --filter="open=true"
```

Output:

```
ACCOUNT_ID: 0188B3-XXXXXX-XXXXXX
NAME: My Billing Account
OPEN: True
MASTER_ACCOUNT_ID:
```

Print only the account ID (handy for scripts):

```bash
gcloud billing accounts list --filter="open=true" --format="value(name)"
```

Output:

```
0188B3-XXXXXX-XXXXXX
```

If the list is empty, your account has no billing account, or you lack the **Billing Account Viewer** role on it.

## 2. Show the active account

```bash
gcloud auth list
```

Output:

```
Credentialed Accounts
ACTIVE: *
ACCOUNT: your-email@gmail.com

To set the active account, run:
    $ gcloud config set account `ACCOUNT`
```

Only the active account email:

```bash
gcloud config get-value account
```

Output:

```
Your active configuration is: [cloudshell-28707]
your-email@gmail.com
```

Active project:

```bash
gcloud config get-value project
```

Output:

```
Your active configuration is: [cloudshell-28707]
circular-genius-481305-u1
```

All active settings together:

```bash
gcloud config list
```

Output:

```
[accessibility]
screen_reader = True
[component_manager]
disable_update_check = True
[compute]
gce_metadata_read_timeout_sec = 30
[core]
account = your-email@gmail.com
disable_usage_reporting = False
project = circular-genius-481305-u1
universe_domain = googleapis.com
[metrics]
environment = devshell

Your active configuration is: [cloudshell-28707]
```

## 3. List projects and their billing account IDs

List all projects (compact view):

```bash
gcloud projects list --format="table(projectId,name)"
```

Output:

```
PROJECT_ID: circular-genius-481305-u1
NAME: My First Project

PROJECT_ID: community-ai-qa
NAME: Community AI QA

PROJECT_ID: foresightview
NAME: ForesightView

PROJECT_ID: gen-lang-client-0049236982
NAME: Gemini API

PROJECT_ID: studio-7101380740-3147c
NAME: Firebase app
```

(Trimmed. Your list shows every project you can access.)

Full list, with project numbers:

```bash
gcloud projects list
```

Output (one entry shown):

```
PROJECT_ID: circular-genius-481305-u1
NAME: My First Project
PROJECT_NUMBER: 667XXXXXXXXX
ENVIRONMENT:
```

Check billing for one project. Replace `PROJECT_ID` with a **real** project ID from the list above:

```bash
gcloud billing projects describe circular-genius-481305-u1
```

Output shows `billingAccountName` (`billingAccounts/XXXXXX-XXXXXX-XXXXXX`) and `billingEnabled` (`true` or `false`).

Show billing for **every** project in one go:

```bash
for p in $(gcloud projects list --format="value(projectId)"); do
  echo -n "$p -> "
  gcloud billing projects describe "$p" \
    --format="value(billingAccountName,billingEnabled)"
done
```

Projects with no billing account print a blank name and `False`. Projects you cannot read billing for may print a permission error. That is expected for projects you only have limited access to.

List all projects linked to one billing account:

```bash
gcloud billing projects list --billing-account=0188B3-XXXXXX-XXXXXX
```

---

## Mistake to avoid: using the placeholder `PROJECT_ID` literally

`PROJECT_ID` in the docs is a placeholder. If you type it as is, you get errors:

```bash
gcloud billing projects describe PROJECT_ID
```

```
ERROR: (gcloud.billing.projects.describe) INVALID_ARGUMENT: Request contains an invalid argument.
```

```bash
gcloud config set project PROJECT_ID
```

```
WARNING: INVALID_ARGUMENT: Request contains an invalid argument.
Are you sure you wish to set property [core/project] to PROJECT_ID?

Do you want to continue (Y/n)?  y

ERROR: (gcloud.config.set) The project property must be set to a valid project ID, not the project name [PROJECT_ID]
```

Fix: replace `PROJECT_ID` with a real ID from `gcloud projects list`:

```bash
gcloud config set project circular-genius-481305-u1
```

Use the **project ID** (for example `circular-genius-481305-u1`), not the project name ("My First Project") or the project number.

---

## Important Day 2 commands

### Projects

```bash
# Create a project
gcloud projects create my-gcp-demo-12345 --name="My Project"

# Show project details (name, number, state)
gcloud projects describe my-gcp-demo-12345

# Switch to a project
gcloud config set project my-gcp-demo-12345

# Delete a project (recoverable for about 30 days)
gcloud projects delete my-gcp-demo-12345

# Restore a deleted project
gcloud projects undelete my-gcp-demo-12345
```

### Link or unlink billing

```bash
# Link a project to a billing account
gcloud billing projects link my-gcp-demo-12345 \
  --billing-account=0188B3-XXXXXX-XXXXXX

# Unlink billing (resources that need billing stop working)
gcloud billing projects unlink my-gcp-demo-12345
```

### Budgets

```bash
# Create a $10 budget with alerts at 50%, 90%, 100%
gcloud billing budgets create \
  --billing-account=0188B3-XXXXXX-XXXXXX \
  --display-name="Monthly learning budget" \
  --budget-amount=10USD \
  --threshold-rule=percent=0.5 \
  --threshold-rule=percent=0.9 \
  --threshold-rule=percent=1.0

# List budgets
gcloud billing budgets list --billing-account=0188B3-XXXXXX-XXXXXX
```

### APIs

```bash
# Enable APIs
gcloud services enable compute.googleapis.com storage.googleapis.com

# List enabled APIs
gcloud services list --enabled

# Search available APIs
gcloud services list --available --filter="name:compute"

# Disable an API
gcloud services disable compute.googleapis.com
```

### Quotas

```bash
# Compute quotas for a region (CPUs, disks, IPs, ...)
gcloud compute regions describe us-central1 --format="yaml(quotas)"

# Project-wide compute quotas
gcloud compute project-info describe --format="yaml(quotas)"
```

(The Compute Engine API must be enabled first.)

### Help

```bash
gcloud billing --help
gcloud projects --help
gcloud <group> <command> --help
```

---

## Quick checklist

- [ ] `gcloud billing accounts list` shows your billing account
- [ ] `gcloud config get-value account` shows your email
- [ ] `gcloud config get-value project` shows the right project
- [ ] The billing loop shows `billingEnabled` as `True` for your lab project
- [ ] A budget exists and appears in `gcloud billing budgets list`

## Common errors

| Error | Cause and fix |
|-------|---------------|
| `INVALID_ARGUMENT: Request contains an invalid argument` | You typed the placeholder `PROJECT_ID` literally. Use a real project ID |
| `The project property must be set to a valid project ID, not the project name` | You passed a name or placeholder. Use the ID from `gcloud projects list` |
| `The project property is set to the empty string` | Run `gcloud config set project <real-project-id>` |
| `PERMISSION_DENIED` on billing commands | You need Billing Account Viewer/User/Administrator on the billing account |
| `API [...] not enabled` | Run `gcloud services enable <api>` and retry |
| Project ID already exists | Project IDs are globally unique. Choose another |
| Billing commands not found | Update gcloud (`gcloud components update`) or try `gcloud beta billing ...` |

[Back to Day 2](README.md)
