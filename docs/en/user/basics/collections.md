# Collections

A **collection** groups [classes](classes.md) by topic, for example _Hardware_, _Network device_, or _Contact_.
Collections give the Finder its structure: choose a collection, and the class list shows only the classes of this collection.
This page explains how you use collections in the Finder and on the mobile UI and how you choose which collections you see.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/Finder/components/PersonalCollectionPopup.js` with `setUserSetting`, translations `docu.topNavigation.tabs.Finder.*`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). The dialog "Collection view settings" was closed with Cancel. -->

## Default collections

i-doit up comes with 13 collections:
_Contact_, _Display Device_, _End user system_, _Hardware_, _Information_, _Infrastructure_, _Input output device_, _Location_, _Network_, _Network device_, _Protection system_, _Software_, and _Supply_.

A class can belong to several collections, for example a _Router_ to _Hardware_ and _Network device_.
The [class reference](class-reference/index.md) lists the collections of every default class.

## Choose a collection in the Finder

Click the collection selector next to **Finder**; it shows **All classes** with the number of objects.

![The open collection selector in the Finder: All classes (256) with a check mark, Favorites (0), the collections Contact (17), Display Device (2), End user system (40), Hardware (149), Information (3), Infrastructure (76), Input output device (36), Location (36), Network (4), and Network device (84), and at the bottom Configure with a gear icon.](../../img/user/basics/collections-dropdown.png)

| Entry | Description |
|---|---|
| **All classes** | All classes, without limit. |
| **Favorites** | Only your favorite classes, see [Favorites](favorites.md#favorite-classes). |
| Collection | Only the classes of this collection. The number is the number of objects in these classes. |
| **Configure** | Opens **Collection view settings**, see below. |

When you choose a collection, the class list and the table show only its classes and their objects.
The heading of the class list shows the name of the collection.

## Choose which collections you see

If you never use some collections, hide them from the selector:

1. Open the collection selector and click **Configure**.
2. In **Collection view settings**, untick the collections you do not need.
    Use the search field to find a collection.
3. Click **Save**.

![The dialog "Collection view settings" with a search field, the list "Collections (13)" in which all 13 collections are ticked, and the buttons Save and Cancel.](../../img/user/basics/collections-view-settings.png)

i-doit up saves the choice for your user account.
The collections and their classes stay unchanged for everyone else.

## Collections in the mobile UI

In the [mobile UI](../mobile.md), the menu at the top left opens **Object groups**: the collections with their number of objects.
Tap a collection to see its objects.

## Manage collections

Administrators manage collections in **Settings > CMDB Configuration > Collections**: create collections, assign classes, and delete collections.
Deleting a collection removes only the grouping; the classes and their objects stay.
This needs the right **Manage Collections**.
See [Manage classes and collections](../../admin/class-collection-management.md).

## Further readings

- [Classes](classes.md)
- [Favorites](favorites.md)
- [Finder](../finder/finder.md)
- [Manage classes and collections](../../admin/class-collection-management.md)
