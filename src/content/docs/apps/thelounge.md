---
title: The Lounge
description: "Tips and fixes for running The Lounge on PikaPods: adding users, resetting passwords and editing user configuration."
---

The Lounge is a self-hosted web IRC client that stays connected, so you never miss a message. Once you have [deployed The Lounge on PikaPods](https://www.pikapods.com/apps/thelounge), here are a few common scenarios you might face. Refer to the [official The Lounge docs](https://thelounge.chat/docs) for complete documentation.

## Managing Users From the Shell

You can add users, reset passwords and manage accounts directly from your pod's [Shell](/manage/shell) without restarting the pod. Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Add a User

```sh
thelounge add <username>
```

The command prompts you for a password and whether to save logs to disk. The new user is available immediately.

### Reset a Password

```sh
thelounge reset <username>
```

Enter the new password when prompted. The change takes effect immediately without restarting the pod.

### List or Remove Users

```sh
thelounge list
thelounge remove <username>
```

Removing a user disconnects them immediately, though any saved log files remain on disk.

### Editing User Configuration

The Lounge stores user configurations as JSON files under `/thelounge/users`, accessible via [SFTP](/manage/files). To edit advanced settings for an existing user, modify their `<username>.json` file over SFTP and restart the pod via *More > Restart*.

:::note
Avoid running `thelounge edit <username>` in the Shell, as interactive text editors are blocked.
:::

For more details, refer to the [official user management documentation](https://thelounge.chat/docs/users).
