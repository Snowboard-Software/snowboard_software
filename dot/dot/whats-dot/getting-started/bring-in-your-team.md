---
description: Invite colleagues, decide their role, add Dot to Slack or Teams and schedule a report.
---

# 6. Bring in your team

<figure><img src="../../../.gitbook/assets/getting-started-step6-team.jpg" alt="Four people at their laptops connected to a shared glowing dot"><figcaption></figcaption></figure>

Dot is most useful when the whole team asks it questions. In this step you invite colleagues and bring Dot to where they already work.

## Decide who becomes an admin

Open **Settings → Users** before you invite anyone. Two switches at the top decide how people join:

* **Allow Other Registrations**: anyone with your company's email domain can sign up and join on their own. On by default.
* **Default new users to admin role**: everyone who joins becomes an admin, including the people you invite. On by default.

<figure><img src="../../../.gitbook/assets/getting-started-users.png" alt="Settings, Users: Allow Other Registrations and Default new users to admin role are on. Two users, both Admin. An invite field with Send Invites."><figcaption><p>Here a colleague signed up with the same email domain and joined as an admin.</p></figcaption></figure>

Admins can change connections, users and billing. If only a few people should do that, turn off **Default new users to admin role**. New people then join as users, and you make someone an admin when needed. Turning the switch off does not change anyone who already joined. Change their role in the table.

Dot has three roles:

* **Admin**: full access, including settings, connections, users and billing.
* **Modeler**: looks after the data model and sees chat history, without settings or billing.
* **User**: asks questions.

[More about roles and permissions →](../permissions.md)

## Invite colleagues

1. On **Settings → Users**, type their email addresses into **Invite Team Members**, separated by spaces.
2. Click **Send Invites**.

Each person gets an email with an **Accept invitation** button. The invitation expires after 14 days. If you set up SSO, the button says **Continue with SSO** instead.

If an invitation does not arrive, ask the person to check their spam folder. With SSO, also check that your identity provider assigns the Dot app to them. People without that assignment cannot sign in, even with an invitation.

## Add Dot to Slack or Teams

People ask Dot in Slack or Microsoft Teams the same way they ask in Dot.

**Slack**

1. On **Settings → Connections**, open the **Slack** card.
2. Click **Add Dot to Slack** and approve it in Slack. In many companies only a Slack admin may approve new apps. Find out who that is before you start.
3. In a Slack channel, add Dot and mention it, for example: "@Dot how many orders did we get yesterday?"

<figure><img src="../../../.gitbook/assets/getting-started-slack.png" alt="The Slack card with the Add Dot to Slack button"><figcaption></figcaption></figure>

**Microsoft Teams**

1. On **Settings → Connections**, open the **Teams** card.
2. Click **Add Dot to Teams** to add the app to your organization.
3. Enter your **Teams Tenant ID** and click **Save**.

<figure><img src="../../../.gitbook/assets/getting-started-teams.png" alt="The Teams card: Add Dot to Teams and Teams Tenant ID"><figcaption></figcaption></figure>

[Set up Slack →](../../integrations/slack-and-teams/slack.md) · [Set up Microsoft Teams →](../../integrations/slack-and-teams/microsoft-teams.md)

## Schedule a report

Any answer can come back on its own, every day, week or month. Dot runs the question again each time, so the numbers are fresh.

1. Under an answer, click **Schedule**.
2. Under **To**, add email addresses, or a Slack or Teams channel once those are connected.
3. Choose how often under **Every**.
4. Click **Test** to send one copy to these recipients now. It can take a couple of minutes to arrive.
5. Click **Schedule**.

<figure><img src="../../../.gitbook/assets/getting-started-schedule.png" alt="Schedule message: To, Name, Each run, Every day at a time, Only send when, Test and Schedule buttons"><figcaption></figcaption></figure>

With **Only send when…** Dot sends the report only when something happens, for example when sales drop below a target.

[More about scheduling →](../scheduling.md)

## You're set up

Your team can now ask Dot questions about your data, and Dot uses your definitions to answer them. From here:

* Keep teaching Root whenever a definition is missing. [Maintaining Dot →](../maintaining-dot.md)
* Ask Dot to build a dashboard. [Build apps →](../apps/README.md)
* Watch your credits on **Settings → Billing**. [Agent Compute Credits →](../agent-compute-credits.md)
