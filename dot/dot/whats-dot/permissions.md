---
description: permissive or restrictive, however you like it
---

# Permissions

## Roles in Dot

Choose a role under **Settings > Users**. Only admins can change roles.

* **Admin** manages workspace settings, people, connections and the data model.
* **Modeler** manages the data model. Admins can adjust [modeler permissions](#modeler-permissions) for each workspace.
* **User** can ask questions and use the apps shared with them.

<figure><img src="../../.gitbook/assets/role-tooltip.png" alt=""><figcaption><p>Users page with role descriptions tooltip</p></figcaption></figure>

### Access Matrix

These are the defaults for a new workspace.

| Feature | Admin | Modeler | User |
|---|:---:|:---:|:---:|
| Chat | Yes | Yes | Yes |
| History | Yes | Yes | No |
| Model page | Yes | Yes | No |
| Evaluations | Yes | Yes | No |
| Advanced Settings | Yes | No | No |
| Connections | Yes | Syncs only | No |
| Billing | Yes | No | No |
| Users | Yes | Group membership only | No |

## Modeler Permissions

Only admins can change these permissions. Switch to the workspace you want to change, then go to **Settings > Advanced Settings > Modeler Permissions**. The main workspace and each sub-workspace have separate settings.

**Can modelers create app folders?** Yes, when **Can manage all apps like an admin** is on. This gives modelers control over every app in that workspace. There is no separate permission for creating folders. It leaves table access rules and other workspaces unchanged.

New workspaces start with all 12 permissions on. Workspaces created before August 13, 2026 kept the settings they had when the defaults changed. Some permissions added later also start off in existing workspaces. Check the switches in each workspace to see what applies there.

| Setting | What a modeler can do |
|---|---|
| Skills tab visible to modelers | Open the Skills tab. |
| History page visible to modelers | Open History and its Adoption metrics. |
| Unrestricted chat access for modelers | Open all user chats in the workspace. With this off, modelers can open their own chats and explicitly shared chats within their groups. |
| Can create and run evaluations | Create evaluations and spend credits running them. |
| Can trigger and schedule connection syncs | Open Connections to start a sync or set a schedule. |
| Can manage access group membership | Add and remove workspace users, including themselves and admins, from access groups. |
| Can test row-level security as a user | See a user's groups, attribute values and how many rows a table rule lets them see. |
| Can merge changes to production | Merge an environment or accept chat changes into production. |
| Can review Root's proposals | Review, merge or reject anyone's proposals. |
| Can resolve data gaps | See, take ownership of and resolve anyone's data gaps. |
| Can revert to a previous commit | Restore workspace documentation from Version History. |
| Can manage all apps like an admin | Create, rename and move folders, set folder permissions, and edit, publish, archive, rename, move or delete any app. |

Unrestricted chat access also lets modelers review proposals and resolve data gaps. To remove either permission, turn off both unrestricted chat access and the corresponding switch.

## Data Access Control

Groups manage who gets access to what data. A user can only query a table if they share at least one group with that table.

* A user can belong to multiple groups and a table can also belong to multiple groups.
* By default, new tables are assigned the group `all_users` and new users are also added to this group.
* An admin can configure that new users don't automatically get the `all_users` group if your organization operates on a "need to know" basis.

To manage groups for a table, open the table on the Model page and click the **Access** tab.

<figure><img src="../../.gitbook/assets/access-groups.png" alt=""><figcaption><p>Access groups for a table on the Model page</p></figcaption></figure>

## Row Level Permissions

Groups can also be used to apply row-level filtering on tables.

To enable row level permissions, open a table on the Model page, go to the **Access** tab, enable the **Row Level Permissions** toggle, and specify a where clause template.

The where clause should contain the placeholder `${groupname}`, which is replaced by the user's first group name at query time. You can also use `${all_groupnames}` to match against all of a user's groups.

**Examples**

```sql
-- Filter by a single group
WHERE '${groupname}' = country_code

-- Map group names to values
WHERE CASE '${groupname}' WHEN 'germany' THEN 'DE' WHEN 'france' THEN 'FR' END = country_code

-- Match any of the user's groups
WHERE country_code IN (${all_groupnames})
```

<figure><img src="../../.gitbook/assets/row-level-permissions.png" alt=""><figcaption><p>Row Level Permissions configuration on the Access tab</p></figcaption></figure>
