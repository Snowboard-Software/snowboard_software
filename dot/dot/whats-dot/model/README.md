---
description: Train Dot on your data model, semantic layer, documentation, ...
---

# Model

Every good analysis is not just based on writing SQL, but on understanding how your business relates to the data you capture. The Model page is where the data team configures:

* Which data should Dot have access to?
* What does each table, column and row represent?
* What are existing analyses that can be build upon?

{% hint style="info" %}
**Edit safely with environments.** Every change here — selecting data, writing descriptions, defining relationships — can be made inside an [Environment](../environments.md): an isolated copy of the model where you preview changes against real questions, then merge to production when you're ready.
{% endhint %}



## Select Data 

**Datasource**\
In the **Data Sources** list, turn on the **Active** switch for each table or explore Dot should use.

<figure><img src="../../../.gitbook/assets/grafik (14).png" alt="" width="257"><figcaption></figcaption></figure>



**Fields**

Click a table to open it, then turn on the fields Dot should know about. The switch at the top turns all fields on or off.

<figure><img src="../../../.gitbook/assets/grafik (12).png" alt=""><figcaption></figcaption></figure>

## **Describe Data**

When you turn a table on, Dot writes descriptions and fetches sample values for it. To refresh them, open the table and click **Scan**. Scan saves its results itself. Click **Save** after your own edits.




## Define Relationships / Joins

Joining data across different tables is really powerful because it allows us to answer much more broad questions about our business. However, joining data correctly is requires a good understanding of the relationships between your tables.

To ensure Dot avoids join fan-outs or the chasm trap, you can predefine relationships. 

Add a relationship with **Table**, **Key(s)**, **Type**, **Other Table** and **Other Key(s)**. The type is **Foreign Key** for a plain join, or **Shared Dimension** for tables with a many-to-many relationship, which Dot combines by aggregating on the shared dimension instead of joining.

Note: 

* a foreign key can be composed key, consisting of multiple columns
* foreign keys should usually refer to primary or natural keys

**Example**

<figure><img src="../../../.gitbook/assets/grafik (32).png" alt=""><figcaption></figcaption></figure>

Given the data model above, you want to define 2 Relationships:

* For Orders
  * Table `Orders`, Key(s) `user_id`, Type Foreign Key
  * Other Table `Users`, Other Key(s) `id`
* For OrderItems
  * Table `OrderItems`, Key(s) `order_id`, Type Foreign Key
  * Other Table `Orders`, Other Key(s) `id`

