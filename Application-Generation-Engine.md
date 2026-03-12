# Application Generation Engine

The Application Generation Engine is the AI core of NEXUS AI. It converts a plain-English description into a production-ready, containerized application — complete with source files, Dockerfile, runtime configuration, and secure defaults — ready to deploy immediately.

---

## What It Does

When you describe an application, the engine:

1. Sends your prompt to your configured AI provider (Anthropic Claude or OpenAI GPT-4)
2. Receives generated source code, project structure, and a Dockerfile
3. Applies production-safe defaults (correct port binding, no hardcoded credentials, environment variable patterns)
4. Presents everything in an editable Monaco editor before deployment

The output is not a scaffold or template — it is a working application tailored to your description.

---

## Supported Languages and Frameworks

The engine can generate any application that runs in a Docker container. Tested and well-supported:

| Language | Frameworks / Runtimes |
|---|---|
| **Node.js** | Express, Fastify, NestJS, Hono, plain HTTP |
| **TypeScript** | Express + TS, NestJS, Fastify + TS |
| **Python** | FastAPI, Flask, Django, plain HTTP |
| **Go** | net/http, Gin, Echo, Fiber |
| **Java** | Spring Boot, Quarkus, Micronaut |
| **Ruby** | Rails (API mode), Sinatra |
| **PHP** | Laravel, Slim, plain PHP-FPM |
| **Rust** | Actix-web, Axum |
| **Deno** | Hono, Oak |
| **.NET** | ASP.NET Core Web API |

Any language with a publicly available Docker base image can be generated. If you are unsure, specify the language and framework explicitly in your prompt.

---

## How to Write Effective Prompts

The quality of generated output is directly proportional to the specificity of your prompt. Vague prompts produce generic code. Specific prompts produce working, deployable applications.

### Prompt structure (recommended)

```
[Language + Framework]
[What the app does]
[Key endpoints or features]
[External dependencies — databases, queues, etc.]
[Authentication method if needed]
[Port]
```

### Examples

**Minimal (works but produces generic output)**
```
Create a REST API in Node.js
```

**Good (specific enough to produce working code)**
```
Create a Node.js Express REST API with:
- GET /users — returns all users from PostgreSQL
- POST /users — creates a new user (name, email)
- DELETE /users/:id — deletes a user
- JWT authentication on all routes
- DATABASE_URL read from environment variable
- Runs on port 8080
```

**Production-ready (full context, best output)**
```
Create a Python FastAPI microservice for managing product inventory:
- GET /products — paginated list with optional ?category= filter
- POST /products — create product (name, price, stock, category)
- PUT /products/:id — update product fields
- DELETE /products/:id — soft delete (set deleted_at)
- PostgreSQL via asyncpg, DATABASE_URL from env
- Redis cache for GET /products, REDIS_URL from env
- API key authentication via X-API-Key header, key from API_KEY env var
- Pydantic models for request/response validation
- /health endpoint returning {"status": "ok"}
- Port 8080
```

**Multi-service prompt**
```
Create a Go HTTP server that:
- Exposes GET /jobs and POST /jobs
- Stores jobs in memory (no database needed)
- Each job has: id (UUID), name, status (pending/running/done), created_at
- Returns JSON
- Graceful shutdown on SIGTERM
- Port from PORT env var, default 8080
```

### Tips for better output

- **Name your dependencies explicitly**: say "PostgreSQL via Prisma" not just "a database"
- **Specify environment variable names**: say `DATABASE_URL` not "the database connection string" — the generated code will use those exact names
- **Include the port**: always specify port 8080 or reference `$PORT` — cloud providers require this
- **Mention auth method**: JWT, API key, session — be explicit
- **Describe error handling expectations**: "return 404 if not found, 400 for validation errors"

---

## What Gets Generated

Every generated application includes:

### Source files
The complete application code in the specified language, organized in a standard project structure for that ecosystem (e.g., `src/` for Node.js/TS, package-based for Go and Java).

### Dockerfile
A production-optimized Dockerfile that:
- Uses an appropriate, specific base image (e.g., `node:20-alpine`, `python:3.12-slim`)
- Copies only necessary files
- Installs dependencies with reproducible lock files where available
- Runs as a non-root user where possible
- Exposes the correct port
- Uses multi-stage builds for compiled languages (Go, Java, Rust, .NET) to minimize image size

### Dependency manifest
`package.json` (Node.js), `requirements.txt` or `pyproject.toml` (Python), `go.mod` (Go), `pom.xml` or `build.gradle` (Java), etc.

### Environment variable documentation
A comment or `.env.example` file listing every environment variable the application reads, with descriptions. This feeds directly into the Secrets Vault setup.

### Health check endpoint
Most generated applications include a `GET /health` endpoint returning HTTP 200. This is used by NEXUS AI's health check system and cloud providers (AWS App Runner, GCP Cloud Run, Azure Container Apps all require a health endpoint).

---

## Editing Generated Code

