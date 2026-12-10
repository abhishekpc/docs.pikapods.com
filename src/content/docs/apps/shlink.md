---
title: Shlink
description: "Tips and fixes for running Shlink on PikaPods: accessing the dashboard and generating an API key."
---

Shlink is a self-hosted, open-source URL shortener. It consists of an API server and uses a separate web client for management. Here are a few tips and fixes for [Shlink](https://www.pikapods.com/apps/shlink) pods hosted on PikaPods. For anything not covered here, see the [official Shlink docs](https://shlink.io/documentation/).

## Accessing the Dashboard

To manage your Shlink instance, use the official web client at [app.shlink.io](https://app.shlink.io):

1.  Click **Add a server**.
2.  **URL**: Enter your PikaPod URL (e.g., `https://your-pod.pikapod.net`).
3.  **API Key**: Use the `INITIAL_API_KEY` found in *⚙️ Edit Pod Settings* > *Env Vars*.
4.  Click **Create server**.

## Manage API Keys From the Shell

You can generate, list and revoke API keys directly from your pod's [Shell](/manage/shell). Make sure the pod is running, then open *Troubleshooting > Shell* on your pod card.

### Generate a New API Key

```sh
shlink api-key:generate
```

You can also give the key a label with `--name="Dashboard access key"` or set an expiration date with `--expiration-date=YYYY-MM-DD`.

:::note
Copy the generated key right away — Shlink hashes API keys before storing them, so the plaintext key is only shown once.
:::

Use the generated key to connect at [app.shlink.io](https://app.shlink.io).

### List or Disable API Keys

To see all existing API keys and their names:

```sh
shlink api-key:list
```

To revoke a key by its name:

```sh
shlink api-key:disable <name> --by-name
```

For more details and role options, see the [official Shlink authentication docs](https://shlink.io/documentation/rest-api/authentication/).
