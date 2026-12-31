# Updated Version of CI/CD Pipeline — SureLM Form Site

**Prepared for:** Tech Lead Review  
**Prepared by:** Techvenom18 (Junior Backend Developer)  
**Repository:** `sakshamist/surelm-form`  
**Date:** 29 December 2026  
**Status:** Proposal — awaiting lead review and approval

---

## 1. Project Information

| Field | Value |
|---|---|
| Project | SureLM Form Site — CI/CD Pipeline Update |
| Owner | sakshamist (Lead); Techvenom18 (Implementer) |
| Status | Proposal — awaiting lead review |
| Repository | https://github.com/sakshamist/surelm-form |
| Current staging URL | `https://staging.apply.surelm.com/` (pending cPanel setup) |
| Staging folder on server | `/home1/esaad88a/public_html/staging-surelm/` |

---

## 2. The Story (What We Want to Do)

### 2.1 The Problem

Right now, the SureLM form site (`surelm-form`) has a working GitHub Actions pipeline that deploys code to a **staging folder** on a HostGator cPanel server. However, it has several limitations:

1. **No branch isolation** — Developers push directly to `main`, so there's no separation between "feature work," "staging testing," and "production."
2. **No development branch** — New features can accidentally break the main company website if merged carelessly.
3. **No rollback branch** — If a deploy fails, we rely on server-side backups, but there's no quick way to restore a known-good version from Git.
4. **No failure alerts** — When a deploy fails, nobody gets notified automatically; we only find out by checking GitHub manually.
5. **Health check disabled** — The `SITE_URL` variable was deleted because the previous URL returned 404, so the pipeline can't verify the site actually loads.

### 2.2 What We Want to Build

We want to upgrade the pipeline with:

| # | Requirement | How It Helps |
|---|---|---|
| 1 | **Staging branch** | Changes must be approved/merged on GitHub before deploying to cPanel staging |
| 2 | **Development branch** | Developers work on features in isolation; main stays untouched |
| 3 | **Rollback branch** | Quick recovery if a deploy breaks the site |
| 4 | **Failure alert system** | Email notification to tech lead when deploy fails |
| 5 | **Staging URL activation** | Set `SITE_URL = https://staging.apply.surelm.com/` so health check runs |

### 2.3 What We Initially Thought vs What We'll Actually Build

| Initially | Now |
|---|---|
| Single `main` branch deploys everything | Three-branch model: `development` → `staging` → `main` |
| Health check disabled | Health check active with staging subdomain |
| No alerts | Email alert on deploy failure |
| Rollback = server backup only | Rollback = `git revert` or `rollback` branch |

---

## 3. Why This Matters to SureLM

- **Protects the live website:** New features can't accidentally break production because they're isolated on `development` and `staging` branches.
- **Enforces review:** Lead must approve every change before it reaches staging or production.
- **Fast recovery:** If something breaks, we can roll back quickly using Git instead of manually copying files from backups.
- **Team visibility:** Everyone knows what's on staging vs production; failures are noticed immediately via email.
- **Professional workflow:** Mirrors industry-standard GitFlow (development/staging/main) that SureLM can reuse for future projects.

---

## 4. How the Pipeline Works (Before vs After)

### 4.1 Before (Current State)

```
┌─────────────┐     push      ┌─────────────────┐
│  Developer  │──────────────►│  GitHub Actions  │
└─────────────┘               │  deploy.yml      │
      │                       │  (push main)     │
      │                       └────────┬────────┘
      │                                │
      ▼                                ▼
┌─────────────┐               ┌─────────────────┐
│   GitHub    │               │  Build/Test     │
│   main      │               │  (PHP lint)     │
└─────────────┘               └────────┬────────┘
      │                                │
      │                                ▼
      │                       ┌─────────────────┐
      │                       │  Backup + Rsync │
      │                       │  to cPanel      │
      │                       └────────┬────────┘
      │                                │
      ▼                                ▼
┌─────────────┐               ┌─────────────────┐
│  cPanel     │               │  Health Check   │
│  staging    │◄──────────────│  (SITE_URL=empty│
│  folder     │   deploy      │   → skipped)    │
└─────────────┘               └─────────────────┘
```

