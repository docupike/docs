# Relations

Starting with i-doit up 4.0, objects can be connected by **relations**.
A relation links two objects and has a **relation type**, for example _Location_ or _Software assignment_.
One object is the **source** of the relation, the other one the **target**.

This page explains the two kinds of relations, how to view, create, and delete relations on an object, and how administrators configure relation types and rules.

## System and manual relations

Every relation has an **Origin**:

- **System** relations are created by i-doit up from a **relation rule**.
    A rule watches an attribute that refers to another object, for example the parent location in the **Location** category.
    As soon as you assign an object there, i-doit up creates the relation.
    When you remove the assignment, the relation is removed as well.
- **Manual** relations are created by a user on the object.

You cannot change or delete a system relation directly.
To remove it, change the data it comes from, for example remove the assignment in the category.

Archiving an object keeps its relations.
When an object is deleted, all of its relations are removed, system and manual relations alike.

## Predefined relation types

i-doit up comes with the following relation types.
Each one comes with a relation rule that creates system relations from the attribute listed.

| Relation type | Reverse title | Attribute of the rule |
|---|---|---|
| Software assignment | Installed on | Software (Installed software) |
| Operating system assignment | Operating system of | Operating system (Installed OS) |
| Location | Location of | Location (Location) |
| Contact assignment | Contact for | Name (Contacts) |
| Contract assignment | Contract for | Name (Contracts) |
| Person group membership | Group member | Name (Person groups) |
| IP network assignment | Network member | Network (IP networking) |
| Employer | Employee | Company (Employee) |
| Supernet | Subnet | Supernet (Network definition) |
| Purchased from | Supplier of | Purchased at (Accounting) |
| Invoice approval | Invoice approver for | Approved by (Invoices) |
| Warranty contact | Warranty contact for | Vendor contact (Warranty) |

The attributes are shown as _Attribute (Category)_, as in the **Relation rules** table.
All predefined types have the direction **Directed** and a reverse title, for example **Installed on** for **Software assignment**.
In none of the rules is the referenced object the source.

The titles of the relation types are stored as entered and are not translated.

## View the relations of an object

1. Open the object.
2. In the sidebar of the [object details page](object-details.md), expand **Tools** and select **Relations**.

The table lists every relation in which the object is the source or the target:

![The Relations page of the server srv-app-02. Above the table are the button "New relation" and the filters Type, Target, Direction, and Origin. The table lists three manual relations, each with a delete button: "Depends on" to srv-app-03 with the direction Outgoing, "Required by" to srv-app-04 with the direction Incoming, and "Connected to" to sw-access-02 with the direction Undirected.](../../img/user/basics/relations-object.png)

| Column | Content |
|---|---|
| **Type** | The relation type. For incoming relations, the reverse title of the type, if it has one. |
| **Target** | The object on the other side of the relation. Use the button next to it to open the object in a new browser tab. |
| **Direction** | How the relation looks from the object you are viewing (see below). |
| **Origin** | **System** or **Manual**. |
| **Attribute** | For system relations: the attribute and category the relation comes from. Use the button next to it to open the category entry in a new browser tab. |

The **Direction** column shows one of the following values:

- **Outgoing**: the object you are viewing is the source of the relation.
- **Incoming**: the object you are viewing is the target of the relation.
- **Undirected**: the relation type has the direction **Undirected**, so the relation has no direction.

Use the filters **Type**, **Target**, **Direction**, and **Origin** above the table to narrow the list.
Each filter accepts several values.
Click **Clear** to remove all filters.

If the object has no relations, the page shows _No relations for this object._
If no relation matches the filters, it shows _No relations match the selected filters._

If you are not permitted to read the target object, the **Target** column shows a prohibition icon and **No permission** instead of the title.
There is no button to open the object.
Type, direction, and origin of the relation remain visible.

## Create a relation

1. Open the **Relations** page of the object as described above.
2. Click **New relation**.

    ![The dialog "New relation" with the required fields Type (set to "Depends on"), Direction (preset to "Depends on" with an arrow pointing right), and Target with the object browser button next to it, and the buttons Save and Cancel.](../../img/user/basics/relations-new.png)

3. Select the **Type**.
4. Select the **Direction**:
    - The option with the title of the type (arrow pointing right) makes the current object the source.
    - The option with the reverse title of the type (arrow pointing left) makes the current object the target.

    Before you select a type, the field shows **Outgoing**.
    If the relation type has the direction **Undirected**, the **Direction** field is not shown.
5. Select the other object under **Target**.
    Type part of its name and pick it from the suggestions, or click the button next to the field to open the **Object browser**.
    In the object browser, select the object and click **Next**.
6. Click **Save**.
    The button is available as soon as **Type** and **Target** are filled.

The new relation appears with the origin **Manual**, on this object and on the target object.

Manual relations cannot be edited on the **Relations** page.
To change one, delete it and create it again.

## Delete a relation

1. Open the **Relations** page of the object.
2. Click the delete button in the row of the relation.
3. Confirm **Delete relation?** with **Yes, delete**.

