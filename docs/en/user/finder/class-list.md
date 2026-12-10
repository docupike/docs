# Class list

<!-- REVIEW (`cpm358`, 2026-12-10): checked against i-doit up 4.0.0-rc.5 (`modules.objects-view.sidebar.*` in `l10n/static/messages.en.json`) and the documentation instance (4.0.0-rc.4, 2026-12-10); content unchanged, screenshots added. -->

The **class list** is the left sidebar of the Finder.
It shows every class of the selected collection with the number of objects in each one and is the main way to filter the Finder table by class.

## Layout

The sidebar header is labelled **All classes**, or shows the name of the collection you picked in the *All classes* dropdown.
Three controls sit below the header:

- **Sort**: opens a menu with four sort orders.
    Under *Sort by number of objects* you find *Highest to lowest* (the default) and *Lowest to highest*, under *Sort by alphabetical order* you find *A-Z* and *Z-A*.
    The icon next to **Sort** shows the active order.

    ![The menu of the button "Sort" in the class list with the groups "Sort by number of objects" (Highest to lowest, selected, and Lowest to highest) and "Sort by alphabetical order" (A-Z and Z-A).](../../img/user/finder/class-list-sort.png)

- A **show/hide empty classes** toggle (eye icon).
    When the icon shows an open eye, classes with zero objects are visible.
    When the icon shows an eye with a strike-through, empty classes are hidden.
    The tooltip names what clicking will do, *Hide empty classes* or *Show empty classes*.
- A **Search** icon.
    Click it to open an inline search box and filter the class list by name.
    Click the **×** inside the box to clear the filter.
    While the filter is active, **All objects** counts only the objects of the classes that are still listed.

Below the controls comes the actual list:

- **All objects**: a synthetic entry that selects every object across every class.
    Highlighted by default.
- Your favorite classes under a **Favorites** heading, followed by the remaining classes.
    Each class row shows the class icon, the class name, and the number of objects in that class.

## Filter the Finder by class

Click any class entry.
The Finder table updates to show only objects of that class.
The right-pane heading changes from *All objects* to the class name and a **★ Favorite** star appears next to the class name, see [Favorites](../basics/favorites.md).

Click **All objects** to remove the filter and see every object again.

After a search or a filter in the Finder, the class list shows only the classes that contain matching objects, with the number of matches per class.

## Collection dropdown

The **All classes (n)** dropdown in the search bar does not list classes but [collections](../basics/collections.md).
It offers *All classes*, *Favorites*, your collections, a *More* submenu with hidden collections, and *Configure* to choose which collections are shown or hidden.
Picking a collection limits the class list to the classes of that collection, and the dropdown then shows the collection name.
Each entry shows the number of objects in the collection.

![The open collection dropdown of the Finder with the entries "All classes 256" (selected), "Favorites 0", the collections Contact, Display Device, End user system, Hardware, Information, Infrastructure, Input output device, Location, Network, and Network device with their object counts, and "Configure" at the bottom.](../../img/user/finder/collection-dropdown.png)

## Hide and show empty classes

By default the sidebar shows every class, including classes that have zero objects.
Click the eye icon to hide empty classes so that the list stays compact, or click again to show every class once more.
The current state is reflected by the icon itself (open eye = empty classes visible, struck-through eye = empty classes hidden).

## Further readings

- [Favorites](../basics/favorites.md)
- [Save search](saved-views.md)
- [Preset configuration](preset-configuration.md)