**Problems:**
- ❌ No branch protection — anyone can push to `main`
- ❌ No staging gate — changes go straight from `main` to server
- ❌ Health check skipped — we don't know if site actually loads
- ❌ No email alert — failures go unnoticed

---

### 4.2 After (Proposed Design)

```
┌──────────────┐
│  Developer   │
│  (feature/<name>) │
└──────┬───────┘
       │ push feature branch
       ▼
┌──────────────────┐
│  PR: feature →   │  ← GitHub PR (review required)
│  development         │
└──────┬───────────┘
       │ merge
       ▼
┌──────────────────┐
│  development branch  │  ← Integration branch (build/test only)
└──────┬───────────┘
       │ push to development
       ▼
┌──────────────────┐
│  Build/Test Only │  ← PHP lint, no deploy
└──────┬───────────┘
       │
       │ lead opens PR
       ▼
┌──────────────────┐
│  PR: development →   │  ← Lead approves PR
│  staging         │
└──────┬───────────┘
       │ merge
       ▼
┌──────────────────┐
│  staging branch  │  ← Push triggers deploy
└──────┬───────────┘
       │
       ▼
┌─────────────────────────────────────────────┐
│  GitHub Actions deploy.yml                  │
│                                             │
│  1. Settings guard (check vars)             │
│  2. SSH setup (key + fingerprint)           │
│  3. rsync exclude list                      │
│  4. Backup current staging (keep 5)         │
│  5. rsync upload to cPanel                  │
│  6. Version marker (version.txt)            │
│  7. Health check: entry file exists         │
│  8. Health check: https://staging.apply.surelm.com/ → 200
│  9. Rollback if any failure                 │
│ 10. Email alert if failure                  │
└─────────────────────────────────────────────┘
       │
       │ success
       ▼
┌──────────────────┐
│  cPanel staging  │  ← Site live at staging.apply.surelm.com
│  folder          │
└──────────────────┘
       │
       │ lead approves production
       ▼
┌──────────────────┐
│  PR: staging →   │  ← Lead approves
│  main            │
└──────┬───────────┘
       │ merge
       ▼
┌──────────────────┐
│  main branch     │  ← Production deploy (future)
└──────────────────┘
```

---

## 5. Branching Strategy (Detailed Flowchart)

### 5.1 The Three-Branch Model

```
                    ┌─────────────────────────────────────────┐
                    │              main                       │
                    │         (Production-Ready)              │
                    │                                         │
                    │  • Protected: PR + lead review required │
                    │  • Never pushed directly                │
                    │  • Only merges from staging             │
                    └──────────────────┬──────────────────────┘
                                       │
                                       │  PR approved by lead
                                       │  (staging → main)
                                       │
                                       ▼
                    ┌─────────────────────────────────────────┐
                    │            staging                      │
                    │         (QA / UAT Testing)              │
                    │                                         │
                    │  • Deploys to cPanel staging folder     │
                    │  • Health check: staging.apply.surelm.com│
                    │  • PR from development, lead approval       │
                    └──────────────────┬──────────────────────┘
                                       │
                                       │  PR approved by lead
                                       │  (development → staging)
                                       │
                                       ▼
                    ┌─────────────────────────────────────────┐
                    │            development                      │
                    │     (Developer Integration)             │
                    │                                         │
                    │  • Feature branches merge here          │
                    │  • Build/test only (no deploy)          │
                    │  • PRs from feature branches, lead reviews     │
                    └──────────────────┬──────────────────────┘
                                       │
                                       │  Feature PRs
                                       │
                                       ▼
                    ┌─────────────────────────────────────────┐
                    │  feature/login-form                     │
                    │  feature/contact-api                    │
                    │  feature/css-update                     │
                    │  ... (individual developer branches)    │
                    └─────────────────────────────────────────┘
```

### 5.2 Developer Daily Workflow (Flowchart)

