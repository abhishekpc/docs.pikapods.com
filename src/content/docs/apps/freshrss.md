---
title: FreshRSS
description: "Tips and fixes for running FreshRSS on PikaPods: resetting passwords, refreshing feeds, changing the domain and extensions."
---

FreshRSS is a self-hosted RSS and Atom feed aggregator that is lightweight, fast, and easy to customize. Running [FreshRSS on PikaPods](https://www.pikapods.com/apps/freshrss)? These notes cover a few things worth knowing. Anything else is covered in the [official FreshRSS docs](https://freshrss.github.io/FreshRSS/).

## Reset Password

You can reset a forgotten user or admin password from your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card and run:

```sh
./cli/update-user.php --user <username> --password '<new-password>'
```

If you aren't sure of the exact username, list all users first (the default admin user is listed first):

```sh
./cli/list-users.php
```

You can also update a user's API password for mobile apps by passing `--api-password '<new-api-password>'`. See the [official FreshRSS CLI docs](https://github.com/FreshRSS/FreshRSS/blob/edge/cli/README.md) for all available commands.

## Automatically Refresh Feeds
Containers are set up to refresh feeds twice an hour, at 7 and 37 minutes past the hour. To trigger a manual refresh on demand from *Troubleshooting > Shell*, run:

```sh
./cli/actualize-user.php --user <username>
```

## Change Domain
This app saves the domain name during setup. If you change your pod's domain later, update `base_url` from *Troubleshooting > Shell* ([Shell](/manage/shell)):

```sh
./cli/reconfigure.php --base-url https://your-domain.example
```

You can also edit the `base_url` option directly in `data/config.php` using [SFTP](/manage/files).

## Extensions
You can find the `extensions` folder via [SFTP](/manage/files). To add an extension just extract it locally and then upload it to this folder. For more details and a list of extensions see the [official FreshRSS extension repository](https://github.com/FreshRSS/Extensions?tab=readme-ov-file#freshrss-extensions).
