---
title: Discourse
description: "Tips and fixes for running Discourse on PikaPods: resetting passwords, disabling 2FA, installing plugins and setting up email."
---

Discourse is an open-source discussion and community forum platform. Once you have [deployed Discourse on PikaPods](https://www.pikapods.com/apps/discourse), here are a few common scenarios you might face. Full documentation is in the [official Discourse docs](https://meta.discourse.org/c/documentation/10).

## Reset Password and Disable 2FA From the Shell

You can reset an admin or user password, create an admin account or disable two-factor authentication (2FA) using Discourse's Rake tasks in your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Reset a Password or Create an Admin Account

```sh
bundle exec rake admin:create
```

Enter an existing user's email and answer `Y` when prompted to reset their password (and optionally grant admin privileges), or enter a new email address to create a new admin account. See the [Discourse admin creation guide](https://meta.discourse.org/t/create-an-admin-account-from-the-console/17274).

### Disable 2FA for a Locked-Out User

```sh
bundle exec rake "users:disable_2fa[USERNAME]"
```

Replace `USERNAME` with the user's username. Keep the double quotes around the task name. See the [Discourse 2FA recovery guide](https://meta.discourse.org/t/disable-2fa-via-console/147668).

### Other Useful Rake Tasks

```sh
bundle exec rake "api_key:create_master[DESCRIPTION]"   # generate a master API key
bundle exec rake posts:rebake                           # re-render Markdown posts to HTML
bundle exec rake search:reindex                         # rebuild the search index
```

:::note
On large forums, `posts:rebake` and `search:reindex` may exceed the Shell's 10-minute timeout. For large sites, use `bundle exec rake posts:rebake_uncooked_posts` to resume in batches.
:::

## Installing Extensions

You can enable, disable and manage extension settings in the admin interface under _Admin > Plugins_.

To install new plugins:

1. Get the plugin source code from the plugin's GitHub repository. Either by cloning it or downloading the code as a zip via _Code > Download ZIP_.
2. Upload the plugin folder via [SFTP](/manage/files) into `/plugins`.
3. Restart the pod. This will detect the plugin and compile related web assets.
4. Now the new plugin should show up in _Admin > Plugins_. (Restarting Discourse can take a few minutes.)

## Sending Emails

You need the SMTP details of an email provider, as described in our [email FAQ](/faq/technical#sending-emails). To set up email for your Discourse pod:

1. Configure SMTP-related fields (`SMTP_*`) in your pod settings by going to the [PikaPods dashboard](https://www.pikapods.com/pods), clicking *⚙️ Edit Pod Settings* at the bottom-left of your pod's card, and navigating to the *Env Vars* tab.

2. After configuring SMTP, you must also update the email settings in the Discourse admin panel:
   - Go to _Admin > Site Settings_
   - Search for "notification email" to find the setting
   - Update this setting to match your sending domain
   - This setting controls the domain used in the "From" address for outgoing emails

If you encounter relay errors like "Relay not permitted" or "You can only send using [yourdomain.com]", make sure both your SMTP settings and the notification email address in Discourse settings match your authorized sending domain.