```
┌─────────────────┐
│ Start work day  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ git checkout     │
│ development          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ git pull         │
│ (get latest)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ git checkout -b  │
│ feature/xyz      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Write code       │
│ Test locally     │
│ php -l file.php  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ git add + commit │
│ git push origin  │
│ feature/xyz      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Open GitHub PR:  │
│ feature/xyz →    │
│ development          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Lead reviews PR  │
│ (approve/reject) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐    Yes   ┌──────────────┐
│ Merged to        │────────►│ Push to       │
│ development?         │         │ development       │
└────────┬─────────┘         │ (build/test)  │
         │ No                └──────────────┘
         ▼
┌─────────────────┐
│ Fix issues       │
│ Push again       │
└─────────────────┘
```

### 5.3 Staging Deployment Flowchart

```
┌─────────────────────┐
│ development is ready    │
│ for staging         │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ Lead opens PR:      │
│ development → staging   │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐    Yes   ┌──────────────────┐
│ PR checks pass?     │────────►│ Lead approves    │
│ (PHP lint, etc.)    │         │ and merges PR    │
└────────┬────────────┘         └────────┬─────────┘
         │ No                           │
         ▼                              ▼
┌─────────────────────┐         ┌──────────────────┐
│ Fix issues          │         │ Push to staging  │
│ Push again          │         │ triggers deploy  │
└─────────────────────┘         └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ GitHub Actions   │
                                │ deploy.yml runs  │
                                └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Step 1: Backup   │
                                │ current staging  │
                                └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Step 2: Rsync    │
                                │ upload files     │
                                └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Step 3: Health   │
                                │ check URL        │
                                │ (staging.apply.) │
                                └────────┬─────────┘
                                         │
                          ┌──────────────┴──────────────┐
                          │                             │
                          ▼                             ▼
                   ┌──────────────┐            ┌──────────────┐
                   │  HTTP 200 ✓  │            │  Fail / 404  │
                   │  Deploy OK   │            │  Deploy FAIL │
                   └──────────────┘            └──────┬───────┘
                                                      │
                                                      ▼
                                               ┌──────────────┐
                                               │ Auto-Rollback│
                                               │ + Email Alert│
                                               └──────────────┘
```

### 5.4 Production Deployment Flowchart (Future)

```
┌─────────────────────┐
│ staging is verified │
│ (browser test OK)   │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ Lead opens PR:      │
│ staging → main      │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐    Yes   ┌──────────────────┐
│ PR checks pass?     │────────►│ Lead approves    │
│ + manual QA sign-off│         │ and merges PR    │
└────────┬────────────┘         └────────┬─────────┘
         │ No                           │
         ▼                              ▼
┌─────────────────────┐         ┌──────────────────┐
│ Fix and retry       │         │ Push to main     │
│                     │         │ triggers deploy  │
└─────────────────────┘         │ to PRODUCTION    │
                                │ (live folder)    │
                                └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Same 5-layer     │
                                │ protection       │
                                └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Live site updated │
                                │ with new version  │
                                └──────────────────┘
```

---

## 6. Workflow Changes (Technical Details)

### 6.1 New `deploy.yml` Trigger Logic

```yaml
name: Deploy

on:
  push:
    branches: [development, staging, main]   # Only these 3 branches trigger deploy
  pull_request:
    branches: [development, staging, main]   # PRs run build-test only
  workflow_dispatch:                     # Manual trigger
```

**What happens per branch:**

| Event | Branch | `build-test` job | `deploy` job |
|---|---|---|---|
| `push` | `development` | ✅ Runs (PHP lint) | ❌ Skipped (no deploy) |
| `push` | `staging` | ✅ Runs | ✅ Runs (deploy to staging folder) |
| `push` | `main` | ✅ Runs | ✅ Runs (deploy to production folder) |
| `pull_request` | any | ✅ Runs | ❌ Skipped (no deploy until merged) |

> **Note:** `feature/*` is a pattern meaning "any branch starting with `feature/`". It is not an actual branch name. It lets GitHub apply the same protection rules to all feature branches automatically.

### 6.1b Branch Protection & Security (Lead Requirement — All Branches)

