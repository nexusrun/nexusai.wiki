# Secrets Vault

The NEXUS AI Secrets Vault stores sensitive configuration — API keys, database credentials, tokens, and environment variables — using AES-256-GCM encryption. Secrets are injected into containers at runtime and never appear in plaintext in source code, container images, build logs, or runtime logs.

---

## Why a Secrets Vault?

The most common cause of production security incidents is credentials in the wrong place:

- Hardcoded in source code and committed to Git
- Stored as plaintext in CI/CD environment variable UIs
- Printed in build or runtime logs
- Baked into container images and discoverable with `docker inspect`

NEXUS AI's Secrets Vault prevents all of these by design. Secrets are encrypted at rest, decrypted only at container startup, and injected directly as environment variables — never touching logs, images, or source files.

---

## Encryption

| Property | Implementation |
|---|---|
| Algorithm | AES-256-GCM |
| Key storage | Separate from the database; managed by NEXUS AI's key management layer |
| Encryption scope | Per-secret — each value encrypted independently |
| Transit | TLS 1.2+ for all API calls |
| Audit | Every read, write, and deletion is logged with timestamp, user, and action |

AES-256-GCM provides both confidentiality (the value cannot be read without the key) and integrity (any tampering with the ciphertext is detectable). It is the same encryption standard used by AWS KMS, Google Cloud KMS, and HashiCorp Vault.

---

## Adding a Secret

1. Go to **Settings → Secrets**
2. Click **Add Secret**
3. Enter:
   - **Name**: the environment variable name your application expects (e.g., `DATABASE_URL`, `STRIPE_SECRET_KEY`, `REDIS_URL`)
   - **Value**: the secret value
   - **Environment**: Development, Staging, or Production
4. Click **Save**

The value is encrypted immediately on save. It is never stored in plaintext after this point, including in NEXUS AI's own infrastructure.

> **Naming convention**: Use `UPPER_SNAKE_CASE` for secret names. This matches the environment variable convention across all languages and frameworks. Your application reads secrets the same way it reads any environment variable:
> ```javascript
> process.env.DATABASE_URL        // Node.js
> os.environ["DATABASE_URL"]      // Python
> os.Getenv("DATABASE_URL")       // Go
> System.getenv("DATABASE_URL")   // Java
> ```

---

## Environment Scoping

Secrets are scoped to an environment: **Development**, **Staging**, or **Production**.

- A `DATABASE_URL` in Production and a `DATABASE_URL` in Development are independent secrets with independent values
- Deploying to a Development environment injects Development secrets; deploying to Production injects Production secrets
- This prevents production credentials from leaking into development deployments and vice versa

**Setting up environment-specific secrets:**

| Environment | Typical Use |
|---|---|
| Development | Local databases, sandbox API keys, test tokens |
| Staging | Staging databases, test-mode payment keys |
| Production | Production databases, live API keys, real credentials |

---

## Runtime Injection

Secrets are injected at container startup as environment variables. The injection process:

1. Container image is pulled (the image itself contains no secret values)
2. Before the container process starts, NEXUS AI decrypts the applicable secrets
3. Decrypted values are set as environment variables in the container process environment
4. The container process starts and reads them with `process.env`, `os.environ`, etc.
5. Decrypted values exist only in the container's process environment — they are never written to disk, logs, or any persistent storage

**What this means in practice:**
- Running `docker inspect` on the container image reveals no secret values
- Build logs contain no secret values
- Runtime logs contain no secret values (unless your application explicitly logs them — avoid this)
- Secrets are not in the Dockerfile or any generated source file

---

## Editing a Secret

1. Go to **Settings → Secrets**
2. Find the secret by name
3. Click **Edit**
4. Enter the new value
5. Click **Save**

The old value is overwritten immediately. **Existing running containers continue using the old value until they are redeployed.** To apply the new value, redeploy the affected deployment. Each redeploy creates a new version — see [Versioning and Rollbacks](Versioning-and-Rollbacks).

---

## Deleting a Secret

1. Go to **Settings → Secrets**
2. Find the secret
3. Click **Delete** and confirm

The encrypted value is permanently deleted. **Existing running containers that depend on this secret will fail at their next restart** if the secret is not replaced. Before deleting a secret that is in use, either replace it with a new value or update your application to not require it, then redeploy.

---

## Secret Rotation

Rotating a secret (replacing it with a new value without downtime) follows this pattern:

1. **Update the secret value** in Settings → Secrets with the new credential
2. **Redeploy** the affected deployment — the new value is injected at startup
3. The old deployment version continues running with the old credential until the new version is live
4. Once the new version is healthy, the old version is stopped — zero-downtime rotation

For secrets shared across multiple deployments (e.g., a shared database password), rotate each deployment in sequence.

---

## Audit Trail

Every action on a secret is logged:

| Event | Logged |
|---|---|
| Secret created | Timestamp, user, secret name, environment |
| Secret value updated | Timestamp, user, secret name, environment |
| Secret deleted | Timestamp, user, secret name, environment |
| Secret read at deploy | Timestamp, deployment ID, secret name |

Secret **values** are never written to audit logs — only metadata (name, user, action, timestamp). Audit logs are available in the dashboard under Settings → Audit Logs and can be exported on Pro and above. Extended retention and export are available on Healthcare Pro and Enterprise plans.

