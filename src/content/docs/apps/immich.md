---
title: Immich
description: "Tips and fixes for running Immich on PikaPods: resetting the admin password, unlocking OAuth lockouts and using external libraries."
---

Immich is a high-performance, self-hosted photo and video backup solution with mobile apps and a web UI. Running [Immich on PikaPods](https://www.pikapods.com/apps/immich)? These notes cover a few things worth knowing. Refer to the [official Immich docs](https://immich.app/docs) for complete documentation.

New to Immich? Start with our [Immich tutorial](/tutorials/photo/immich-1-basics).

## Reset Admin Password and Unlock Access

You can recover admin access directly from your pod's [Shell](/manage/shell) using Immich's built-in `immich-admin` tool. Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Reset the Admin Password

```sh
immich-admin reset-admin-password
```

Follow the prompts to set a new password and choose whether to sign out existing sessions.

### Re-enable Password Login (OAuth Lockout)

If password login was disabled or an OAuth/OIDC configuration locked you out, re-enable password login:

```sh
immich-admin enable-password-login
```

### Other Useful Admin Commands

```sh
immich-admin list-users                # list all users and their email addresses
immich-admin grant-admin <email>       # grant admin rights to an existing user
immich-admin enable-maintenance-mode   # enable maintenance mode (disable with disable-maintenance-mode)
```

See the [official Immich server commands docs](https://immich.app/docs/administration/server-commands) for the full list.

## Using External Libraries

You can add an existing photo collection using the [External Libraries feature](https://github.com/imagegenius/docker-immich?tab=readme-ov-file#add-existing-libraries). The `/libraries` folder is already available in your pod for this purpose - simply connect via [SFTP](/manage/files) to upload your photos there. Then add the same path as library path in Immich (e.g. `/libraries/personal-library`).

It can take some time for all photos to be processed, if the library is large. You can see pending import tasks in _Administration > Jobs_.
