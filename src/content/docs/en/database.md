---
title: Database browser
description: View tables and rows right in the browser, edit fields like in DataGrip and run SQL – protected by re-authentication, a time limit and the audit log.
order: 14.5
section: Administration
source: docs/permissions.md
---

<script>
	import DocShot from '$lib/components/docs/DocShot.svelte';
</script>

Under **Administration → Database** you see Atrium's PostgreSQL database right in the browser – much like a database tool such as DataGrip: all tables on the left, a grid of individual fields on the right, plus the table structure and an SQL console. Viewing works straight away. **Changing** data requires a one-time unlock with your password, which lasts 30 minutes.

<DocShot name="34-database-browse" lang="en" />

> **Important:** Changes here go **straight** to the database – past all of the app's checks and side effects: no permissions are checked, no mails are sent, no caches are cleared and no modules are notified. Use the database browser for diagnosis and targeted fixes, not for everyday work. Create a [backup](/en/docs/backup-restore) before larger changes.

## Requirements

- The permission **`core.system.database`** (“Database”). It is **admin-level**: whoever can run writing SQL can change any setting and any account. Only administrators can therefore grant it; the **Administrator** role has it automatically (see [Users, roles and permissions](/en/docs/users-roles#admin-level-permissions)).
- For changes: your account password and – if enabled – the code from your authenticator app. API keys cannot use the database browser.

You find the page in the sidebar under **Administration → Database** or via search (<kbd>Ctrl</kbd>+<kbd>K</kbd>, e.g. “SQL” or “table”).

## Viewing tables

The left column lists all schemas and their tables – the core in the `public` schema and each module in its own `mod_<id>` schema. **Filter tables** narrows the list. Clicking a table opens it in the **Data** tab:

- **Grid:** every row has a number on the left, every column shows its name and data type; the primary key carries a key icon. Empty values appear as `<null>`.
- **Sorting:** click a column name to sort ascending, click again for descending.
- **Searching:** the search field in the toolbar finds rows in which the text occurs in any column (Enter starts the search).
- **Paging:** the toolbar shows “1–50 of 123” on the right with arrows for the next and previous page. A page has 50 rows.
- **Selecting:** a click selects a field; the arrow keys and <kbd>Tab</kbd> move the selection. The **status bar** at the bottom shows column, type and the full value – handy for long texts that are cut off in the grid.

The **Structure** tab shows the table's columns with type, whether `NULL` is allowed, the primary key and references (foreign keys) to other tables:

<DocShot name="34d-database-structure" lang="en" crop="420" />

## Unlocking editing

As long as editing is locked, the **Unlock editing** button sits at the top right. It opens a dialog where you enter your password and – if enabled – your 2FA code:

<DocShot name="34b-database-unlock" lang="en" />

Editing is then unlocked for **30 minutes**. The remaining time counts down at the top right; **Lock** ends the unlock immediately. When it expires – or after a server restart – simply unlock again. Too many wrong passwords or codes block the dialog for a few minutes.

## Editing fields

Once unlocked, you edit fields right in the grid:

<DocShot name="34f-database-edit-anim" lang="en" />

| Action | How |
|---|---|
| Open a field | double-click, <kbd>Enter</kbd> or <kbd>F2</kbd> |
| Save | <kbd>Enter</kbd> or click elsewhere |
| Save and move to the next field | <kbd>Tab</kbd> (<kbd>Shift</kbd>+<kbd>Tab</kbd> for the previous one) |
| Cancel | <kbd>Esc</kbd> |
| Set a value to `NULL` | select the field, **Set NULL** in the toolbar (only for columns that allow `NULL`) |
| Add a row | **+** in the toolbar; empty fields get the column's default value |
| Delete a row | select a field of the row, **−** in the toolbar, confirm |

<DocShot name="34c-database-edit" lang="en" crop="420" />

You enter values as text; PostgreSQL converts them to the column's type. Write a date as `2026-12-24`, a boolean as `true` or `false`, JSON as JSON text. If a value does not fit the type or breaks a rule of the table (required field, unique value, reference), the database rejects the change and you see PostgreSQL's message. If someone has deleted the row or changed its key in the meantime, you are asked to reload the page.

### What cannot be edited

Some tables are always **read-only** and marked with a lock in the list:

| Table | Reason |
|---|---|
| `audit_log` | The log is immutable |
| `session`, `account`, `verification`, `two_factor` | Sign-in data, sessions and passwords |
| `api_key`, `login_qr_request`, `user_impersonation` | Keys, QR sign-ins and “act as person” |
| Tables **without a primary key** | A row cannot be addressed unambiguously |

Columns whose name suggests a secret (`password`, `secret`, `token`, `hash`, `private`) are shown as `••••` only and cannot be edited. Primary keys are exempt from this.

## Running SQL

The **SQL** tab is a console for your own queries. Enter a query and start it with **Run** or <kbd>Ctrl</kbd>+<kbd>Enter</kbd>; the result appears below in the same grid.

<DocShot name="34e-database-sql" lang="en" crop="520" />

| | Without unlock | With unlock and “Run with write access” |
|---|---|---|
| Allowed | read only (`SELECT`, `EXPLAIN` …) | everything, including `UPDATE`, `DELETE`, `ALTER` |
| Statements | exactly one (no `;` in between) | several; the result of the last one is shown |
| Time limit | 10 seconds | 10 seconds |
| Output | at most 500 rows | at most 500 rows |
| Audit log | – | yes, with length and checksum of the statement |

Read-only queries run in a read-only transaction – an accidental `DELETE` fails there. With write access, however, **no** protection list applies: even the protected tables listed above can be changed via SQL. So check writing statements first with a `SELECT` using the same conditions.

## Audit log

The following actions are recorded in the [audit log](/en/docs/security):

| Action | Entry |
|---|---|
| Editing unlocked | `core.system.database_unlocked` |
| Field changed | `core.system.database_row_updated` with table, primary key and column name |
| Row added | `core.system.database_row_inserted` with table and column names |
| Row deleted | `core.system.database_row_deleted` with table and primary key |
| Writing SQL run | `core.system.database_sql_executed` with length and SHA-256 of the statement |

The **values** themselves are deliberately not logged, so no personal or secret data ends up there. Viewing and read-only SQL are not logged.

## Tips

- **Back up first, then change:** create a [backup](/en/docs/backup-restore) before larger fixes.
- **Prefer the interface:** accounts, roles, settings and module data are better changed on their own pages – that is where checks, notifications and caches apply. Atrium reads some values (e.g. settings) with a short cache, so changes may only take effect after a few seconds.
- **Encrypted values** (e.g. SMTP or storage credentials in `setting`) appear as encrypted text. Change them only under **Administration → Settings**.
- **Lock when done:** end the unlock with **Lock** instead of letting the 30 minutes run out.

## Next steps

- Permissions and admin-level permissions: [Users, roles and permissions](/en/docs/users-roles)
- Backing up and restoring data: [Backup and restore](/en/docs/backup-restore)
- Database basics for developers: [Architecture](/en/docs/architecture)
