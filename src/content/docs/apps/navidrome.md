---
title: Navidrome
description: "Tips and fixes for running Navidrome on PikaPods: resetting passwords, multiple libraries, advanced configuration and known issues."
---

Navidrome is a self-hosted music server and streamer that is compatible with Subsonic clients. Once you have [deployed Navidrome on PikaPods](https://www.pikapods.com/apps/navidrome), here are a few common scenarios you might face. Full documentation is in the [official Navidrome docs](https://www.navidrome.org/docs/).

## Reset Password and Manage Users From the Shell

Navidrome doesn't have a built-in "Forgot Password" page, so if you're locked out you can reset your password from your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Reset a Forgotten Password

```sh
/app/navidrome user edit --user <username> --set-password
```

Enter and confirm the new password when prompted.

### List, Create or Promote Admin Users

```sh
/app/navidrome user list
/app/navidrome user create --username <username> --admin
/app/navidrome user edit --user <username> --set-admin
```

### Other Useful CLI Commands

```sh
/app/navidrome scan --full   # force a full library rescan
/app/navidrome doctor        # check SQLite database integrity (read-only)
```

:::note
Avoid running write commands (`user edit`, `user create`, `scan`) while a heavy library scan is already running, as SQLite may return a `database is locked` error.
:::

See the [official Navidrome CLI user docs](https://www.navidrome.org/docs/usage/admin/cli/user/) for more details.

## Multi-Library Setup

Navidrome supports [multiple libraries](https://www.navidrome.org/docs/usage/features/multi-library/) for separate collections with user-specific access controls. This can be useful for separating personal, family, friend, audiobook, or other collections.

On PikaPods, the default library uses `/music`. This library scans recursively, so adding another library inside `/music`, such as `/music/friend`, can cause duplicate entries because the default `/music` library will also see those files.

For additional libraries, use the separate `/libraries` folder instead. For example:

```txt
/music
/libraries/family
/libraries/friend
/libraries/audiobooks
```

Keep your main collection in `/music`, then create additional folders under `/libraries` and add them in Navidrome under _Settings > Libraries_. Each library should have its own non-overlapping folder.

## Advanced Configuration: Using navidrome.toml

Some advanced Navidrome settings, such as custom tag splitters for artist fields, can only be set via a configuration file (`navidrome.toml`) and not through environment variables.

### How to Use a Custom navidrome.toml

1. **Create your `navidrome.toml` file**

   - Example for custom artist splitters:
     ```toml
     [Tags.Artist]
     Split = ["/", " / ", " feat. ", " ft. ", "; "]
     ```
   - For all available options, see the [Navidrome configuration documentation](https://www.navidrome.org/docs/usage/configuration-options/#configuration-file).

2. **Upload the file to your pod**

   - Enable [SFTP access](/manage/files) for your pod.
   - Connect via SFTP and upload your `navidrome.toml` file to the `/data` directory.

3. **Restart your pod**
   - After uploading, restart your Navidrome pod from the PikaPods dashboard to apply the new settings.

**Note:**

- The configuration file must be named `navidrome.toml` and placed directly in the `/data` directory.
- Some settings (like default theme) may only apply to new users or require a fresh login (try incognito mode to test).
- If you encounter issues, double-check the file format and restart the pod again.

## Known Issues

### Performance Issues with Navidrome Pod

Some users have reported performance issues with their Navidrome pods, such as freezing, locking, and unresponsiveness when streaming music. These issues may occur when the default settings are not adjusted for larger music libraries or multiple users.

### Solution

To improve the performance of your Navidrome pod, consider adjusting the scan interval and resource allocation:

1. **Adjust Scan Interval**: Change the default scan interval from `@every 1min` to `@every 60m` to reduce the frequency of scans and alleviate performance issues.

   - Navigate to [**My Pods**](https://www.pikapods.com/pods).
   - Select your **Navidrome Pod**.
   - Click *⚙️ Edit Pod Settings* at the bottom-left of the pod card.
   - Go to *Env Vars* and update the `ND_SCANSCHEDULE` field to `@every 60m`.

2. **Increase Resources**: Consider increasing the RAM and CPU allocation for your pod. Users have found that allocating 1GB of RAM and an additional CPU can improve performance.
