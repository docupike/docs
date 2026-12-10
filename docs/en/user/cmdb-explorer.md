# CMDB Explorer

<!-- REVIEW (`cpm358`, 2026-12-10): new, written from the add-on repository `addon-cmdb-explorer` (branch `milestone/no-ref/release/v1.0.0`, commit `b9fef6b` of 2026-12-08): user documentation `docs/user/USER_DOCUMENTATION.md` and `docs/visio/user/USER_DOCUMENTATION.md`, manifest `apps/addon-backend/src/manifest/manifest.ts`, host bundle `apps/addon-frontend/src`, UI texts `apps/visio-web/src/i18n/en.ts`, e2e tests `e2e/standalone.spec.ts`, and `deep-relations-handover.md`. Not checked on an instance: the add-on is not installed on the documentation instance, so the page has no screenshots. Take screenshots of the dialog "Choose what to load", the graph with the sidebar, the Filter panel, and the widget Explorer once the add-on runs on the documentation instance with sample data. Bilder folgen: The add-on comes to the documentation instance next week; screenshots will be added then. -->

The CMDB Explorer shows the objects of your CMDB and their [relations](basics/relations.md) as an interactive graph.
You start from one object and see what it depends on and what depends on it, across several levels.
In edit mode you can also create objects and relations, change objects, and plan changes before you write them to i-doit up.
This page explains how you open the Explorer, choose what it loads, and work with the graph.

The Explorer works with your i-doit up login; there is no separate sign-in.
It reads and writes CMDB data through i-doit up, so you only see and change objects that your permissions allow.

## Requirements

