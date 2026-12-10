# Category Builder

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten from the code of `4.0.0-rc.5` (`js/src/pages/Settings/Category`, `routes/settings/index.yaml`, `GET /api/v2/property-type`) and the documentation instance (4.0.0-rc.4, 2026-12-10). Screenshots show unsaved states: nothing was saved on the instance, so the save notifications, the error banner, and the dialog "Save changes and delete attributes" are described from the code only. -->

The **Category Builder** is the editor for categories in i-doit up.
You use it to create a [custom category](custom-categories.md) and to change the attributes of an existing category, including the categories that ship with i-doit up.
This page describes the screen, the attribute types, and the attribute settings.
The validations of an attribute have their own page, [Attribute validation](attribute-validation.md).

## Requirements

- **Right:** You need the right **Manage Categories** in the **CMDB** rights, see [Rights and permissions](rights-and-permissions.md).
    The Category Builder and the list **Settings > CMDB Configuration > Categories** are only reachable with this right.
- **License:** Creating categories and attributes is limited by the metrics **Custom categories** and **Custom properties**, see [Licenses](licenses.md#metrics-of-i-doit-up).
    When a limit is reached, **New category** and the attribute type buttons are disabled.
    The **Validations** section is only shown when the license includes the metric **Validation**.

## Open the Category Builder

Open **Settings** from the user menu (top right) and go to **CMDB Configuration > Categories**.

- To create a category, click **New category +** above the list.
    The Category Builder opens with the heading **Create category**.
- To change a category, select it in the list and click **Edit category** next to its name.
    The Category Builder opens with the heading **Edit category**.

The arrow next to the heading leads back to the previous page.
If you leave the Category Builder with unsaved changes, i-doit up asks: _You will lose all unsaved work. Are you sure you want to leave this page?_

## Layout

![The Category Builder for a new category named "Maintenance contract". On the left are the fields Name, Type (Single value), and Classes, and below them the heading "Add attribute to category" with buttons for the attribute types, grouped into Text attributes, Number attributes, and Pulldown attributes. The middle area shows the name of the category and the banner "Start building your category". On the right, the area "Attribute Settings" reads "Select an attribute to see and adjust its setting."](../img/admin/category-builder-new.png)

The Category Builder has three areas:

| Area | Content |
|---|---|
| Left | The settings of the category and the buttons that add attributes. |
| Middle | The attributes of the category in the order in which users see them. Click an attribute to select it. |
| Right, **Attribute Settings** | The settings and validations of the selected attribute. |

**Save** next to the heading saves the category with all attributes.
Nothing is stored before you click **Save**.

## Category settings

| Field | Description |
|---|---|
| **Name** | Required, at most 255 characters. For categories that ship with i-doit up, the name cannot be changed. |
| **Type** | **Single value**: one set of values per object. **Multi value**: a list of entries per object. The type can only be changed as long as the category has no attributes. |
| **User can create multiple entries at once** | Only for **Multi value**. Allows users to add several entries in one step. |
| **Classes** | The [classes](../user/basics/classes.md) whose objects show the category. You can also assign the category to classes later, see [Create custom classes](custom-classes.md#add-or-remove-categories). |

The buttons for the attribute types appear as soon as the category has a name.
Until then, the banner _Getting started_ asks for the name.

## Attribute types

Click a button under **Add attribute to category** to add an attribute of that type at the end of the list.
The new attribute is selected immediately, so that you can enter its title on the right.

| Group | Button | Input for users | Type-specific settings |
|---|---|---|---|
| Text attributes | **Short text** | One line of text | **Prefix**, **Suffix** |
| | **Long text** | Several lines of text | none |
| | **Masked text** | Text that is shown masked, for example a password | **Prefix**, **Suffix** |
| | **Url** | A web address | none |
| | **E-Mail** | An e-mail address | none |
| Number attributes | **Number** | A number | **Prefix**, **Suffix** |
| | **Date** | A date (`YYYY-MM-DD`) | none |
| | **Time** | A time | none |
| | **Date and time** | A date with a time | none |
| | **Currency** | An amount | **Currency**, **Show as prefix** |
| | **Phone** | A phone number | none |
| Pulldown attributes | **Dialog+** | One value from a list that users can extend | **Pulldown options** |
| | **Multi dialog+** | Several values from a list that users can extend | **Pulldown options** |
| | **Single select pulldown** | One value from a fixed list | **Pulldown options** |
| | **Multi select pulldown** | Several values from a fixed list | **Pulldown options** |
| Object reference attributes | **Single object** | A link to one object | **Classes for object scope** |
| | **Multi object** | Links to several objects | **Classes for object scope** |
| Other attributes | **True/False** | Yes or no | **True value**, **False value** (default _Yes_ and _No_) |
| | **Color** | A color | none |

<!-- REVIEW (`cpm358`, 2026-12-10): the difference between "Dialog+" (users extend the list) and "Single select pulldown" (fixed list) is concluded from the names and from i-doit; the option components `DialogPlusOptions` and `SingleSelectOptions` were not traced into the object view. -->

**Classes for object scope** limits the objects users can select to the chosen classes.
If no class is selected, users can select any object they have permissions or rights for.

The available validations differ per type, see [Attribute validation](attribute-validation.md#validations-per-attribute-type).

## Attribute settings

![The Category Builder with three new attributes: Date, Number, and Short text. The Short text attribute is selected and titled "Contract number". On the right, the Attribute Settings show the fields Attribute title, Prefix, and Suffix, the check boxes Hide attribute and Disable attribute, and the section Validations with General validations, Operator validations (Minimum Length, Maximum Length), and Other validations (Regular expression, Case insensitive).](../img/admin/category-builder-attribute.png)

| Setting | Description |
|---|---|
| **Attribute title** | Required for new attributes, at most 255 characters. Shown as the label of the field. For attributes that ship with i-doit up, the title is fixed. |
| Type-specific settings | See the table [Attribute types](#attribute-types). |
| **Hide attribute** | Hides the attribute. In the category list, hidden attributes are listed under **Hidden Attributes**. |
| **Disable attribute** | Deactivates the attribute. Not available for attributes that i-doit up requires. |
| **Validations** | Rules that a value must meet, see [Attribute validation](attribute-validation.md). |

<!-- REVIEW (`cpm358`, 2026-12-10): what "Hide attribute" and "Disable attribute" change for users on the object (hidden in the category form, kept or removed in reports and the API, existing values) was not checked on the instance, because that needs a save. Code: `GeneralSettings.tsx` sets `hidden` and `status` (`STATUS_INACTIVE`). -->

In the middle area, a hidden attribute shows an eye icon and a disabled attribute a crossed-out circle.

## Arrange and remove attributes

- **Change the order:** drag an attribute by the handle on its left side to the new position.
- **Remove a new attribute:** click the trash icon of the attribute.
    It disappears immediately, because it was never saved.
- **Remove a saved custom attribute:** click the trash icon of the attribute.
    The attribute is marked for deletion, and the banner _Attribute will be permanently deleted from this category after saving._ appears.
    **Restore** undoes the mark.
    When you click **Save**, the dialog **Save changes and delete attributes** lists the attributes and warns that this cannot be undone.

Attributes that ship with i-doit up are marked **System attribute** and cannot be removed.

!!! warning "Data loss"
    Deleting an attribute deletes its values in all objects.
    This may lead to data loss or dependency issues and cannot be undone.

## Change a category that ships with i-doit up

You can open any category with **Edit category**, also the categories that ship with i-doit up, for example **Contract**.

![The Category Builder with the heading "Edit category" for the category Contract. The Name field shows "Contract" and cannot be changed, the Classes field contains the class Contract. Every attribute in the middle is marked "System attribute" with a lock icon. The attribute Contract ID is selected, and the Attribute Settings on the right show the fixed title, the check boxes Hide attribute and Disable attribute, and the validations Minimum Length, Maximum Length, and Regular expression.](../img/admin/category-builder-standard-category.png)

For such a category you can:

- assign it to further classes or remove classes,
- reorder, hide, or disable its attributes,
- add validations to its attributes,
- add custom attributes.

You cannot rename the category, change its type, or remove its system attributes.

<!-- REVIEW (`cpm358`, 2026-12-10): whether custom attributes on categories that ship with i-doit up are intended for customers and survive updates is a product decision (Martin). The code allows it: the attribute buttons are shown for every existing category (`CategorySettings.tsx`, condition `title || attributesCount > 0 || !isNew`). -->

## Save

Click **Save**.
Before anything is sent, i-doit up checks the name of the category and the titles of all attributes.
If one is missing or too long, the notification **Saving failed** appears and the fields are marked.

After a successful save, the notification **Category created** or **Category updated** appears.
A new category then appears in the list **Settings > CMDB Configuration > Categories**, in the group **Assigned to classes** or **Not yet assigned to classes**.

## Limits and pitfalls

- The type of a category (**Single value** or **Multi value**) is locked as soon as the category has an attribute.
    Decide on the type first.
- A category without classes does not appear on any object.
- Validations are only shown and only take effect if the license includes **Validation**.

<!-- REVIEW (`cpm358`, 2026-12-10): on the documentation instance, the Attribute Settings of a new "Long text" attribute show the text "Component not found" (screenshot `shots/B/b8_Long_text.png`). Cause in the code: `GET /api/v2/property-type` returns `docu.control.options.MultiLineTextOptions`, which is not exported in `js/src/controls/Options/index.ts`. Reported in the findings for development. -->

## Further readings

- [Creating custom categories](custom-categories.md)
- [Attribute validation](attribute-validation.md)
- [Create custom classes](custom-classes.md)
- [Manage classes and collections](class-collection-management.md)
- [Categories and attributes](../user/basics/categories-and-attributes.md)
