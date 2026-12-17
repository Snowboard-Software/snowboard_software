---
description: Use Dot where you get work done
---

# Slack

<figure><picture><source srcset="../../../.gitbook/assets/front-dark.png" media="(prefers-color-scheme: dark)"><img src="../../../.gitbook/assets/front-ligth.png" alt=""></picture><figcaption></figcaption></figure>

## Add @Dot to Slack

You need to be a Dot admin to connect Slack.

1. Go to **Settings → Connections** and open the **Slack** card under **Communication**.
2. Click **Add Dot to Slack** and approve the app in Slack. In many companies only a Slack admin may approve new apps, so ask yours if Slack asks for approval.

<figure><img src="../../../.gitbook/assets/getting-started-slack.png" alt="The Slack card in Settings, Connections, with the Add Dot to Slack button and the Slack Team ID field"><figcaption><p>The Slack card in Settings → Connections</p></figcaption></figure>

3. Add Dot to a channel, for example with `/invite @Dot`, and mention it there: "@Dot how many orders did we get yesterday?"

Dot links your Slack workspace by itself when the person who installed it is a Dot admin with the same email domain. Otherwise, Dot answers in Slack that you need to add your Slack team ID. Open the **Slack** card again, enter your **Slack Team ID** (it starts with T), and click **Save settings**. For Slack Enterprise Grid, also enter the **Slack Enterprise ID**.


<figure><img src="../../../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>





### Slack Data Handling

What Dot reads

* Only messages where someone mentions @Dot. If you mention Dot in a thread, it also reads the earlier messages in that thread. By default it then keeps answering new replies in that thread.
* Dot does not read unrelated channel messages.



Private channels

* Adding Dot to a private channel does not let it read the channel's history. It only reads threads where someone mentions it.
* Dot can only see messages where it’s invoked or within threads it’s participating in.
* Non-Dot messages remain invisible to Dot.



Direct messages (optional)

* Direct messages are off until an admin turns on **Allow direct messages** on the **Slack** card. These interactions are stored like channel interactions and are auditable.



Retention & admin audit

* We securely store only interactions involving Dot to provide context and auditability.
* Admins and modelers can review them under **History** in the sidebar.
* Workspace data deletion is available on request.

## Tips for talking with Dot

1. To start a new topic, begin a new thread with `@Dot` in a channel.
2. Follow-up questions in the same thread use the whole thread as context, so you don't need to mention `@Dot` again. Dot skips replies that mention another person. Admins can turn this off with **Autoreply in channel threads** on the **Slack** card.
3. If Dot didn't get it right, just rephrase your question.
4. You can upload files (CSVs, spreadsheets) and Dot will analyze them.
5. Ask Dot to create charts, generate PowerPoint presentations, or schedule recurring reports.

### Next Steps

See [Channel Routing](channel-routing.md) to route specific channels to different workspaces.





