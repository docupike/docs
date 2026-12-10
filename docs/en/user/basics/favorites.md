# Favorites

Favorites give you quick access to the things you use most.
i-doit up has two kinds of favorites:

- **Favorite attributes**: attributes you mark on an object appear together on the page **Favorites** in the sidebar of the [object details page](object-details.md).
- **Favorite classes**: classes you mark appear in the collection **Favorites** in the Finder.

This page explains how you set and remove both kinds.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`modules/Favorite/containers/FavoriteIcon.js`, `modules/ObjectDetails/containers/ObjectDetailsContent.js` with the favorite type `classification-<class id>`, `modules/ObjectsView/containers/SelectedClassificationsHeading.js`, `FavoriteBundle` with one favorite list per user and type) and checked on the documentation instance (4.0.0-rc.4, 2026-12-10). No favorite was set on the instance; the dialogs were closed with Cancel. -->

## Who sees your favorites

Favorites are personal.
i-doit up stores them for your user account; other users do not see them and are not affected.

You need no special right.
You can mark every class and attribute that you can read.

## Favorite attributes

Favorite attributes apply to a **class**, not to a single object.
If you mark the attribute **Serial number** on a server, the page **Favorites** shows the serial number on every server.

### Mark an attribute

1. Open an object and select a category in the sidebar.
2. Point at the attribute.
    The star **Add to favorites** appears next to the field.
    In multi-value categories, the star is in the column header.
3. Click the star.

To remove the attribute again, click the filled star (**Remove from favorites**).

### Set several favorites at once

1. Open an object and click **Favorites** at the top of the sidebar.
    If you have no favorite attributes for this class yet, the page shows _Define your own favorites_.
2. Click **Add favorite**.
    The dialog **Set favorites** opens.
3. Select a category on the left and tick the attributes on the right, or **Select All** for all attributes of the category.
    Use the search field to find an attribute.
4. Click **Confirm**.

![The page Favorites of the server SRV-RZ01-U01 before any favorite is set: the heading Favorites with the button "Add favorite" and the hint "Define your own favorites. Keeping track of all attributes of an object is hard work. Simply choose attributes you often use and save them to this page. This will be stored for all objects in this class." with the button "Get Started".](../../img/user/basics/favorites-attributes-empty.png)

![The dialog "Set favorites" with a search field, the list of categories on the left with Access selected, and on the right the attributes of Access with checkboxes: Select All, Title, URL, Username, Password, Recovery information, Public key, Private key, and Private key passphrase. At the bottom the buttons Confirm and Cancel.](../../img/user/basics/favorites-set-favorites.png)

### Work with the favorites page

The page **Favorites** shows the values of your favorite attributes for the open object, grouped by category and displayed like the categories themselves.
The menu of each category block offers **Send to top**, **Move up**, **Move down**, and **Send to bottom** to change the order of the blocks.
To remove an attribute, click its filled star (**Remove from favorites**).

## Favorite classes

### Mark a class

1. In the [Finder](../finder/finder.md), click the class in the class list on the left, for example **Room**.
    The address changes to `/finder?class=<class-id>`, and the heading above the table shows the class name instead of _All objects_.
2. Click the outlined star next to the class name.

The star is filled once the class is a favorite.
Click the filled star again to remove the class from your favorites.

![The Finder with the class Room selected in the class list. Above the table the heading Room with the outlined star, followed by the buttons New object and Edit.](../../img/user/basics/favorites-class-star.png)

<!-- REVIEW (`cpm358`, 2026-12-10): the empty collection Favorites says "Hover over a class entry in the left sidebar. A star will appear." (`modules.objects-view.favorites.onboarding.body3`). In 4.0.0-rc.4 no star appears when pointing at a class in the class list (checked on the documentation instance); in the code of rc.5 the star (`FavoriteIcon`) is only used in the heading (`SelectedClassificationsHeading.js`) and on the object page. Text or behaviour should be aligned, see findings. -->

### Use the collection Favorites

Open the collection selector **All classes** next to **Finder** and choose **Favorites**.
The class list then shows only your favorite classes, and the table only their objects.

![The Finder with the collection Favorites selected and no favorite class yet: the class list shows only All objects (0), the table area shows the hint "Define your own favorites" with the steps to mark a class with a star.](../../img/user/basics/favorites-finder-collection.png)

If you have no favorite class yet, the collection is empty and **New object** shows _You need to favorite at least one class to create new objects._

## Further readings

- [Object details page](object-details.md)
- [Classes](classes.md)
- [Collections](collections.md)
- [Finder](../finder/finder.md)
