---
description: Connect your database so Dot can answer questions about your own data.
---

# 2. Connect your data

<figure><img src="../../../.gitbook/assets/getting-started-step2-connect.jpg" alt="A database connected by a cable to a glowing dot"><figcaption></figcaption></figure>

Dot answers questions by running queries on your data. In this step you connect your database, and Dot learns what is in it.

## Before you start

Have these ready:

* **A read-only database user.** Dot only needs to read. A user that can only run `SELECT` keeps your data safe.
* **Access to the right schemas.** Dot sees only the tables this user may read. Grant it every schema Dot should use, and nothing more. If the user can read too little, Dot finds only a table or two. If it can read everything, the first sync takes long and lists tables nobody needs.
* **The connection details**: host, port, database name, username and password. Your database admin has them.
* **Access through your firewall.** If your database only accepts known addresses, allow Dot's IP addresses: `5.78.211.110` (US) and `178.105.217.177` (EU). Allowing both is fine.

## Connect

Type passwords and tokens only into the connection form. Never paste them into a chat, an email or a shared channel.

1. Go to **Settings**. It opens on **Connections**.
2. Search for your database, for example "postgres", and click its card.
3. Fill in the form. The fields differ a little per database.
4. Click **Connect**.

<figure><img src="../../../.gitbook/assets/getting-started-postgres-form.png" alt="The Postgres form with Host, Port, Database, Username, Password, Schemas, SSL Mode and Network"><figcaption><p>The Postgres form. Schemas is optional: list the ones Dot should read, or leave it empty for all.</p></figcaption></figure>

Each database has its own page with the exact fields, for example [Snowflake](../../integrations/databases/snowflake.md), [BigQuery](../../integrations/databases/bigquery.md) or [Postgres](../../integrations/databases/postgres.md). [See all databases →](../../integrations/databases/README.md)

## Watch the sync

Dot connects and reads your tables right away. A log at the bottom of the screen shows its progress. Dot writes a short description of every table it turns on.

<figure><img src="../../../.gitbook/assets/getting-started-sync-log.png" alt="Sync Logs ending with: Synced 5 tables. Turned on 5 of 5 tables. Model your data button."><figcaption><p>When the sync is done, the log says which tables Dot turned on.</p></figcaption></figure>

If you connect your company's first database before anyone else has started chatting, Dot picks up to ten of the most useful tables and turns them on, so Dot starts focused. Every other table starts off. If colleagues were already chatting, every table starts off: turn on the ones you need on the **Model** page. When the log says it is done, click **Model your data**.

You can turn any table on or off later on the **Model** page, with the switch in the **Active** column.

Syncing copies only the structure: table names, columns and a few sample values. Your data stays in your database. Every question runs a fresh query, so answers always use your latest data.

## If something goes wrong

* **The connection fails.** Check the firewall first: are Dot's IP addresses allowed? Then check the host, the port and the **SSL Mode**. Most cloud databases need SSL. A database on your own network may not support it.
* **Dot finds fewer tables than you expect.** The database user cannot read the others. Grant it access to those schemas, then sync again.
* **Some BigQuery tables fail.** Tables that read from Google Sheets or Cloud Storage need extra access: share those files or buckets with the service account you gave Dot too.

## No database at hand?

You can still try Dot with your own data:

* **A file.** On **Connections**, use the **Upload file** card for a CSV or Excel file. Anyone can also attach a file to a chat. [More about files →](../../integrations/files.md)
* **A Google Sheet.** Share the sheet as "Anyone with the link" and paste its URL into the **Google Sheets** card. [More about Google Sheets →](../../integrations/databases/google-sheets.md)

## Do you use dbt or a BI tool?

If your team already defines its metrics in dbt, Looker, Power BI, Tableau or a similar tool, connect it as well, after the database. Dot then learns your definitions instead of guessing them. See [Semantic Layers](../../integrations/semantic-layers/README.md), [BI Tools](../../integrations/bi-tools/README.md) and [dbt Core](../../integrations/code-repositories/dbt-core.md).

**Next:** [3. Teach Dot your business →](teach-dot-your-business.md)
