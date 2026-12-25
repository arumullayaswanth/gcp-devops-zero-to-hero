## **1. Install Google Cloud CLI on your laptop**

Download the official installer:

[Google Cloud CLI – Windows installation](https://cloud.google.com/sdk/docs/install?utm_source=chatgpt.com)

- Download the Windows installer.
- Run the installer.
- Keep the option to install bundled Python enabled if prompted.
- Finish installation.

Open a new PowerShell terminal and verify:

```powershell
gcloud --version
```

## **2. Login to your Google account**

Open PowerShell or VS Code terminal:

```powershell
gcloud init
```

It will:

1. Open your browser.
2. Ask you to sign in.
3. Select your Google account: `yaswanth.arumulla@gmail.com`.
4. Select your GCP project.

Alternatively:

```powershell
gcloud auth login
```

## **3. Set your default GCP project**

Your current Cloud Shell project is:

`circular-genius-481305-u1`

Run:

```powershell
gcloud config set project circular-genius-481305-u1
```

## **4. Verify your connection**

```powershell
gcloud auth list
```

```powershell
gcloud config list
```

```powershell
gcloud projects list
```

If these commands return your account and projects, your laptop is connected!

## **5. Configure Application Default Credentials**

This is useful when developing applications locally using Google Cloud SDKs and APIs.

```powershell
gcloud auth application-default login
```

This opens your browser for authentication.

## **6. Test GCP access**

Try these commands:

```powershell
# Check billing accounts
gcloud billing accounts list

# List projects
gcloud projects list

# List Compute Engine instances
gcloud compute instances list

# List GKE clusters
gcloud container clusters list

# List storage buckets
gcloud storage buckets list
```

## **Expected architecture**

![Expected architecture](images/Expected%20architecture.png)
