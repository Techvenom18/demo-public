# What `lock` Means — Explained with a Simple Example

> File: `docs/LOCK-EXPLAINED.md`
> Topic: the `lock(resource: ...)` step in the `Jenkinsfile` (Deploy stage)
> and its GitHub Actions twin: `concurrency:` + `cancel-in-progress: false`

---

## The one-line answer

**`lock` = only ONE deploy can touch the server at a time. If another deploy arrives, it WAITS in line until the first one finishes.**

---

## A simple example: the hotel lift

Imagine a hotel lift that fits **1 person's luggage**. If two guests try to load at the same time, the lift jams.

```
Without a rule:                     With a rule (the lift key):
Guest A ──┐                          Guest A takes the key ──→ goes up
Guest B ──┤ both enter at once       Guest B waits at the door
          ▼                               │
        JAM 😵                          Guest A finishes, returns key
                                        Guest B takes the key ──→ goes up ✅
```

A deploy lock works the same way: **the server is the lift, each build is a guest, the lock is the key.**

---

## The problem it solves (concrete story)

Two employees push code to `main` at almost the same time:

```
10:00:00   Employee A pushes fix-login
10:00:30   Employee B pushes fix-payment
```

Jenkins starts **two builds**. Both reach the Deploy stage together.

### ❌ WITHOUT lock — both uploads run at the same time

```
Time        Build A (fix-login)          Build B (fix-payment)
────────    ─────────────────────        ──────────────────────
10:01:00    backup live/ → backup-41
10:01:02                                 backup live/ → backup-42
                                         (copies A's half-done state!)
10:01:05    rsync upload A's files
10:01:07                                 rsync upload B's files
                                         (mixing A and B together)
10:01:09    rsync --delete                rsync --delete
                                         (each deleting the other's files)
10:01:12    health check FAILED?
```

**Result:** a site that is half A's code + half B's code, broken backups, a rollback that restores the *wrong* version.

This is called a **race condition** — two processes racing on the same folder.

### ✅ WITH lock — they take turns

```
Time        Build A                      Build B
────────    ─────────────────────        ──────────────────────
10:01:00    acquires lock 🔑
10:01:01    backup live/
10:01:05    rsync upload A's files
10:01:10    health check ✅
10:01:11    releases lock 🔑
10:01:11                                 acquires lock 🔑  (was waiting)
10:01:12                                 backup live/  (now A's version is live)
10:01:16                                 rsync upload B's files
10:01:21                                 health check ✅
10:01:22                                 releases lock 🔑
```

**Result:** clean, in-order deploys. B's backup contains A's *finished* deploy — so rollback always restores a complete, working version.

---

## How it looks in your code

### Jenkinsfile (Deploy stage)

```groovy
lock(resource: env.LOCK_NAME) {        // LOCK_NAME = "cpanel-demo"
    sshagent(['cpanel-ssh-key']) {
        // 1. backup the live folder
        // 2. rsync upload
        // 3. health check
        // 4. rollback if anything failed
    }
}
```

- The **whole** backup → upload → check → rollback block is inside the lock.
- While any build holds `cpanel-demo`, every other build shows
  **"Waiting for next available executor"** in the Jenkins log — that's the queue.
- Lock name is **per app**: `cpanel-demo` does **not** block `cpanel-demo-private`.
  Different apps can deploy at the same time; same app takes turns.

### GitHub Actions equivalent (`deploy.yml`)

```yaml
concurrency:
  group: deploy-${{ vars.APP_NAME || 'demo' }}   # same idea: one group per app
  cancel-in-progress: false                      # waiting build does NOT kill the running one
```

| Jenkins | GitHub Actions | Meaning |
|---|---|---|
| `lock(resource:)` | `concurrency.group` | name of the queue |
| (default: wait) | `cancel-in-progress: false` | a new push **waits**, never cancels a deploy that is already uploading |

> ⚠️ If `cancel-in-progress` were `true`, a second push would **kill** the first deploy halfway
> through `rsync --delete` — exactly the mixed-site disaster the lock prevents.

---

## Key points to remember

1. **Purpose:** prevent two deploys from writing to the same server folder at the same time.
2. **Scope:** one lock per app — same app queues, different apps run in parallel.
3. **Builds/tests still run in parallel** — only the *Deploy* stage waits in line.
4. **The lock covers rollback too** — a rollback never collides with another deploy.
5. **Rule of thumb:** any step that does `backup → upload --delete → verify` on a shared
   server must be inside a lock/concurrency group. Otherwise: race condition.

---

## One-sentence summary for your notes

> **`lock` turns concurrent deploys into a queue: one deploy at a time per app, so
> backup, upload and rollback always operate on a stable server — never two at once.**