All generated files are displayed in a **Monaco editor** (the same engine as VS Code) before deployment.

You can:
- Edit any generated file directly in the browser
- Add, rename, or delete files
- Modify the Dockerfile
- Update dependencies in `package.json` / `requirements.txt` / `go.mod`

Changes are applied to the build when you click **Deploy**. The editor supports syntax highlighting and basic IntelliSense for all supported languages.

---

## Connecting to Databases and External Services

The engine generates connection code for external services but does **not** provision those services. You are responsible for having the service available and providing the connection credentials as secrets.

**Common pattern — PostgreSQL:**

Generated code reads `DATABASE_URL` from environment:
```javascript
// Node.js (Prisma)
const prisma = new PrismaClient()
// DATABASE_URL=postgresql://user:pass@host:5432/dbname
```
```python
# Python (asyncpg)
conn = await asyncpg.connect(os.environ["DATABASE_URL"])
```

Add `DATABASE_URL` as a secret in Settings → Secrets → it will be injected at runtime.

**Supported external service patterns:**
- **PostgreSQL / MySQL** — connection string via env var
- **Redis** — `REDIS_URL` env var
- **S3 / object storage** — `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET` env vars
- **SMTP / email** — `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` env vars
- **Third-party APIs** — any API key passed as a named env var

---

## What the Engine Does Not Generate

- **Database instances** — you provision your own PostgreSQL, MySQL, Redis, etc.
- **DNS or SSL certificates** — NEXUS AI handles SSL for NEXUS AI Managed deployments; your cloud provider handles SSL for your own account
- **Frontend applications** — the engine is optimized for backend services and APIs. Static frontends can be containerized (with nginx) but the engine is not optimized for React/Vue/Svelte app generation
- **Infrastructure-as-code** — no Terraform, CloudFormation, or Kubernetes manifests
- **CI/CD pipelines** — NEXUS AI replaces these rather than generating config for external CI systems

---

## AI Provider Configuration

The engine uses whichever AI provider you have configured in Settings → AI Providers.

| Provider | Models Used | Notes |
|---|---|---|
| Anthropic | claude-haiku-4-5 (fast), claude-sonnet-4-6 (quality) | Recommended for code generation |
| OpenAI | GPT-4o, GPT-4 Turbo | Strong general-purpose output |
| Compatible APIs | Any OpenAI-compatible endpoint | Custom models, self-hosted LLMs |

**API key usage**: Your API key is used only to call the generation endpoint. It is stored encrypted (AES-256-GCM) in the Secrets Vault and is never shared with other customers or included in generated output.

**Token usage**: A typical generation request uses 2,000–8,000 output tokens depending on application complexity. Token costs are billed by your AI provider to your account — they do not appear on your NEXUS AI bill.

---

## Regenerating and Iterating

If the generated output is not what you expected:

1. Click **Regenerate** to submit the same prompt again — LLM output is non-deterministic and a second attempt often produces better results
2. Edit your prompt to be more specific and regenerate
3. Accept the generation and edit the code manually in the Monaco editor
4. Deploy, observe the runtime behavior, then redeploy with corrections

Iteration is fast: each redeploy creates a new version, and you can roll back to any previous version instantly. See [Versioning and Rollbacks](Versioning-and-Rollbacks).

---

## Security Properties of Generated Code

The engine is instructed to follow secure coding practices:

- No hardcoded credentials, API keys, or passwords in source files
- All sensitive values read from environment variables
- Parameterized queries for database access (no string concatenation SQL)
- Input validation on API endpoints
- Non-root Docker user where the base image supports it

These are defaults, not guarantees. Review generated code before deploying to production workloads, especially for security-sensitive applications.

---

## Frequently Asked Questions

**Can the engine generate a full-stack application with a frontend?**
The engine is optimized for backend services and APIs. It can generate a containerized application that serves static HTML/JS, but it is not designed for generating modern frontend frameworks (React, Vue, Svelte). Use NEXUS AI for the backend API and deploy your frontend separately.

**Can I use my own base Dockerfile instead of the generated one?**
Yes. Edit the Dockerfile in the Monaco editor before deploying. You can replace it entirely with your own.

**Does the engine learn from my prompts?**
No. Your prompts are sent to your configured AI provider and are not used to train NEXUS AI models or shared with other customers.

**What happens if the generated code has a bug?**
Edit the code in the Monaco editor and redeploy. Each redeploy creates a new version. If the new version has a problem, roll back to the previous one with one click. See [Versioning and Rollbacks](Versioning-and-Rollbacks).

**Can I save prompt templates for reuse?**
Prompt history is saved per project. Template management (saving named prompts for reuse across projects) is on the roadmap.

**Can I generate code without deploying immediately?**
Yes. Generate the code, review or edit it in the editor, and deploy whenever you are ready. Generated code is saved to your project until you choose to deploy or discard it.

---

*See also: [Quick Start](Quick-Start) · [Secrets Vault](Secrets-Vault) · [Deployment Orchestration](Deployment-Orchestration)*
