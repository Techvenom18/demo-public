# demo-public — CI/CD Pipeline Documentation

> **What this repo is:** a small React (Vite) demo app used as a **test ground for building the company's CI/CD pipeline** — the pipeline that will automatically take code from GitHub and deploy it to the BigRock cPanel hosting server, so employees stop uploading files by hand.
>
> This is the **public** repo of a pair (`demo-public` + `demo-private`). The private one mirrors the same pipeline for private company repos.

---

## Table of contents

1. [Why this repo exists](#1-why-this-repo-exists)
2. [Tech stack](#2-tech-stack)
3. [Repo structure — every file explained](#3-repo-structure--every-file-explained)
4. [The demo app](#4-the-demo-app)
5. [Pipeline #1 — Jenkins (Jenkinsfile)](#5-pipeline-1--jenkins-jenkinsfile)
6. [Pipeline #2 — GitHub Actions (workflows)](#6-pipeline-2--github-actions-workflows)
7. [The 5 protection layers](#7-the-5-protection-layers)
8. [Timeline — what we did, in order](#8-timeline--what-we-did-in-order)
9. [What we faced (problems & decisions)](#9-what-we-faced-problems--decisions)
10. [What we achieved](#10-what-we-achieved)
11. [Current state & what is left](#11-current-state--what-is-left)
12. [Branch & PR workflow](#12-branch--pr-workflow)
13. [Docs guide — which document to read when](#13-docs-guide)
14. [Run the app locally](#14-run-the-app-locally)

---

## 1. Why this repo exists

**The company problem:** employees push code, then **manually upload it to cPanel** through the File Manager. That wastes a lot of time and effort.

**The goal:** push code to GitHub → automatic build → automatic deploy to cPanel. One pipeline, usable by every employee, for **public and private repos**.

**Why a demo repo first:** we cannot experiment on live company sites. So `demo-public` (this repo) and `demo-private` were created as safe sandboxes to:

- build and test the pipeline before touching any real site
- prove the same pipeline works for a **public** repo (no auth to clone) and a **private** repo (token/deploy-key auth)
- write the documentation the team will follow

**Target flow:**

```
Developer push / merge to main
        ↓
GitHub webhook (or poll) → CI server (Jenkins or GitHub Actions)
        ↓
Checkout → Build → Test
        ↓
Deploy: rsync over SSH → BigRock cPanel public_html
        ↓
Health check → (rollback automatically if anything failed)
```

---

## 2. Tech stack

| Area | Tool |
|---|---|
| App | React 19 + Vite 8, ESLint |
| CI/CD (original) | **Jenkins** — `Jenkinsfile` (multi-language, 4 stages, 5 layers) |
| CI/CD (current port) | **GitHub Actions** — 3 workflow files |
| Deploy method | **Method : rsync over SSH** (not the cPanel API) |
| Hosting target | BigRock cPanel (PHP-first shared hosting) |
| Transfer/excludes | `rsync -az --delete` + `.rsync-exclude` |
| Safety | backups (keep 5), health checks, auto-rollback, main-only deploys, concurrency lock |

---

## 3. Repo structure — every file explained

```
demo-public/
├── README.md                      ← this file
├── Jenkinsfile                    ← Pipeline #1: full multi-language Jenkins pipeline (Jenkins → cPanel)
├── package.json                   ← app + scripts (dev / build / lint / preview)
├── index.html, vite.config.js     ← Vite entry & config
├── eslint.config.js               ← lint rules
├── .gitignore                     ← ignores node_modules, dist, logs, editor files
│
├── .github/workflows/
│   ├── ci.yml                     ← simple CI: checkout → npm ci → build → test (no deploy)
│   ├── deploy.yml                 ← Pipeline #2: full GitHub Actions port (build-test job ACTIVE,
│   │                                 deploy job written but waiting for SSH secrets)
│   └── test-connection.yml        ← 7-step diagnostic: can a GitHub runner reach BigRock over
│                                     SSH, log in with the key, and use rsync? DEPLOYS NOTHING
│
├── docs/
│   ├── CICD-PIPELINE-EXPLAINED.md     ← deep dive: 4 stages, 5 layers, backup rotation,
│   │                                    rsync excludes, rollback, diagrams (~740 lines)
│   ├── GITHUB-ACTIONS-STUDY-GUIDE.md  ← beginner → pro study guide: YAML, events, jobs,
│   │                                    secrets, concurrency, security, 10 exercises
│   ├── Workflow-Explanation.md        ← THE PLAN: Method A vs B, staged rollout,
│   │                                    secrets/variables names, open questions
│   └── PROGRESS-UPDATE-2026-10-27.md  ← progress report: what was built, decisions, next steps
│
├── src/                           ← React app source (App.jsx, CSS, assets)
├── public/                        ← static files copied as-is (favicon, icons,
│   └── rollback-test.txt          ←   test marker file used during rollback tests)
└── dist/                          ← build output (gitignored locally, present here
                                     from a build; what actually gets uploaded)
```

---

## 4. The demo app

A standard Vite + React starter page (hero image, counter button, links) with a couple of small edits made for testing ("Documentation-query-fast", "Testing para"). Its real purpose is to give the pipeline something real to **build → test → upload → verify**:

- `npm run build` produces `dist/` → the deploy stage uploads `dist/`, not the source
- `index.html` inside `dist/` is the **health file** the pipeline checks after every deploy

---

## 5. Pipeline #1 — Jenkins (Jenkinsfile)

The original pipeline, written for the company's Jenkins server (the lead's first ask). It is **multi-language**: it detects the project type from the files in the repo.

**Detection order (first match wins):**

| If the repo contains… | Type | Build | Test | Deploy? |
|---|---|---|---|---|
| `composer.json` | `php` | `composer install` | `php -l` syntax check + PHPUnit (if present) | ✅ whole folder |
| `package.json` | `node` | `npm ci` + `npm run build` | `npm test --if-present` | ✅ `dist/` (static) or source + restart (server mode) |
| `CMakeLists.txt` / `Makefile` | `cpp` | cmake / make | ctest / make test | ❌ compiled & tested only, never uploaded |
| any `*.html` | `static` | none | none | ✅ uploaded as-is |

**Stages:** `Checkout → Build → Test → Deploy`

**Deploy stage highlights:**

- `when { branch 'main' }` — **only `main` deploys**, other branches just build/test
- `lock` — only **one deploy at a time** per app (concurrent pushes take turns)
- `milestone` — a newer build cancels an older one still waiting
- **Layer 2:** backup live folder before upload, keep newest 5
- **Layer 3:** writes `.rsync-exclude` (never uploads/deletes `.env`, `node_modules`, `.git`, `tests`…)
- **Layer 4:** `rsync -az --delete` upload → health check (`test -f` entry file) → **automatic rollback** from the backup if anything fails (inside the lock, build stays red)
- `version.txt` marker written into every deploy (know exactly which build is live)
- `post { always { cleanWs() } }` — workspace always cleaned

**Needs on Jenkins:** plugins NodeJS, SSH Agent, Lockable Resources; a NodeJS tool named `node20`; a credential with ID `cpanel-ssh-key`; a **Multibranch Pipeline** job. Server values (`HOST`, `DEPLOY_USER`, `SSH_PORT`) are still placeholders (`fakecpanel`, `deploy`, `2222`) — the real BigRock details are an open question.

**Trigger:** currently `pollSCM` (practice setup). On the company Jenkins it switches to `githubPush()` (webhook).

---

## 6. Pipeline #2 — GitHub Actions (workflows)

Because the runners' IPs change and the team also wanted a zero-maintenance option, the Jenkins pipeline was **ported to GitHub Actions** ("Method B: SSH + rsync"). Three files:

### `ci.yml` — simple CI (active on `main`)
- Runs on **every push to any branch** + manual button
- checkout → Node 20 (npm cache) → `npm ci` → `npm run build` → `npm test` → show `dist/`
- **No deploy.** This was Step 1 of the port. *(Plan says it gets removed once `deploy.yml` fully takes over — see "current state".)*

### `deploy.yml` — the full port (2 jobs = 3 stages)

| Job | Status | Does |
|---|---|---|
| `build-test` | ✅ **ACTIVE** | checkout → node → `npm ci` → build → test → **detect step** (Layer 3 guard: refuses to continue if there is no `dist/index.html`, `index.html` or `index.php` — an empty upload + `--delete` would wipe the site) |
| `deploy` | ✍️ **written, not yet runnable** | config guard → SSH key setup from secrets → exclude list → `version.txt` → Layer 2 backup (keep 5) → rsync upload → Layer 4 health checks (file + optional `curl SITE_URL`) → Layer 4 rollback `if: failure()` → Layer 5 alert → key cleanup |

**Triggers:** push to `main` → build+test (and deploy, once enabled); **PR toward `main` → build+test and deploys**;
**Guards:** `if: github.event_name == 'push' && github.ref == 'refs/heads/main'`; `needs: build-test` (broken tests skip deploy); `permissions: contents: read` (least privilege); `concurrency: deploy-<app>` with `cancel-in-progress: false` (a running deploy is never cancelled halfway); 15/20-min timeouts; a **config guard** that fails fast with a helpful message while secrets are still placeholders (and rejects `PLACEHOLDER`/`CHANGEME` values).

**Secrets it will read (names only — values live in GitHub's secret store, never in files):**
`SSH_PRIVATE_KEY`, `SSH_HOST`, `SSH_PORT`, `SSH_USER`, `SSH_KNOWN_HOSTS`
**Variables:** `APP_NAME`, `REMOTE_DIR`, `BACKUP_DIR`, `SITE_URL`, `SERVER_ONLY`, `NODE_VERSION`
**Environment:** `demo` now → `production` later with required reviewers.

### `test-connection.yml` — the diagnostic (deploys nothing)
Answers one question: *can a GitHub runner reach BigRock over SSH, log in with our key, and use rsync there?* Seven steps:

0. Are the secrets configured? → 1. Load key + pinned fingerprint (never printed) → 2. **TCP to SSH port** (red = wrong port / firewall / BigRock IP restriction) → 3. TCP to cPanel port (informational) → 4. **SSH login** (red = key not installed / wrong user) → 5. **Is rsync installed?** (red = need lftp/SFTP fallback) → 6. Verdict summary + key cleanup.

The `workflow_dispatch` button only appears once the file exists on the **default branch** — a GitHub rule. A temporary `push: branches: [ci/github-actions]` trigger was added so it could be tested **before** the merge (that block is now removable).

---

## 7. The 5 protection layers

Both pipelines implement the same defense-in-depth (the heart of this project):

| Layer | Name | What it does |
|---|---|---|
| **1** | Git history | checkout — the base recovery path; any bad deploy can be reverted to a known commit |
| **2** | Backup before deploy | `cp -a live → backup-<run>` outside `public_html`, **keep newest 5** (rotation by timestamp) |
| **3** | Excludes + guard | `.rsync-exclude` (`.env`, `node_modules`, `tests`, `Jenkinsfile`… + `SERVER_ONLY` list) — never uploaded, and protected **from `--delete`**; detect step **refuses empty uploads** before any `--delete` can run |
| **4** | Health check + rollback | `test -f` entry file (+ `curl SITE_URL` retries) → on **any** failure, restore the backup automatically; the job stays red so humans investigate |
| **5** | Safety rules | only `main` deploys, PRs never deploy, one deploy at a time (concurrency, never cancel in progress), timeouts (no endless builds), config guard, failure alert |

**Backup rotation (Layer 2)** — on the server:
```
backup-110  backup-109  ... backup-106   → all backups, newest first
                                  delete from the 6th onward (tail -n +6)
```
**Rollback (Layer 4, sad path):** upload fails or health check fails → inside the lock: `rsync -a --delete backup-<run>/ live/` → live folder is exactly the pre-deploy state → build stays failed.

---

## 8. Timeline — what we did, in order

| Date (2026) | Commit / event | What happened |
|---|---|---|
| Oct 6 | `8af7c53` | Repo created with the default React+Vite code ("Testing public repo" purpose) |
| Oct 8 | `d7e13d5` | **`Jenkinsfile` added** — multi-language pipeline (php/node/cpp/static detection, 5 layers) |
| Oct 10 | `591119a`…`441cf47` | **Forced-deploy-failure tests** — broke deploys on purpose to prove Layer 4 rollback works, then restored; added `version.txt` marker to every deploy |
| Oct 12 | `3580251`, `a563147` | Second round of forced failure → rollback → restore testing |
| Oct 14–15 | **PR #1** (`Test-branch` → `main`) | **Branch-protection test:** commit "test: branch should not deploy" → proved a non-`main` branch builds but does **not** deploy; PR merged (8 minutes) |
| Oct 22 | `ce0aba8` | "Testing public repo" — general smoke test |
| Oct 24 | `b076952` | `docs/CICD-PIPELINE-EXPLAINED.md` (the deep-dive explainer) |
| Oct 25 | `1d5e0ed`, `349d98c` | `docs/GITHUB-ACTIONS-STUDY-GUIDE.md` + `.github/workflows/ci.yml` added (Step 1 of the Jenkins → Actions port) |
| Oct 27 | `488d822`, `a41ae2e` | **Big day:** `deploy.yml` (277 lines, all 5 layers) + `docs/Workflow-Explanation.md` (the plan) on branch `ci/github-actions`; then `test-connection.yml` |
| Oct 28 | `b92cbc7` | Temporary push trigger added so `test-connection.yml` could run **before** merging (the "Run workflow" button needs the file on `main`) |
| **Dec 17** | **PR #2 merged** (`196def1`) | `ci/github-actions` → `main`: all workflows + docs landed on `main`; branch deleted after merge |

---

## 9. What we faced (problems & decisions)

**Problems / tricky moments**

1. **Forced failures to trust the rollback** — before trusting the pipeline we deliberately broke deploys (Oct 10 & 12) and confirmed the backup was restored automatically each time.
2. **"Branch should not deploy"** — needed proof that feature branches and PRs never touch the server → PR #1 on `Test-branch` verified the `main`-only rule.
3. **GitHub's "Run workflow" button rule** — the manual button only appears if the workflow file exists on the **default branch**. We were testing on `ci/github-actions`, so we added a **temporary push trigger** to run it before the merge (documented in the file header, to be removed after merge).
4. **Jenkins → GitHub Actions port** — the Jenkinsfile had to be translated stage-by-stage into YAML; Jenkins idioms (`when { branch }`, `lock`, `milestone`, `sshagent`) map to `if:`, `concurrency:`, `needs:` and manual SSH setup.
5. **Methods** — chose **Method: (rsync over SSH)** over Method A (cPanel API + Git Version Control): it keeps the proven backup/health-check/rollback logic and doesn't require committing `dist/` to the repo.
6. **The big unknown: BigRock** — we do not yet know: exact SSH host/port/user, `REMOTE_DIR`/`BACKUP_DIR` paths, whether **`rsync` is installed**, and whether **BigRock restricts SSH by IP** (GitHub runner IPs change every run — this would break Method B). `test-connection.yml` was written precisely to answer these.
7. **Secrets discipline** — SSH keys **deliberately not configured yet** (stage 3 needs explicit approval). No secret values ever appear in files or logs — only their *names*. The deploy job fails fast with a helpful message while config is missing.
8. **Empty-upload danger** — `rsync --delete` combined with a wrong/empty source would wipe the live site → the **detect guard** aborts before any `--delete` if no entry file exists.
9. **Private vs public repo** — same pipeline both sides; the private repo needs `GITHUB_TOKEN` (or a deploy key), the public one needs no auth to clone.

**Decisions made**

1. Method: (SSH + rsync), not the cPanel API.
2. Secrets added only in stage 3, on explicit approval.
3. One unified `deploy.yml` replaces `ci.yml` at merge time (no duplicate builds).
4. `environment: demo` now; `production` later **with required reviewers**.
5. Concurrency = `deploy-<app>` with `cancel-in-progress: false` — a deploy in progress is never cancelled halfway.
6. Jenkins stays the "last known deployer" until GitHub Actions proves itself — nothing gets disabled prematurely.

---

## 10. What we achieved

✅ A **working multi-language Jenkinsfile** — auto-detects PHP / Node / C++ / static, 4 stages, all 5 protection layers, tested with real forced failures (rollback proven).
✅ A **full GitHub Actions port** — `ci.yml` active on `main`, `deploy.yml` written with every layer (backup, excludes, health check, rollback, safety), gated behind missing secrets so it cannot do damage.
✅ A **connection-test workflow** that turns "why doesn't SSH work?" into a 7-line PASS/FAIL verdict.
✅ **Branch discipline proven** — PR flow tested end-to-end: PR #1 (branch must not deploy), PR #2 (CI work merged to `main`); `main` is the only merge target and the only deploy source.
✅ **Four documentation files** (~1,500 lines): pipeline deep-dive, GitHub Actions study guide, implementation plan with staged rollout, progress report.
✅ **A repeatable pattern** for the company's real repos: copy `deploy.yml` + `Jenkinsfile`, set variables per repo (`APP_NAME`, `REMOTE_DIR`…), add secrets once — same 5 layers everywhere.
✅ Safe-by-design: PRs only build/test, secrets never in files, least-privilege `contents: read`, timeouts everywhere, workspace cleaned after every run.

---

## 11. Current state & what is left

**Working today**

- App builds and lints; `ci.yml` runs on every push (checkout → build → test).
- `deploy.yml` `build-test` job is active; `deploy` job is fully written but **guarded** (missing secrets → clear failure message, no upload possible).
- All workflows + docs are on `main` (PR #2 merged 2026-12-17).

**Deliberately done:-**

- [ ] BigRock SSH host / port / username → then add the 5 SSH secrets
- [ ] `REMOTE_DIR` + `BACKUP_DIR` absolute paths → variables
- [ ] Is `rsync` installed on the server? → run **Test connection** step 5
- [ ] Does BigRock restrict SSH by IP? → **Test connection** step 2 (the big unknown)
- [ ] Demo folder path + demo URL for verification (`SITE_URL` for the curl health check)
- [ ] Server-only files list (`uploads/`, config) → fills `SERVER_ONLY`
- [ ] Where failure alerts go (Slack/email — `echo` placeholder now)
- [ ] First real deploy **to a demo folder only**, then create `production` environment with required reviewers
- [ ] Port to company repos + disable old Jenkins jobs so nothing deploys twice
- [ ] Cleanup leftovers: old `ci.yml` (plan: removed once `deploy.yml` fully takes over), `origin/Test-branch` on GitHub

---

## 12. Branch & PR workflow

| Branch | Role |
|---|---|
| **`main`** | Only merge target. Only branch that **deploys**. Workflows live here. |
| `ci/github-actions` | Work branch for the Actions port (merged via PR #2 on Dec 17, remote deleted after merge) |
| `Test-branch` | One-off test: proved non-main branches do not deploy (PR #1, merged Oct 14) |
| `status` | Local scratch branch (never pushed) |

**Rules the pipeline enforces:**

- Push to **any** branch → build + test
- **PR toward `main`** → build + test only, **never deploy**
- **Push/merge to `main`** → build + test + **deploy** (once secrets exist)
- One deploy at a time; a running deploy is never cancelled

---

## 13. Docs guide

| I want to… | Read |
|---|---|
| Understand the whole pipeline with diagrams (stages, layers, backups, rollback) | `docs/CICD-PIPELINE-EXPLAINED.md` |
| Learn GitHub Actions from scratch (YAML, events, jobs, secrets, exercises) | `docs/GITHUB-ACTIONS-STUDY-GUIDE.md` |
| See the implementation plan: Method A vs B, rollout stages, secrets names, open questions | `docs/Workflow-Explanation.md` |
| Know what was accomplished on a given day + next steps | `docs/PROGRESS-UPDATE-2026-10-27.md` |
| Understand the Jenkins pipeline line by line | top comments of `Jenkinsfile` |
| Debug "can we even reach the server?" | header comments of `.github/workflows/test-connection.yml` |

---

## 14. Run the app locally

```bash
npm install        # install dependencies
npm run dev        # start dev server (hot reload)
npm run build      # production build → dist/
npm run lint       # ESLint check
npm run preview    # preview the production build
```

---

### The one-line summary

**This repo proves the company's auto-deploy pipeline end-to-end:** a push to `main` builds and tests the code and (once the BigRock SSH secrets are added) rsyncs it to cPanel with backup, health check, and automatic rollback — replacing manual File Manager uploads for every employee, on public and private repos alike.