**Hacker mindset:** Every unprotected branch is a potential entry point. If one branch lacks approval requirements, someone could push malicious code that later gets merged into staging or production.

**Required GitHub Branch Protection Rules (ALL branches):**

| Branch | Require PR | Require Approval | Direct Push | Dismiss Stale Review |
|---|---|---|---|---|
| `main` | ✅ | ✅ (Lead) | ❌ Not allowed | ✅ |
| `staging` | ✅ | ✅ (Lead) | ❌ Not allowed | ✅ |
| `development` | ✅ | ✅ (Lead or senior) | ❌ Not allowed | ✅ |
| `feature/*` (pattern) | ✅ | ✅ (Any reviewer) | ❌ Not allowed | ❌ |

**Why this matters:**
- Without protection on `development`, a compromised account could push bad code that flows to staging
- Without protection on feature branches, unauthorized changes could slip in undetected
- `feature/*` is a wildcard pattern — one rule protects all current and future feature branches
- Branch protection is GitHub's first line of defense

### 6.2 `SITE_URL` Health Check Activation

**Current state:** `SITE_URL` variable is empty → health check step skipped

**New state:** Set GitHub Variable:
```
SITE_URL = https://staging.apply.surelm.com/
```

**Effect:** The Layer 4 "site responds" step now runs:
```yaml
- name: "Layer 4: health check - site responds"
  if: ${{ vars.SITE_URL != '' }}
  run: |
    curl -fsS --retry 3 --retry-delay 5 --max-time 20 \
      -o /dev/null -w "HTTP %{http_code}\n" "$SITE_URL"
```

This verifies the staging application is alive (HTTP 200 heartbeat) after upload. Note: this is a heartbeat check for the application, not a full end-to-end validation of the whole site. Deeper health checks (form submission, email delivery) are planned as future improvements.

### 6.3 Failure Alert Email

**New step** added at the end of `deploy.yml` (runs only when `failure()`):
```yaml
- name: Send deploy failure alert
  if: failure()
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: ${{ secrets.SMTP_HOST }}
    server_port: ${{ secrets.SMTP_PORT }}
    username: ${{ secrets.SMTP_USER }}
    password: ${{ secrets.SMTP_PASS }}
    subject: "SureLM Deploy Failed — ${{ github.repository }} — Run ${{ github.run_id }}"
    to: ${{ secrets.ALERT_EMAIL_TO }}
    from: ${{ secrets.ALERT_EMAIL_FROM }}
    body: |
      Deploy failed on branch ${{ github.ref_name }}
      Commit: ${{ github.sha }}
      Run: ${{ github.run_id }}
      Workflow: ${{ github.workflow }}
      Check: ${{ github.run_url }}
```

**Required GitHub Secrets (never committed to code):**
| Secret Name | Purpose |
|---|---|
| `SMTP_HOST` | Company mail server host |
| `SMTP_PORT` | Company mail server port (e.g., 587) |
| `SMTP_USER` | Company email username |
| `SMTP_PASS` | Company email app password |
| `ALERT_EMAIL_FROM` | Sender email address |
| `ALERT_EMAIL_TO` | Recipient (tech lead email) |

---

## 7. Protection Layers (Maintained + Enhanced)

| Layer | Purpose | Before | After |
|---|---|---|---|
| **Layer 1** | Git history (commit = source of truth) | ✅ | ✅ |
| **Layer 2** | Backup before upload (keep newest 5) | ✅ | ✅ |
| **Layer 3** | rsync exclude list (skip `.git/`, `.env`, etc.) | ✅ | ✅ |
| **Layer 4** | Upload + health check + auto-rollback | ⚠️ Partial (URL check skipped) | ✅ Full (URL check active) |
| **Layer 5** | Failure alert | ❌ Missing | ✅ **New: email alert** |

### Layer 4 Detail (Health Checks)