- The Explorer add-on is available on your instance, see [Add-on management](../admin/addons.md).
- To see objects and relations, you need the **Read** permission for the objects, see [Permissions](../admin/permissions.md).
- To create, change, archive, or delete objects and relations from the Explorer, you need the same permissions as in i-doit up.
- To change the shared workspace settings and shapes, you need the right **Manage Explorer workspace settings and stencils**, see [Rights](#rights).

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: the deep relation endpoint (`GET /api/v2/relation/deep/{object}`) is documented in `deep-relations-handover.md` as requiring the right to read relations (`docu.rights.relation.read`); `user/basics/relations.md` states that this right is not evaluated in 4.0.0-rc.5. Decide whether the Explorer needs **Read relations** and add it to the requirements. -->

## Open the Explorer

You open the Explorer in two ways:

- **CMDB-Explorer** in the main navigation, next to **Inventory** and **Reporting**.
    The Explorer asks for a starting object first, see [Choose the starting object](#choose-the-starting-object).
- **Open in Explorer** in the widget **Explorer** on the object page.
    The Explorer opens with this object as the starting object.
    To show or hide the widget, see [Object details page](basics/object-details.md#widgets).

The starting object is part of the page address (`…/view?objectId=…`).
You can bookmark or share the address; opening it goes straight to the dialog **Choose what to load** for that object.
The Back button of your browser returns to the previous starting object.

## Choose the starting object

When you open the Explorer without a starting object, the screen **Select a starting object** covers it, and i-doit up's object browser opens on top.

1. Find the object: browse by class, search, or filter, as elsewhere in i-doit up.
2. Select the object and click **Show relations**.

Choosing a starting object is required.
If you close the object browser, click **Select object** to open it again.
To start from another object later, click **Starting object…** in the toolbar of the Explorer.

## Choose what to load

After you have chosen the starting object, the dialog **Choose what to load** opens.
The settings are on the left, the preview on the right:

| Setting | Content |
|---|---|
| **Starting object** | The chosen object. **Change…** picks another one. |
| **Levels** | How far relations are followed: 1 to 4 levels or **All**. Each option shows how many objects it loads, for example _2 Level — 10 objects_. Level 1 is preselected. |
| **Class** | One checkbox per class of the chosen levels, with the number of objects. |
| **Relation** | One checkbox per relation type, with the number of objects. |

- Clearing a class or relation type leaves out its objects, and also every object that can only be reached through them.
    For example, if object B is connected to the starting object only by a _Location_ relation, clearing _Location_ leaves out B.
- The preview shows the objects as a tree.
    Select or clear single objects, or drag a frame around several.
    The buttons above it limit the tree to **Parents** or **Children** and change its **Orientation**.
- **Select all** is on by default: everything shown is selected, also when you change the level or a filter.
    Selecting or clearing an object yourself switches it off.
- The line below the preview counts the selection, for example _12 objects, 15 relations selected for loading_.

Click **Load selected** to load the chosen objects and the relations between them.
**Cancel** returns to the selection of the starting object.

**All** follows relations up to ten levels.
If the graph of an object is very large, the dialog says _Showing a capped subset (the related graph was large)._

### Reload and return

When you reload the page, the Explorer shows the graph of the starting object as you left it: the loaded, added, and removed objects and the layout.
The Explorer remembers one graph at a time, in this browser only.
After you switch to another starting object, returning to the previous one asks again what to load.

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: the add-on documentation says both that a reload keeps "what you had hidden" and that hidden items are kept "until you reload the page" (`docs/user/USER_DOCUMENTATION.md`, sections "Choosing the starting object" and "Hiding and removing"). State here whether hidden objects survive a reload. -->

## The Explorer window

| Area | Content |
|---|---|
| Toolbar, left | **Show sidebar** / **Hide sidebar**, the view selector (see [Views](#views)), and the layout menu of the view. |
| Toolbar, middle | **Starting object…**, the search field **Search…**, and the number of objects and relations in the graph. |
| Toolbar, right | **Export** and **Settings**. |
| Canvas | The graph. Drag the background to pan, scroll to zoom. |
| Sidebar | The panels, see [Panels](#panels). |

At the top left of the canvas you find **Edit** to switch to edit mode and, in edit mode, **+ Object**, **Quick**, and **Plan**, see [Change the CMDB](#change-the-cmdb).

### Views

| View | Shows |
|---|---|
| **Dynamic** | An automatic layout of the graph. The layout menu chooses the variant, for example a force-directed, hierarchical, circular, or grid layout. |
| **Tree** | The graph as a tree, starting from the starting object. |
| **Layers** | Horizontal bands grouped by a field, for example the class. |
| **Network** | A free diagram canvas for network maps, see [Network maps](#network-maps). |

Changing the view or the layout never changes data in i-doit up.

### Panels

| Panel | Content |
|---|---|
| **Classes & Relations** | The classes and relation types in the graph. Click an entry to switch between show, highlight, and hide. |
| **CMDB Objects** | The classes of your CMDB with the number of objects in each. Pick a class to list its objects and drag objects onto the canvas. |
| **Filter** | Impact analysis and conditions, see [Filter the graph](#filter-the-graph). |
| **Tools** | Path tracing between two objects. |
| **Object Properties** | The i-doit up data of the selected object, see [Object details](#object-details). |
| **Canvas Objects** | All objects of the graph and, under **Hidden elements**, the hidden objects and relations. |
| **History** | The edits of a network map, with **Undo**. |

## Work with the graph

- **Select:** click an object or relation.
    Hold **Shift** and drag a frame to select several; **Shift** + click adds or removes single items.
- **Search:** type in **Search…** to find objects and relations in the graph and jump to a result.
- **Context menu:** right-click an object for further actions:

| Action | Effect |
|---|---|
| **Show all neighbors** | Highlights the direct connections of the object. **Reset** in the highlight bar ends it. |
| **Show parent tree** / **Show child tree** | Highlights everything above or below the object; the variants _(isolated)_ hide the rest. |
| **Trace from here** | Starts a path trace; click the destination to show the shortest path. Variants for parents and children only. |
| **Analyse impact (what depends on this)** / **Analyse dependencies (what this needs)** | Opens the impact analysis of the **Filter** panel for the object. |
| **Edit object**, **Open in i-doit up** | See [Object details](#object-details). |
| **Hide object**, **Remove from view** | See [Hide and remove objects](#hide-and-remove-objects). |

### Object details

Click an object in the graph.
The panel **Object Properties** shows its i-doit up data: name, system ID, class, lifecycle stage, purpose, tags, and when and by whom it was created and last changed.
The data cannot be edited in the panel.
Below it are two buttons:

- **Edit object** opens a dialog on top of the Explorer.
    Change the name, system ID, lifecycle stage, purpose, and tags with the same fields as in i-doit up, then click **Save**.
    The Explorer shows the new values at once.
    Class, created, and last change are read-only.
- **Open in i-doit up** opens the object page in a new browser tab; the Explorer stays open.

Both actions are also in the context menu of the object.
A double-click on an object opens **Edit object** too.

### Filter the graph

The panel **Filter** has three modes:

- **Impact:** choose an object (**Focus CI**) and see what depends on it (**Impact**), what it needs (**Dependencies**), or **Both**.
    Set the **Depth** and choose **Highlight** or **Isolate**, then click **Apply**.
- **Find:** add conditions with **+ Add condition** on **ID**, **Label**, or **Object class** ("Is any of" a comma-separated list).
    Several conditions must all apply.
    **Highlight** marks the matches, **Show only** hides the rest.
- **Declutter:** keep only objects with a minimum number of connections (**Minimum connections**) or only the largest cluster (**Largest cluster only**), hidden or dimmed.

The panel **Classes & Relations** filters by class and relation type: click an entry to cycle through show, highlight, and hide.

### Hide and remove objects

Right-click an object or relation:

- **Hide object** / **Hide relation** is always available.
    Hidden items disappear from the graph but stay in the Explorer.
- **Remove from view** is offered only for objects you added yourself that are not connected to the starting object through relations.
    **Remove relation from view** follows the same rule.
    Items that belong to the relation graph of the starting object can only be hidden.

Hiding and removing never change i-doit up.
To show hidden items again, open the panel **Canvas Objects**: under **Hidden elements**, click the eye next to an entry or click **Unhide all**.

## Change the CMDB

Click **Edit** at the top left of the canvas to switch to edit mode; while it is on, the button reads **Editing**, and another click leaves edit mode.
In edit mode, changes are written to i-doit up at once, unless **Plan** is on.

### Add objects

Right-click the canvas:

- **Add existing object** opens i-doit up's object browser.
    Select one or more objects and click **Select**; they appear where you right-clicked.
- **Add existing object + related** opens the object browser and then the dialog known from [Choose what to load](#choose-what-to-load), with starting objects, levels, filters, and preview.
    **Add selected** adds the chosen objects and relations to the graph.
- **Add object here…** creates a new object, see below.

**+ Object**, **Add object here…**, **Add child**, and **Add parent** open i-doit up's dialog **Create new object** with name, class, number of objects, and numbering.
When you save, the objects are created in i-doit up and added to the graph.
For **Add child** and **Add parent**, the Explorer then asks for the relation type that connects the objects.
Closing the dialog adds nothing.
See [Create an object](basics/create-object.md).

After you add or create objects, the graph moves to the new object.

### Create relations

Drag from the handle of an object to another object, or use **Add child** / **Add parent** with an existing object.
You choose the relation type from the relation types defined in i-doit up; the first type of the list is preselected.
Only manual relation types can be used; system relations are maintained by i-doit up from category data and cannot be created or changed here.

### Archive and delete

- **Archive object** and **Delete object** in the context menu change the object in i-doit up, after you confirm.
- **Remove relation from view** only removes a relation from the graph.
- The **Delete** key (or Backspace) on selected items never deletes anything in i-doit up.
    After you confirm, removable objects are removed from the view, and objects connected to the starting object are hidden.

### Quick edit

**Quick** (only in edit mode) places new objects at once as placeholders, without a dialog.
New relations get the first relation type of the list.

### Plan changes

With **Plan** (only in edit mode), you prepare changes without touching i-doit up yet.
Everything you do is only staged and shown in the Explorer: new objects, new relations, renamed or reclassified objects, changed relation types, deleted relations, and deleted or archived objects.
The bar at the top counts the staged changes; planned objects carry a badge.

- New objects in plan mode use a dialog **Create new object** in the style of i-doit up; **Save** only adds them to the plan.
- **Save** in the bar applies the plan: the Explorer writes every change to i-doit up and shows the progress, for example _Applying to i-doit up… 3/7_.
    New objects, relations (also to objects created in the same plan), relation type changes, deletions, and archiving are carried out.
- **Cancel** discards the plan; i-doit up stays unchanged.

If a change cannot be applied, for example a relation that i-doit up maintains from category data such as _Location_, the rest is still applied.
The Explorer lists what failed and marks the affected objects and relations.

Leaving edit mode switches plan mode off; the graph shows the current state of i-doit up.
The staged changes are kept and appear again when you return to edit mode with **Plan** on.

## Network maps

The view **Network** is a diagram canvas for network maps.
Everything on it is presentation only and never changes your CMDB objects, so you can build several maps from the same data.

- The panel **Network Maps** lists your maps with **New design**, **Rename**, **Duplicate**, and **Delete**.
- Place shapes from the panel **Shapes**, draw zones, and add text, callouts, tables, and background images.
- Lock or hide single elements; hidden elements are listed in **Canvas Objects**.
- **History** lists your edits; **Ctrl+Z** undoes the last one.
    Changes are saved automatically.

Maps shared with you for viewing open read-only (_View only_): you can look at them and duplicate them, but not change or delete them.
Only the owner of a map can delete it.

## Export

**Export** in the toolbar saves the graph as a file:

| Entry | Result |
|---|---|
| **View as PNG**, **View as PDF**, **View as SVG** | The visible part of the graph as an image or PDF. |
| **Whole graph as PNG**, **Whole graph as PDF**, **Whole graph as SVG** | The whole graph. |
| **Graph as GEXF** | The objects and relations as a GEXF file for other graph tools. |
| **Workspace as JSON** | The whole session: graph, filters, appearance, and layout. |

## Settings

**Settings** in the toolbar changes the display for you:

- **Long object names:** **Leave untouched**, **Line break**, **Truncate end**, or **Truncate front**.
- **Arrow markers**, **Minimap**, and **Zoom controls** on or off.
- **Background:** **Blank**, **Dots**, or **Grid** with **Grid size**.

## Stored data

- The graph itself is loaded from i-doit up every time.
    The layout and the graph you worked on are kept in your browser.
- Network maps, shapes, and the workspace settings are stored by the add-on for your tenant.
- One stored map or shape may be at most 2 MB, including background images.
    A larger map is not saved, and the Explorer says so.
- Workspace settings (for example layers and interface options) and shapes apply to everyone in the tenant.

## Rights

The Explorer brings one right of its own.
You find it on the **Rights** page under **Add-on rights > Explorer**, see [Rights and permissions](../admin/rights-and-permissions.md).

| Right | Allows |
|---|---|
| **Manage Explorer workspace settings and stencils** | Changing the workspace settings and the shapes that apply to the whole tenant. Without it, the Explorer shows an error and undoes the change. |

The administrator role receives the right when the add-on is set up or updated.
Everything else depends on your permissions in i-doit up.

## Limits

- The Explorer follows relations up to ten levels from the starting object.
- Relations from an object to itself are not shown in the graph.
- System relations cannot be created, changed, or deleted in the Explorer.
- Removing from view, hiding, and layout changes never change i-doit up; only creating, editing, archiving, deleting, and relating do.
- Opened outside i-doit up, the Explorer has no CMDB data and shows _No CMDB source connected. Open Explorer from i-doit up._

## Further readings

- [Relations](basics/relations.md)
- [Object details page](basics/object-details.md)
- [Create an object](basics/create-object.md)
- [Rights and permissions](../admin/rights-and-permissions.md)
