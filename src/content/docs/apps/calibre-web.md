---
title: Calibre Web
description: "Tips and fixes for running Calibre Web on PikaPods: resetting passwords, uploading and reading books."
---

Calibre Web is a web app for browsing, reading, and downloading e-books from a Calibre library. This help page addresses common scenarios for users who have [deployed Calibre Web on PikaPods](https://www.pikapods.com/apps/calibre-web). Refer to the [official Calibre Web docs](https://github.com/janeczku/calibre-web/wiki) for complete documentation.

## Reset Password

If you've forgotten your admin or user password, you can reset it from your pod's [Shell](/manage/shell):

1. Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.
2. Run:

   ```sh
   python3 /app/calibre-web/cps.py -p /config/app.db -s '<username>:<new-password>'
   ```

   Replace `<username>` (default admin is `admin`) and `<new-password>` with your values, keeping the single quotes if your password contains special characters.

3. Wait for the `Password for user '<username>' changed` confirmation, then log in with the new password.

:::note
Always include `-p /config/app.db` so the command updates your pod's persistent database.
:::

See the [LinuxServer.io Calibre-Web docs](https://docs.linuxserver.io/images/docker-calibre-web/) for more details.

## Uploading Books

To enable uploading books from the web interface, go to _Admin > Edit Basic Configuration > Feature Configuration > Enable Uploads_. Then click _Save_. After this, an _Upload_ button will appear in the top-right corner.

## Reading Books

To enable reading books from the web interface, go to _Admin > Edit Basic Configuration > External Binaries_ and set the value as follows:

- *Path to Calibre binaries*: `/usr/bin/`
- _Path to Kepubify E-Book Converter_: `/usr/bin/kepubify`

Finally, allow viewing books in _Admin > Users > Edit Users > Allow View_. After this a "Read in Browser" button will appear when opening the book.
