---
title: Access Pod Files (SFTP)
description: With PikaPods, all data is under your control. Here you learn how to directly access your files using SFTP.
sidebar:
  label: Access Files (SFTP)
  order: 2
---

Most apps keep the files you add in permanent storage, called *volumes*. Volumes live outside your pod and persist across updates and configuration changes. E.g. a photo app will usually keep the pictures you upload in such a volume. This has the benefit that you can easily upload or download those files.

## Accessing Pod Files Using SFTP

SFTP is a way to securely transfer files between your computer and a server. It's similar to FTP, but uses encryption. To access your pod's files, first enable SFTP in the pod's settings on the *⚙️ Edit Pod Settings* > *Files* tab (1) and turn on "Enable SFTP Access" (2). This will display the details you need to connect:

- Hostname: This is the `.pikapod.net` domain of your pod. E.g. `eager-beaver.pikapod.net`
- Port: This is always 22, which is the default port for SFTP
- Username: Usually something like `p9999`
- Password: A randomly generated password

<img class="screenshot" src="/manage/files/pikapods-enable-sftp-access.webp" alt="Files tab with the Enable SFTP Access switch turned on and the SFTP login details shown below it" width="1600" height="636" loading="lazy" />

Then use any SFTP client to connect to the displayed hostname. Some popular SFTP clients:

- [FileZilla](https://filezilla-project.org/): free, Windows, macOS, Linux
- [WinSCP](https://winscp.net/eng/index.php): free, Windows
- [Cyberduck](https://cyberduck.io/): free, macOS
- [Rclone](https://rclone.org/sftp/): free, Unix command line, good for larger transfers
- [OpenSSH SFTP](https://man.openbsd.org/sftp): free, Unix command line, included with OpenSSH

The first time you connect, you may be prompted to verify the server signature. This lets you be certain you're connecting to the correct server in the future.

Here are the keys we deploy. Those will be the same for all servers.

```text
3072 SHA256:pKUIT/ITOIp3xjvnQHhOyKgNC+Xd0xUSUR35pXPYwik (RSA)
256 SHA256:3J+hd0oGw8WFNQs4hzQfqXFxjaj63M5+xo9vDJxIkjs (ECDSA)
256 SHA256:NxFGy3MAKP6FlZQS3QlOf7FWmxhNUQcD8u4PGWpOJ4M (ED25519)
```

Also note that you can only _write_ to subfolders, like `data` or `music` that you may see. You can **not** add files in the top folder, since those wouldn't be accessible in your pod.

Files starting with a dot (like `.config`) may be hidden in your SFTP client. If you don't see any files, try changing the setting to show hidden files.
