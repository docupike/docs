# Relations

<!-- REVIEW (`cpm358`, 2026-12-09): draft from code v4.0.0-rc.5; QA FAILED (ID2-6284..6286), so this page is pending QA and may change. The Relations code of rc.4 and rc.5 is identical (fixes landed between rc.3 and rc.4). Screenshots from the documentation instance (4.0.0-rc.4, 2026-12-10). Fact sheet with sources: `fakten-up/relations.md`. -->

Starting with i-doit up 4.0, objects can be connected by **relations**.
A relation links two objects and has a **relation type**, for example _Location_ or _Software assignment_.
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

When an object is deleted, all of its relations are removed, system and manual relations alike.

<!-- REVIEW: archiving an object keeps its relations according to the QA notes of ID2-6285; not verified on an instance. -->

## Predefined relation types

i-doit up comes with the following relation types.
Each one comes with a relation rule that creates system relations from the attribute listed.

| Relation type | Attribute of the rule |
|---|---|
| Software assignment | Software (Installed software) |
| Operating system assignment | Operating system (Installed OS) |
| Location | Location (Location) |
| Contact assignment | Name (Contacts) |
| Contract assignment | Name (Contracts) |
| Person group membership | Name (Person groups) |
| IP network assignment | Network (IP networking) |
| Employer | Company (Employee) |
| Supernet | Supernet (Network definition) |
| Purchased from | Purchased at (Accounting) |
| Invoice approval | Approved by (Invoices) |
| Warranty contact | Vendor contact (Warranty) |

The attributes are shown as _Attribute (Category)_, as in the **Relation rules** table.
All predefined types have the direction **Normal**, and none of the rules is reversed.

<!-- REVIEW: labels resolved on the rc.4 test instance via `GET /api/v2/property/{path}` and `/api/v2/category/{id}`. The phase-1 note mentioned 14 types; code (`Version20260625120000.php`) and the test instance have 12. -->

The titles of the relation types are stored as entered and are not translated.

## View the relations of an object

1. Open the object.
2. In the sidebar of the [object details page](object-details.md), expand **Tools** and select **Relations**.

The table lists every relation in which the object is the source or the target:

![The Relations page of a server, opened via Tools > Relations in the sidebar. Above the table are the filters Type, Target, Direction, and Origin and the button "New relation". The table lists three system relations of the types Location, Operating system assignment, and Contact assignment, each with the direction "Depends on", the origin System, and the attribute that created it; their delete buttons are disabled.](../../img/user/basics/relations-object.png)


| Column | Content |
|---|---|
| **Type** | The relation type. |
| **Target** | The object on the other side of the relation. Use the button next to it to open the object in a new browser tab. |
| **Direction** | How the relation looks from the object you are viewing (see below). |
| **Origin** | **System** or **Manual**. |
| **Attribute** | For system relations: the attribute and category the relation comes from. Use the button next to it to open the category entry in a new browser tab. |

The **Direction** column shows one of the following values:

- **Depends on**: the object you are viewing is the source of the relation.
- **Required by**: the object you are viewing is the target of the relation.
- **Related to**: the relation type has the direction **Related to**, so the relation has no direction.

Use the filters **Type**, **Target**, **Direction**, and **Origin** above the table to narrow the list.
Each filter accepts several values.
Click **Clear** to remove all filters.

## Create a relation

1. Open the **Relations** page of the object as described above.
2. Click **New relation**.

    ![The dialog "New relation" with the required fields Type, Direction (preset to "Depends on"), and Target, and the buttons Save and Cancel.](../../img/user/basics/relations-new.png)

3. Select the **Type**.
4. Select the **Direction**:
    - **Depends on** makes the current object the source.
    - **Required by** makes the current object the target.

    If the relation type has the direction **Related to**, the **Direction** field is not shown.
5. Select the other object under **Target**.
6. Click **Save**.

The new relation appears with the origin **Manual**, on this object and on the target object.

<!-- REVIEW: the "Target" field is an object browser (`RelationTargetBrowser`, `cmdb.general.id`); exact interaction not checked in a browser. -->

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
| **Read relations** | Defined, but not checked anywhere in this version. |

Both rights belong to the **Relations** group on the rights page.
The administrator role holds them from the start.
See [Rights and permissions](../../admin/rights-and-permissions.md).

<!-- REVIEW: in v4.0.0-rc.5 creating and deleting manual relations (UI and `POST`/`DELETE /api/v2/relation`) checks no right and no object permission, and the Relations page is shown to every user. "Read relations" (`docu/relation/read`) is not evaluated. ID2-6286 asked for a decision on this and is closed; confirm with development before publishing. -->

## Configure relation types and rules

Administrators manage relation types and rules under **Settings > CMDB Configuration > Relations**.
The page needs the **Manage relations** right.

![The page Settings > CMDB Configuration > Relations with the sections "Relation types" (columns Title and Direction, button "New type") and "Relation rules" (columns Attribute, Type, and Reversed, button "New rule"), each listing the 12 predefined entries.](../../img/user/basics/relations-settings.png)

<!-- REVIEW: menu path and page checked on the documentation instance (4.0.0-rc.4, same Relations code as rc.5, 2026-12-10). -->

### Relation types

The **Relation types** table lists all types with **Title** and **Direction**.

To create a type, click **New type**, enter a **Title**, select a **Direction**, and save.
To change a type, click its edit button.

The **Direction** of a type can be one of the following:

| Direction | Effect |
|---|---|
| **Normal** | Default. Relations show **Depends on** or **Required by**. |
| **Reverse** | Stored with the type. |
| **Bidirectional** | Stored with the type. |
| **Related to** | Relations of this type have no direction. They show **Related to**, and the **Direction** field is not offered when creating a relation. |

<!-- REVIEW: in v4.0.0-rc.5 only "Related to" (value 3) changes the behavior (`relationFlow.ts`, `CreateRelationModal.tsx`); "Reverse" and "Bidirectional" are stored but not evaluated anywhere. Clarify with development what they are meant to do. -->

A relation type that is still used by a relation rule or by a relation cannot be deleted.
In that case the dialog **Can't delete relation type** shows how many rules and manual relations use the type, and in which tenants objects with relations of this type exist.
Assign a different type to those rules, or delete them and the manual relations, then delete the type.
System relations disappear together with their rule.

### Relation rules

The **Relation rules** table lists all rules with **Attribute**, **Type**, and **Reversed**.

To create a rule, click **New rule** and fill in the following fields:

- **Attribute**: the attribute that refers to another object.
    Only attributes that point to objects can be selected.
- **Type**: the relation type of the relations the rule creates.
- **Reversed**: **No** makes the object holding the attribute the source of the relation.
    **Yes** makes it the target.

When you save a new rule, i-doit up also applies it to the data that already exists.
When you change the type of a rule, all relations the rule created get the new type.
When you delete a rule, all relations it created are removed.

**Attribute** and **Reversed** cannot be changed after the rule has been created.
To change them, delete the rule and create a new one.

## API

Relations, relation types, and relation rules are available in the REST API under `/api/v2/relation`, `/api/v2/relation-type`, and `/api/v2/relation-rule`.
In addition, `GET /api/v2/relation/by-object/{object}` returns the relations of one object, and `GET /api/v2/relation/deep/{object}` follows relations across several objects (default depth 5).
Changing relation types and rules requires the **Manage relations** right.
System relations cannot be changed or deleted through the API.

## Further readings

- [Object details](object-details.md)
- [Object tools](object-tools.md)
- [Categories and attributes](categories-and-attributes.md)
- [Rights and permissions](../../admin/rights-and-permissions.md)
- [API](../../dev/api.md)