```
┌─────────────────────────────────────────────────────────┐
│ Layer 4: Upload + Verify + Rollback                     │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Step A: Entry file check                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │ ssh test -f /path/to/staging-surelm/quokka.php  │    │
│  │ ✅ Confirms files landed on server               │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  Step B: Site responds check (NEW - will run now)       │
│  ┌─────────────────────────────────────────────────┐    │
│  │ curl https://staging.apply.surelm.com/          │    │
│  │ ✅ Confirms site loads in browser (HTTP 200)    │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  If either fails:                                       │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Rollback from backup-<run-id>                   │    │
│  │ + Send failure email                            │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Problems We Faced & How We Solved Them

### Problem 1: Build step crashed without `package.json`

**What happened?**
- `npm run build --if-present` failed with ENOENT because `surelm-form` has no `package.json`.
- `--if-present` only skips a missing *script*, not a missing package file.

**Why did it happen?**
- Workflow was copied from `demo-public` (a Node project).
- `surelm-form` is a static/PHP project with no npm setup.

**What we tried?**
- Added `if: hashFiles('package.json') != ''` to Build and Test steps.

**What finally worked?**
- Steps now skip cleanly instead of crashing. If a `package.json` is added later, they auto-enable.

**What should someone do if this happens again?**
- Guard npm steps with `hashFiles('package.json') != ''`.

---

### Problem 2: Deploy failed at "site responds" health check (404)

**What happened?**
- Upload succeeded, but `curl -fsS "$SITE_URL"` returned 404.
- `SITE_URL` pointed to `surelm.com/staging-surelm/`, which does not serve this account's docroot.

**Why did it happen?**
- We assumed `surelm.com` was served from this HostGator account.
- It is not — `surelm.com/` serves a separate marketing site hosted elsewhere.

**What we tried?**
- Probed URLs:
  - `https://surelm.com/` → 200 (but wrong site)
  - `https://surelm.com/staging-surelm/` → 404
  - `https://esaadhan.com/About.htm` → 200 (proves esaadhan.com serves our `public_html/`)

**What finally worked?**
- Deleted `SITE_URL` so health check skips → deploy green.
- Now with new staging subdomain `staging.apply.surelm.com`, we'll set `SITE_URL` again.

**What should someone do if this happens again?**
- Verify which domain serves this account's docroot before setting `SITE_URL`.
- If unsure, leave `SITE_URL` empty and rely on entry-file check + manual browser test.

---

### Problem 3: rsync `--delete` risk on production folder

**What happened?**
- `rsync --delete` removes files in the target that are not in the repo.
- `public_html/surelm.com/` contains leftover folders (`saksham/`, `soham/Adam.pdf`) that are not in the repo.

**Why did it happen?**
- Production target was not confirmed; `--delete` would erase those leftovers.

**What we tried?**
- Deployed to staging only (`staging-surelm/`), where there are no important pre-existing files.

**What finally worked?**
- Staging deploy safe because staging folder was empty/created by pipeline.

**What should someone do if this happens again?**
- Confirm the production folder and whether `--delete` is safe there.
- Consider removing `--delete` or excluding specific paths before first production deploy.

---

### Problem 4: No visibility when deploys fail

**What happened?**
- Deploy failed silently; we only found out by checking GitHub manually.

**Why did it happen?**
- No alerting step in the workflow.

**What we tried?**
- Monitored GitHub Actions run history manually.

**What finally worked?**
- Adding failure email alert step (proposed in this document).

**What should someone do if this happens again?**
- Use the `if: failure()` email step with company SMTP credentials in GitHub Secrets.

---

## 9. What Did We Learn?

### Technical Learnings
- `npm run build --if-present` fails without `package.json`; guard npm steps with `hashFiles('package.json')`.
- rsync `--delete` is destructive on folders with pre-existing files; use only on isolated targets.
- Passphrase-protected SSH keys hang CI; use no-passphrase keys for automation.
- `SSH_KNOWN_HOSTS` must match server's actual host keys or SSH login fails.

### Product Learnings
- The SureLM form app has no build step; it's pure static + PHP.
- Test email to `contact@surelm.com` proves PHP execution + mail delivery + upload handling.

### Process Learnings
- Validate YAML before pushing.
- Check run results via GitHub API.
- Document variable names before asking someone to set them.
- Staging-first deployment requires explicit lead sign-off before touching production.

