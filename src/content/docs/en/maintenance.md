---
title: Maintenance mode
description: Lock Atrium for maintenance – by hand or automatically during a core update. Only authorised accounts can sign in; everyone else sees a maintenance page.
order: 24.5
section: Operations
source: docs/deployment.md
---

<script>
	import DocShot from '$lib/components/docs/DocShot.svelte';
</script>

In **maintenance mode**, Atrium is only available to accounts with the `core.maintenance.access` permission. Everyone else sees a maintenance page – on public pages such as registration forms and in the REST API, too. This lets you check data, restore a backup or finish an update without anyone working in between.

Maintenance mode is on for one of two reasons:

| Trigger | When | Ends |
|---|---|---|
| **By hand** | you switch it on under **Administration → Settings → General** | when you switch it off again |
| **Automatically** | after a [core update](/en/docs/updates#installed-modules-and-core-versions), while installed modules are recompiled for the new version | by itself as soon as all modules are ready – usually in under a minute |

> **Note:** Maintenance mode is part of the core from the version with [PR #14](https://github.com/KalypzoSolutions/kalypzo-atrium/pull/14) onwards. Older versions do not show the card.

## Switching it on and off

1. Open **Administration → Settings → General** and scroll to the **Maintenance mode** card. Search (<kbd>Ctrl</kbd>+<kbd>K</kbd>) finds it under “maintenance”.
2. Tick **Maintenance mode on**.
3. Optional: enter a short text under **Note on the maintenance page**, e.g. “Expected to be back by 6 pm.” Without a text, a default text is shown.
4. Click **Save**. The mode applies immediately.

<DocShot name="32-maintenance-settings" lang="en" crop="460" />

This is what switching it on looks like – after saving, the notice bar appears at the top:

<DocShot name="32e-maintenance-toggle" lang="en" />

To end it, untick the box and save.

> **Important:** Only accounts that have the `core.maintenance.access` permission themselves (in addition to `core.settings.manage`) can switch maintenance mode. That way nobody can lock themselves out by accident. Without the permission, the card is read-only.

## Who can keep working

The `core.maintenance.access` permission (“Sign in during maintenance”) allows you to:

- **sign in** during maintenance – with password, two-factor code or QR code,
- use all pages and the **REST API** as usual,
- **switch** maintenance mode on and off.

The **Administrator** role has the permission automatically. Other roles get it under **Administration → Roles** (see [Accounts and roles](/en/docs/users-roles)). For API keys the **scope** counts: a key keeps working during maintenance only if it has the `core.maintenance.access` scope – even if its owner has the permission.

Authorised accounts see a bar at the top, so nobody forgets to switch the mode off again:

<DocShot name="32b-maintenance-banner" lang="en" caption="Notice bar for authorised accounts while maintenance mode is on. “Settings” leads straight to the maintenance mode card." />

## What everyone else sees

**Sign-in page:** it stays available and points out the maintenance mode. People without the permission can enter the correct password, but then get the message “Maintenance mode: only authorised accounts can sign in right now”. A wrong password stays “wrong credentials” – so the page does not reveal which accounts are authorised.

<DocShot name="32c-maintenance-login" lang="en" caption="The sign-in page in maintenance mode." />

**All other pages** – internal pages of people already signed in, public module pages (`/p/…`) and embedded pages (`/embed/…`) – show a standalone maintenance page: a large “Maintenance” message with animated gears and your note below it. If “reduce motion” is set in the operating system, the gears stand still. In the footer, “Sign-in for authorised accounts” leads to the sign-in page.

The page loads no modules and no external files and therefore also works during an update. People already signed in are not signed out and simply carry on once maintenance ends.

<DocShot name="32d-maintenance-page" lang="en" caption="The maintenance page (HTTP 503) with your note. After a core update the heading reads “Back in a moment” and the page reloads itself every 20 seconds until Atrium is ready again." />

## What happens technically

| Area | Behaviour in maintenance mode |
|---|---|
| Pages without permission | `503` with the maintenance page and `Retry-After` (300 s, 30 s during an update) |
| Navigation inside the app (`__data.json`) | `503` with a JSON message; reloading shows the maintenance page |
| REST API without permission or scope | `503` with error code `unavailable` and `Retry-After: 60`, public endpoints included |
| Signing in without permission | rejected with code `MAINTENANCE` (after the password check) |
| Always available | `/login`, “Forgot password”, “Reset password”, logo and icons, app assets |
| Health check `GET /api/v1/health` | **stays open** – Docker and the supervisor use it to check that the app is running |
| Existing sessions | are kept |

Atrium re-reads the state at most every 3 seconds per process. Saving in the interface takes effect immediately; if you change the setting through the REST API (`PUT /api/v1/settings` with `core.maintenance.enabled`), it applies within 3 seconds.

## A typical maintenance window

1. Switch maintenance mode on and enter a note with the expected end.
2. Create a [backup](/en/docs/backup-restore).
3. Do the work, e.g. clean up data, restore a backup or install an [update](/en/docs/updates).
4. Check with an authorised account that everything works.
5. Switch maintenance mode off.

## Next steps

- [Updates](/en/docs/updates): what happens automatically during a core update
- [Accounts and roles](/en/docs/users-roles): grant the `core.maintenance.access` permission
- [Troubleshooting](/en/docs/troubleshooting): when the maintenance page does not go away
