# Categories and attributes

A **category** groups related information about an object, for example _General_, _Location_, _CPU_, _IP networking_, or _Contracts_.
The fields inside a category are its **attributes**, for example _Name_, _Lifecycle stage_, and _Description_ in _General_.
This page explains the two kinds of categories and how you choose which categories and attributes you see.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/ObjectDetails`: `uiConfiguration.js`, `ObjectDetailsSagas.js`, `HideCategoryDialog.js` with `setUserSetting`; translations `modules.object-details.*`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10; 59 categories, 56 of them assigned to classes). -->

## Categories and classes

Each [class](classes.md) has its own set of categories.
A _Server_ has, for example, _Form factor_, _CPU_, _Memory_, _IP networking_, and _Host name_; a _Person_ has _Address and contact_ and _Employee_; a _Network_ has _Network definition_, _IP addresses_, and _DHCP scopes_.
Some categories, such as _General_, belong to every class.
The [class reference](class-reference/index.md) lists the categories of every default class.

On the [object details page](object-details.md), the sidebar lists the categories of the object under **All categories**, with the number of entries next to each name.
Related categories can be grouped under a heading, for example **Storage** with _Controllers_, _Devices_, and _Volumes_.

## Single-value and multi-value categories { #single-value-vs-multi-value-categories }

| Kind | Holds | Shown as | Examples |
|---|---|---|---|
| **Single-value** | One set of values per object | A form with one field per attribute | _General_, _Form factor_, _Model_, _Location_ |
| **Multi-value** | Any number of entries per object | A table with one row per entry | _CPU_, _Memory_, _IP networking_, _Contacts_ |

How you edit both kinds is explained on the object details page: [Single-value categories](object-details.md#single-value-categories) and [Multi-value categories](object-details.md#multi-value-categories).

![The multi-value category CPU of a server with the buttons New entry, Delete, Columns, and Filters and a table with two Intel processors in the columns Vendor, Model, Clock speed, Cores, and Threads.](../../img/user/basics/object-details-multi-value.png)

## Attributes

An attribute has a type that decides how you enter its value, for example text, number, date, a selection from a list, or a reference to another object.

- Required attributes are marked **REQUIRED**; i-doit up does not save the entry without them.
- Some attributes are filled by i-doit up and cannot be edited, for example _Object ID_, _Created_, or _Last change_.
- Administrators can add validation rules, for example a pattern for text fields, see [Attribute validation](../../admin/attribute-validation.md).

## Choose what you see

You can adapt categories and attributes to your work without changing anything for other users.
All settings below are saved for your user account and apply to all objects of the same class.

| What | Where | How |
|---|---|---|
| Categories in the sidebar | Gear icon **Edit categories** next to **Overview** | Untick categories, **Confirm**. See [Show and hide categories](object-details.md#show-and-hide-categories). |
| Attributes in a single-value category | Gear icon **Configure attributes** next to the category name | Untick attributes to move them behind **Show**, **Confirm**. See [Choose which attributes are shown](object-details.md#choose-which-attributes-are-shown). |
| Columns of a multi-value category | **Columns** above the table | See [Preset configuration](../finder/preset-configuration.md). |
| Favorite attributes | Star next to the attribute | See [Favorites](favorites.md#favorite-attributes). |
| Columns in the Finder | Column preset of the Finder | See [Preset configuration](../finder/preset-configuration.md). |

![The dialog "Edit attributes" for the category General with the visible attributes Name, System ID, Lifecycle stage, Purpose, Tags, and Description and the hidden attributes Object ID, Documentation state, Class, Created by, Created, Changed by, Last change, and Tenant.](../../img/user/basics/object-details-edit-attributes.png)

Hidden categories and attributes keep their data; they are only not displayed for you.

## Custom categories

Administrators can create their own categories for information the standard categories do not cover, and assign them to classes.
A custom category works like a built-in one; its attributes can have types such as text, number, date, yes/no, selection, or object reference.
This needs the right **Manage Categories**.
See [Category Builder](../../admin/category-builder.md) and [Create custom categories](../../admin/custom-categories.md).

## Further readings

- [Object details page](object-details.md)
- [Classes](classes.md)
- [Preset configuration](../finder/preset-configuration.md)
- [Category Builder](../../admin/category-builder.md)
- [Create custom categories](../../admin/custom-categories.md)