---

## Access Control

Who can manage secrets depends on their organization role:

| Role | Can View Secret Names | Can View Secret Values | Can Add / Edit / Delete |
|---|---|---|---|
| Owner | ✅ | ❌ (masked) | ✅ |
| Admin | ✅ | ❌ (masked) | ✅ |
| Member | ✅ | ❌ (masked) | Configurable |

**Secret values are never shown in the UI after creation.** The value field is masked for all roles including Owner. If you lose a secret value, you must regenerate it from the source (e.g., your database provider or API key issuer) and update the secret with the new value.

---

## Common Secret Patterns

### Database connection

```
DATABASE_URL = postgresql://username:password@host:5432/dbname
REDIS_URL    = redis://username:password@host:6379
```

### API keys

```
STRIPE_SECRET_KEY     = sk_live_...
OPENAI_API_KEY        = sk-...
ANTHROPIC_API_KEY     = sk-ant-...
SENDGRID_API_KEY      = SG....
AWS_ACCESS_KEY_ID     = AKIA...
AWS_SECRET_ACCESS_KEY = ...
```

### Authentication secrets

```
JWT_SECRET            = [random 64+ character string]
SESSION_SECRET        = [random 64+ character string]
ENCRYPTION_KEY        = [random 32-byte hex string]
```

### Storage

```
S3_BUCKET             = my-bucket-name
S3_REGION             = us-east-1
AWS_ACCESS_KEY_ID     = AKIA...
AWS_SECRET_ACCESS_KEY = ...
```

---

## Security Best Practices

**Generate strong secrets**
Use a cryptographically secure random generator for tokens, JWT secrets, and encryption keys:
```bash
# Generate a 64-character random secret
openssl rand -hex 32

# Generate a URL-safe base64 secret
openssl rand -base64 48
```

**One secret per purpose**
Do not reuse the same secret value across multiple purposes. A compromised `JWT_SECRET` should not also be your `ENCRYPTION_KEY`.

**Rotate regularly**
For production deployments, rotate database passwords and API keys on a regular schedule (every 90 days is a common standard). NEXUS AI's zero-downtime rotation pattern makes this straightforward.

**Never log secret values**
Your application code should never log environment variable values that are secrets. Even if NEXUS AI does not log them, your own logging statements can expose them.

**Use environment scoping**
Always use separate secret values for Development, Staging, and Production. Never use a production database URL in a development environment.

**Limit secret access by role**
On Enterprise plans, use project-level RBAC to ensure team members only have access to secrets relevant to their work.

---

## HIPAA Considerations

For healthcare workloads handling PHI (Protected Health Information):

- All secrets accessed during deployment are logged in the audit trail — required for HIPAA access controls
- Use environment scoping to ensure PHI-adjacent credentials (database passwords, API keys) are isolated to production
- Rotate credentials for systems that process PHI regularly
- On Enterprise plans, use customer-owned cloud accounts to ensure all secret injection occurs within your own cloud boundary

See [HIPAA Compliance](HIPAA-Compliance) for full infrastructure guidance.

---

## Frequently Asked Questions

**Can I see a secret value after saving it?**
No. Secret values are masked in the UI for all users including the Owner. If you need the value, you must generate a new one from the source system and update the secret. This is by design — it prevents accidental exposure through UI screenshots or shoulder surfing.

**Are secrets shared between deployments?**
Secrets are organization-scoped by default. Multiple deployments within the same organization can reference the same secret. Each deployment specifies which environment to use (Development, Staging, Production), and receives the corresponding scoped values.

**What happens to secrets when I delete a deployment?**
Secrets in the Secrets Vault are not deleted when a deployment is deleted. They remain available for reuse in other deployments. Delete secrets explicitly from Settings → Secrets.

**Can I import secrets from a .env file?**
Bulk import from `.env` file format is on the roadmap. Currently, secrets are added individually via the UI or programmatically via the REST API.

**Can I use secrets in the Dockerfile?**
No — and this is intentional. Secrets should never be in the Dockerfile because Docker image layers are persistent and inspectable. Use `ARG` only for non-sensitive build-time values. All sensitive values must be provided at runtime via environment variables.

**Is there a limit on the number of secrets?**
There is no enforced limit on the number of secrets per organization.

**What if I accidentally commit a secret to Git?**
This is a separate concern from NEXUS AI's Secrets Vault. If a secret value is committed to Git, treat it as compromised — rotate it immediately in NEXUS AI and at the source (your database provider, API key issuer, etc.). Consider using a tool like `git-secrets` or `truffleHog` to scan for secrets in your repositories.

**How are secrets handled in the MCP integration?**
MCP tools (`nexusai_secrets_list`, `nexusai_secrets_create`) follow the same access controls as the UI. Secret values are never returned by the list tool — only names and metadata. Secret creation via MCP writes encrypted values through the same vault pathway as the UI.

---

*See also: [Encryption and Secrets](Encryption-and-Secrets) · [Audit Logs](Audit-Logs) · [Role-Based Access Control](Role-Based-Access-Control) · [HIPAA Compliance](HIPAA-Compliance)*
