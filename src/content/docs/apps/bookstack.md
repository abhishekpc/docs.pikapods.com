---
title: BookStack
description: "Tips and fixes for running BookStack on PikaPods: recovering admin access, resetting 2FA, advanced settings, sending emails and image upload errors."
---

BookStack is a self-hosted wiki platform that organizes content into shelves, books, chapters, and pages. Here are a few tips and fixes for [BookStack](https://www.pikapods.com/apps/bookstack) pods hosted on PikaPods. The [official BookStack docs](https://www.bookstackapp.com/docs/) cover the full feature set.

New to BookStack? Start with our [BookStack tutorial](/tutorials/documentation/bookstack-1-basics).

## Recover Admin Access and Reset 2FA From the Shell

If you're locked out of BookStack (for example, without email configured for password resets) or lost your two-factor authentication (MFA) device, you can run BookStack's Artisan commands from your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Create a New Admin User

BookStack doesn't have a direct CLI password-reset command. Instead, create a temporary admin user and use it to reset passwords in the web UI:

```sh
php /app/www/artisan bookstack:create-admin
```

Enter the name, email and password when prompted, then log in with the new account and update your original user under *Settings > Users*.

### Reset 2FA (MFA) for a User

```sh
php /app/www/artisan bookstack:reset-mfa --email="user@example.com"
```

### Update Stored URLs After Changing Your Domain

If you changed your pod's domain (and updated `APP_URL` in `/config/www/.env`), update existing hardcoded links and image URLs in the database. Take a [backup](/manage/backup) first:

```sh
php /app/www/artisan bookstack:update-url https://old-url.example.com https://new-url.example.com
```

See the [official BookStack admin commands docs](https://www.bookstackapp.com/docs/admin/commands/) for additional maintenance commands like `bookstack:regenerate-search` and `bookstack:cleanup-images`.

## Edit Advanced Settings
Many BookStack settings are configured via its `.env` file. To edit this file, find it in `/config/www/.env` using [SFTP](/manage/files). This path already contains a pre-populated settings file. If you can't see the file, please make sure your SFTP client shows hidden files, also known as dotfiles.

## Sending Emails
BookStack doesn't always require emails, but uses it for select features, like forgotten passwords. Available options can be found [here](https://www.bookstackapp.com/docs/admin/email-webhooks/) and you can add them to the `.env` file, as described above. For email providers and the details you need, see our [email FAQ](/faq/technical#sending-emails).

## Failures When Uploading Images
If you see errors when uploading images, check the pod's Nginx logs for memory errors. They can be found in `config/log/nginx/error.log` after enabling [SFTP](/manage/files#accessing-pod-files-using-sftp). If you see something like `PHP Fatal error:  Allowed memory size of 134217728 bytes exhausted`, it can help to increase the pod's internal memory limit, which is separate from the pod's limit.

To do so enable [SFTP](/manage/files#accessing-pod-files-using-sftp) and add this line at the end of `config/php/php-local.ini`:

```
memory_limit = 512M
```

Then restart the pod to apply the new setting.
