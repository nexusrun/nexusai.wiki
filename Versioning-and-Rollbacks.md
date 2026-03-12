# Versioning and Rollbacks

Every deployment in NEXUS AI is versioned automatically. Each deploy creates an immutable, numbered release that can be restored with one click at any time — no rebuild, no downtime, no manual intervention.

---

## How Versioning Works

When you deploy an application, NEXUS AI:

1. Builds a container image from your source code or provided image
2. Tags the image with a unique version identifier
3. Stores the image in the container registry (your cloud provider's registry or NEXUS AI's registry)
4. Records the deployment configuration: environment variables, secrets snapshot reference, cloud target, region, and replica count
5. Assigns a sequential version number (v1, v2, v3, …)

**The version number is permanent and immutable.** Once v3 is deployed, v3's image and configuration are locked. Subsequent deploys create v4, v5, and so on. You can always restore any previous version exactly as it was deployed.

```
v1  ── initial deploy          [Running → Stopped when v2 deployed]
v2  ── added authentication    [Running → Stopped when v3 deployed]
v3  ── updated database schema [Running → FAILED — health check failing]
         ↓ one-click rollback
v2  ── restored in < 60 seconds [Running]
```

---

## Version History

Every deployment has a **History** tab showing all versions:

| Column | Description |
|---|---|
| Version | Sequential number (v1, v2, v3…) |
| Status | Running, Stopped, Failed, Rolled Back |
| Deployed at | Timestamp of when this version went live |
| Deployed by | User or API token that triggered the deploy |
| Source | AI-generated, GitHub commit SHA, or image tag |
| Duration | How long this version was the active release |

Versions are retained for the lifetime of the project. There is no automatic pruning.

---

## One-Click Rollback

To restore a previous version:

1. Go to your deployment dashboard
2. Click the **History** tab
3. Find the version you want to restore
4. Click **Restore**
5. Confirm the rollback

NEXUS AI immediately:
- Pulls the previously built container image (already in the registry — no rebuild)
- Starts new containers from that image
- Waits for the health check to pass
- Routes traffic to the restored version
- Stops the current (broken) version

**Typical rollback time: 30–90 seconds** depending on cloud provider and application startup time.

