# Lab Example: Completed Reference
## Module 3 · Building Reliable Operations with Git and Documentation

> **Instructor use only.** This document contains completed examples of all student deliverables. Share only after students have submitted their own work.

---

## Git History (Expected)

```
$ git log --oneline --all --graph
* b3e9f12 (HEAD -> feature/apache-timeout) Add README and Apache restart runbook
* a7c4d81 Increase Apache timeout from 30s to 60s for upstream API latency
* 1f2e3c4 (main) Initial repository setup
```

---

## apache.conf (Final State)

```apache
# Apache HTTPD Configuration
# Last updated: see git log for change history
ServerName localhost
Timeout 60
MaxKeepAliveRequests 100
KeepAliveTimeout 5
```

---

## Pull Request Summary Evaluation

### Example AI-Generated Summary (typical output)

> *"This PR updates the Apache HTTPD configuration to increase the connection timeout from 30 seconds to 60 seconds. This may improve reliability for long-running requests."*

### Evaluation

| Question | Assessment |
|---|---|
| Is the summary factually accurate? | **Partially.** Values are correct but vague. |
| Does it correctly state old and new values? | **Yes** — 30s to 60s is captured. |
| Does it explain the *reason* for the change? | **No.** "May improve reliability" is not specific. The upstream API latency issue is not mentioned. |
| Is anything important missing? | **Yes.** No rollback plan, no testing steps, no risk assessment. |
| Does it mention risk? | **No.** The risk of increasing timeout is that hung connections are held longer, which can exhaust worker threads under failure conditions. |
| Would you approve based on this alone? | **No.** Missing context and risk assessment. |

### Instructor-Revised PR Summary

> **Increase Apache Timeout: 30s → 60s**
>
> **What changed:** `Timeout` in `apache.conf` increased from 30 to 60 seconds.
>
> **Why:** Upstream API is experiencing latency spikes of 45–55 seconds. The previous 30s timeout was causing premature connection failures and client-visible errors.
>
> **Risk:** Increasing the timeout means hanging connections are held for longer during upstream failures. Monitor worker thread utilization after deploy. If upstream fails completely, this could exhaust Apache's connection pool faster.
>
> **Rollback:** `git revert` this commit and re-deploy `apache.conf`.
>
> **Testing:** Verified with `curl -I localhost` in staging. No 502/503 errors observed after 10 minutes of load testing.

**Teaching point:** AI gave a correct but shallow summary. It knew the values changed but not the business context. A human who understands the system wrote a better version in 60 seconds — and caught a risk the AI missed entirely.

---

## README.md (Completed Example)

```markdown
# sre-lab

Site Reliability Engineering practice repository for Apache configuration management.
This repository tracks all changes to our Apache HTTPD configuration with full history,
review process, and documentation.

## Purpose

This repository manages the Apache HTTPD configuration for our company's primary web server.
All configuration changes go through a Git-based review process before deployment.
The goal is to prevent undocumented configuration drift and ensure any change can be
reviewed, understood, and rolled back.

## Files

| File | Description |
|---|---|
| `apache.conf` | Apache HTTPD configuration file deployed to `/etc/httpd/conf/httpd.conf` |
| `runbook.md` | Step-by-step operational procedures for common Apache tasks |
| `README.md` | This file — project overview and deployment guide |

## Requirements

- SSH access to the production web server
- `sudo` rights on the target host
- Git installed locally

## How to Deploy

1. Review the change in Git and confirm it is merged to `main`:
   ```bash
   git log --oneline main
   ```

2. Copy the configuration to the server:
   ```bash
   scp apache.conf user@webserver:/tmp/httpd.conf
   ssh user@webserver
   ```

3. On the server, validate the configuration before applying:
   ```bash
   sudo apachectl configtest
   ```
   Expected output: `Syntax OK`

4. Apply the configuration:
   ```bash
   sudo cp /tmp/httpd.conf /etc/httpd/conf/httpd.conf
   sudo systemctl restart httpd
   ```

5. Verify the server is responding:
   ```bash
   curl -I localhost
   ```
   Expected: `HTTP/1.1 200 OK`

## Troubleshooting

**Apache fails to start after config change**
Run `sudo apachectl configtest` to check for syntax errors before restarting.

**curl returns 503 after restart**
Check error logs: `sudo tail -100 /var/log/httpd/error_log`
If the issue persists after 2 minutes, follow the escalation steps in `runbook.md`.

**Need to revert a config change**
Use `git revert <commit-hash>` and redeploy following the steps above.

## Owner

SRE Team — escalation via PagerDuty on-call rotation.
```

