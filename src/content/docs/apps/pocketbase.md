---
title: PocketBase
description: "Tips and fixes for running PocketBase on PikaPods: first-time admin setup, resetting superuser passwords and unlocking access."
---

PocketBase is an open-source backend in a single file, with a realtime database, authentication, file storage, and an admin dashboard. Once you have [deployed PocketBase on PikaPods](https://www.pikapods.com/apps/pocketbase), here are a few common scenarios you might face. Anything else is covered in the [official PocketBase docs](https://pocketbase.io/docs/).

## First-Time Admin Setup

The quickest way to create your first superuser account is from your pod's [Shell](/manage/shell):

1. Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.
2. Run:

   ```sh
   pocketbase superuser upsert <email> <password>
   ```

3. Open your pod's admin dashboard at `https://<YOUR_POD_SLUG>.pikapod.net/_/` and log in with those credentials.

### Alternative: Using the Setup URL in Logs

Starting with PocketBase version 0.23.x, you can also use the one-time setup link printed on first start:

1. After creating your PocketBase pod, go to [Troubleshooting > Logs](/manage/debug#check-logs) on your pod card
2. Look for a line containing a URL that starts with `http://0.0.0.0:8090/_/#/pbinstal/` followed by a JWT token

   ![PocketBase setup token in logs](/img/pocketbase-token-logs.png)

3. Copy this URL and replace `http://0.0.0.0:8090` with your pod's URL (`https://<YOUR_POD_SLUG>.pikapod.net`)
4. Open the modified URL in your browser to access the setup page
5. Follow the on-screen instructions to create your admin account

## Reset Superuser Password and Unlock Access

You can recover superuser access from *Troubleshooting > Shell* ([Shell](/manage/shell)):

- **Reset a forgotten superuser password** (updates the password if the email exists, or creates a new superuser if not):

  ```sh
  pocketbase superuser upsert <email> <new-password>
  ```

- **Generate a One-Time Password (OTP)** if MFA/OTP is enabled and email delivery isn't working:

  ```sh
  pocketbase superuser otp <email>
  ```

- **Clear superuser IP allowlist restrictions** if you locked yourself out via *Settings > Application > Superuser IPs*:

  ```sh
  pocketbase superuser ips
  ```

:::note
If the command doesn't find your data directory automatically, pass `--dir=/pb_data` (or the path to your `pb_data` folder).
:::

See the [official PocketBase production guide](https://pocketbase.io/docs/going-to-production/) for more details.
