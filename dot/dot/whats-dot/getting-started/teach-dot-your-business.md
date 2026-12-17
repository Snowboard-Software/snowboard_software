---
description: Tell Dot how your company defines its key numbers, with the help of Root.
---

# 3. Teach Dot your business

<figure><img src="../../../.gitbook/assets/getting-started-step3-teach.jpg" alt="A person writing in a notebook while a glowing dot reads along"><figcaption></figcaption></figure>

Dot can read your tables, but it does not yet know what your numbers mean. Does "sales" include shipping? Do returned orders count? In this step you tell it, with the help of Root, Dot's context agent.

## Meet Root

Open **Model** in the sidebar. Root sits in the panel on the left, headed **Context Agent**. If Dot turned tables on in step 2, a chat called **Getting started** waits under **Context Agent History** for you, the admin who connected the database. If it is not there, start a new chat with Root and tell it about your business.

Root lists the tables it turned on and asks what to learn first. Its suggestions come from your own tables. Pick the one that matters most to your business.

<figure><img src="../../../.gitbook/assets/getting-started-root-welcome.png" alt="Root lists the five tables it turned on and asks: What should I learn first? Options: Sales performance, Marketing returns, Product profitability, Connect my BI tool or dbt."><figcaption><p>Root suggests where to start, based on your tables.</p></figcaption></figure>

The first 10 credits of this chat are free.

## Answer Root's question

Root looks at your data and settles one or two definitions. When something is unclear, it asks you, with suggested answers. Click one, or type your own under **Other**.

<figure><img src="../../../.gitbook/assets/getting-started-root-question.png" alt="Root asks: should sales mean item value after discounts, counting only completed orders and excluding shipping?"><figcaption><p>Root asks before it decides what a number means.</p></figcaption></figure>

Answer this first question before you start asking Dot about your data. It takes a minute, and every later answer builds on it.

Root then writes what it learned into a **note**: your definition in words, and the tables, columns and joins that go with it. Dot reads this note whenever someone asks about the topic.

## Review and merge

Root works in a test environment, so nothing changes for anyone else yet. When it is done, it asks whether to make the change live.

1. Click **Review changes** at the bottom of the chat to see exactly what Root wrote.
2. If it looks right, click **Merge into Production** in the chat.

<figure><img src="../../../.gitbook/assets/getting-started-review-changes.png" alt="The review page shows the new note, line by line, with an Open proposal button"><figcaption><p>Every change Root makes is shown before it goes live.</p></figcaption></figure>

Once merged, the note appears under **Notes** on the Model page, and every answer uses it.

## Keep teaching

You can talk to Root at any time. Click **New Session** and tell it what you need in plain words, for example:

* "Active customers are customers with an order in the last 90 days."
* "Revenue always means net revenue in EUR."

Once your team uses Dot, Root also suggests changes on its own, for example after a wrong answer. Pick one person who reviews these suggestions once a week. A short weekly look keeps the list small and your definitions current.
* "Ignore the test orders where the customer email ends in @example.com."

You can also write a note yourself: on the Model page, click **Add Note**.

[More about Root →](../context-agent.md) · [More about notes →](../model/notes.md)

**Next:** [4. Ask your first questions →](ask-your-first-questions.md)
