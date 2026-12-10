---
title: Nextcloud
description: "Tips and fixes for running Nextcloud on PikaPods: common occ Shell commands, updates, troubleshooting broken custom apps, PHP settings and known warnings."
---

Nextcloud is a self-hosted collaboration platform for files, calendars, contacts, and more. Running [Nextcloud on PikaPods](https://www.pikapods.com/apps/nextcloud)? These notes cover a few things worth knowing. For anything not covered here, see the [official Nextcloud docs](https://docs.nextcloud.com/).

## Common Shell Commands (`occ`)

You can run Nextcloud's built-in `occ` command-line tool directly in your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card. Commands run inside the Nextcloud container as the app user, so you don't need `sudo` or a user switch. For all available commands, see the [official Nextcloud `occ` command reference](https://docs.nextcloud.com/server/stable/admin_manual/occ_command.html#command-reference).

:::caution
Take a [backup](/manage/backup) before running commands that change your Nextcloud installation.
:::

### View Nextcloud Logs

If Nextcloud has an error or you can't log in, check Nextcloud's own logs — they show actual application errors rather than just web requests from the pod logs. To view the last 20 formatted entries:

```sh
./occ log:tail 20
```

You can also inspect the raw log file at `/data/nextcloud.log` via [SFTP](/manage/files#accessing-pod-files-using-sftp) or the Shell. If you see errors pointing to `custom_apps`, see [Fix Failed Updates and Broken Custom Apps](#fix-failed-updates-and-broken-custom-apps) below.

### Reset Password and Unlock Access

- **Reset a user or admin password** (prompts for the new password twice):

  ```sh
  ./occ user:resetpassword <username>
  ```

- **Disable two-factor authentication (2FA)** — first check the user's active provider IDs (such as `totp`), then disable the provider:

  ```sh
  ./occ twofactorauth:state <username>
  ./occ twofactorauth:disable <username> <provider_id>
  ```

- **Clear brute-force login throttling** for an IP address:

  ```sh
  ./occ security:bruteforce:reset <ip-address>
  ```

- **Create a new admin user** (prompts for a password):

  ```sh
  ./occ user:add --group="admin" <username>
  ```

See the [official Nextcloud password reset guide](https://docs.nextcloud.com/server/latest/admin_manual/configuration_user/reset_admin_password.html) for more options.

### Scan for Added Files

If you uploaded files over [SFTP](/manage/files), Nextcloud won't show them until it scans the filesystem:

```sh
./occ files:scan <username>
```

To scan all users, run `./occ files:scan --all` (or `./occ files:scan --unscanned --all` for only newly added files). For large pods, scanning a single user or a specific folder with `--path="/<username>/files/<folder>"` avoids hitting the 10-minute Shell timeout.

If you prefer Nextcloud to check for external changes automatically, add the following line to `config/config.php` via [SFTP](/manage/files) (see [this forum thread](https://help.nextcloud.com/t/how-to-make-nextcloud-aware-of-added-files/10824/4) and the [Nextcloud config docs](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/config_sample_php_parameters.html)):

```php
'filesystem_check_changes' => 1,
```

### Toggle Maintenance Mode

A failed upgrade can leave Nextcloud stuck in maintenance mode, showing a maintenance message instead of the login page. Turn it off (or back on) from the Shell:

```sh
./occ maintenance:mode --off
./occ maintenance:mode --on
```

If maintenance mode keeps switching back on, [rerun the upgrade](#fix-failed-updates-and-broken-custom-apps) to see what is failing.

You can also toggle it via [SFTP](/manage/files) by editing `'maintenance' => false,` in `config/config.php`.

## Updates and Troubleshooting

### How Updates Work

You may see a notification to update in Nextcloud's admin section. Since updates are centrally managed, this feature is disabled. Your pod will automatically receive updates within 1-2 weeks of their release, and we run any required migration scripts for you. 😇

### _Update Needed_ Notification

You may see an _Update Needed_ notification instead of the login page after adding a new custom app or if your pod was paused when updates were applied. To run Nextcloud's update script:

1. Select *More > Pause Pod* in your PikaPods dashboard.
2. Wait for about a minute.
3. Resume the pod via *More > Resume Pod*. This runs the update script and can take several minutes.

If you still see the error afterwards, a custom app may be breaking the update — follow the steps below to see the exact error.

### Fix Failed Updates and Broken Custom Apps

Most Nextcloud errors after an update are caused by custom apps that no longer work with the new version. Open *Troubleshooting > Shell* and rerun the upgrade to see each step and which app fails:

```sh
./occ upgrade
```

If the output (or [Nextcloud's logs](#view-nextcloud-logs)) names a custom app, disable it by its app ID (its folder name under `custom_apps`, for example `calendar`):

```sh
./occ app:disable <app-id>
```

To see all installed apps and their IDs, run `./occ app:list`. (You can also remove the affected folder from `custom_apps` via [SFTP](/manage/files#accessing-pod-files-using-sftp).)

Then run `./occ upgrade` again. Once it finishes without errors, turn [maintenance mode](#toggle-maintenance-mode) off with `./occ maintenance:mode --off`. Once Nextcloud is working again, you can check whether a newer version of the app supports your Nextcloud version and re-enable it under *Apps* or with `./occ app:enable <app-id>`.

## Configuration and Known Warnings

### Adjust PHP Settings

The default maximum upload size is set to 512 MB. You can increase this or adjust other PHP settings by editing `uploads.ini` via [SFTP](/manage/files#accessing-pod-files-using-sftp). If you increase the upload limit, you may also need to increase the pod's memory allocation. Changes take effect after restarting the pod (*More > Restart*) or changing its resources. Common settings:

- [Increase maximum upload size](https://docs.nextcloud.com/server/latest/admin_manual/configuration_files/big_file_upload_configuration.html#configuring-php)
- [Increase cache memory](https://github.com/nextcloud/docker/issues/2184#issuecomment-2078954908)

See the [PHP core `php.ini` directives](https://www.php.net/manual/en/ini.core.php) for a full list of settings.

### Warnings Regarding `.well-known` Paths

You may see warnings regarding `.well-known` paths to CalDAV and CardDAV services in the *Security & setup warnings* section. Those are false positives and those paths will work as expected.
