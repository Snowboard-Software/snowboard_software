---
description: Connect Dot to Power BI semantic models with one click
---

# Power BI Semantic Layer

Connect Dot to your Power BI semantic models to query your measures and dimensions using natural language. Dot syncs your workspaces, datasets, measures, and columns—including their descriptions—so you can ask questions about your data without writing DAX.

{% hint style="info" %}
**Requirements**

* **Power BI Premium or Premium Per User (PPU)** capacity is required
* "Dataset Execute Queries REST API" must be enabled in your tenant settings
* You must have access to the workspaces you want to sync
{% endhint %}

## Connect to Power BI

<figure><img src="../../../.gitbook/assets/powerbi-connector.png" alt="Power BI connection settings"><figcaption></figcaption></figure>

1. Go to **Settings → Semantic Layers → Power BI**
2. (Optional) Enter a **Workspace ID** to sync only that workspace, or leave it empty to sync all workspaces you have access to
3. Click **Connect with Microsoft**
4. Sign in with your Microsoft account and grant access
5. Dot will start syncing your semantic models

{% hint style="success" %}
**Finding your Workspace ID**

Open your workspace in Power BI. The Workspace ID is in the URL:
`https://app.powerbi.com/groups/{workspace-id}/...`
{% endhint %}

## What Gets Synced

When you connect Power BI, Dot imports:

* **Workspaces** — appear as schemas in Dot
* **Datasets / Semantic models** — appear as tables
* **Measures and columns** — with their descriptions and data types
* **Relationships** — connections between tables

Dot periodically re-syncs to pick up new or changed models. You can also trigger a manual sync from the connection settings.

## Limitations

{% hint style="warning" %}
**Known limitations**

* **Premium or PPU capacity required** — datasets on shared capacity cannot be queried via the API
* **Row-Level Security (RLS) not supported** — datasets with RLS enabled cannot be queried
* **Personal workspaces not supported** — "My Workspace" cannot be accessed via OAuth
* **Maximum 100,000 rows per query** — larger result sets are truncated
{% endhint %}

## Troubleshooting

When a model stops syncing, the sync log says why. Go to **Settings → Connections**, find the Power BI card under **Semantic Layers**, and click **Last synced …** to open the log. Each model that failed has its own line. Look up the message below.

You only need to sign in again for the last message on this list. For the others, Dot is still signed in and Power BI refuses the request.

### "…is in a blocked state"

Power BI refuses to run the semantic model. This usually means the workspace lost its Premium features, for example when a Premium Per User trial or a Fabric trial capacity ended. Reports in Power BI can keep working, because they only need a Pro license. Dot reads the model over the XMLA endpoint, which needs Premium.

To fix it:

1. Check the license of the Microsoft account you connected Dot with. In the Microsoft 365 admin center, go to **Users → Active users**, select the account and open **Licenses and Apps**. It needs **Power BI Premium Per User**, unless the workspace runs on a Premium or Fabric capacity.
2. In Power BI, open the workspace settings and check the workspace type. It must be Premium Per User, Premium or a Fabric capacity.
3. Refresh the semantic model once in Power BI. After a license change, Power BI keeps a model blocked until it is refreshed.
4. Click **Sync** on the Power BI card in Dot.

### "XMLA permission denied for dataset"

Power BI did not let Dot read the model's structure over the XMLA endpoint. One of these is missing:

* The workspace is on Premium Per User, Premium or a Fabric capacity.
* For a Premium Per User workspace: the account you connected with has a Premium Per User license.
* The account has **Build** permission on the semantic model. Contributors, Members and Admins of the workspace have it.

Fix the missing piece, then click **Sync** on the Power BI card.

### "No cached Microsoft token found"

Dot's Microsoft sign-in has expired, usually after 90 days without use, or the requested permissions were never granted. On the Power BI card, click **Edit**, then **Connect with Microsoft**, and sign in again.
