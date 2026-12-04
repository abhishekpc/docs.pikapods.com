---
title: Run Shell Commands
description: Run simple shell commands inside your pod to inspect files, check disk usage or run an app's own command-line tools.
sidebar:
  label: Shell
  order: 6
---

Sometimes the quickest way to find out what's going on inside a pod is to look around from the inside. The Shell lets you run simple commands directly in your pod's app container, right from the dashboard.

:::note[Rolling out]
The Shell is already available to our most trusted users and will be available to all users shortly. Please share any feedback with [hello@pikapods.com](mailto:hello@pikapods.com).
:::

## Opening the Shell

1. Make sure the pod is running. Resume it first via *More > Resume Pod* if it's paused.
2. On your pod card, open *Troubleshooting > Shell*.

   <img class="screenshot" src="/manage/shell/pikapods-shell-1-open-from-pod-card.webp" alt="Pod card with the Shell link under Troubleshooting highlighted" width="1600" height="626" loading="lazy" />

3. Enter a command and run it. The output is shown below the command.

   <img class="screenshot" src="/manage/shell/pikapods-shell-2-run-commands.webp" alt="Shell window showing the output of the ls and ls -lh commands, with the ls -lh command highlighted" width="1600" height="510" loading="lazy" />

Commands run inside the app's container, so they see the same files and environment as the app itself.

## What to Use It For

- **Check disk usage**: Find out what's filling up your storage.
- **Read config and log files**: Check that a config change made via [SFTP](/manage/files) actually landed, or read an app's own log file without setting up an SFTP client.
- **Check environment variables**: Confirm that a value set under *⚙️ Edit Pod Settings* > *Env Vars* reached the app.
- **Run an app's own CLI**: Many apps ship command-line tools for maintenance tasks, such as clearing caches or resetting a password. See the [App Help](/apps) page for your app and the app's official documentation.

Some useful commands to start with:

```sh
df -h            # free and used space
du -sh /data/*   # size of each folder under /data
ls -la /data     # list files, including hidden ones
cat /path/to/config.file
env              # environment variables
```

Folder names differ between apps. Use the same paths you see over [SFTP](/manage/files) as a guide.

## Things to Know

- **Simple commands only**: The Shell is meant for short, non-interactive commands. Editors (like `vi` or `nano`), commands that ask for input, and long-running jobs won't work.
- **Time limit**: Commands are currently limited to about 15 seconds of run time. Longer commands are supported via other methods.
- **Available tools depend on the app**: Each app runs in its own container image, built by the app's authors. Minimal images may lack common tools like `curl`, `less` or even `bash`.
- **Changes outside volumes don't persist**: Only files in your pod's persistent volumes (the ones you see over SFTP) survive restarts and updates. Anything else is reset. See [Editing App Files or Source Code](/faq/apps#editing-app-files-or-source-code).

:::caution
Commands run with the app's permissions and can modify or delete your data. Take a [backup](/manage/backup) before running anything that changes files or the database, and only run commands you understand. We can't undo changes made via the Shell.
:::

If you're stuck, see [Troubleshooting a Pod](/manage/debug) for other checks, or click *Report Issue* on your pod card and include the commands you ran and their output.
