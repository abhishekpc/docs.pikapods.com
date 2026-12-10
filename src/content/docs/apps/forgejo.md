---
title: Forgejo
description: "Tips and fixes for running Forgejo on PikaPods: using Git over HTTPS, resetting passwords and disabling 2FA."
---

[Forgejo](https://forgejo.org/) is a self-hosted, community-driven Git service (a Gitea fork) with a web UI, issues, pull requests, and CI via Forgejo Actions. This help page addresses common scenarios for users who have [deployed Forgejo on PikaPods](https://www.pikapods.com/apps/forgejo). The [official Forgejo docs](https://forgejo.org/docs/) cover the full feature set.

## Git Over HTTPS Only

PikaPods exposes a single **HTTPS** port per pod on its shared infrastructure, so the separate SSH port a Git server would normally listen on can't be reached from the outside. As a result, **SSH access is not available** — this applies to all Git-based apps on PikaPods (Forgejo and Gitea alike). The SSH clone URL shown in the web UI won't work; ignore it.

All Git operations work over HTTPS instead. Clone, pull, and push against your pod's HTTPS URL:

```
git clone https://your-pod.pikapod.net/user/repo.git
```

Authenticate with your username and password, or — recommended — a **personal access token** created under _Settings > Applications_ in Forgejo. Use the token in place of your password when Git prompts for credentials.

There's an open discussion about SSH support on our feedback site: [Fix Gitea SSH](https://feedback.pikapods.com/posts/418/fix-gitea-ssh).

## Reset Password and Manage Users From the Shell

You can reset forgotten passwords, disable two-factor authentication (2FA) and manage accounts from your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Reset a Forgotten Password

```sh
forgejo admin user change-password --username <username> --password '<new-password>'
```

### Disable 2FA (MFA) for a User

```sh
forgejo admin user reset-mfa --username <username>
```

### List or Create Admin Users

```sh
forgejo admin user list
forgejo admin user create --username <username> --password '<password>' --email <email> --admin --must-change-password=false
```

### Generate an Access Token

```sh
forgejo admin user generate-access-token --username <username> --token-name <token-name> --scopes all
```

See the [official Forgejo CLI docs](https://forgejo.org/docs/latest/admin/command-line/) for all available commands, including `forgejo doctor check --all` for diagnostics.
