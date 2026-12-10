---
title: Gitea
description: "Tips and fixes for running Gitea on PikaPods: using Git over HTTPS, resetting passwords and managing users from the Shell."
---

[Gitea](https://about.gitea.com/) is a lightweight, self-hosted Git service with a web UI, issues, pull requests, and a built-in package registry. This help page addresses common scenarios for users who have [deployed Gitea on PikaPods](https://www.pikapods.com/apps/gitea). For anything not covered here, see the [official Gitea docs](https://docs.gitea.com/).

## Git Over HTTPS Only

PikaPods exposes a single **HTTPS** port per pod on its shared infrastructure, so the separate SSH port a Git server would normally listen on can't be reached from the outside. As a result, **SSH access is not available** — this applies to all Git-based apps on PikaPods (Gitea and Forgejo alike). The SSH clone URL shown in the web UI won't work; ignore it.

All Git operations work over HTTPS instead. Clone, pull, and push against your pod's HTTPS URL:

```
git clone https://your-pod.pikapod.net/user/repo.git
```

Authenticate with your username and password, or — recommended — a **personal access token** created under _Settings > Applications_ in Gitea. Use the token in place of your password when Git prompts for credentials.

There's an open discussion about SSH support on our feedback site: [Fix Gitea SSH](https://feedback.pikapods.com/posts/418/fix-gitea-ssh).

## Reset Password and Manage Users From the Shell

You can reset forgotten passwords, create admin accounts and generate access tokens from your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Reset a Forgotten Password

```sh
gitea admin user change-password --username <username> --password '<new-password>'
```

### List or Create Admin Users

```sh
gitea admin user list
gitea admin user create --username <username> --password '<password>' --email <email> --admin --must-change-password=false
```

### Generate a Personal Access Token

```sh
gitea admin user generate-access-token --username <username> --token-name <token-name> --scopes all
```

See the [official Gitea CLI docs](https://docs.gitea.com/administration/command-line) for all available commands, including `gitea doctor check` for diagnostics.
