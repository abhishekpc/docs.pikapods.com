---
title: MediaWiki
description: "Tips and fixes for running MediaWiki on PikaPods: resetting passwords, disabling 2FA, running maintenance scripts, adjusting settings, extensions and skins."
---

MediaWiki is the wiki software that powers Wikipedia, suited for building large, collaborative knowledge bases. Running [MediaWiki on PikaPods](https://www.pikapods.com/apps/mediawiki)? These notes cover a few things worth knowing. The [official MediaWiki docs](https://www.mediawiki.org/wiki/Documentation) cover the full feature set.

## Reset Password and Maintenance From the Shell

You can reset passwords, promote admins, disable two-factor authentication (2FA) and run database updates from your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Reset a Forgotten Password

```sh
php maintenance/run.php changePassword --user <username> --password '<new-password>'
```

See [Manual:ChangePassword.php](https://www.mediawiki.org/wiki/Manual:ChangePassword.php) for more options.

### Create or Promote an Admin User

To create a new administrator (sysop and bureaucrat):

```sh
php maintenance/run.php createAndPromote --sysop --bureaucrat <username> '<password>'
```

To promote an existing user instead, add `--force` and omit the password:

```sh
php maintenance/run.php createAndPromote --sysop --force <username>
```

See [Manual:CreateAndPromote.php](https://www.mediawiki.org/wiki/Manual:CreateAndPromote.php).

### Disable 2FA (OATHAuth)

```sh
php maintenance/run.php OATHAuth:DisableOATHAuthForUser <username>
```

See [Extension:OATHAuth](https://www.mediawiki.org/wiki/Extension:OATHAuth).

### Run Database Updates

If you enable a bundled extension in `LocalSettings.php` that requires new database tables, take a [backup](/manage/backup) first and run:

```sh
php maintenance/run.php update --quick
```

See [Manual:Update.php](https://www.mediawiki.org/wiki/Manual:Update.php) and [Manual:RunJobs.php](https://www.mediawiki.org/wiki/Manual:RunJobs.php) (`php maintenance/run.php runJobs`) for additional maintenance scripts.

## Adjust Settings

Some settings can only be changed in a file called `LocalSettings.php`. You can edit this file for your pod using [SFTP](/manage/files). This file is already populated with some common settings, like database settings. You shouldn't change those, but you can change most other settings. See [here](https://www.mediawiki.org/wiki/Manual:LocalSettings.php#Standard_settings) for a full reference.

## Extensions and Skins Limitations

Due to the way the official MediaWiki Docker image is structured, installing additional extensions or skins through SFTP is not supported. The image only includes pre-installed extensions and skins, and does not provide access to the `extensions` or `skins` directories.

While you can configure existing extensions through `LocalSettings.php`, adding new extensions or custom skins is currently not possible. This is a limitation of using the containerized version of MediaWiki.
