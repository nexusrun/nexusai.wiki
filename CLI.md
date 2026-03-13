# NEXUS AI CLI Reference

The `nexus` CLI is the official command-line interface for NEXUS AI. It gives you complete control over deployments, secrets, projects, and custom domains directly from your terminal — with the same capabilities as the web dashboard and REST API, scripted or interactive.

**Package name:** `nexusai-cli`
**Binary name:** `nexus`
**Runtime:** Node.js 18+

---

## Table of Contents

1. [Installation](#installation)
2. [Authentication](#authentication)
   - [Interactive Login (Browser Flow)](#interactive-login-browser-flow)
   - [Token Login (Skip Browser)](#token-login-skip-browser)
   - [CI/CD — Environment Variable Authentication](#cicd--environment-variable-authentication)
   - [Checking Who You Are Logged In As](#checking-who-you-are-logged-in-as)
   - [Logging Out](#logging-out)
3. [Configuration Reference](#configuration-reference)
   - [Config File](#config-file)
   - [Environment Variables](#environment-variables)
   - [Precedence Order](#precedence-order)
4. [Global Conventions](#global-conventions)
5. [deploy — Deployment Commands](#deploy--deployment-commands)
   - [deploy list](#deploy-list)
   - [deploy get](#deploy-get)
   - [deploy create](#deploy-create)
   - [deploy source](#deploy-source)
   - [deploy redeploy](#deploy-redeploy)
   - [deploy stop](#deploy-stop)
   - [deploy start](#deploy-start)
   - [deploy delete](#deploy-delete)
   - [deploy logs](#deploy-logs)
   - [deploy scale](#deploy-scale)
   - [deploy rollback](#deploy-rollback)
   - [deploy status](#deploy-status)
6. [secret — Secret Management](#secret--secret-management)
   - [secret list](#secret-list)
   - [secret create](#secret-create)
   - [secret update](#secret-update)
   - [secret delete](#secret-delete)
7. [project — Project Management](#project--project-management)
   - [project list](#project-list)
   - [project create](#project-create)
   - [project delete](#project-delete)
8. [domain — Custom Domain Management](#domain--custom-domain-management)
   - [domain list](#domain-list)
   - [domain add](#domain-add)
   - [domain verify](#domain-verify)
   - [domain remove](#domain-remove)
9. [CI/CD Pipeline Examples](#cicd-pipeline-examples)
   - [GitHub Actions — Image Deploy](#github-actions--image-deploy)
   - [GitHub Actions — Source Deploy](#github-actions--source-deploy)
   - [GitHub Actions — Rollback on Failure](#github-actions--rollback-on-failure)
   - [Multi-Environment Promotion Workflow](#multi-environment-promotion-workflow)
   - [Preview Environment per Pull Request](#preview-environment-per-pull-request)
10. [Troubleshooting](#troubleshooting)

---

## Installation

### From source (recommended for development)

```bash
cd cli
npm install
npm run build
npm install -g .
```

After installation, verify the binary is available:

```bash
nexus --version
# 1.0.0

nexus --help
```

### One-off usage without a global install

```bash
npx nexusai-cli auth login
npx nexusai-cli deploy list
```

### Node.js version requirement

Node.js 18 or later is required. The CLI uses the native `URL` class and ES module semantics internally.

```bash
node --version   # should be v18.x.x or higher
```

---

## Authentication

### Interactive Login (Browser Flow)

The default login flow opens your browser and completes authentication through the NEXUS AI web application — no need to handle tokens manually.

```bash
nexus auth login
```

What happens:

1. The CLI starts a temporary local HTTP server on a random ephemeral port.
2. Your browser opens to `https://app.nexusai.run/cli-auth?callback=http://localhost:<port>`.
3. You log in (or are already logged in) in the browser.
4. The web app redirects back to the local server with your access token.
5. The CLI saves the token to `~/.nexusai/config.json` with permissions `600`.
6. The browser tab displays a confirmation page and can be closed.

The CLI waits up to **2 minutes** for the browser to complete the flow. If it times out, run the command again.

If your browser did not open automatically, the CLI prints the full URL — copy it and paste it into your browser.

**Options:**

| Option | Description |
|--------|-------------|
| `--api-url <url>` | Override the API base URL (default: `https://api.nexusai.run`) |
| `--web-url <url>` | Override the web application URL (default: derived from `--api-url`) |
| `--token <nxk_...>` | Provide an existing token and skip the browser entirely |

**Self-hosted or local development:**

```bash
nexus auth login --api-url http://localhost:3001 --web-url http://localhost:3002
```

---

### Token Login (Skip Browser)

If you have an API token (format: `nxk_...`), you can authenticate directly without opening a browser:

```bash
nexus auth login --token nxk_your_token_here
```

The CLI verifies the token against the API and saves it to the config file. This is useful for initial setup on remote machines where a browser is unavailable.

---

### CI/CD — Environment Variable Authentication

In automated environments (GitHub Actions, GitLab CI, Jenkins, etc.), do not use `nexus auth login`. Instead, set environment variables:

```bash
export NEXUSAI_TOKEN=nxk_your_token_here
export NEXUSAI_API_URL=https://api.nexusai.run   # optional — this is the default
```

When `NEXUSAI_TOKEN` is set, every `nexus` command uses it automatically. The config file is not read or written. No login step is required.

**Generating a token for CI/CD:**
Log in to the NEXUS AI dashboard, go to **Settings → API Tokens**, and create a token with the appropriate permissions. Tokens begin with the `nxk_` prefix.

---

### Checking Who You Are Logged In As

```bash
nexus auth whoami
```

Sample output:

```
Field          Value
Email          alice@example.com
Organization   Acme Corp
Role           ADMIN
```

With `--json` for scripting:

```bash
nexus auth whoami --json
```

```json
{
  "email": "alice@example.com",
  "organization": { "name": "Acme Corp" },
  "role": "ADMIN"
}
```

---

### Logging Out

```bash
nexus auth logout
```

This revokes the stored token against the API (best-effort) and deletes `~/.nexusai/config.json`. After logout, commands requiring authentication will fail with a prompt to log in again.

---

## Configuration Reference

### Config File

The CLI stores authentication state in `~/.nexusai/config.json`. The file and its parent directory are created automatically on first login.

**Location:** `~/.nexusai/config.json`
**Permissions:** `600` (owner read/write only)
**Directory permissions:** `700`

**Contents:**

```json
{
  "apiUrl": "https://api.nexusai.run",
  "token": "nxk_...",
  "tokenId": "uuid-of-the-token-record"
}
```

| Field | Description |
|-------|-------------|
| `apiUrl` | API base URL used for all requests |
| `token` | Bearer token sent as `Authorization: Bearer <token>` with every authenticated request |
| `tokenId` | Internal token record ID, used to revoke on logout |

You can edit this file manually if needed (e.g., to point at a staging API). Ensure permissions remain `600` after editing.

---

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `NEXUSAI_TOKEN` | Bearer token for authentication. Takes precedence over the config file. | — |
| `NEXUSAI_API_URL` | API base URL. Takes precedence over the config file. | `https://api.nexusai.run` |
| `NEXUSAI_WEB_URL` | Web application URL, used only during `auth login`. | Derived from `NEXUSAI_API_URL` |

---

### Precedence Order

When the CLI resolves the API URL and token, it applies the following priority (highest first):

1. Environment variables (`NEXUSAI_TOKEN`, `NEXUSAI_API_URL`)
2. Config file (`~/.nexusai/config.json`)
3. Compiled-in default (`https://api.nexusai.run`)

Setting `NEXUSAI_TOKEN` in your shell always overrides a saved login session, which is the correct behavior for CI/CD pipelines running on machines that may also have a developer's personal login saved.

---

## Global Conventions

**`<name-or-id>` arguments**

All deployment commands that take a `<name-or-id>` argument accept either:
- The deployment's **UUID** (e.g., `3f2e1a00-abcd-1234-efgh-000000000001`)
- The deployment's **name** or **display name** (e.g., `my-api`, `My API`)

When a name is given, the CLI fetches the full deployment list and searches by `name` and `displayName`. If multiple deployments share a name, use the UUID to be precise.

**`--json` flag**

Any command with a `--json` flag outputs raw JSON to stdout and suppresses all table formatting. Use this when piping output to `jq` or other tools.

```bash
nexus deploy list --json | jq '.[].url'
```

**`--yes` flag**

Destructive commands (`deploy stop`, `deploy delete`, `deploy rollback`, `deploy redeploy`, `secret delete`, `project delete`, `domain remove`) prompt for confirmation by default. Pass `--yes` to skip the prompt — required in non-interactive CI environments.

**`--wait` flag**

`deploy create`, `deploy source`, and `deploy redeploy` accept `--wait`, which polls the deployment status every 3 seconds until the deployment reaches a terminal state (`RUNNING`, `FAILED`, `TERMINATED`, or `STOPPED`). Without `--wait`, the command returns immediately after queuing the deployment and prints the ID and a suggested status command.

**Status colors**

The CLI color-codes deployment statuses in table output:

| Status | Color |
|--------|-------|
| RUNNING | Green |
| BUILDING / DEPLOYING | Yellow |
| FAILED | Red |
| STOPPED / TERMINATED | Gray |
| PENDING / QUEUED | Blue |

**Request timeout**

All API requests have a 30-second timeout. If the API is unreachable, the CLI prints the API URL and exits with code 1.

**Exit codes**

- `0` — success
- `1` — error (API error, resource not found, validation failure, auth failure)

---

## deploy — Deployment Commands

### deploy list

List all deployments in your organization.

```bash
nexus deploy list [--project <id>] [--status <status>] [--json]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--project <id>` | Filter to deployments in a specific project (project UUID) |
| `--status <status>` | Filter by status: `RUNNING`, `FAILED`, `STOPPED`, `BUILDING`, `QUEUED`, etc. |
| `--json` | Output raw JSON array |

**Examples:**

```bash
# List all deployments
nexus deploy list

# List only running deployments
nexus deploy list --status RUNNING

# List deployments in a specific project
nexus deploy list --project 3f2e1a00-abcd-1234-efgh-000000000001

# Extract URLs of running deployments
nexus deploy list --json | jq '[.[] | select(.status == "RUNNING") | .url]'
```

**Sample output:**

```
NAME          ID                                    STATUS    PROVIDER    URL                              CREATED
my-api        3f2e1a00-abcd-...                     RUNNING   docker      https://my-api.nexusai.run       2h ago
staging-app   7c8d9e00-efgh-...                     STOPPED   docker      https://staging-app.nexusai.run  1d ago
```

---

### deploy get

Show full details for a single deployment.

```bash
nexus deploy get <name-or-id> [--json]
```

**Examples:**

```bash
nexus deploy get my-api
nexus deploy get 3f2e1a00-abcd-1234-efgh-000000000001
nexus deploy get my-api --json
```

**Sample output:**

```
Field      Value
ID         3f2e1a00-abcd-1234-efgh-000000000001
Name       my-api
Status     RUNNING
Provider   docker
Image      nginx:latest
Port       80
URL        https://my-api.nexusai.run
Replicas   2
Project    project-uuid
Created    2h ago
Updated    30m ago
```

---

### deploy create

Create a deployment from a pre-built container image.

```bash
nexus deploy create --image <image> --port <port> [options]
```

**Required options:**

| Option | Description |
|--------|-------------|
| `--image <image>` | Container image reference, e.g. `nginx:latest`, `gcr.io/my-project/my-app:v1.2.3` |
| `--port <port>` | Port the container listens on (integer) |

**Optional options:**

| Option | Description |
|--------|-------------|
| `--name <name>` | Human-readable deployment name |
| `--project <id>` | Associate with a project (project UUID) |
| `--provider <provider>` | Cloud provider: `docker`, `gcp_cloud_run`, `aws_ecs_fargate`, `azure_container_apps` |
| `--env <KEY=VALUE>` | Environment variable (repeat for multiple) |
| `--wait` | Block until deployment reaches a terminal status |
| `--json` | Output raw JSON |

**Examples:**

```bash
# Minimal deploy — Docker provider, port 8080
nexus deploy create --image my-registry/my-app:v1.2.3 --port 8080

# Named deploy on GCP Cloud Run with environment variables
nexus deploy create \
  --image gcr.io/my-project/api:latest \
  --port 8080 \
  --name production-api \
  --provider gcp_cloud_run \
  --env DATABASE_URL=postgresql://prod-host/mydb \
  --env NODE_ENV=production

# Deploy and wait for RUNNING before returning
nexus deploy create \
  --image nginx:latest \
  --port 80 \
  --name nginx-demo \
  --wait

# Capture the deployment ID from JSON output
DEPLOY_ID=$(nexus deploy create --image nginx:latest --port 80 --json | jq -r '.id')
echo "Deployed: $DEPLOY_ID"
```

**Passing multiple `--env` values:**

Repeat the `--env` flag for each variable:

```bash
nexus deploy create --image my-app:latest --port 3000 \
  --env NODE_ENV=production \
  --env PORT=3000 \
  --env LOG_LEVEL=info
```

---

### deploy source

Deploy directly from a Git repository. NEXUS AI clones the repo, builds a container image using detected settings or your overrides, and deploys it.

```bash
nexus deploy source --repo <url> [options]
```

**Required option:**

| Option | Description |
|--------|-------------|
| `--repo <url>` | Git repository URL (HTTPS or SSH) |

**Optional options:**

| Option | Description |
|--------|-------------|
| `--name <name>` | Deployment name |
| `--branch <branch>` | Git branch to deploy (defaults to the repository's default branch) |
| `--provider <provider>` | Cloud provider (see `deploy create`) |
| `--env <KEY=VALUE>` | Environment variable (repeat for multiple) |
| `--framework <framework>` | Framework hint: `node`, `python`, `go`, `ruby`, etc. |
| `--build-command <cmd>` | Custom build command, e.g. `npm run build` |
| `--start-command <cmd>` | Custom start/run command, e.g. `node dist/index.js` |
| `--install-command <cmd>` | Custom dependency install command, e.g. `npm ci` |
| `--output-dir <dir>` | Build output directory, e.g. `dist` |
| `--dockerfile <path>` | Path to Dockerfile within the repo, e.g. `./docker/Dockerfile.prod` |
| `--repo-secret <name>` | Name of a NEXUS AI secret containing a private repo access token |
| `--environment <env>` | Target environment: `DEVELOPMENT`, `STAGING`, `PRODUCTION` (default: `DEVELOPMENT`) |
| `--auto-destroy <hours>` | Automatically terminate the deployment after N hours |
| `--wait` | Block until deployment reaches a terminal status |
| `--json` | Output raw JSON |

**Examples:**

```bash
# Deploy a public GitHub repo on the default branch
nexus deploy source --repo https://github.com/acme/my-api

# Deploy a specific branch to staging
nexus deploy source \
  --repo https://github.com/acme/my-api \
  --branch develop \
  --environment STAGING \
  --name my-api-staging

# Full Node.js deploy with custom build steps
nexus deploy source \
  --repo https://github.com/acme/my-api \
  --branch main \
  --framework node \
  --install-command "npm ci" \
  --build-command "npm run build" \
  --start-command "node dist/server.js" \
  --environment PRODUCTION \
  --env DATABASE_URL=postgresql://prod-host/mydb \
  --env NODE_ENV=production \
  --wait

# Deploy a private repo using a stored access token
nexus deploy source \
  --repo https://github.com/acme/private-api \
  --repo-secret GITHUB_ACCESS_TOKEN

# Ephemeral preview environment that auto-destroys after 4 hours
nexus deploy source \
  --repo https://github.com/acme/my-app \
  --branch feature/my-feature \
  --environment DEVELOPMENT \
  --auto-destroy 4 \
  --name preview-my-feature
```

---

### deploy redeploy

Redeploy an existing deployment using the same image or repository configuration. Useful for applying updated secrets or environment variable changes without code changes.

```bash
nexus deploy redeploy <name-or-id> [options]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--name <name>` | Override the name for the new deployment |
| `--provider <provider>` | Override the cloud provider |
| `--env <KEY=VALUE>` | Override or add environment variables (merged on top of existing) |
| `--wait` | Block until redeployment reaches a terminal status |
| `--yes` | Skip confirmation prompt |
| `--json` | Output raw JSON |

**Examples:**

```bash
# Redeploy with the same configuration
nexus deploy redeploy my-api --yes

# Redeploy and override an environment variable
nexus deploy redeploy my-api --env LOG_LEVEL=debug --yes --wait

# Redeploy to a different provider
nexus deploy redeploy my-api --provider aws_ecs_fargate --yes
```

**How it works:** The CLI inspects the existing deployment. If it was created from an image, it submits a new create request with the same image and port. If it was created from a source repository, it fetches the project's repo URL and triggers a new source build from the same branch. Existing environment variables are carried forward with any `--env` overrides merged in.

---

### deploy stop

Stop a running deployment without deleting it. The deployment configuration and history are preserved and the deployment can be started again.

```bash
nexus deploy stop <name-or-id> [--yes]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--yes` | Skip confirmation prompt |

**Examples:**

```bash
nexus deploy stop my-api
nexus deploy stop my-api --yes
nexus deploy stop 3f2e1a00-abcd-1234-efgh-000000000001 --yes
```

---

### deploy start

Start a deployment that was previously stopped.

```bash
nexus deploy start <name-or-id>
```

**Example:**

```bash
nexus deploy start my-api
```

---

### deploy delete

Permanently delete a deployment and free its resources. This action cannot be undone.

```bash
nexus deploy delete <name-or-id> [--yes]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--yes` | Skip confirmation prompt |

**Examples:**

```bash
nexus deploy delete my-api
nexus deploy delete my-api --yes   # required in CI
```

---

### deploy logs

View build or runtime logs for a deployment.

```bash
nexus deploy logs <name-or-id> [--type runtime|build] [--lines <n>] [--follow]
```

**Options:**

| Option | Default | Description |
|--------|---------|-------------|
| `--type <type>` | `runtime` | Log type: `runtime` (stdout/stderr of the running container) or `build` (build-time output) |
| `--lines <n>` | `100` | Number of log lines to fetch |
| `--follow` | — | Poll for new log lines every 2 seconds. Press Ctrl-C to stop. |

**Examples:**

```bash
# Last 100 runtime log lines
nexus deploy logs my-api

# Build logs
nexus deploy logs my-api --type build

# Tail runtime logs live
nexus deploy logs my-api --follow

# Retrieve the last 500 build lines
nexus deploy logs my-api --type build --lines 500

# Follow logs for a deployment referenced by UUID
nexus deploy logs 3f2e1a00-abcd-1234-efgh-000000000001 --follow
```

**Note on `--follow`:** The follow mode polls the API every 2 seconds and is not a true streaming connection. Transient API errors during polling are silently ignored to avoid interrupting log output.

---

### deploy scale

Scale the number of running replicas for a deployment.

```bash
nexus deploy scale <name-or-id> <replicas>
```

`<replicas>` must be an integer from **1 to 10**.

**Examples:**

```bash
# Scale up to 3 replicas
nexus deploy scale my-api 3

# Scale back down to 1
nexus deploy scale my-api 1
```

---

### deploy rollback

Roll back a deployment to its previous version. A new deployment is created from the previously running image or source configuration.

```bash
nexus deploy rollback <name-or-id> [--target <deployment-id>] [--yes]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--target <deployment-id>` | UUID of a specific previous deployment to restore to. Omit to roll back to the most recent previous version. |
| `--yes` | Skip confirmation prompt |

**Examples:**

```bash
# Roll back to the previous version
nexus deploy rollback my-api

# Roll back to a specific version
nexus deploy rollback my-api --target 2a1b3c00-abcd-0000-0000-000000000001 --yes

# Non-interactive rollback in CI
nexus deploy rollback my-api --yes
```

**What is restored:** The container image associated with the target deployment is redeployed. Secrets are **not** rolled back — the restored deployment receives the current values from the Secrets Vault, not the values that existed at the time of the original deployment. See [Versioning and Rollbacks](Versioning-and-Rollbacks) for full details.

---

### deploy status

Show the current status of a deployment. Use `--watch` for a continuously-refreshing status display.

```bash
nexus deploy status <name-or-id> [--watch] [--json]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--watch` | Refresh the status display every 3 seconds (clears the terminal on each refresh). Press Ctrl-C to stop. |
| `--json` | Output raw JSON |

**Examples:**

```bash
# One-shot status check
nexus deploy status my-api

# Watch status until a deployment finishes
nexus deploy status my-api --watch

# Check status in a script
STATUS=$(nexus deploy status my-api --json | jq -r '.status')
if [ "$STATUS" != "RUNNING" ]; then
  echo "Deployment not running: $STATUS"
  exit 1
fi
```

**Sample output:**

```
Field      Value
Name       my-api
Status     RUNNING
Provider   docker
URL        https://my-api.nexusai.run
Replicas   2
Updated    3m ago
```

---

## secret — Secret Management

Secrets are encrypted key-value pairs scoped to an environment (`DEVELOPMENT`, `STAGING`, `PRODUCTION`). Values are stored encrypted with AES-256-GCM and are never returned in plaintext through the API. See [Secrets Vault](Secrets-Vault) for full details.

### secret list

List all secrets for your organization.

```bash
nexus secret list [--environment <env>] [--json]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--environment <env>` | Filter by environment: `DEVELOPMENT`, `STAGING`, `PRODUCTION` |
| `--json` | Output raw JSON array |

**Examples:**

```bash
# List all secrets
nexus secret list

# List only production secrets
nexus secret list --environment PRODUCTION

# Extract secret names
nexus secret list --json | jq '.[].name'
```

**Sample output:**

```
ID                                    NAME            ENVIRONMENT    CREATED
ab12cd34-0000-0000-0000-000000000001  DATABASE_URL    PRODUCTION     2d ago
ab12cd34-0000-0000-0000-000000000002  API_KEY         PRODUCTION     5d ago
ab12cd34-0000-0000-0000-000000000003  REDIS_URL       STAGING        1d ago
```

Secret **values are never shown** in any CLI output.

---

### secret create

Create a new secret. If `--value` is omitted, the CLI prompts for the value using a masked password input to prevent the value from appearing in shell history.

```bash
nexus secret create --name <name> --environment <env> [--value <value>]
```

**Required options:**

| Option | Description |
|--------|-------------|
| `--name <name>` | Secret name, e.g. `DATABASE_URL`, `API_KEY` |
| `--environment <env>` | Environment to scope this secret to |

**Optional options:**

| Option | Description |
|--------|-------------|
| `--value <value>` | Secret value. If omitted, an interactive masked prompt is shown. |

**Examples:**

```bash
# Interactive prompt — recommended, keeps value out of shell history
nexus secret create --name DATABASE_URL --environment PRODUCTION

# Inline value — use with caution, appears in shell history
nexus secret create --name API_KEY --environment STAGING --value sk-abc123

# In CI — read from a CI environment variable
nexus secret create --name DATABASE_URL --environment PRODUCTION --value "$DB_URL"
```

---

### secret update

Update the value of an existing secret. The secret name and environment cannot be changed; only the value is updated.

```bash
nexus secret update <id> [--value <value>]
```

`<id>` is the secret UUID shown in `nexus secret list`.

If `--value` is omitted, the CLI prompts with a masked password input.

**Examples:**

```bash
# Interactive update
nexus secret update ab12cd34-0000-0000-0000-000000000001

# Inline update
nexus secret update ab12cd34-0000-0000-0000-000000000001 --value new-secret-value

# In CI
nexus secret update ab12cd34-0000-0000-0000-000000000001 --value "$NEW_DB_URL"
```

---

### secret delete

Permanently delete a secret.

```bash
nexus secret delete <id> [--yes]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--yes` | Skip confirmation prompt |

**Examples:**

```bash
nexus secret delete ab12cd34-0000-0000-0000-000000000001
nexus secret delete ab12cd34-0000-0000-0000-000000000001 --yes
```

---

## project — Project Management

Projects are logical groupings of deployments. Each deployment can be associated with a project for organization and filtering.

### project list

List all projects in your organization.

```bash
nexus project list [--json]
```

**Examples:**

```bash
nexus project list
nexus project list --json | jq '.[].id'
```

**Sample output:**

```
ID                                    NAME          CREATED
aa11bb22-0000-0000-0000-000000000001  backend-api   5d ago
aa11bb22-0000-0000-0000-000000000002  web-frontend  3d ago
```

---

### project create

Create a new project.

```bash
nexus project create --name <name> [--json]
```

**Required option:**

| Option | Description |
|--------|-------------|
| `--name <name>` | Project name |

**Examples:**

```bash
nexus project create --name backend-api

# Capture the new project ID
PROJECT_ID=$(nexus project create --name my-project --json | jq -r '.id')
```

---

### project delete

Permanently delete a project. All deployments associated with the project will also be removed.

```bash
nexus project delete <id> [--yes]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--yes` | Skip confirmation prompt |

**Examples:**

```bash
nexus project delete aa11bb22-0000-0000-0000-000000000001
nexus project delete aa11bb22-0000-0000-0000-000000000001 --yes
```

---

## domain — Custom Domain Management

Custom domains let you serve your deployment from your own hostname (e.g., `api.yourdomain.com`) instead of the default `*.nexusai.run` subdomain.

**Typical workflow:**
1. `domain add` — register the domain and receive DNS verification instructions
2. Create the DNS TXT record at your registrar
3. `domain verify` — trigger verification check; SSL is provisioned automatically once verified

### domain list

List custom domains attached to a deployment.

```bash
nexus domain list <deployment> [--json]
```

**Examples:**

```bash
nexus domain list my-api
nexus domain list my-api --json
```

**Sample output:**

```
ID                                    DOMAIN               STATUS    SSL  ADDED
dd11ee22-0000-0000-0000-000000000001  api.example.com      VERIFIED  ✓    2d ago
dd11ee22-0000-0000-0000-000000000002  www.example.com      PENDING   —    1h ago
```

---

### domain add

Add a custom domain to a deployment. The CLI prints the DNS record required for ownership verification.

```bash
nexus domain add <deployment> <domain>
```

**Example:**

```bash
nexus domain add my-api api.example.com
```

**Sample output:**

```
✓ Domain "api.example.com" added to "my-api"

  Next steps to verify ownership:
  1. Add a DNS TXT record:
     Name:  _nexusai-verify.api.example.com
     Value: nexusai-verify=abc123xyz

  2. Run: nexus domain verify my-api dd11ee22-0000-0000-0000-000000000001
```

DNS changes can take up to 48 hours to propagate. You can run `nexus domain verify` at any time — it will report the current verification status.

---

### domain verify

Trigger DNS verification for a custom domain. Run this after creating the required DNS TXT record at your registrar.

```bash
nexus domain verify <deployment> <domain-id>
```

`<domain-id>` is the UUID shown in `nexus domain list` or printed after `nexus domain add`.

**Example:**

```bash
nexus domain verify my-api dd11ee22-0000-0000-0000-000000000001
```

If verification succeeds:
```
✓ Domain "api.example.com" verified successfully
  SSL: active
```

If DNS has not yet propagated:
```
  Status: PENDING

  DNS changes can take up to 48h to propagate.
  Run this command again once DNS has updated.
```

Once verification succeeds, SSL is provisioned automatically. No further commands are required.

---

### domain remove

Remove a custom domain from a deployment.

```bash
nexus domain remove <deployment> <domain-id> [--yes]
```

**Options:**

| Option | Description |
|--------|-------------|
| `--yes` | Skip confirmation prompt |

**Example:**

```bash
nexus domain remove my-api dd11ee22-0000-0000-0000-000000000001 --yes
```

---

## CI/CD Pipeline Examples

All CI/CD examples authenticate using `NEXUSAI_TOKEN`. Store this as an encrypted secret in your CI provider. Never commit tokens to source control.

### GitHub Actions — Image Deploy

Deploy a pre-built container image after it is built and pushed to a registry.

```yaml
name: Deploy to NEXUS AI

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Install NEXUS AI CLI
        run: npm install -g nexusai-cli

      - name: Deploy image
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          nexus deploy create \
            --image ghcr.io/${{ github.repository }}:${{ github.sha }} \
            --port 8080 \
            --name production-api \
            --provider gcp_cloud_run \
            --env NODE_ENV=production \
            --wait
```

---

### GitHub Actions — Source Deploy

Build and deploy directly from the repository on every push to `main`. NEXUS AI handles the container build step.

```yaml
name: Deploy from Source

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Install NEXUS AI CLI
        run: npm install -g nexusai-cli

      - name: Deploy from source
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          nexus deploy source \
            --repo https://github.com/${{ github.repository }} \
            --branch ${{ github.ref_name }} \
            --name production-api \
            --provider gcp_cloud_run \
            --framework node \
            --install-command "npm ci" \
            --build-command "npm run build" \
            --start-command "node dist/server.js" \
            --environment PRODUCTION \
            --wait
```

---

### GitHub Actions — Rollback on Failure

Deploy, verify the deployment is healthy, and automatically roll back if the status check fails.

```yaml
name: Deploy with Automatic Rollback

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Install NEXUS AI CLI
        run: npm install -g nexusai-cli

      - name: Deploy
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          nexus deploy create \
            --image ghcr.io/${{ github.repository }}:${{ github.sha }} \
            --port 8080 \
            --name production-api \
            --wait

      - name: Verify deployment is RUNNING
        id: verify
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          STATUS=$(nexus deploy status production-api --json | jq -r '.status')
          echo "Deployment status: $STATUS"
          if [ "$STATUS" != "RUNNING" ]; then
            echo "Deployment did not reach RUNNING — initiating rollback"
            exit 1
          fi

      - name: Rollback on failure
        if: failure() && steps.verify.outcome == 'failure'
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          nexus deploy rollback production-api --yes
          echo "Rollback initiated — previous version is being restored"
```

---

### Multi-Environment Promotion Workflow

Deploy to staging, run smoke tests, then promote to production via a manual approval gate.

```yaml
name: Staging to Production Promotion

on:
  push:
    branches: [main]

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    steps:
      - name: Install NEXUS AI CLI
        run: npm install -g nexusai-cli

      - name: Deploy to staging
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          nexus deploy source \
            --repo https://github.com/${{ github.repository }} \
            --branch main \
            --name api-staging \
            --environment STAGING \
            --wait

      - name: Smoke test staging
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          STAGING_URL=$(nexus deploy get api-staging --json | jq -r '.url')
          curl --fail --silent "$STAGING_URL/health"
          echo "Smoke test passed"

  deploy-production:
    runs-on: ubuntu-latest
    needs: deploy-staging
    environment: production   # GitHub environment with required reviewers
    steps:
      - name: Install NEXUS AI CLI
        run: npm install -g nexusai-cli

      - name: Deploy to production
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          nexus deploy source \
            --repo https://github.com/${{ github.repository }} \
            --branch main \
            --name api-production \
            --environment PRODUCTION \
            --wait
```

---

### Preview Environment per Pull Request

Create an ephemeral preview deployment for each pull request and tear it down when the PR is closed.

```yaml
name: PR Preview Environment

on:
  pull_request:
    types: [opened, synchronize, reopened, closed]

jobs:
  preview:
    runs-on: ubuntu-latest
    if: github.event.action != 'closed'
    steps:
      - name: Install NEXUS AI CLI
        run: npm install -g nexusai-cli

      - name: Deploy preview
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          nexus deploy source \
            --repo https://github.com/${{ github.repository }} \
            --branch ${{ github.head_ref }} \
            --name "preview-pr-${{ github.event.number }}" \
            --environment DEVELOPMENT \
            --auto-destroy 48 \
            --wait

  teardown:
    runs-on: ubuntu-latest
    if: github.event.action == 'closed'
    steps:
      - name: Install NEXUS AI CLI
        run: npm install -g nexusai-cli

      - name: Delete preview deployment
        env:
          NEXUSAI_TOKEN: ${{ secrets.NEXUSAI_TOKEN }}
        run: |
          nexus deploy delete "preview-pr-${{ github.event.number }}" --yes || true
```

The `|| true` at the end of the delete step prevents the workflow from failing if the deployment was already cleaned up by `--auto-destroy`.

---

## Troubleshooting

### "Not logged in. Run 'nexus auth login' first."

You are not authenticated. Either:

```bash
# Interactive login
nexus auth login

# Or set the token environment variable
export NEXUSAI_TOKEN=nxk_your_token_here
```

---

### "Session expired. Run 'nexus auth login'"

The API returned `401 Unauthorized`. Your token is invalid or has been revoked.

```bash
nexus auth logout
nexus auth login
```

In CI/CD, generate a new API token from the NEXUS AI dashboard (**Settings → API Tokens**) and update the secret in your CI provider.

---

### "Cannot reach NEXUS AI API at https://api.nexusai.run."

The CLI cannot connect to the API. Possible causes and fixes:

1. **Network or firewall**: Verify your machine can reach the internet. Check that outbound HTTPS on port 443 is permitted.
2. **Proxy**: If you route traffic through a proxy, set `HTTPS_PROXY` in your environment before running `nexus`.
3. **Self-hosted instance**: If you are running a self-hosted NEXUS AI installation, set the correct API URL:

```bash
export NEXUSAI_API_URL=https://your-nexusai-instance.example.com
nexus deploy list
```

Test connectivity manually:

```bash
curl -s https://api.nexusai.run/health
```

---

### "Deployment not found: \"my-deploy-name\""

The name provided does not match any deployment in your organization.

- Names are case-sensitive and must match the `name` or `displayName` field exactly.
- Confirm the exact name with `nexus deploy list`.
- If multiple deployments share a name, use the UUID:

```bash
nexus deploy list
nexus deploy get 3f2e1a00-abcd-1234-efgh-000000000001
```

---

### Browser login times out: "Timed out waiting for browser authorization (2 minutes)."

The browser did not complete authentication within 2 minutes.

1. Run `nexus auth login` again.
2. If your browser did not open automatically, copy the printed URL and paste it into your browser.
3. In headless or remote environments where a browser is unavailable, use the `--token` flag:

```bash
nexus auth login --token nxk_your_token_here
```

---

### `--follow` logs stop updating

The `--follow` mode polls the API every 2 seconds. If logs stop appearing:

- Confirm the deployment is still running: `nexus deploy status my-api`
- If the deployment has stopped or failed, no new log lines will be produced.
- For `--type build`, the build must still be in progress.

---

### "Replicas must be a number between 1 and 10."

The `deploy scale` command only accepts integers from 1 to 10:

```bash
# Valid
nexus deploy scale my-api 3

# Will fail — out of range
nexus deploy scale my-api 0
nexus deploy scale my-api 11
```

---

### Secret value appears in shell history

If you passed `--value` on the command line, the value is recorded in your shell history. Mitigation options:

- **Omit `--value`**: The CLI shows a masked password prompt that is not logged to history.
- **Read from a variable in CI**: `--value "$MY_SECRET_ENV_VAR"` — the shell expands the variable before recording the command, so the variable name is stored rather than the value in most shells.
- **Clear the history entry if needed**: `history -d <line-number>` in bash, or edit `~/.zsh_history` in zsh.

---

### Access denied (403 Forbidden)

Your token does not have permission for the requested operation. This means either:

- Your organization role does not permit the action (e.g., a `VIEWER` role attempting to create a deployment).
- The resource belongs to a different organization than the one your token is scoped to.

Contact your organization administrator to adjust your role. See [Role-Based Access Control](Role-Based-Access-Control) for a full permission matrix.

---

### CLI hangs during `--wait`

The `--wait` flag polls every 3 seconds until a terminal status is reached. If a deployment is stuck in `BUILDING` or `DEPLOYING`:

1. Press Ctrl-C to stop waiting.
2. Check the build logs: `nexus deploy logs my-api --type build`
3. Check runtime logs: `nexus deploy logs my-api`
4. Check current status: `nexus deploy status my-api`

Most deployments should reach a terminal state within 5–10 minutes. If yours has not, check your cloud provider resource quotas and examine build output for errors.

---

*See also: [Quick Start](Quick-Start) · [Versioning and Rollbacks](Versioning-and-Rollbacks) · [Secrets Vault](Secrets-Vault) · [REST API Reference](REST-API-Reference)*
