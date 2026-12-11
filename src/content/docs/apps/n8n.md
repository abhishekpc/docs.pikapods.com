---
title: n8n
description: "Tips and fixes for running n8n on PikaPods: resetting your password, disabling 2FA, pruning old executions and fixing high CPU usage."
---

n8n is a fair-code workflow automation platform that connects apps and services with a visual editor. This help page addresses common scenarios for users who have [deployed n8n on PikaPods](https://www.pikapods.com/apps/n8n). Anything else is covered in the [official n8n docs](https://docs.n8n.io/).

## Reset Password

If SMTP is configured, use n8n's **Forgot password** option on the login page.

### Reset via Pod Shell (Single-User Pods)

If you are the only user on the pod and SMTP is not configured, you can reset user management back to its initial setup state from your pod's [Shell](/manage/shell).

:::caution
`n8n user-management:reset` deletes all **non-owner** user accounts and pending invites. Your workflows, credentials, owner API keys and owner MFA settings are preserved. If you have other users you need to keep, use the database method below instead.
:::

1. Open *Troubleshooting > Shell* on your pod card and run:

   ```sh
   n8n user-management:reset
   ```

2. Restart the pod via *More > Restart*.
3. Open your n8n URL and create the owner account again.

### Reset via Database Access (Multi-User Pods)

If you need to reset a single user's password without removing other accounts, you can update it through [database access](/manage/database). n8n stores user passwords as bcrypt hashes.

1. Generate a bcrypt hash for a temporary password.

   If you have `htpasswd` installed locally:

   ```bash
   htpasswd -bnBC 10 "" "your-new-password" | cut -d: -f2
   ```

   You can also use [bcrypt-generator.com](https://bcrypt-generator.com/). Set **Rounds (Cost Factor)** to `10`.

2. Enable [database access](/manage/database) for the pod and open Adminer.
3. In Adminer, select the n8n database and open **SQL command**.
4. Run the following SQL, replacing the email address and bcrypt hash:

```sql
UPDATE "user"
SET "password" = 'YOUR_BCRYPT_HASH'
WHERE "email" = 'you@example.com';
```

5. Log in with the temporary password and change it immediately in n8n.

For future password resets, configure SMTP for n8n. See our [email FAQ](/faq/technical#sending-emails) and the [official n8n CLI docs](https://docs.n8n.io/deploy/configure/command-line/).

## Disable Two-Factor Authentication (2FA)

If a user is locked out after losing their authenticator app or recovery codes, disable MFA from *Troubleshooting > Shell* ([Shell](/manage/shell)):

```sh
n8n mfa:disable --email=you@example.com
```

Replace `you@example.com` with the user's email address.


## Prune Old Executions Automatically

Execution history grows over time and can eventually slow n8n down or cause problems when it updates. To keep it in check, enable automatic pruning. These are available under *⚙️ Edit Pod Settings* > *Env Vars*:

* `EXECUTIONS_DATA_PRUNE` — set to `true` to automatically delete old executions.
* `EXECUTIONS_DATA_MAX_AGE` — how long (in hours) to keep finished executions. For example, `168` keeps a week of history.

With pruning enabled, n8n removes old execution records on its own, keeping the database small and the instance responsive.

:::note
Pruning only removes **finished** executions. It keeps history from building up over time, but it won't clear a backlog that has already accumulated — see [High CPU From a Large Execution Backlog](#high-cpu-from-a-large-execution-backlog) below for that.
:::


## High CPU From a Large Execution Backlog

A backlog of stored executions usually builds up when an active workflow triggers far more runs than n8n can handle — a short-interval schedule or polling trigger, or a webhook being called repeatedly. The runs get stuck in the database and n8n keeps trying to process them.

### Symptoms

n8n needs a long time to start and you may notice:

* CPU usage stays high, often pinned at the pod's limit.
* The logs repeat `Execution is already being resumed by another process` many times.
* The logs may also show `timeout exceeded when trying to connect` errors, even though your database is running fine.
* The instance feels slow, and the number of stored executions does not go down on its own.

### Confirm It in the Database

Connect to your pod's PostgreSQL database (for example with Adminer) and run:

```sql
SELECT status, count(*) FROM execution_entity GROUP BY status ORDER BY 2 DESC;
```

If you see a very large number (tens of thousands or more) of executions in the `new` status, that is the backlog causing the problem. For example:

```
status      count
new         100000
canceled    20000
crashed     13000
success     171
error       138
```

### Resolve It

If a runaway workflow is actively creating new executions, deactivate all workflows first from *Troubleshooting > Shell* ([Shell](/manage/shell)):

```sh
n8n unpublish:workflow --all
```

Then clear the stored executions in Adminer and restart your pod:

```sql
TRUNCATE execution_entity RESTART IDENTITY CASCADE;
```

After running this, restart the n8n pod from your dashboard. With the backlog gone, CPU usage should return to normal and the repeated log messages should stop.

:::note[What is deleted]
Only your **execution history** — the logs of past, failed, and pending workflow runs. Your **workflows and credentials are not affected**; they are stored separately and remain intact. The pending runs that are removed were stuck and would not have completed anyway.
:::

## Calling One Workflow From Another on the Same Instance

If a workflow needs to trigger another workflow running on the same n8n instance, use the built-in **Execute Workflow** node instead of an HTTP Request node calling the webhook's URL.

Calling your own instance's public URL via HTTP Request routes the request out through DNS and back in over the network, adding unnecessary latency and an extra point of failure. The Execute Workflow node calls the target workflow directly within the same n8n process, with no network round-trip involved.