Only manual relations can be deleted.
For system relations the delete button is disabled and shows the hint **Handled by system**.

## Rights

| Right | What it allows |
|---|---|
| **Manage relations** | Open **Settings > CMDB Configuration > Relations** and create, change, and delete relation types and relation rules, also through the API. |

The right belongs to the **Relations** group on the rights page.
The administrator role holds it from the start.
See [Rights and permissions](../../admin/rights-and-permissions.md).

Users without **Manage relations** can still view the **Relations** page of an object.
For them, the button **New relation** and the delete buttons are not shown.

Access to the relation entries of objects is controlled by permissions.
In the dialog **Create new permission**, select the category **Relations** in the field **Category**.
See [Permissions](../../admin/permissions.md).

## Filter objects by relation

In the [Finder](../finder/finder.md), you can filter objects by their relations.
In the dialog **Set filter**, select the category **Relations** and one of the attributes **Direction**, **Origin**, **Target**, or **Type**.

## Configure relation types and rules

Administrators manage relation types and rules under **Settings > CMDB Configuration > Relations**.
The page needs the **Manage relations** right.

![The page Settings > CMDB Configuration > Relations with the sections "Relation types" (columns Title and Direction, button "New type") and "Relation rules" (columns Attribute, Type, and Referenced object is source, button "New rule"). The types table lists the 12 predefined types with the direction Directed plus the custom types "Depends on" (Directed) and "Connected to" (Undirected); the rules table lists the 12 predefined rules with the value No.](../../img/user/basics/relations-settings.png)

Each row has an edit button and a delete button.
Deleting asks for confirmation with **Yes, delete**.

### Relation types

The **Relation types** table lists all types with **Title** and **Direction**.

To create a type, click **New type**, enter a **Title** and optionally a **Reverse title**, select a **Direction**, and save.
To change a type, click its edit button.

The **Reverse title** names the relation as seen from the target object, for example **Installed on** for **Software assignment**.
Incoming relations show the reverse title.
The reverse title is not shown in the **Relation types** table, only in the dialog of the type.

The **Direction** of a type can be **Directed** or **Undirected**:

| Direction | Effect |
|---|---|
| **Directed** | Default. Relations show **Outgoing** or **Incoming**. |
| **Undirected** | Relations of this type have no direction. They show **Undirected**, and the **Direction** field is not offered when creating a relation. |

A relation type that is still used by a relation rule or by a relation cannot be deleted.
In that case the dialog **Can't delete relation type** shows how many rules and manual relations use the type, and in which tenants objects with relations of this type exist.
Use the button in the row of a tenant to open these objects in the finder, filtered by the criterion _Relation type: &lt;title&gt;_.

![The dialog "Can't delete relation type" for a predefined type. It reads "This relation type is still used by 1 relation rule." and "To delete it, assign a different relation type there or delete those entries." Below is a table with the columns Action, Tenant, and Number of objects, listing the tenant Default with 3 objects, and the button Close.](../../img/user/basics/relations-type-in-use.png)

Assign a different type to those rules, or delete them and the manual relations, then delete the type.
System relations disappear together with their rule.

### Relation rules

The **Relation rules** table lists all rules with **Attribute**, **Type**, and **Referenced object is source**.

To create a rule, click **New rule** and fill in the following fields:

- **Attribute**: the attribute that refers to another object.
    Only attributes that point to objects can be selected.
- **Type**: the relation type of the relations the rule creates.
- **Referenced object is source**: **No** makes the object holding the attribute the source of the relation.
    **Yes** makes the referenced object the source.

When you save a new rule, i-doit up also applies it to the data that already exists.
When you change the type of a rule, all relations the rule created get the new type.
When you delete a rule, all relations it created are removed.

**Attribute** and **Referenced object is source** cannot be changed after the rule has been created.
To change them, delete the rule and create a new one.

## API

Relations, relation types, and relation rules are available in the REST API under `/api/v2/relation`, `/api/v2/relation-type`, and `/api/v2/relation-rule`.
In addition, `GET /api/v2/relation/by-object/{object}` returns the relations of one object, and `GET /api/v2/relation/deep/{object}` follows relations across several objects (default depth 5).

Through the API, a relation can also carry custom attributes, and `PUT /api/v2/relation/{id}` changes the type and the attributes of a manual relation.
`GET /api/v2/relation/by-object/{object}` accepts `offset` and `limit` (default and maximum 10000) and returns the total number of relations of the object.
The object search accepts the filter fields `relation.object.type` (relation type ID), `relation.object.target` (object ID), `relation.object.direction` (`outbound`, `inbound`, or `related`), and `relation.object.origin` (`system` or `manual`).

Listing all relations with `GET /api/v2/relation` and changing relation types and rules require the **Manage relations** right.
System relations cannot be changed or deleted through the API.
An unknown relation type is rejected.

## Further readings

- [Object details](object-details.md)
- [Object tools](object-tools.md)
- [Categories and attributes](categories-and-attributes.md)
- [Rights and permissions](../../admin/rights-and-permissions.md)
- [API](../../dev/api.md)