The restored version receives a new version number (e.g., restoring v2 creates v4 with v2's image and configuration). The full audit trail is preserved.

---

## What a Rollback Restores

| Restored | Not Restored |
|---|---|
| Container image (exact binary) | Current secret values |
| Application source at time of that deploy | Current replica count |
| Dockerfile used for that build | Custom domain configuration |
| Environment at deploy time (Dev/Staging/Prod) | Cloud provider account binding |

### Secrets and rollbacks

Secrets are **not** rolled back. The container from v2 runs with the current values in the Secrets Vault, not the values that existed when v2 was originally deployed.

This is intentional — if you rotated a database password between v2 and v3, rolling back to v2's image while also restoring v2's old database password would leave you with an invalid credential that has been rotated out.

**If you need to roll back a secret value**, update it manually in Settings → Secrets before or after the rollback. The redeployed container will pick up whatever is currently in the vault.

---

## Immutable Builds

Container images in NEXUS AI are immutable. Once an image is built and tagged for a given version:

- The image content never changes
- The tag is never overwritten
- The image is retained until the deployment or project is deleted

This means:

- **Rollback is instantaneous** — no rebuild required, the image already exists in the registry
- **Auditable** — you can verify exactly what code is running in any environment at any time
- **Reproducible** — the same image that ran in staging is exactly what runs in production after promotion

---

## Promoting Versions Across Environments

A common workflow is to deploy to Staging, verify, then promote the same image to Production without rebuilding:

1. Deploy to **Staging** → creates Staging v3
2. Run tests, QA verification
3. Go to the Staging deployment → History → find v3 → click **Promote to Production**
4. NEXUS AI deploys the exact same container image to Production as Production v7 (or whatever the next version number is)

No code is rebuilt. The same image that passed staging verification runs in production. This eliminates "works in staging, fails in production" bugs caused by environment differences during build.

---

## Plan Availability

| Feature | Starter | Pro | Healthcare | Enterprise |
|---|---|---|---|---|
| Automatic versioning | ✅ | ✅ | ✅ | ✅ |
| Version history | ✅ | ✅ | ✅ | ✅ |
| One-click rollback | ❌ | ✅ | ✅ | ✅ |
| Environment promotion | ❌ | ✅ | ✅ | ✅ |
| Unlimited version retention | ✅ | ✅ | ✅ | ✅ |

On the **Starter plan**, every deployment is versioned and history is visible, but restoring a previous version requires a manual redeploy using the same source. Upgrade to Pro for one-click rollback.

---

## Rollback via API

Rollback is available programmatically through the REST API and MCP tools.

**REST API:**
```http
POST /api/deployments/:deploymentId/rollback
Authorization: Bearer <token>
Content-Type: application/json

{
  "targetDeploymentId": "uuid-of-target-version"  // optional — defaults to previous version
}
```

**MCP tool:**
```json
{
  "tool": "nexusai_deploy_rollback",
  "deploymentId": "uuid-of-current-deployment",
  "targetDeploymentId": "uuid-of-target-version"
}
```

Omitting `targetDeploymentId` rolls back to the most recent previously running version.

See [MCP Tools Reference](MCP-Tools-Reference) and [REST API Reference](REST-API-Reference).

---

## Versioning with GitHub Deployments

When deploying from a GitHub repository, each version records the commit SHA that triggered the build:

| Version | Commit SHA | Message |
|---|---|---|
| v1 | `a1b2c3d` | Initial commit |
| v2 | `e4f5g6h` | Add authentication |
| v3 | `i7j8k9l` | Update database schema (FAILED) |
| v4 | `e4f5g6h` | Rollback to v2 |

This makes it trivial to correlate a production failure with a specific Git commit and identify exactly what changed.

---

## Audit Trail

All versioning events are recorded in the audit log:

| Event | Logged Fields |
|---|---|
| Deployment created | Version number, user, source, environment, cloud target, timestamp |
| Deployment succeeded | Version number, timestamp, image digest |
| Deployment failed | Version number, failure reason, timestamp |
| Rollback initiated | User, from version, to version, timestamp |
| Rollback completed | New version number, timestamp |
| Environment promotion | User, source environment, target environment, version, timestamp |

Audit logs are available in Settings → Audit Logs. See [Audit Logs](Audit-Logs) for export and retention details.

---

## Common Rollback Scenarios

### Bad deploy broke production
```
v5 deployed → health checks failing → users seeing errors
→ Click Restore on v4
→ v4 running again within 60 seconds
→ Investigate v5 failure in build/runtime logs
```

### Database migration went wrong
```
v8 deploys with a breaking schema migration
→ Application errors due to schema incompatibility
→ Roll back database migration (outside NEXUS AI)
→ Click Restore on v7 in NEXUS AI
→ Application and schema back in sync
```

### Wrong environment promotion
```
Staging v3 accidentally promoted to Production
→ Production v11 is running staging configuration
→ Click Restore on Production v10
→ Correct production version restored
```

### Regression discovered after multiple deploys
```
Bug introduced in v6, discovered in v9
→ History shows v6 as the first failing version
→ Restore v5 (last known good)
→ Use v5 image in production while fixing v6 regression
```

---

## Frequently Asked Questions

**How quickly can I roll back?**
Typical rollback time is 30–90 seconds. The container image is already built and stored — there is no rebuild. The time is spent starting the container, passing the health check, and routing traffic.

**Does a rollback cause downtime?**
No for Pro and above. NEXUS AI uses a blue-green deployment strategy — the previous version's containers are started and verified healthy before traffic is switched over. The current version continues serving traffic until the rollback is confirmed healthy.

**Can I roll back to any version, not just the previous one?**
Yes. The History tab shows all versions. Click Restore on any version, regardless of how many subsequent deploys have occurred.

**Does rolling back delete the failed version from history?**
No. All versions remain in the history permanently, including failed and rolled-back ones. The restored version receives a new version number. History is append-only.

**What if I roll back and the older version also fails?**
You can roll back again to an even earlier version. If no known-good version exists, fix the issue and deploy a new version. History and logs from all failed versions remain available to help diagnose the problem.

**Can I roll back a rollback?**
Yes. Every restore operation creates a new version entry. Roll back v4 (which was a rollback to v2) and you get v5, which restores whichever version you choose.

**Are version numbers shared across environments?**
No. Development, Staging, and Production each maintain independent version sequences. Production v7 and Staging v7 are different deployments.

**How long are old container images retained?**
Images are retained for the lifetime of the project. When you delete a project or explicitly delete a deployment version, the associated image is removed from the registry.

**Can I set up automatic rollback on health check failure?**
Automatic rollback on health check failure during a deploy is on the roadmap. Currently, NEXUS AI stops a failing deploy and marks it as Failed — you trigger the rollback manually from the dashboard or API.

**Does versioning work for deployments from container images (not source code)?**
Yes. When you deploy from a pre-built container image, NEXUS AI tags and stores a reference to that image as the version. Rollback restores the same image reference.

---

*See also: [Deployment Orchestration](Deployment-Orchestration) · [Real-Time Logs and Observability](Real-Time-Logs-and-Observability) · [Health Checks](Health-Checks) · [REST API Reference](REST-API-Reference)*
