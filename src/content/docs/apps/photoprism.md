---
title: PhotoPrism
description: "Tips and fixes for running PhotoPrism on PikaPods: resetting passwords, disabling 2FA, syncing from mobile apps, importing via WebDAV and upload size."
---

PhotoPrism is an AI-powered, self-hosted photo management app for browsing, organizing, and sharing your library. This help page addresses common scenarios for users who have [deployed PhotoPrism on PikaPods](https://www.pikapods.com/apps/photoprism). Refer to the [official PhotoPrism docs](https://docs.photoprism.app/) for complete documentation.

New to PhotoPrism? Start with our [PhotoPrism tutorial](/tutorials/photo/photoprism-1-basics).

## Reset Password and Manage Users From the Shell

If you've forgotten your PhotoPrism password or lost access to two-factor authentication (2FA), you can recover your account from your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Reset a Forgotten Password

```sh
photoprism passwd admin
```

Enter and confirm the new password when prompted. Replace `admin` with another username if needed (run `photoprism users ls` to list existing usernames).

### Disable 2FA

```sh
photoprism users mod --disable-2fa admin
```

Place all flags before the username. Changes made from the CLI can take up to 15 minutes to take effect due to session caching — to apply them immediately (or clear stuck sessions), run:

```sh
photoprism auth reset --yes
```

### Create an Admin User

```sh
photoprism users add --role admin --superadmin <username>
```

You will be prompted to set a password for the new user.

See the [official PhotoPrism user CLI docs](https://docs.photoprism.app/user-guide/users/cli/) and [2FA docs](https://docs.photoprism.app/user-guide/users/2fa/) for more commands.

## Sync from Mobile Apps

The official PhotoPrism site already has a [guide](https://docs.photoprism.app/user-guide/sync/mobile-devices/) on how to sync with different mobile apps. For PikaPods specifically, the settings are as follows for WebDAV-based sync:

- **Server**: Your PikaPods domain. E.g. `eager-beaver.pikapod.net`
- **Port**: `443`
- **Login**: Always `admin` (until multi-user support is added)
- **Password**: The password used to log into PhotoPrism. Set as `PHOTOPRISM_ADMIN_PASSWORD` when setting up the pod and then editable from the PhotoPrism settings page.
- **Directory**: `/originals/` or `/import/`
- **Use SSL**: Should be enabled

Automatic indexing will only start some minutes after upload. You can still follow the upload progress on *Library > Logs*.

Example:

[<img src="/img/photoprism-example-photosync.png" alt="PhotoPrism PhotoSync WebDAV settings example" width="250" />](/img/photoprism-example-photosync.png)


## Import from WebDAV Storage (e.g. Nextcloud)

It's possible to import pictures from a remote WebDAV location, which e.g. Nextcloud (also available on PikaPods) can provide. Here are the steps:

1. Add a PhotoPrism pod (make sure to configure the name and password)
2. Log in as admin with "admin" and the password that you just generated
3. Click on the user profile avatar in the bottom left
4. Navigate to the "Services" tab and click "Connect"
5. Open a new tab and log into your previously set up Nextcloud page
6. Click on your user profile in the top right
7. Navigate to the "Security" tab
8. At the bottom, type "photoprism" into "App name" and click "Create new app password" (save this for later)
9. Navigate to the "Files" tab in Nextcloud
10. In the bottom left, click on "Files settings"
11. Copy the WebDAV address
12. Head back to the PhotoPrism tab and paste in the WebDAV URL, user, and password
13. Enable Directory sync by clicking the little sync button on the remote. Choose the appropriate folder and interval
14. Give the server a couple of hours to copy and index all files.


## Maximum Upload Size

PikaPods does not impose a maximum upload limit. PhotoPrism itself applies two
separate size limits, both defaulting to 1000 MB (1 GB):

- `PHOTOPRISM_UPLOAD_LIMIT`: the maximum total size of files uploaded through the web interface, in MB.
- `PHOTOPRISM_ORIGINALS_LIMIT`: the maximum size of any single media file, in MB. This applies to all media files when they are indexed, not only web uploads. Files larger than this are skipped even when added over WebDAV or placed directly in the originals folder.

Both limits apply to web uploads, so to upload larger files you generally need to raise both. To allow 2 GB, set each to `2000`. To remove the limits entirely, set each to `-1`.

To change these values:

- Open the PikaPods control panel.
- Click *⚙️ Edit Pod Settings*.
- Navigate to the *Env Vars* tab.
- Set `PHOTOPRISM_UPLOAD_LIMIT` and `PHOTOPRISM_ORIGINALS_LIMIT` to your desired
  value in MB.
- Click "Save".

The maximum upload limit will be updated to the desired value.

