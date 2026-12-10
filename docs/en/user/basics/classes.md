# Classes

A **class** is the type of an object, for example _Server_, _Person_, _Room_, or _Switch_.
Every object belongs to exactly one class.
The class decides which categories the object has and with which icon it is shown.
This page explains where you meet classes and how you work with them as a user; creating and changing classes is an administrator task.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/ObjectsView/containers/FinderSidebar`, `SelectedClassificationsHeading.js`, `modules/Finder/containers/Actions`, translations `modules.objects-view.sidebar.*`, `modules.edit-class.*`) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10; 89 classes, 86 of them in a collection). -->

The [class reference](class-reference/index.md) describes every default class with its collections and categories.

## Classes in the Finder

![The Finder with the class Room selected. On the left the class list "All classes" with Sort, the eye icon, and the search, and the classes with their number of objects, for example Wireless access point (54), Printer (36), Room (35), and Switch (26). On the right the heading Room with the star, the buttons New object and Edit, and the table of the rooms with the column Class.](../../img/user/basics/classes-finder.png)

The class list on the left of the [Finder](../finder/finder.md) shows every class with the number of its objects.
**All objects** at the top shows the objects of all classes.

| Control | Description |
|---|---|
| **Sort** | Sorts the class list by name (**A-Z**, **Z-A**) or by number of objects (**Highest to lowest**, **Lowest to highest**). |
| Eye icon | **Hide empty classes** hides classes without objects; **Show empty classes** shows them again. |
| Magnifying glass | Searches the class list by name. |

Click a class to show only its objects.
The address changes to `/finder?class=<class-id>`, the heading above the table shows the class name, and **New object** preselects this class.

The collection selector next to **Finder** limits the class list to the classes of one collection, see [Collections](collections.md).
In the Locations view, the list **Classes in _location_** below the tree shows the classes of the objects in the selected location, see [Locations](locations.md).

## The class of an object

- On the [object details page](object-details.md), the class is shown below the object name, with the class icon.
- In tables, the column **Class** shows the class with its icon.
- The class decides which categories the sidebar of the object page lists.
    You can hide categories you do not need for your user account, see [Show and hide categories](object-details.md#show-and-hide-categories).

## Change the class of objects

You can give one or more objects another class:

- for one object: on the object page, **Edit** menu > **Change class**;
- for several objects: in the Finder, select the objects and choose **Edit** > **Change class**, see [Bulk actions](../finder/bulk-actions.md).

If the new class lacks categories of the old class, i-doit up shows _Some categories are missing in selected class_.
The content of these categories is not deleted; it stays hidden until an administrator assigns the categories to the new class.
**Show missing categories** lists them.

Archived objects cannot be changed; restore them first.
You need the **Edit** permission for the objects.

## Favorite classes

Click the star next to the class name above the table to add the class to your favorites.
Your favorite classes form the collection **Favorites**, see [Favorites](favorites.md#favorite-classes).

## Manage classes

Administrators manage classes in **Settings > CMDB Configuration > Classes**: create classes, assign categories, change the icon, and delete classes that have no objects.
This needs the right **Manage Classes**.
See [Manage classes and collections](../../admin/class-collection-management.md) and [Create custom classes](../../admin/custom-classes.md).

## Further readings

- [Class reference](class-reference/index.md)
- [Collections](collections.md)
- [Categories and attributes](categories-and-attributes.md)
- [Favorites](favorites.md)
- [Manage classes and collections](../../admin/class-collection-management.md)
