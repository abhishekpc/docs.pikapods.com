---
title: Flarum
description: "Tips and fixes for running Flarum on PikaPods: installing extensions, clearing cache, sending emails and changing the admin user."
---

Flarum is a modern, extensible forum software with a clean, fast interface. Here are a few tips and fixes for [Flarum](https://www.pikapods.com/apps/flarum) pods hosted on PikaPods. For anything not covered here, see the [official Flarum docs](https://docs.flarum.org/).

## Installing Extensions

The easiest way to install extensions and persist them across pod updates is from your pod's [Shell](/manage/shell). Open *Troubleshooting > Shell* on your pod card and run:

```sh
extension require <vendor/package-name>
```

To remove or list persisted extensions:

```sh
extension remove <vendor/package-name>
extension list
```

These helper commands automatically update `/data/extensions/list` so your extensions survive restarts and updates. See the [docker-flarum extension docs](https://github.com/crazy-max/docker-flarum#manage-extensions) for details.

You can also install extensions from the web UI via the pre-installed [Extension Manager](https://github.com/flarum/extension-manager) under *Administration > Features > Extension Manager*. If an extension installed through the UI isn't persisted automatically, add its `vendor/package-name` on a new line in `/data/extensions/list` via [SFTP](/manage/files#accessing-pod-files-using-sftp).

## Troubleshooting From the Shell

If your forum behaves unexpectedly after installing or updating an extension, open *Troubleshooting > Shell* ([Shell](/manage/shell)) and clear Flarum's cache:

```sh
php /opt/flarum/flarum cache:clear
```

Other helpful maintenance commands from the [official Flarum console docs](https://docs.flarum.org/console/):

```sh
php /opt/flarum/flarum assets:publish   # republish frontend assets
php /opt/flarum/flarum migrate          # run pending database migrations
php /opt/flarum/flarum info             # show Flarum, PHP and extension versions
```


## Sending Emails

You need the SMTP details of an email provider, as described in our [email FAQ](/faq/technical#sending-emails). Then log in to the Flarum forum as an administrator and follow these steps:

1. Go to **Administration > Email**.
2. Under **Choose a Driver**, select **SMTP**.
3. Fill in the following settings:
   - **Addresses:** The email address from which the emails will be sent.
   - **Host:** The hostname of your SMTP server.
   - **Port:** The port number of your SMTP server. Typically `465` (for SSL) or `587` (for TLS)
   - **Encryption:** The encryption type. Typically `ssl` (for port 465) or `tls` (for port 587).
   - **Username:** The username for your SMTP server.
   - **Password:** The password for your SMTP server.
4. Click the **Save** button.

Once you have completed these steps, Flarum will be able to send its verification emails.

:::tip
If you receive an error message when sending the test email, please check your SMTP settings carefully and make sure that they are correct.
:::

## Changing Initial Admin User

You MUST set up [email with SMTP](#sending-emails) before editing the initial admin user.

**Step 1: Change username**

1. Go to **Administration > Users**.
2. Click the **Edit** button next to the user `flarum` (default admin user).
3. In the new popup, change the username to the desired one.
4. Click **Save Changes**.

**Step 2: Change email**

1. Go to **Profile > Settings**.
2. Under **Account**, click **Change Email**.
3. In the popup, change the email in the first field, and enter the account password (default `flarum`) in the second field.
4. Click **Save Changes**.
5. You will now receive a confirmation email to the new email address. Click the link in the email to verify the changes.

**Step 3: Change password**

1. Go to **Profile > Settings**.
2. Under **Account**, click **Change Password**.
3. In the popup, click **Send Password Reset Email** and check your email.
4. You will now receive a password reset email to your account email. Click the link in the email to reset your password.
