---
title: Updates
description: Update Atrium safely – with Docker Compose or Dokploy, recompiling the modules, pinned images, rollback and shutdown.
order: 24
section: Operations
source: docs/deployment.md
---

An Atrium update consists of a new application image. Database migrations run automatically at startup, and installed modules are recompiled when needed. This page describes the process and what to watch out for.

## Before every update

1. **Create a backup** – a backup from the interface or an immediate run of the backup service (`docker compose run --rm db-backup run`). See [Backup and restore](/en/docs/backup-restore).
2. **Read the changes** – release notes or commits in the [repository](https://github.com/KalypzoSolutions/kalypzo-atrium).
3. **Pick the time** – not during bulk operations (e.g. sending mail to many recipients) or a restore. Background jobs don't react to shutdown yet.

> **Important:** Migrations are not automatically reversible. A rollback means: start the image of the previous version **and** restore the database from the backup. The commands are listed under [Installation – Restore](/en/docs/installation#restore).

## With Docker Compose

```bash
git pull
docker compose build app
docker compose up -d app     # migrations run at startup
docker compose ps            # app should be "healthy" again
```

At startup Atrium first applies the core migrations, then synchronizes the modules and applies the migrations of already enabled modules. A database lock (advisory lock) ensures every migration runs exactly once – even if two starts overlap.

## With Dokploy

Dokploy deploys automatically on every push to the selected branch (autodeploy), or on demand with **Deploy**. The procedure is the same: back up first ([Backups on Dokploy](/en/docs/dokploy#backups-on-dokploy)), then check in the `app` log that migrations and startup completed.

> **Tip:** If you only want to deploy after a green CI run, allow pushes to the deploy branch only through protected pull requests, or trigger Dokploy via webhook from the CI.

## Installed modules and core versions

Modules you installed under **Administration → Modules** are compiled individually and live in the data volume (`/data/atrium/bundles`). The app itself is never rebuilt; it always runs from the image.

Each compiled module belongs to a specific core interface (core and Svelte version, shared building blocks). If it changes with a new image, the following happens:

1. The app starts right away with all modules that still fit.
2. The affected modules show **“Being prepared for the new version”**; their pages and API endpoints respond with `503` in the meantime. Their data stays untouched.
3. The supervisor recompiles them from the stored source (a few seconds per module) and restarts the app briefly once.

While modules are being recompiled, **[maintenance mode](/en/docs/maintenance) is on automatically**: only accounts with the `core.maintenance.access` permission (e.g. administrators) can sign in and work, everyone else sees a maintenance page. The health check stays available. Once all modules are ready, maintenance mode ends by itself.

If compiling fails, the module appears under **Not loaded** as **Broken** with the reason, e.g. “Package “x” is missing – update the module”. The other modules keep running. The fix is usually an update of the module.

Existing installations with older build generations (`/data/atrium/gen`) are taken over once by the supervisor on the first start with the new image and deleted afterwards – you don't have to do anything.

You update modules themselves independently of the core via **Modules → Check for updates** (see [Managing modules](/en/docs/module-management#updating)). If a module no longer matches the new core version, the installation preview says so.

## Pinned images

All images are pinned with a **fixed version and digest** (`name:tag@sha256:…`), for example `oven/bun:1.4.4-slim` (app), `postgres:17.11-alpine3.24` and `nginx:1.30.6-alpine3.24`. A deploy therefore never changes a base version unnoticed.

- Bump **tag and digest together** when updating.
- When updating PostgreSQL, change the `db` service and `deploy/backup/Dockerfile` together so that `pg_dump` matches the server version.
- A PostgreSQL **major upgrade** (e.g. 17 → 18) requires a dump and restore or `pg_upgrade` – swapping the image is not enough.
- The repository keeps dependencies current with Dependabot (Bun, Docker, GitHub Actions; weekly).

## Shutting down

```bash
docker compose stop
```

Compose sends SIGTERM and waits a fixed time per service (`stop_grace_period`) before stopping the process:

| Service | Grace period |
|---|---|
| `app` | 30 s (45 s in the Dokploy stacks) |
| `db`, `db-backup` | 60 s |

The HTTP server closes in an orderly way. Background jobs, Chromium (PDF) and the database pool in the app do **not** react to shutdown yet, though – a running job may be interrupted. An interrupted job counts as finished after 10 minutes without a heartbeat and runs again on a later tick.

## Only one instance

Atrium is designed for **one** app instance. Rate limiters, the sign-in lock and live editing work in process memory. Don't start a second instance in parallel – not even for a "rolling update".

## Checks after the update

- [ ] `docker compose ps` or Dokploy shows `app` as "healthy"
- [ ] `GET /api/v1/health` returns `200`
- [ ] Signing in works; under **Administration → Modules** all modules are enabled and none is "Broken"
- [ ] Test email and storage test under **Settings** succeed

## Next steps

- If something doesn't start: [Troubleshooting](/en/docs/troubleshooting)
- Backups and rollback: [Backup and restore](/en/docs/backup-restore)
