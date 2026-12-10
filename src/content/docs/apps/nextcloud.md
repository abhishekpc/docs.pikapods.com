---
title: Nextcloud
description: "Tips and fixes for running Nextcloud on PikaPods: resetting passwords, disabling 2FA, fixing update errors from the Shell, scanning SFTP files, PHP settings and maintenance mode."
---

Nextcloud is a self-hosted collaboration platform for files, calendars, contacts, and more. Running [Nextcloud on PikaPods](https://www.pikapods.com/apps/nextcloud)? These notes cover a few things worth knowing. For anything not covered here, see the [official Nextcloud docs](https://docs.nextcloud.com/).

## _Update Needed_ Notification
You may see an _Update Needed_ notification instead of the login page. This can occur after adding a new custom app or if your pod was paused when updates were applied.

To resolve this, run _Nextcloud_'s update script:

1. Select *More > Pause Pod* in your PikaPods dashboard.
2. Wait for about a minute.
3. Now resume the pod via *More > Resume Pod*. This step will run the update script, which can take several minutes.

If you keep seeing the error after this, a custom app may be breaking the update. [Rerun the upgrade](#rerun-the-upgrade-and-see-errors) from the Shell to see the exact error.

## Nextcloud Updates
You may see a notification to update in Nextcloud's admin section. Since updates are centrally managed, this feature is disabled. Your pod will automatically receive updates within 1-2 weeks of their release. We also run any required migration scripts for you. 😇

## Warnings Regarding `.well-known` Paths
You may see warnings regarding `.well-known` paths to CalDAV and CardDAV services in the *Security & setup warnings* section. Those are false positives and those paths will work as expected.

## Debug Nextcloud Errors
If your Nextcloud pod still has an error or you can't log in, the first place to check is Nextcloud's own logs, which show actual Nextcloud errors rather than just web requests from the pod logs. To view the last 20 formatted entries in your pod's [Shell](/manage/shell), open *Troubleshooting > Shell* and run:

```sh
./occ log:tail 20
```

You can also inspect the raw log file at `/data/nextcloud.log` via [SFTP](/manage/files#accessing-pod-files-using-sftp) or the Shell.

A common error is with custom apps. If you see an error related to files in `custom_apps` near the end of the log file, [disable the broken app](#disable-a-broken-custom-app) from the Shell. You can also use [SFTP](/manage/files#accessing-pod-files-using-sftp) to remove the affected app from the `custom_apps` folder.

## Fix Update Errors From the Shell
Most Nextcloud errors after an update are caused by custom apps that no longer work with the new version. You can find and fix them with Nextcloud's own command-line tool, `occ`, in your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card and run the commands below. They run directly inside the Nextcloud container, so you don't need `sudo` or a user switch. For all available `occ` commands, see the [official Nextcloud `occ` command reference](https://docs.nextcloud.com/server/stable/admin_manual/occ_command.html#command-reference).

:::caution
Take a [backup](/manage/backup) before running commands that change your Nextcloud installation.
:::

### Rerun the Upgrade and See Errors
If an update didn't finish, run the upgrade again. The output shows each step, and if a custom app fails, it names that app:

```sh
./occ upgrade
```

If the output names a custom app, [disable it](#disable-a-broken-custom-app) and run `./occ upgrade` again.

### Disable Maintenance Mode
A failed upgrade can leave Nextcloud in maintenance mode, which shows a maintenance message instead of the login page. Once the upgrade finishes without errors, turn maintenance mode off:

```sh
./occ maintenance:mode --off
```

### Disable a Broken Custom App
After finding out which custom app causes the error, from the upgrade output or `/data/nextcloud.log`, disable it by its app ID:

```sh
./occ app:disable <app-id>
```

Replace `<app-id>` with the app's ID, which is the name of its folder in `custom_apps`, for example `./occ app:disable calendar`. To see all installed apps and their IDs, run `./occ app:list`.

Once Nextcloud works again, you can check whether a newer version of the app supports your Nextcloud version and enable it again under *Apps* in Nextcloud, or with `./occ app:enable <app-id>`.

## Reset Password and Unlock Access

You can reset forgotten passwords, disable two-factor authentication (2FA) and clear brute-force lockouts using `occ` in your pod's [Shell](/manage/shell). Open *Troubleshooting > Shell* on your pod card and run the command you need:

- **Reset a user or admin password** (prompts for the new password twice):

  ```sh
  ./occ user:resetpassword <username>
  ```

- **Disable 2FA for a locked-out user** — first check their active provider IDs (such as `totp`), then disable the provider:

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

See the [official Nextcloud password reset guide](https://docs.nextcloud.com/server/latest/admin_manual/configuration_user/reset_admin_password.html) and [`occ` command reference](https://docs.nextcloud.com/server/stable/admin_manual/occ_command.html#command-reference) for more options.

## Adjust PHP Settings
The default maximum upload size is set to 512 MB. You can increase this or adjust other PHP settings by editing the `uploads.ini` file using [SFTP](/manage/files#accessing-pod-files-using-sftp). If you increase this value, you may also need to increase the pod's memory allocation. Settings in this file are applied after restarting the pod or changing its resources. The most common settings:

- [Increase maximum upload size](https://docs.nextcloud.com/server/latest/admin_manual/configuration_files/big_file_upload_configuration.html#configuring-php)
- [Increase cache memory](https://github.com/nextcloud/docker/issues/2184#issuecomment-2078954908)

See [here](https://www.php.net/manual/en/ini.core.php) for a detailed description of available settings.


## Scan for Added Files
If you uploaded files over [SFTP](/manage/files), Nextcloud won't show them until it scans the filesystem. Run a scan from *Troubleshooting > Shell* ([Shell](/manage/shell)):

```sh
./occ files:scan <username>
```

To scan all users, run `./occ files:scan --all` (or `./occ files:scan --unscanned --all` for only newly added files). For large pods, scanning a single user or a specific folder with `--path="/<username>/files/<folder>"` avoids hitting the 10-minute Shell timeout.

If you prefer Nextcloud to check for external changes automatically, you can instead add the following setting to `config/config.php` via [SFTP](/manage/files) (see [this forum thread](https://help.nextcloud.com/t/how-to-make-nextcloud-aware-of-added-files/10824/4) and the [Nextcloud config docs](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/config_sample_php_parameters.html)):

```php
'filesystem_check_changes' => 1,
```

## Maintenance Mode
In rare cases an installation can stay in maintenance mode after an update. The quickest way to turn it off is from the [Shell](/manage/shell) with `./occ maintenance:mode --off`, and `./occ maintenance:mode --on` turns it on again. If it keeps switching back on, [rerun the upgrade](#rerun-the-upgrade-and-see-errors) to see what fails.

You can also change it in the configs, accessible over [SFTP](/manage/files). Find the file `config/config.php` and look for a line containing `'maintenance' => false,`. Then change to `true` or `false` as needed.
