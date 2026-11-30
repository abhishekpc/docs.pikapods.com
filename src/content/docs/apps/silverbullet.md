---
title: SilverBullet
description: "Tips and fixes for running SilverBullet on PikaPods: login credentials and updating to 3.0."
---

SilverBullet is a self-hosted, programmable note-taking app built on Markdown. This help page addresses common scenarios for users who have [deployed SilverBullet on PikaPods](https://www.pikapods.com/apps/silverbullet). The [official SilverBullet docs](https://silverbullet.md/) cover the full feature set.

## SilverBullet Login Credentials

- **Pods created before version 2.11:** You had set a username and password when the pod was created. This can't be changed from the control panel.
- **Pods created on version 2.11 or later:** You set your username and password yourself, in SilverBullet's setup wizard.

On SilverBullet 3.0, manage accounts in the Dashboard at `/.dashboard`.

## SilverBullet 3.0

SilverBullet 3.0 always runs in multi-space mode. Accounts, spaces and access are now managed in the built-in **Dashboard**, not through environment variables.

### Updating From 2.x

- The first time you open the pod after the update you will see a **migration wizard** instead of your notes. Sign in with your existing username and password (the `SB_USER` variable).
- Your notes stay at the same address. Behind the scenes, your files move into a `spaces/notes` folder inside the data folder. It is recommended to switch to the “native” git sync support you can configure via the web UI at a per-space level.

### After the Update

- Manage accounts, spaces and access at `/.dashboard`.
- Settings such as `SB_USER`, `SB_AUTH_TOKEN`, `SB_READ_ONLY`, `SB_INDEX_PAGE` and `SB_SPACE_IGNORE` no longer have any effect. Change these in the Dashboard instead.

### Using More Than One Space

- A space bound to `/` owns the whole address, so it can't share it with other spaces under a path like `/work`.
- To add a second space, you have to move all your spaces to paths such as `/notes` and `/work`. And in this case, there is no space at `/` (of your domain).
- If no space is at `/`, opening the pod URL takes you to the Dashboard login. SilverBullet has no home page that sits above your spaces.

### Memory

3.0 adds full-text search, and an optional semantic search that uses extra memory. If your pod runs out of memory, leave semantic search off.

Even when you enable the Runtime API together with the MCP, it spins up headless Chrome instances that will take up ~300+MB of RAM each. 

Keep notes of these things when you enable these new AI features.