### Things We Misunderstood
- Initially believed `surelm.com` was hosted on this HostGator account — it is not.
- Initially thought demo repos could deploy to the server — they are frozen portfolio artifacts.

### Things That Surprised Us
- `https://esaadhan.com/About.htm` returned 200, proving esaadhan.com serves this account's root even though `surelm.com` is the brand domain.

### What Would We Do Differently?
- Confirm the live hosting location of `surelm.com` before designing the production target.
- Create the staging subdomain before the first deploy so the health check can validate a real URL.

---

## 10. Current Limitations

- No automated end-to-end browser test of the form submission.
- Production folder for `surelm.com` not yet confirmed.
- `rsync --delete` on production risky until folder is confirmed clean.
- SMTP credentials not yet provided/added as GitHub Secrets.
- Staging subdomain `staging.apply.surelm.com` not yet configured in cPanel.

---

## 11. What We Can Build on Top of This

### Immediate Improvements
- Configure `staging.apply.surelm.com` in cPanel.
- Set `SITE_URL` GitHub Variable.
- Add SMTP secrets for failure alerts.
- Enable GitHub branch protection on **all branches** (`main`, `staging`, `development`, `feature/*` pattern).

### Future Possibilities
- Deeper health check beyond HTTP 200 heartbeat (test form submission, email delivery).
- Playwright/Cypress test that fills the form headlessly.
- Slack notification (in addition to email).
- Auto-promote from staging to main after manual QA sign-off.
- Reuse this 3-branch workflow pattern for other SureLM repos.

### Future Possibilities
- Playwright/Cypress test that fills the form headlessly.
- Slack notification (in addition to email).
- Auto-promote from staging to main after manual QA sign-off.
- Reuse this 3-branch workflow pattern for other SureLM repos.

---

## 12. How to Reproduce / Run It

### Prerequisites
- Write access to `sakshamist/surelm-form`
- cPanel/SSH access to HostGator (`esaad88a` on `sh020.hostgator.in`)

### Required Secrets (GitHub Settings → Secrets and variables → Actions)
| Secret | Purpose |
|---|---|
| `SSH_PRIVATE_KEY` | Server SSH key (no passphrase) |
| `SSH_HOST` | `sh020.hostgator.in` |
| `SSH_PORT` | `22` |
| `SSH_USER` | `esaad88a` |
| `SSH_KNOWN_HOSTS` | Pinned host fingerprints |
| `SMTP_HOST` | Company mail server host (for alerts) |
| `SMTP_PORT` | Company mail server port |
| `SMTP_USER` | Company email username |
| `SMTP_PASS` | Company email app password |
| `ALERT_EMAIL_FROM` | Sender email |
| `ALERT_EMAIL_TO` | Recipient email |

### Required Variables
| Variable | Value |
|---|---|
| `APP_NAME` | `surelm-form` |
| `REMOTE_DIR` | `/home1/esaad88a/public_html/staging-surelm/` |
| `BACKUP_DIR` | `/home1/esaad88a/backups/surelm-form` |
| `SITE_URL` | `https://staging.apply.surelm.com/` |

### Steps to Run
1. Create `development` and `staging` branches from `main`
2. Update `.github/workflows/deploy.yml` with new triggers + alert step
3. Add `SITE_URL` variable in GitHub
4. Add SMTP secrets in GitHub
5. Enable branch protection on `main` and `staging`
6. Push a trivial change to `staging` to test deploy
7. Browser-test `https://staging.apply.surelm.com/`
8. Lead sign-off → proceed to production planning

---

## 13. Maintenance & Ownership

| Field | Value |
|---|---|
| Owner | sakshamist (Lead); Techvenom18 (Day-to-day) |
| Repository | https://github.com/sakshamist/surelm-form |
| Production / Deployment | Pending lead sign-off |
| Monitoring | GitHub Actions run history |
| Logs | GitHub Actions job logs; HostGator SSH logs |
| Important dependencies | GitHub Secrets/Vars, HostGator SSH/rsync/PHP, Company SMTP |
| Common failure points | Wrong `SITE_URL` → 404 → rollback; missing secrets → guard abort; `rsync --delete` on wrong folder → data loss |

