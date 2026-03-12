# Quick Start — Deploy Your First App in Under 10 Minutes

This guide takes you from a new NEXUS AI account to a live, publicly accessible containerized application running in the cloud.

**Time required**: 5–10 minutes
**Prerequisites**: A web browser. No cloud account required for your first deployment.

---

## Overview

```
Step 1 — Create your account
Step 2 — Connect an AI provider
Step 3 — Choose a deployment target
Step 4 — Generate your application
Step 5 — Deploy and access your app
Step 6 — Explore logs, secrets, and rollbacks
```

---

## Step 1 — Create Your Account

1. Go to [nexusai.run/register](https://nexusai.run/register)
2. Enter your name, email, and password — or sign in with GitHub
3. Verify your email address
4. You will land on the NEXUS AI dashboard

> **No credit card required** to create an account. The Starter plan is available at $29/month when you are ready to deploy to production.

---

## Step 2 — Connect an AI Provider

The Application Generation Engine requires an AI provider API key to generate your application code.

1. From the dashboard, go to **Settings → AI Providers**
2. Click **Add Provider**
3. Select your provider:
   - **Anthropic** (Claude) — recommended for code generation quality
   - **OpenAI** (GPT-4) — widely used, good for most use cases
   - Any OpenAI-compatible API endpoint
4. Paste your API key
5. Click **Save**

NEXUS AI uses this key only to call the generation API on your behalf. The key is stored encrypted (AES-256-GCM) and never appears in logs or container images.

**Where to get an API key:**
- Anthropic: [console.anthropic.com](https://console.anthropic.com)
- OpenAI: [platform.openai.com/api-keys](https://platform.openai.com/api-keys)

---

## Step 3 — Choose a Deployment Target

For your first deployment, use **NEXUS AI Managed Infrastructure** — no cloud account setup required.

1. Go to **Settings → Providers**
2. NEXUS AI Managed is already available by default — no additional configuration needed

To deploy to your own AWS, GCP, or Azure account, see:
- [AWS App Runner setup](AWS-App-Runner)
- [Google Cloud Run setup](Google-Cloud-Run)
- [Azure Container Apps setup](Azure-Container-Apps)

---

## Step 4 — Generate Your Application

1. From the dashboard, click **New Project** or **Generate App**
2. In the prompt field, describe what you want to build. Be specific:

   **Good prompts:**
   ```
   Create a Node.js Express REST API with JWT authentication,
   a /health endpoint, and PostgreSQL database connection via environment variables
   ```
   ```
   Build a Python FastAPI service with two endpoints:
   GET /items and POST /items, using in-memory storage
   ```
   ```
   Create a simple Go HTTP server that returns "Hello from NEXUS AI"
   on GET / and runs on port 8080
   ```

3. Select your AI provider from the dropdown
4. Click **Generate**

NEXUS AI will produce:
- Application source files
- A `Dockerfile` optimized for containerized deployment
- Runtime configuration with secure defaults
- No hardcoded credentials, no plaintext secrets

You can review and edit the generated code in the Monaco editor before deploying.

---

## Step 5 — Deploy and Access Your App

1. Click **Deploy**
2. Select your deployment target (NEXUS AI Managed for first deploy)
3. Select environment: **Development**, **Staging**, or **Production**
4. Click **Confirm Deploy**

NEXUS AI will:
1. Build a container image from the generated code
2. Push the image to the container registry
3. Deploy the container to your chosen cloud target
4. Provision a public HTTPS endpoint
5. Begin streaming build logs in real time

**Watch the build live** in the Logs panel — you will see every build step as it executes.

When the status changes to **Running**, your application is live. Click the provided URL to access it.

> **Typical deploy time**: 2–4 minutes for NEXUS AI Managed. AWS App Runner and GCP Cloud Run are similar. Azure Container Apps may take 3–6 minutes on first deploy.

---

## Step 6 — Explore Logs, Secrets, and Rollbacks

### View live runtime logs
- Go to your deployment → **Logs** tab
- Switch between **Build Logs** (what happened during the container build) and **Runtime Logs** (your app's stdout/stderr in real time)

### Add a secret or environment variable
- Go to **Settings → Secrets**
- Click **Add Secret**
- Enter a key (e.g. `DATABASE_URL`) and value
- Click **Save**
- Redeploy — the secret will be injected at container startup, encrypted, never in plaintext

### Roll back to a previous version
- Go to your deployment → **History** tab
- Every previous deployment is listed with its version number, timestamp, and status
- Click **Restore** on any version to roll back instantly

---

## What to Do Next

Now that your first app is deployed, explore the platform:

| Topic | Guide |
|---|---|
| Deploy from a GitHub repo instead of generating | [Deploy from GitHub Repository](Deploy-from-GitHub-Repository) |
| Set up AWS, GCP, or Azure as your cloud target | [Cloud Provider Overview](Cloud-Provider-Overview) |
| Add team members and set permissions | [Role-Based Access Control](Role-Based-Access-Control) |
| Set up HIPAA-aligned infrastructure | [HIPAA Compliance](HIPAA-Compliance) |
| Use the REST API or MCP tools | [REST API Reference](REST-API-Reference) |
| Understand all platform features | [Application Generation Engine](Application-Generation-Engine) |

---

## Common First-Deploy Issues

**Build fails immediately**
- Check that your Dockerfile exposes the correct port
- Make sure the base image exists (NEXUS AI uses the generated Dockerfile directly)
- See [Common Build Failures](Common-Build-Failures)

**App deploys but returns 502 / not found**
- Your app is likely starting on the wrong port. The generated Dockerfile sets `PORT` as an environment variable — make sure your app reads from `process.env.PORT` (Node.js) or `os.environ.get("PORT", 8080)` (Python)

**AI generation produces empty output**
- Check that your API key is valid and has sufficient credits
- Try a shorter, more specific prompt

---

## Frequently Asked Questions

**Do I need a cloud account to get started?**
No. NEXUS AI Managed Infrastructure is included on all plans and requires no external cloud account setup. You can deploy immediately after creating an account.

**Can I use my own AWS or GCP account?**
Yes. Connect your cloud account in Settings → Providers. See [AWS App Runner](AWS-App-Runner) or [Google Cloud Run](Google-Cloud-Run) for setup instructions.

**What languages and frameworks are supported?**
Any language or framework that runs in a Docker container. The Application Generation Engine has strong support for Node.js, Python, Go, Java, Ruby, PHP, and Rust. If it can be containerized, NEXUS AI can deploy it.

**Is there a free tier?**
There is no free tier, but the Starter plan at $29/month gives full access to the platform. No credit card is required to create an account and explore.

**How is my API key protected?**
API keys are encrypted with AES-256-GCM before storage. They are never logged, never included in container images, and never transmitted in plaintext.

---

*Next: [Creating Your First Deployment](Creating-Your-First-Deployment) — deeper walkthrough of deployment options and configuration*
