---
title: FreeScout
description: "Tips and fixes for running FreeScout on PikaPods: resetting your password, clearing the cache, installing modules and migrating."
---

FreeScout is a self-hosted help desk and shared mailbox, an open-source alternative to Help Scout. Once you have [deployed FreeScout on PikaPods](https://www.pikapods.com/apps/freescout), here are a few common scenarios you might face. Refer to the [official FreeScout docs](https://github.com/freescout-help-desk/freescout/wiki) for complete documentation.

## Reset Password

If you forgot your password and don't have email configured, the quickest way to regain access is to create a new admin user from your pod's [Shell](/manage/shell), then use it to reset your original account's password in the FreeScout UI:

1. Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.
2. Run:

   ```sh
   php artisan freescout:create-user
   ```

3. When prompted, enter `admin` for the role, followed by a first name, last name, email address and password.
4. Log in to FreeScout with the new admin account and update the password for your original user under *Manage > Users*.

See the [official FreeScout console commands docs](https://github.com/freescout-help-desk/freescout/wiki/Console-Commands) for optional flags.

## Cache Not Clearing After Changes

When making changes in FreeScout, such as updating profile photo sizes, the changes may not take effect immediately due to caching. It's important to clear the cache to see the changes.

### Solution

To clear the FreeScout cache, follow these steps:

1. **Go to Manage > System > Tools.**
2. Click on **Clear Cache**.

This will ensure that any changes you make, such as modifying profile photo sizes, are properly applied.

## Clearing Module Cache

The quickest way to clear the FreeScout cache from outside the web UI is via your pod's [Shell](/manage/shell):

```sh
php artisan freescout:clear-cache
```

If a broken module prevents FreeScout from booting at all:

1. Enable SFTP access to your FreeScout pod via *⚙️ Edit Pod Settings* > *Files* and connect (see [Accessing Pod Files using SFTP](/manage/files#accessing-pod-files-using-sftp)).
2. Remove the broken module from the `data/Modules/` directory.
3. Delete all files in these directories:
   - `data/storage/framework/cache/data/*`
   - `data/storage/framework/views/*`
   - `data/storage/framework/sessions/*`
4. Run `php artisan freescout:clear-cache` in *Troubleshooting > Shell* (or visit `https://your-pod.pikapod.net/tools.php` and enter your `APP_KEY` from `data/config/config.php`).
5. Restart the pod via *More > Restart*.

For more detailed information, see the [official FreeScout cache clearing documentation](https://github.com/freescout-help-desk/freescout/wiki/Clearing-the-Cache).

## Installing Modules

FreeScout modules can be installed on PikaPods without CLI access in most cases. Even if they aren't from the official marketplace, but from GitHub. Here's the process:

* Download the module source from GitHub (Code > Download ZIP)
* Enable SFTP access via *⚙️ Edit Pod Settings* > *Files* and connect using an SFTP client (see [Access Pod Files](/manage/files))
* Upload the module folder to `/data/Modules/`
* Clear the cache via Manage > System > Tools > Clear Cache in the FreeScout UI
* Restart the pod via *More > Restart*

If a module requires `php artisan` commands (for example, `php artisan migrate` or `php artisan freescout:clear-cache`), you can run them yourself via *Troubleshooting > Shell* (see [Run Shell Commands](/manage/shell)). Take a [backup](/manage/backup) first. We can't run artisan commands on your behalf or support third-party modules.

## Migration Guide

When migrating an existing FreeScout installation to PikaPods, follow these steps:

1. **Prepare Your Data**

   - From your existing installation:
     - Export your database (create a SQL dump)
     - Backup your entire FreeScout directory (contains config files, modules, etc.)
     - For detailed backup instructions, see the [FreeScout backup documentation](https://github.com/freescout-help-desk/freescout/wiki/Backup)
   - Create a new empty FreeScout pod in PikaPods and pause it (*More > Pause Pod*) before proceeding

2. **Database Migration**

   - FreeScout pods use PostgreSQL by default
   - For new pods with empty data, you can request MariaDB 10 instead, email us if you prefer MariaDB
   - If migrating from MySQL/MariaDB:
     - Convert your database to PostgreSQL using [PGLoader](https://github.com/dimitri/pgloader)
   - Import your SQL dump via the [database management interface](/manage/database)

3. **File Migration**

   - Enable [SFTP access](/manage/files) to your pod
   - Copy your modules to `/data/Modules`
     - Important: Modules are licensed to your server name. You'll need to either:
       - Enable a custom domain in your pod settings and point it to your original FreeScout domain, or
       - Deactivate modules on the original server and reactivate them on the pod
   - Copy folders from `/storage/app` to `/data/storage/app`

4. **Post-Migration Steps**
   - Resume the pod (*More > Resume Pod*) and verify the login form appears
   - If you encounter any issues, set `APP_DEBUG` to `true` in *⚙️ Edit Pod Settings* > *Env Vars* for detailed error messages
   - Update any necessary configuration settings to match your previous setup
   - Note: After migration, mail server connections will need to be reconfigured. For example, Microsoft 365 email fetching won't work until you establish a new connection. Follow the [Microsoft 365 OAuth setup guide](https://github.com/freescout-help-desk/freescout/wiki/Connect-FreeScout-to-Microsoft-365-Exchange-via-oAuth) and manage tokens via [Microsoft Entra](https://entra.microsoft.com). For other mail servers, refer to the [FreeScout mail server documentation](https://github.com/freescout-help-desk/freescout/wiki/Fetching-Emails).

If you continue to experience issues after following these steps, please contact us via email with the following information:

- Detailed steps you've taken during the migration
- Where exactly the process is failing
- Any error messages you're seeing
- Pod logs (see [Check Logs](/manage/debug#check-logs) for instructions)
- Screenshots if applicable
