# Deployment Guide: Campus Hub on GCP

This guide explains how to deploy the Campus Hub application to Google Cloud Platform (GCP) using **Cloud Run**.

## Prerequisites
1. [Google Cloud Account](https://console.cloud.google.com/)
2. [Google Cloud SDK (gcloud CLI)](https://cloud.google.com/sdk/docs/install) installed locally.
3. Docker installed (optional, if using local builds).

## 1. Project Setup
Enable the necessary services in your GCP project:
```bash
gcloud services enable run.googleapis.com containerregistry.googleapis.com cloudbuild.googleapis.com
```

## 2. Configuration
Ensure your `.env` file has the production variables set:
- `REACT_APP_CANVAS_API_URL`
- `REACT_APP_CANVAS_TOKEN`
- `REACT_APP_ANTHROPIC_API_KEY`

## 3. Build & Deploy (using Cloud Build)
This is the easiest method as it doesn't require Docker to be running locally.

```bash
# Submit to Cloud Build and tag the image
gcloud builds submit --tag gcr.io/[PROJECT_ID]/campus-hub .

# Deploy to Cloud Run
gcloud run deploy campus-hub \
  --image gcr.io/[PROJECT_ID]/campus-hub \
  --platform managed \
  --allow-unauthenticated \
  --region us-east1 \
  --set-env-vars="REACT_APP_CANVAS_TOKEN=your_token,REACT_APP_ANTHROPIC_API_KEY=your_key"
```
Replace `[PROJECT_ID]` with your actual Google Cloud Project ID.

## 4. Custom Domains
To use a custom domain (e.g., `hub.jmu.edu`):
1. Go to **Cloud Run** > **Manage Custom Domains**.
2. Click **Add Mapping**.
3. Follow the DNS verification steps provided by Google.

## 5. Monitoring & CI/CD
- **Monitoring**: Use **Google Cloud Observability** (formerly Stackdriver) to view logs and CPU/Memory usage.
- **CI/CD**: Connect your GitHub repository to **Cloud Build Triggers** for automatic deployments on every `git push`.