---

## runbook.md (Completed Example)

```markdown
# Runbook: Restart Apache HTTPD

**Last reviewed:** See git log
**Owner:** SRE On-call
**Related:** `README.md`, Architecture Diagram (link to wiki)

---

## Purpose

Use this runbook when Apache HTTPD is unresponsive, returning errors (5xx),
or needs to be restarted after a configuration change. This runbook reduces
Mean Time To Recovery (MTTR) by providing tested, step-by-step instructions.

**Do not skip steps.** Each verification catches a different failure mode.

---

## Prerequisites

- SSH access to the affected server
- `sudo` rights on the host
- This runbook open for reference (you are reading it)

---

## Steps

### 1. Check Current Service Status

```bash
systemctl status httpd
```

**Healthy output looks like:**
```
● httpd.service - The Apache HTTP Server
   Active: active (running) since Mon 2025-06-09 14:22:18 UTC; 3h 12min ago
```

**Problem indicators:**
- `Active: failed` — service has crashed; proceed to Step 2
- `Active: activating` — service is mid-start; wait 30 seconds and recheck
- Service not found — Apache may not be installed or named differently (try `apache2`)

---

### 2. Check Error Logs Before Restarting

Before restarting, check recent errors to understand the failure:

```bash
sudo tail -100 /var/log/httpd/error_log
```

Look for:
- `[error]` lines — application-level errors
- `address already in use` — port conflict; another process may be using port 80
- `Permission denied` — file permission issue on config or content files

If you see `address already in use`, identify the process:
```bash
sudo ss -tlnp | grep :80
```

---

### 3. Restart the Service

```bash
sudo systemctl restart httpd
```

Wait 10 seconds for the service to fully initialize.

---

### 4. Verify the Service is Responding

```bash
curl -I localhost
```

**Expected response:**
```
HTTP/1.1 200 OK
Date: Mon, 09 Jun 2025 17:34:22 GMT
Server: Apache/2.4.x
```

If you receive a `000` response or `Connection refused`, proceed to Step 5.

---

### 5. Check Logs After Restart

```bash
sudo tail -50 /var/log/httpd/error_log
```

If errors continue, note the exact error messages before escalating.

---

## Escalation

**Escalate to the on-call SRE lead if:**
- The service fails to start after two restart attempts
- `curl localhost` still returns errors after a successful restart
- You see `address already in use` and cannot identify the conflicting process
- The issue has been ongoing for more than 10 minutes

**How to escalate:** Page via PagerDuty → "Web Infrastructure" → "SRE Lead"

Include in your escalation:
- What you observed
- What steps you took
- The last 20 lines of `/var/log/httpd/error_log`

---

## Related Resources

- `README.md` — Configuration deployment guide
- Architecture Diagram — (link)
- Apache HTTPD Official Docs — https://httpd.apache.org/docs/
```

---

## Common Student Errors to Watch For

| Error | Coaching Point |
|---|---|
| Commits directly to `main` | Reinforce: main is always deployable. Feature branches protect the team. |
| Vague commit message ("update config") | Ask: "Would you understand this message at 2am during an incident?" |
| Accepts AI PR summary without evaluation | This is the core lesson — AI output requires human review before trust. |
| Runbook skips verification step | The curl verification step is the most important — it confirms recovery, not just restart. |
| README missing troubleshooting section | The troubleshooting section is what saves time during incidents. |

---

*Module 3 · Internal Instructor Reference*
