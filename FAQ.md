# Frequently Asked Questions

Complete answers to the most common questions about NEXUS AI — what it is, how it works, pricing, cloud providers, security, compliance, and enterprise features.

---

## Table of Contents

- [General](#general)
- [Getting Started](#getting-started)
- [Application Generation](#application-generation)
- [Deployment & Cloud Providers](#deployment--cloud-providers)
- [Pricing & Plans](#pricing--plans)
- [Secrets & Security](#secrets--security)
- [Teams & Access Control](#teams--access-control)
- [HIPAA & Compliance](#hipaa--compliance)
- [Rollbacks & Versioning](#rollbacks--versioning)
- [Observability & Logs](#observability--logs)
- [Enterprise](#enterprise)
- [API & Integrations](#api--integrations)
- [Troubleshooting](#troubleshooting)

---

## General

### What is NEXUS AI?

NEXUS AI is an AI-native DevOps platform that turns natural language prompts into production-ready containerized applications and deploys them to AWS, Google Cloud, Azure, or NEXUS AI-managed infrastructure. It handles the full application lifecycle: code generation, container builds, deployment orchestration, secrets management, real-time observability, and one-click rollbacks — all from a single platform.

### What problem does NEXUS AI solve?

AI tools like ChatGPT and Claude can rapidly generate application code, but getting that code into production still requires deep DevOps expertise: writing Dockerfiles, configuring CI/CD pipelines, managing cloud provider credentials, setting up observability, and handling secrets. NEXUS AI automates the entire path from AI-generated code to live production application.

### Who is NEXUS AI for?

- **SaaS founders** who want to deploy AI-generated apps without a DevOps engineer
- **Platform and DevOps teams** standardizing deployment workflows across an organization
- **AI product builders** who generate code with LLMs and need a reliable production path
- **Healthcare and fintech teams** needing HIPAA-aligned infrastructure with audit trails
- **Enterprises** with multi-cloud mandates (AWS + GCP + Azure) and compliance requirements

### How is NEXUS AI different from Vercel, Railway, or Render?

NEXUS AI is the only platform that combines AI code generation with multi-cloud deployment (AWS, GCP, and Azure simultaneously), customer-owned cloud accounts, production-grade versioned rollbacks, HIPAA-aligned controls, and a unified control plane for the entire application lifecycle. Vercel is optimized for frontend/serverless. Railway and Render are single-cloud platforms without AI generation or enterprise compliance features.

### Is NEXUS AI a cloud provider?

No. NEXUS AI is a deployment control plane that sits on top of cloud providers. You deploy your workloads to AWS, Google Cloud, Azure, or NEXUS AI-managed infrastructure — NEXUS AI orchestrates the process. Enterprise customers can deploy entirely within their own cloud accounts.

### Does NEXUS AI have vendor lock-in?

No. NEXUS AI deploys standard Docker containers to standard cloud services (AWS App Runner, GCP Cloud Run, Azure Container Apps). Your container images, source code, and configuration are always yours. You can move workloads between cloud providers or away from NEXUS AI at any time.

---

## Getting Started

### How do I create an account?

Go to [nexusai.run/register](https://nexusai.run/register). Sign up with email and password or with your GitHub account. No credit card required to create an account.

### Do I need a cloud account to get started?

No. NEXUS AI Managed Infrastructure is included on all plans and works immediately without any external cloud setup. When you are ready to deploy to your own AWS, GCP, or Azure account, you can connect it in Settings → Providers.

### How long does the first deployment take?

Typically 2–4 minutes for a generated app deploying to NEXUS AI Managed Infrastructure. Deploying to your own cloud provider adds 1–3 minutes for the first deploy (subsequent deploys are faster due to layer caching).

### What do I need to deploy my first app?

1. A NEXUS AI account (free to create)
2. An AI provider API key (Anthropic or OpenAI) — for code generation
3. A text description of what you want to build

That is all. No cloud account, no CLI, no Docker knowledge required for the first deployment.

### Can I import an existing project instead of generating a new one?

Yes. NEXUS AI supports three input methods:
- **AI generation** — describe your app, NEXUS AI builds it
- **GitHub repository** — connect a repo and deploy from source
- **Container image** — provide a pre-built Docker image URL

---

## Application Generation

### What can the Application Generation Engine build?

Any application that runs in a Docker container. It has strong support for:
- **Node.js** (Express, Fastify, NestJS, Next.js API routes)
- **Python** (FastAPI, Flask, Django)
- **Go** (net/http, Gin, Echo)
- **Java** (Spring Boot)
- **Ruby** (Rails, Sinatra)
- **PHP** (Laravel, plain PHP)
- **Rust** (Actix, Axum)

If a runtime can be containerized, NEXUS AI can generate and deploy it.

### How do I write a good prompt?

Be specific about:
- The language and framework (e.g., "Node.js Express" not just "an API")
- The key endpoints or features
- Any external dependencies (PostgreSQL, Redis, etc.)
- The port to listen on (default is 8080 unless specified)

**Example of a good prompt:**
```
Create a Python FastAPI service with:
- GET /products — returns a list of products from PostgreSQL
- POST /products — creates a new product
- JWT authentication on all endpoints
- DATABASE_URL read from environment variables
- Runs on port 8080
```

### Does NEXUS AI generate a Dockerfile?

Yes. Every generated application includes a production-optimized Dockerfile with correct base images, multi-stage builds where appropriate, and no hardcoded credentials.

### Can I edit the generated code before deploying?

Yes. Generated code is displayed in a Monaco editor (the same engine as VS Code) and you can modify any file before deploying.

### What AI providers can I use for generation?

- **Anthropic Claude** (claude-haiku-4-5, claude-sonnet-4-6, and above) — recommended
- **OpenAI** (GPT-4, GPT-4o, and above)
- Any **OpenAI-compatible API** endpoint

You supply your own API key. NEXUS AI uses it to call the provider on your behalf and does not share keys between customers.

---

## Deployment & Cloud Providers

### Which cloud providers does NEXUS AI support?

| Provider | Service | Available On |
|---|---|---|
| AWS | App Runner | Pro, Healthcare Pro, Enterprise |
| Google Cloud | Cloud Run | Starter and above |
| Azure | Container Apps | Pro, Healthcare Pro, Enterprise |
| NEXUS AI | Managed Infrastructure | All plans |
| On-premises | Self-hosted | Enterprise |

### Can I deploy to multiple cloud providers simultaneously?

Yes, on Pro and above. You can run the same application on AWS, GCP, and Azure concurrently from a single dashboard.

### What is NEXUS AI Managed Infrastructure?

NEXUS AI Managed Infrastructure is a shared containerized runtime operated by NEXUS AI. It is the fastest way to start because it requires no cloud account configuration. It is suitable for development, staging, and early production workloads. For regulated workloads or workloads requiring private, isolated runtimes, use your own cloud account.

### Can I deploy into my own AWS account?

Yes. Connect your AWS account in Settings → Providers by providing the required IAM credentials. NEXUS AI will deploy directly to AWS App Runner within your account. Your data stays in your AWS environment.

### Can I deploy into my own Google Cloud account?

Yes. Connect a GCP service account in Settings → Providers. NEXUS AI deploys to Google Cloud Run within your GCP project. See [Google Cloud Run](Google-Cloud-Run) for required permissions.

### Can I deploy into my own Azure account?

Yes, on Pro and above. Connect your Azure subscription and resource group in Settings → Providers. NEXUS AI deploys to Azure Container Apps within your Azure environment.

### Does NEXUS AI support on-premises or air-gapped deployments?

Yes, for Enterprise customers. NEXUS AI can be deployed entirely within your own on-premises or air-gapped environment. Contact [nexusai.run/contact](https://nexusai.run/contact) for details.

### What happens if my cloud provider goes down?

NEXUS AI is a control plane — if your cloud provider has an outage, the running containers continue operating (they are independent of NEXUS AI). The dashboard and deploy operations may be affected until the provider recovers.

### Can I use a custom domain?

Yes. Custom domains can be added in the deployment settings. NEXUS AI provisions DNS and SSL automatically for NEXUS AI Managed deployments. For your own cloud account, you configure the domain through your cloud provider's DNS.

---

## Pricing & Plans

### How much does NEXUS AI cost?

| Plan | Price |
|---|---|
| Starter | $29/month |
| Pro | $149/month |
| Healthcare Starter | $149/month |
| Healthcare Pro | $299/month |
| Enterprise | Custom — contact sales |

### What is included in the Starter plan?

- Application Generation Engine
- NEXUS AI Managed Infrastructure (shared runtime)
- Google Cloud Run deployment target
- 2 concurrent active deployments
- Public HTTPS endpoint
- Community support

### What is included in the Pro plan?

Everything in Starter plus:
- Multi-cloud: AWS App Runner, Google Cloud Run, Azure Container Apps
- 5 active deployments, up to 10 concurrent containers
- Versioned deployments with one-click rollback
- Real-time build and runtime observability
- Encrypted secrets vault
- Team access with RBAC
- Email support

### What are the Healthcare plans?

Healthcare plans include HIPAA-aligned infrastructure controls, full audit logs, and RBAC suitable for regulated healthcare workloads. Healthcare Starter is $149/month. Healthcare Pro is $299/month and adds versioned deployments, extended audit retention, and additional compliance controls. BAAs are available for these plans.

### Is there a free tier or free trial?

There is no permanent free tier or time-limited trial. The Starter plan at $29/month provides full platform access. You can create an account and explore the interface without a credit card.

### Can I cancel anytime?

Yes. Monthly plans can be cancelled at any time with no cancellation fee. Access continues until the end of the current billing period. Annual plans follow the terms of your contract.

### Can I change my plan?

Yes. Upgrade or downgrade at any time from your account settings. Upgrades take effect immediately. Downgrades take effect at the start of the next billing cycle.

### Do cloud provider costs appear on my NEXUS AI bill?

No. If you deploy to your own AWS, GCP, or Azure account, cloud provider costs are billed directly by the cloud provider to your account. NEXUS AI only charges the platform fee.

---

## Secrets & Security

### How are secrets stored?

Secrets are encrypted with AES-256-GCM before being written to the database. The encryption key is separate from the database. Secrets are decrypted only at container startup and injected as environment variables. They are never stored in plaintext, never written to logs, and never included in container images.

### Can secrets appear in build logs or runtime logs?

No. NEXUS AI explicitly prevents secret values from appearing in build output or runtime logs. If you accidentally include a secret value in your application code and it is logged by your application, NEXUS AI cannot prevent that — but secrets managed through the Secrets Vault are never exposed by the platform.

### How do I rotate a secret?

Go to Settings → Secrets, edit the secret value, and save. Redeploy your application to pick up the new value. The old value is overwritten and no longer stored.

### What encryption is used?

- **At rest**: AES-256-GCM for secrets and sensitive configuration
- **In transit**: TLS 1.2 minimum, TLS 1.3 preferred for all connections
- **API keys**: Encrypted with AES-256-GCM, never logged or transmitted in plaintext

### Is my application code stored by NEXUS AI?

Generated application code is temporarily used during the build process to create the container image. Built container images are stored in the container registry associated with your cloud provider. For NEXUS AI Managed deployments, images are stored in NEXUS AI's registry until the deployment is deleted.

### What is tenant isolation?

Each NEXUS AI organization runs in a fully isolated context. No application runtime, storage, network, or configuration is shared between different customer organizations. Enterprise customers can additionally run in fully private runtimes within their own cloud accounts.

### Does NEXUS AI have a bug bounty or responsible disclosure program?

Contact security@nexusai.run to report security vulnerabilities. We take all reports seriously and respond promptly.

---

## Teams & Access Control

### What roles are available?

| Role | Capabilities |
|---|---|
| Owner | Full access — billing, settings, delete org, all operations |
| Admin | All operations except billing and org deletion |
| Member | Deploy, view logs, manage secrets for assigned projects |

### How do I invite team members?

Go to Settings → Team → Invite Member. Enter the email address and select a role. The invited user will receive an email with a link to join the organization.

### Can I restrict access to specific deployments or projects?

Role permissions apply at the organization level on standard plans. Enterprise plans support granular project-level access controls.

### Does NEXUS AI support SSO?

Yes, for Enterprise plans. NEXUS AI supports SAML 2.0 and OIDC-based SSO with providers such as Okta, Azure Active Directory, Google Workspace, and any standards-compliant identity provider. Contact sales to configure SSO for your organization.

### What happens if an organization member leaves?

The Owner or Admin can remove the user from Settings → Team. Removing a user immediately revokes their access to all organization resources.

---

## HIPAA & Compliance

### Is NEXUS AI HIPAA compliant?

NEXUS AI provides HIPAA-aligned technical safeguards — including tenant isolation, encrypted secrets, audit logs, and customer-owned cloud deployments — designed to support customer HIPAA compliance programs. Customers remain responsible for their overall compliance posture, application logic, data classification, internal policies, and HIPAA program governance. NEXUS AI is not a HIPAA-certified entity.

### Does NEXUS AI sign a Business Associate Agreement (BAA)?

Yes. BAAs are available for Enterprise and Healthcare Pro customers. Contact [nexusai.run/contact](https://nexusai.run/contact) to request a BAA.

### What HIPAA-aligned controls does NEXUS AI provide?

- Container-level isolation per deployment (no shared runtime between tenants)
- AES-256-GCM encrypted secrets, runtime injection only
- Full audit logs: every deployment, secret access, configuration change, and login
- Role-based access control with least-privilege policies
- Customer-owned cloud deployment (Enterprise) — data never leaves your environment
- Region-based data residency control
- SSO with SAML / OIDC (Enterprise) for workforce access management
- IP allowlisting and private network controls (Enterprise)

### Can we deploy into our own cloud account for HIPAA workloads?

Yes. Enterprise customers can deploy NEXUS AI entirely within their own AWS, GCP, or Azure accounts. Application data, logs, and container images remain within the customer's cloud environment.

### Where is customer data stored?

Application containers are deployed to the cloud region selected by the customer. For NEXUS AI Managed deployments, infrastructure is hosted in US regions by default. Enterprise customers choose their own regions within their cloud accounts.

### Is data shared between tenants?

No. NEXUS AI enforces full tenant isolation. No application runtime, storage, or configuration is shared between different customer organizations. Enterprise plans add fully private runtimes within customer-owned cloud environments.

### Do you support audit logging for HIPAA compliance?

Yes. NEXUS AI logs all deployment events, secret access events, configuration changes, and user authentication events. Logs include timestamp, user identity, action, resource, and outcome. Audit logs are available in the dashboard and can be exported. Healthcare Pro and Enterprise plans include extended audit log retention.

### Can we restrict network access to our deployments?

Yes. Enterprise deployments support IP allowlisting, private VPC networks, and air-gapped environments.

---

## Rollbacks & Versioning

### How does versioning work?

Every deployment in NEXUS AI creates an immutable, numbered version. Version 1 is the first deploy. Version 2 is the next deploy. Each version captures the container image, configuration, and secrets state at the time of deployment.

### How do I roll back to a previous version?

Go to your deployment → History tab. Every previous version is listed with its version number, timestamp, and status. Click **Restore** to roll back. The previous container image is re-deployed with no rebuild required. Rollback typically takes under 60 seconds.

### Does rolling back affect secrets?

No. Secrets are managed separately from deployments. Rolling back a deployment restores the container image and runtime configuration but does not change current secret values. If you need to restore previous secret values, update them manually in Settings → Secrets before rolling back.

### Which plans include rollbacks?

One-click versioned rollbacks are available on Pro, Healthcare Pro, and Enterprise plans. Starter plan deployments are versioned but rollback requires a manual redeploy.

### How many previous versions are retained?

All versions are retained as long as the project exists. There is no automatic version pruning.

---

## Observability & Logs

### What logs are available?

- **Build logs**: Every step of the container build process, streamed in real time via WebSocket
- **Runtime logs**: stdout and stderr from your running container, streamed live

### How long are logs retained?

Log retention depends on plan. Logs are available in the dashboard for the lifetime of the deployment. Exporting logs for long-term retention is available on Pro and above.

### Can I search or filter logs?

Yes. The log viewer supports text search and filtering by time range. Full-text log search is available on Pro and above.

### Are health checks available?

Yes. Configure a health check endpoint (e.g., `/health`) in your deployment settings. NEXUS AI polls this endpoint at configurable intervals. Failed health checks are flagged in the dashboard and can trigger alerts.

### Can I set up alerts for deployment failures?

Webhook-based alerts for deployment status changes are available on Pro and above. See [Webhooks](Webhooks).

---

## Enterprise

### What does the Enterprise plan include?

- Everything in Pro
- Deployment into customer-owned AWS, GCP, or Azure accounts
- Private build and runtime isolation
- Unlimited deployments, containers, and versions
- Advanced audit logs with configurable retention
- SSO (SAML / OIDC)
- IP allowlisting and private network controls
- Air-gapped and on-premises deployment support
- Unlimited team members
- Dedicated support with SLA
- HIPAA / SOC-ready infrastructure patterns
- BAA available

### Can NEXUS AI be deployed on-premises?

Yes. Enterprise customers can run NEXUS AI entirely within their own on-premises or air-gapped environment. This includes the control plane, container registry, and runtime infrastructure. Contact sales for details.

### What does the Enterprise onboarding process look like?

1. Initial call with the NEXUS AI sales team
2. Technical requirements review (cloud provider, compliance needs, SSO, network controls)
3. Custom contract and BAA (if required)
4. Dedicated onboarding session with your engineering team
5. Ongoing dedicated support channel

Contact [nexusai.run/contact](https://nexusai.run/contact) to start the process.

### Is there a minimum contract length for Enterprise?

Enterprise plans are typically annual contracts. Month-to-month Enterprise arrangements are available; contact sales for pricing.

---

## API & Integrations

### Does NEXUS AI have a REST API?

Yes. NEXUS AI exposes a full REST API for all platform operations. See [REST API Reference](REST-API-Reference) for endpoints, authentication, and examples.

### Does NEXUS AI support MCP (Model Context Protocol)?

Yes. NEXUS AI provides a full suite of MCP tools that allow AI assistants and automation pipelines to interact with the platform:

- `nexusai_deploy_create` — create a deployment from a container image
- `nexusai_deploy_source` — deploy from a Git repository
- `nexusai_deploy_status` — get deployment status and health
- `nexusai_deploy_logs` — retrieve build or runtime logs
- `nexusai_deploy_rollback` — roll back to a previous version
- `nexusai_deploy_scale` — scale container replicas
- `nexusai_deploy_stop` / `nexusai_deploy_start` — lifecycle control
- `nexusai_secrets_list` / `nexusai_secrets_create` — secrets management
- `nexusai_domains_add` / `nexusai_domains_verify` — custom domain management
- `nexusai_db_inspect_schema` — AI-powered database schema introspection
- `nexusai_db_query_preview` / `nexusai_db_execute` — sandboxed query execution

See [MCP Tools Reference](MCP-Tools-Reference) for full parameter documentation.

### Can I deploy from GitHub automatically?

Yes. Connect your GitHub repository in the deployment settings. NEXUS AI can trigger new deployments on push to a specified branch. See [GitHub Integration](GitHub-Integration).

### Does NEXUS AI support webhooks?

Yes. Outgoing webhooks can be configured for deployment lifecycle events (deploy started, deploy succeeded, deploy failed, rollback completed). See [Webhooks](Webhooks).

---

## Troubleshooting

### My build failed — what should I check first?

1. Open the build logs — the failure reason is usually in the last 10 lines
2. Check that your Dockerfile (if custom) has a valid base image
3. Confirm all required environment variables are set in Settings → Secrets
4. Check that your application binds to `0.0.0.0` on the port specified (default `$PORT`)

See [Common Build Failures](Common-Build-Failures) for a full list.

### My app deployed but returns a 502 error

The container started but the application is not responding on the expected port. Check that:
- Your app reads the port from the `PORT` environment variable
- Your app binds to `0.0.0.0` not `127.0.0.1`
- The health check endpoint (if configured) returns HTTP 200

### My cloud provider connection is failing

Check that the credentials you provided in Settings → Providers have the required permissions. See [Cloud Provider Auth Issues](Cloud-Provider-Auth-Issues) for provider-specific permission requirements.

### How do I contact support?

- **Community (Starter)**: Community forums and GitHub issues
- **Email (Pro and above)**: support@nexusai.run
- **Dedicated (Enterprise)**: Your assigned support channel with SLA

---

*For topics not covered here, see the full [wiki home](Home) or contact [support@nexusai.run](mailto:support@nexusai.run).*
