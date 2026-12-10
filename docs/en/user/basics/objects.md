# Objects

An **object** is the basic unit of documentation in i-doit up.
Every server, person, room, network, license, or contract is an object.
This page explains what an object consists of, which states it can have, and where you work with objects.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`shared/modules/Ranking/consts`, translations `modules.ranking.*`, `modules.object-creation.*`) and checked on the documentation instance (4.0.0-rc.4, 256 objects, 2026-12-10). The earlier version mixed up the documentation state (Active, Archived, Deleted) and the lifecycle stage (In operation, …); corrected. -->

![The Finder with all 256 objects of the documentation instance. On the left the class list with the number of objects per class, on the right the table with the columns Name, Documentation state, Description, Last change, Class, and Purpose, for example the supernetwork 10.0.0.0/8 SWM Corporate, several person groups, the person Anna Müller, and wireless access points, all Active.](../../img/user/basics/objects-finder.png)

## What an object consists of

| Part | Description |
|---|---|
| **Class** | The type of the object, for example _Server_. The class decides which categories the object has. Every object has exactly one class, see [Classes](classes.md). |
| **Name** | The name shown everywhere, for example in the Finder, in widgets, and in references from other objects. Names do not have to be unique. |
| **Object ID** | A unique ID that i-doit up assigns; it appears in the address of the object page, for example `/object/d6e5c4ecF5thyXFc`. |
| **Categories** | The information about the object, grouped by topic, for example _General_, _Location_, or _IP networking_. See [Categories and attributes](categories-and-attributes.md). |
| **Documentation state** | Whether the record is in use: **Active**, **Archived**, or **Deleted**. |
| **Lifecycle stage** | Attribute in _General_ that describes the real item, for example _In operation_ or _Stored_. |

Through its class, an object also belongs to one or more [collections](collections.md).

<!-- REVIEW (`cpm358`, 2026-12-10): "Names do not have to be unique" is concluded from the object creation dialog, which gives several objects the same name with the setting "None" (`ObjectsCreationStrategies.js`, preview on the documentation instance). Whether a uniqueness check can be switched on per class was not examined. -->

## Documentation state

| State | Meaning | How to get there |
|---|---|---|
| **Active** | The object is in regular use. | **Restore** an archived or deleted object |
| **Archived** | The object is kept for reference but no longer maintained. It cannot be edited. | **Archive** |
| **Deleted** | The object is marked as deleted. | **Delete** |

You change the state for one object in the **Edit** menu of the [object details page](object-details.md#actions-in-the-edit-menu), or for several objects with the [bulk actions](../finder/bulk-actions.md) in the Finder.
i-doit up asks for confirmation before it changes the state.
You need the permission for the object lifecycle, see [Permissions](../../admin/permissions.md).

<!-- REVIEW (`cpm358`, 2026-12-10): the 4.0 interface offers no action to remove deleted objects permanently ("Delete forever", status 5 `purge`, is commented out in `shared/modules/Ranking/consts/index.js`), although the right "Purge" (`rights.right.cmdb.purge`) exists. Whether and how deleted objects are purged is a question for Martin and development. -->

## Lifecycle stage

The lifecycle stage is a required attribute in the category _General_.
It describes the real item and is independent of the documentation state.
Typical values are _Planned_, _Ordered_, _Delivered_, _Assembled_, _Tested_, _In operation_, _Under repair_, _Defect_, _Inoperative_, _Stored_, _Lost_, _Stolen_, and _Scrapped_.

## Working with objects

| Task | Where |
|---|---|
| Find and filter objects | [Finder](../finder/finder.md), [Set filter](../finder/set-filter.md), [Saved views](../finder/saved-views.md) |
| Browse objects by location | [Locations](locations.md) |
| Create objects | [Create an object](create-object.md) |
| Read and edit an object | [Object details page](object-details.md) |
| Change many objects at once | [Bulk actions](../finder/bulk-actions.md) |
| See who changed an object | [Object tools > History](object-tools.md#history) |
| Document dependencies between objects | [Relations](relations.md) |
| Work on the go | [Mobile UI](../mobile.md) |

## Further readings

- [Classes](classes.md)
- [Collections](collections.md)
- [Categories and attributes](categories-and-attributes.md)
- [Object details page](object-details.md)
- [Create an object](create-object.md)
