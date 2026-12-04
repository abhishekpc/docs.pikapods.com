---
title: Database Access
description: Databases are like the brain of an app. While it's not usually needed, at PikaPods you always have the option to edit, import or export the app's database directly.
sidebar:
  label: Database Access
  order: 3
---

Many apps we offer need a database to keep settings and user data. PikaPods provides a local database to each pod that needs it. This gives the best speed, while still allowing us to take daily backups for you.

## Edit the Pod's Database

Advanced users can directly access the database of certain apps to make small edits or import/export data.

**Enabling Database Access**

1. Navigate to *⚙️ Edit Pod Settings* > *Database*. Start with the gear icon on your pod card.

   <img class="screenshot" src="/manage/database/pikapods-adminer-demo-1-edit-pod-settings.webp" alt="Pod card with the gear icon for Edit Pod Settings highlighted" width="1600" height="639" loading="lazy" />

2. You will find an "Enable Database Access" switch. Toggle it to enable or disable database access, depending on your needs.

3. Enabling it will display a login link, the username and database name, and a password. The link opens Adminer, a web-based tool to browse and edit the database.

   <img class="screenshot" src="/manage/database/pikapods-adminer-demo-2-enable-database-access.webp" alt="Database tab with the Enable Database Access switch turned on and the login details shown below it" width="1600" height="639" loading="lazy" />

4. On the Adminer login page, enter the username, password and database name from your pod settings, then select **Login**.

   <img class="screenshot" src="/manage/database/pikapods-adminer-demo-3-adminer-login.webp" alt="Adminer login form with the server, username, password and database fields and the Login button highlighted" width="1104" height="495" loading="lazy" />

5. You can now browse the database. Pick a table from the sidebar or from the list of tables.

   <img class="screenshot" src="/manage/database/pikapods-adminer-demo-4-browse-tables.webp" alt="Adminer table overview with the table links in the sidebar and the table list highlighted" width="1600" height="1051" loading="lazy" />

:::note
This feature may not be available for all apps. Some apps use SQLite databases, which can be accessed using [SFTP](/manage/files#accessing-pod-files-using-sftp) to retrieve the database file. Open *⚙️ Edit Pod Settings* > *Files* and turn on "Enable SFTP Access".
:::

**Security Considerations**

For improved security, it's essential to keep the database access feature disabled when you're not actively using it. This helps protect your data and minimize potential security risks.

:::note
For MongoDB apps like Rocket Chat in PikaPods, each pod has an individual MongoDB instance. Access its data by enabling SFTP and pausing the pod (*More > Pause Pod*), as the data is mounted directly into [SFTP](/manage/files#accessing-pod-files-using-sftp). This method is tailored for MongoDB's distinct setup and differs from the handling of SQL databases.
:::

## Import and Export the Pod's Database

After enabling database access, you can use the import and export features of Adminer to replace the whole database, if needed. In fact it would be better to export the database before you make any changes to it. Be sure the pod is paused (*More > Pause Pod*) when doing this.

To export the database:

1. Select **Export** in the Adminer sidebar.
2. Choose the output and format. Select *save* as the output to download a file.
3. Select the **Export** button.

<img class="screenshot" src="/manage/database/pikapods-adminer-demo-5-export-database.webp" alt="Adminer export page with the Export link, the output options and the Export button highlighted" width="1300" height="900" loading="lazy" />