---

## 14. Quick Reference

| Item | Details |
|---|---|
| Project | SureLM Form Site CI/CD (Jenkins → GitHub Actions) |
| Owner | sakshamist (Lead); Techvenom18 (Implementer) |
| Status | Staging complete; proposal for branching + alerts pending |
| Repository | https://github.com/sakshamist/surelm-form |
| Main technologies | GitHub Actions, rsync, SSH, PHP, cPanel/HostGator |
| Main purpose | Automated, staging-first, rollback-safe, alert-enabled deployment |
| Current limitation | No branch isolation, no staging URL active, no email alerts |
| Next step | Lead reviews this doc → approve branching + alerts + staging URL |

---

## 15. If You Only Remember 5 Things

1. **Three-branch model:** `development` (features) → `staging` (QA/deploy) → `main` (production), each gated by PR + lead review.
2. **Staging URL:** Set `SITE_URL = https://staging.apply.surelm.com/` so the health check actually runs.
3. **Rollback:** Use `git revert` (or `rollback` branch if lead prefers) to quickly restore a known-good version.
4. **Failure alerts:** Add SMTP secrets + email step so lead gets notified when deploy fails.
5. **Never push directly to `main`:** All changes go through PRs; production stays protected.

---

**Please review this document and confirm if the approach is correct before we proceed with implementation.**

---

## 16. Progress Update — December 30, 2026

### What We Done Today

Today we started building the new pipeline in `demo-public` first (to practice safely before touching the company repo). Here's what we accomplished:

**1. Created all required branches on GitHub**
We created three new branches — `development`, `staging`, and `rollback` — alongside the existing `main`. This gives us a clear flow: features go into `development`, QA happens on `staging`, and only approved code reaches `main` for production. The `rollback` branch is kept as a backup copy of the last working version, so if something breaks, we can quickly restore it.

**2. Turned on branch protection**
We locked down every important branch (`main`, `staging`, `development`) so nobody can push changes directly. Every change must go through a Pull Request (PR) and get at least one approval before merging. This stops accidental or unauthorized code from sneaking in — exactly the "hacker mindset" your lead talked about.

**3. Updated `deploy.yml` with new triggers**
The deployment workflow now watches all three branches:
- Push to `development` → runs build and test only (no deploy)
- Push to `staging` → runs build, test, AND deploys to the staging server
- Push to `main` → runs build, test, AND deploys to production (future)

**4. Added failure alert emails**
If a deployment fails, GitHub Actions will now send an email alert automatically using your company's SMTP mail server. The lead gets notified immediately instead of finding out later.

**5. Added CodeQL security scanning**
We added a GitHub CodeQL workflow that automatically scans our code for security vulnerabilities and suspicious patterns on every push and pull request. This is like having an automated security guard watching every code change.

**6. Added custom security scan step**
On top of CodeQL, we added our own scan step inside the deploy workflow. It checks for dangerous PHP functions (like `eval`, `base64_decode`, `exec`) that are commonly used in malicious webshell attacks. If anything suspicious is found, the deploy stops immediately.

### What's Still Pending

| Task | What's Needed |
|---|---|
| Add SMTP secrets | Waiting for your lead to provide SMTP host, port, and recipient email |
| Set `SITE_URL` variable | Confirm `staging.apply.surelm.com` is configured in cPanel |
| Test staging deploy | Push to `staging` branch after secrets are added |
| Clean up old branches | Delete `feature/add-codeql-scanning`, `feature/fix-codeql-php`, `Test-branch` |
| Sync `main` and `development` | Merge CodeQL fix into `development` branch |

### Next Steps
1. Get SMTP details from lead → add them to GitHub Secrets
2. Confirm staging URL is live in cPanel → set `SITE_URL` variable
3. Test the full pipeline by pushing a small change to `staging`
4. Once everything works, apply the same changes to `surelm-form` (company repo)
