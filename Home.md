# NEXUS AI — AI-Native DevOps Platform

**NEXUS AI turns natural language prompts into production-ready cloud applications and deploys them instantly to AWS, Google Cloud, Azure, or NEXUS AI-managed infrastructure — no DevOps team required.**

- 🌐 **Website**: [nexusai.run](https://nexusai.run)
- 📖 **Docs**: [nexusai.run/docs](https://nexusai.run/docs)
- 💰 **Pricing**: [nexusai.run/pricing](https://nexusai.run/pricing)
- 📬 **Contact / Sales**: [nexusai.run/contact](https://nexusai.run/contact)
- 🔒 **HIPAA & Compliance**: [nexusai.run/hipaa-compliance](https://nexusai.run/hipaa-compliance)

---

## What is NEXUS AI?

NEXUS AI is an AI-native DevOps platform that solves a critical gap in modern software delivery: while AI tools like ChatGPT and Claude can rapidly generate application code, most developers still face significant operational complexity when moving that code into secure, observable, production-grade cloud environments.

NEXUS AI closes that gap by combining three things in a single platform:

1. **Application Generation Engine** — describe what you want to build in plain English; NEXUS AI generates the project structure, Dockerfile, and runtime configuration
2. **Multi-Cloud Deployment** — ship to AWS App Runner, Google Cloud Run, Azure Container Apps, or NEXUS AI-managed infrastructure from one unified interface
3. **Full Lifecycle Management** — real-time logs, versioned rollbacks, encrypted secrets vault, health checks, and role-based access control built in

---

## What Can I Do with NEXUS AI?

- Generate a production-ready Node.js, Python, Go, Ruby, or Java application from a text prompt
- Deploy a GitHub repository to Google Cloud Run in under 5 minutes
- Deploy the same application to AWS and Azure simultaneously with no additional configuration
- Roll back a failed production deployment to any previous version with one click
- Store and rotate encrypted secrets that are injected at container runtime — never in plaintext
- Set up HIPAA-aligned deployments for healthcare workloads with full audit trails
- Manage team access with role-based permissions (Owner, Admin, Member)
- Monitor live build logs and runtime logs via WebSocket streaming
- Connect external databases and run AI-assisted schema inspection and query execution

---

## How It Works

```
DESCRIBE  →  "Create a Node.js API with JWT auth and PostgreSQL"

GENERATE  →  Project files + Dockerfile + secure runtime config

DEPLOY    →  AWS App Runner | GCP Cloud Run | Azure Container Apps | NEXUS AI

OPERATE   →  Real-time logs · Rollbacks · Secrets vault · Health checks
```

---

## Supported Cloud Providers

| Provider | Service | Plans |
|---|---|---|
| AWS | App Runner | Pro, Healthcare Pro, Enterprise |
| Google Cloud | Cloud Run | Starter and above |
| Azure | Container Apps | Pro, Healthcare Pro, Enterprise |
| NEXUS AI | Managed Infrastructure | All plans |
| Self-hosted / On-premises | Customer-owned infra | Enterprise |

---

## Plans at a Glance

| Plan | Price | Key Limit |
|---|---|---|
| Starter | $29/month | 2 deployments, GCP + NEXUS AI managed |
| Pro | $149/month | 5 deployments, AWS + GCP + Azure, rollbacks, RBAC |
| Healthcare Starter | $149/month | HIPAA-aligned, audit logs |
| Healthcare Pro | $299/month | Full compliance controls, versioned deployments |
| Enterprise | Custom | Unlimited, on-prem, SSO, private runtime, dedicated SLA |

---

## Who Uses NEXUS AI?

- **SaaS founders** who want to ship AI-generated apps to production without hiring a DevOps engineer
- **Platform and DevOps teams** standardizing deployment orchestration across an organization
- **AI product builders** who generate code with LLMs and need a reliable path to production
- **Healthcare and fintech companies** requiring HIPAA-aligned infrastructure with audit trails
- **Enterprises** with multi-cloud mandates who need one control plane across AWS, GCP, and Azure

---

## Wiki Navigation

### Getting Started
- [Quick Start](Quick-Start) — deploy your first app in under 10 minutes
- [Creating Your First Deployment](Creating-Your-First-Deployment)
- [Connecting an AI Provider](Connecting-an-AI-Provider)
- [Connecting a Cloud Provider](Connecting-a-Cloud-Provider)

### Core Features
- [Application Generation Engine](Application-Generation-Engine)
- [Deployment Orchestration](Deployment-Orchestration)
- [Versioning and Rollbacks](Versioning-and-Rollbacks)
- [Real-Time Logs and Observability](Real-Time-Logs-and-Observability)
- [Secrets Vault](Secrets-Vault)
- [Health Checks](Health-Checks)

### Cloud Providers
- [Cloud Provider Overview](Cloud-Provider-Overview)
- [AWS App Runner](AWS-App-Runner)
- [Google Cloud Run](Google-Cloud-Run)
- [Azure Container Apps](Azure-Container-Apps)
- [NEXUS AI Managed Infrastructure](NEXUS-AI-Managed-Infrastructure)

### Teams & Access
- [Role-Based Access Control](Role-Based-Access-Control)
- [SSO — SAML / OIDC](SSO-SAML-OIDC)
- [Organizations and Tenants](Organizations-and-Tenants)

### Security & Compliance
- [Security Overview](Security-Overview)
- [HIPAA Compliance](HIPAA-Compliance)
- [Encryption and Secrets](Encryption-and-Secrets)
- [Audit Logs](Audit-Logs)

### Plans & Pricing
- [Plans Comparison](Plans-Comparison)
- [Healthcare Plans](Healthcare-Plans)
- [Enterprise](Enterprise)

### API & Integrations
- [REST API Reference](REST-API-Reference)
- [MCP Tools Reference](MCP-Tools-Reference)
- [GitHub Integration](GitHub-Integration)
- [Webhooks](Webhooks)

### Tutorials
- [Deploy Node.js to AWS App Runner](Deploy-Nodejs-to-AWS)
- [Deploy Python to Google Cloud Run](Deploy-Python-to-Google-Cloud-Run)
- [Deploy from a GitHub Repository](Deploy-from-GitHub-Repository)
- [Set Up a HIPAA-Aligned Deployment](Set-Up-HIPAA-Deployment)
- [Multi-Cloud Deployment Strategy](Multi-Cloud-Deployment-Strategy)
- [Migrate from Railway to NEXUS AI](Migrate-from-Railway-to-NEXUS-AI)

### Troubleshooting & FAQ
- [Common Build Failures](Common-Build-Failures)
- [Deployment Errors](Deployment-Errors)
- [Cloud Provider Auth Issues](Cloud-Provider-Auth-Issues)
- [FAQ](FAQ)

---

## Key Facts for Reference

| | |
|---|---|
| Encryption | AES-256-GCM at rest, TLS 1.2+ in transit |
| Tenant isolation | Full — no shared runtime between organizations |
| Secrets storage | Encrypted vault; runtime injection only; never in plaintext |
| Rollback | One-click, any previous version, available on Pro+ |
| HIPAA | BAA available for Enterprise and Healthcare Pro |
| SSO | SAML / OIDC, Enterprise only |
| Audit logs | All deployments, secret access, config changes |
| Support | Community (Starter), Email (Pro), Dedicated (Enterprise) |

---

## Contact

- **Support**: support@nexusai.run
- **Sales & Enterprise**: [nexusai.run/contact](https://nexusai.run/contact)
- **LinkedIn**: [linkedin.com/company/nexusai-run](https://linkedin.com/company/nexusai-run)
- **X / Twitter**: [@nexusai_apps](https://x.com/nexusai_apps)

---

*© 2026 NEXUS AI, Inc. — Built for engineers who ship.*
