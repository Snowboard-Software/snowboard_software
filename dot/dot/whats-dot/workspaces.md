---
description: Separate environments for different teams
---

# Workspaces

Workspaces are isolated environments within your organization—separate users, data connections, and permissions, but shared billing.

**Use cases**: Team separation (Sales vs Finance), client isolation, regional data separation, testing environments.

### Creating a Workspace

*Org admins only*

1. **Settings → Workspaces → Create Workspace**
2. Enter a **Workspace Name** and, if you like, a **Display Name**. To start from a copy, tick **Copy from an existing workspace** and pick the **Source workspace**
3. Done

A copy brings over Apps, connections, model context, skills, settings, and notes. Data, schedules, and shared links stay in the source. Copying a large workspace can take minutes, so the dialog shows a progress log while it works.

<figure><img src="../../.gitbook/assets/workspace-create-dialog.png" alt=""><figcaption><p>Create a new workspace with optional data copying</p></figcaption></figure>

You can have up to 10 workspaces on the Free plan and up to 200 on a paid plan.

### Sharing usage limits

By default each workspace sets its own weekly credit limits, so a person with a seat in three workspaces gets three allowances. In the main workspace, go to **Settings → Users → Usage Limits** and turn on **Share these limits with all workspaces** to give each person one allowance across all of them. Workspaces then show the main workspace's limits read-only, and usage counts across every workspace. The switch appears once the main workspace has at least one workspace. See [Agent Compute Credits](agent-compute-credits.md).

### Switching Workspaces

Click the workspace name at the bottom of the sidebar (it says **Switch workspace** underneath) and pick another workspace. You only see it if you belong to more than one workspace.

<figure><img src="../../.gitbook/assets/workspace-switcher.png" alt=""><figcaption><p>Switch between workspaces from the sidebar</p></figcaption></figure>

To open a workspace by default when you sign in, click the star next to it in the **Switch Workspace** dialog. Admins can also set a person's default workspace under **Settings → Users**.

### Adding Users

1. In the main workspace, go to **Settings → Workspaces**, find the workspace and click **Manage Users**.
2. Under **Select User**, search for someone already in your organization, choose a role (**User**, **Modeler** or **Admin**) and click **Add User**.

Workspace admins can also add people from inside the workspace: open **Settings → Users**, enter their emails under **Add Users to Workspace** and click **Add Users**. People added this way join as Admin, unless you turn off **Default new users to admin role** in that workspace.

People who are only in a workspace can't see the main workspace. To give someone access to it, open **Settings → Workspaces**, click **Manage Users** on **Main Workspace**, select them and click **Restore Access**.

### Slack & Teams Routing

Route specific channels to workspaces. See [Channel Routing](../integrations/slack-and-teams/channel-routing.md).
