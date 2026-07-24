# Runbook: [Service Name]

<!-- TEMPLATE INSTRUCTIONS (delete this block before committing)
  Profile:   service
  Asset key: runbook
  Copy this file to the path declared in your docs-manifest.yml (e.g. docs/runbook.md).
  Replace every [placeholder] with real content.
  Minimum expectations: deployment, monitoring, common failures,
  escalation paths, and recovery procedures.
  Review this document after every significant operational change.
-->

**Owner Team:** [@Application-Management-Division/github-team-slug](https://github.com/orgs/Application-Management-Division/teams/github-team-slug)
**Last reviewed:** [YYYY-MM-DD]
**Review frequency:** Quarterly and after every major operational change

---

## 1. Service Overview

[One paragraph: what this service does, who depends on it, and its criticality.
Include SLA or uptime expectations if defined.]

**Criticality:** [High / Medium / Low]
**SLA:** [e.g. 99.9% availability, < 200ms p95 response time]

---

## 2. Environments

| Environment | URL / Endpoint | Purpose |
|---|---|---|
| Production | `https://[hostname]/` | Live traffic |
| Staging | `https://[hostname-staging]/` | Pre-release validation |
| Development | `https://[hostname-dev]/` | Feature development |

**Configuration source:** [Where environment-specific config lives, e.g. AWS SSM / Vault / .env files]

---

## 3. Deployment

### Standard deployment

[Describe the normal deployment process. Reference the CI/CD pipeline.]

```bash
# Trigger a production deployment (if manual step required)
[command or link to pipeline]
```

**Deployment steps:**
1. [Step 1 — e.g. Merge PR to main triggers CI pipeline]
2. [Step 2 — e.g. Pipeline runs tests, builds image, pushes to registry]
3. [Step 3 — e.g. Deployment job runs rolling update in Kubernetes]
4. [Step 4 — e.g. Health check confirms pods are healthy]

**Expected deployment time:** [e.g. 5–10 minutes]

### Verifying a deployment

```bash
# Check the deployed version
curl https://[hostname]/[version-endpoint]

# Check health endpoint
curl https://[hostname]/health
# Expected: HTTP 200 {"status": "ok"}
```

### Rollback

```bash
# Rollback to the previous version
[rollback command or pipeline link]
```

**Rollback criteria:** Roll back immediately if any of the following occur
within 10 minutes of deployment:
- Error rate exceeds [threshold, e.g. 1%]
- P95 latency exceeds [threshold, e.g. 500ms]
- Health check endpoint returns non-200
- [Any other rollback trigger specific to this service]

---

## 4. Configuration

| Variable | Description | Required | Default |
|---|---|---|---|
| `[VAR_NAME]` | [Description] | Yes / No | [default or "none"] |

<!-- List all environment variables the service reads.
     Do not include values — point to the secrets manager. -->

**Secrets location:** [e.g. AWS SSM path: /[service-name]/production/]

---

## 5. Monitoring

| Signal | Location | Notes |
|---|---|---|
| Logs | [Link to log query / Splunk / Datadog] | [Retention period] |
| Metrics dashboard | [Link to dashboard] | [Key metrics to watch] |
| Error rate alert | [Link to alert definition] | [Threshold] |
| Latency alert | [Link to alert definition] | [P95 threshold] |

**Key metrics to monitor after deployment:**
- `[metric_name]` — [description and normal range]
- `[metric_name]` — [description and normal range]

---

## 6. Common Failure Scenarios

### [Failure 1 — e.g. Service returns 503 / health check failing]

**Symptoms:** [What the operator or alert sees]

**Likely causes:**
1. [Cause 1]
2. [Cause 2]

**Diagnosis steps:**
```bash
# Check pod/process status
[command]

# Check recent logs for errors
[command]
```

**Resolution:**
1. [Step 1]
2. [Step 2]

**Escalate to:** [Team or individual] if not resolved within [time period].

---

### [Failure 2 — e.g. High error rate on [endpoint]]

**Symptoms:** [What the operator or alert sees]

**Likely causes:**
1. [Cause 1]
2. [Cause 2]

**Diagnosis steps:**
```bash
[command]
```

**Resolution:**
1. [Step 1]
2. [Step 2]

**Escalate to:** [Team or individual] if not resolved within [time period].

---

### [Failure 3 — e.g. Dependency unavailable / downstream service timeout]

**Symptoms:** [What the operator or alert sees]

**Likely causes:**
1. [Cause 1]

**Diagnosis steps:**
```bash
[command]
```

**Resolution:**
1. [Step 1 — e.g. Check dependency status page]
2. [Step 2 — e.g. Enable circuit breaker / fallback mode]

**Escalate to:** [Dependency owner team] if the dependency is confirmed down.

---

## 7. Escalation Path

| Tier | Contact | When to escalate |
|---|---|---|
| First response | [@Application-Management-Division/github-team-slug on-call](https://github.com/orgs/Application-Management-Division/teams/github-team-slug) | Any P1 / P2 alert |
| Engineering Manager | [Name or role] | Unresolved after [30 minutes] |
| Head of Division | [Name or role] | Customer-impacting incident > [1 hour] |

**On-call schedule:** [Link to PagerDuty / OpsGenie / Teams on-call rotation]

---

## 8. Maintenance Procedures

### Database migrations

```bash
# Run pending migrations
[migration command]

# Verify migration completed
[verification command]
```

**Migration policy:** [e.g. Migrations must be backward-compatible for at
least one deployment cycle. Zero-downtime migration guide: [link]]

### Certificate rotation

[Describe the certificate renewal process and who is responsible.]

### Dependency updates

[Describe the process for updating dependencies and any required testing
before promoting to production.]

---

## 9. Recovery Time Objectives

| Scenario | RTO | RPO |
|---|---|---|
| Service restart | [e.g. < 5 minutes] | N/A |
| Data store failure | [e.g. < 30 minutes] | [e.g. < 5 minutes] |
| Full environment rebuild | [e.g. < 2 hours] | [e.g. < 15 minutes] |

---

## 10. Runbook Change Log

| Date | Change | Author |
|---|---|---|
| [YYYY-MM-DD] | Initial version | [Name] |
