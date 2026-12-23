# i-doit up documentation

This documentation explains how to install, use, and administer i-doit up.
It starts with what is new in the current release, then shows where to begin and how the guides are organized.

## What's new in i-doit up 4.1.0

- **Time Travel add-on**: the Time Machine add-on is now called Time Travel.
    It keeps a history of the changes to your objects, shows an object as it was at an earlier point in time, and restores earlier versions and deleted objects, see [Time Travel add-on](admin/time-travel.md).

## What's new in i-doit up 4.0.0

- **Licenses**: the new page **Licenses** shows your licenses, purchased products, and metrics with their current usage, see [Licenses](admin/licenses.md).
    It replaces the page _Subscription, billing, and upgrade_.
- **Add-on management**: administrators switch the add-ons of the instance on and off on one page, see [Add-on management](admin/addons.md).
    The list of add-ons in the user menu is removed.
- **Mobile UI**: i-doit up has its own interface for phones and tablets to search, browse locations and networks, edit, and create objects, see [Mobile UI](user/mobile.md).
- **Relations** connect objects; relation rules create them from attributes, and users add their own, see [Relations](user/basics/relations.md).
- **Whitelabeling** adapts the logo, the login page, and the feedback link in the user menu to your brand, see [Whitelabeling](admin/whitelabeling.md).
- **Drag and drop for locations** moves objects in the location tree with the mouse, after a confirmation, see [Locations](user/basics/locations.md#move-objects-by-drag-and-drop).
- **Widgets per user**: each user chooses which widgets appear on the object page and in which order, see [Object details page](user/basics/object-details.md#widgets).
- **CMDB Explorer add-on (beta)**: the new add-on shows an object and its relations as an interactive graph, see [CMDB Explorer](user/cmdb-explorer.md).
- **DMS add-on**: the new add-on brings the document management system DMS into i-doit up, so you store, share, and approve documents and assign them to objects, see [DMS add-on](user/dms.md).
- **Documents Creator add-on**: the new add-on creates PDF documents from your CMDB data, reuses them as templates, and sends them by e-mail on a schedule, see [Documents Creator](user/documents-creator.md).
- **Flows add-on**: the new add-on automates repetitive tasks: a flow reacts to a trigger, such as a button on an object, a schedule, or a change in the CMDB, and runs actions, see [Flows](user/flows.md).
- **JDisc add-on**: the new add-on brings the devices discovered by JDisc Discovery into your CMDB through a JDisc Bridge, see [JDisc add-on](admin/jdisc.md).
- **MCP add-on**: the new add-on lets an AI client such as Claude read and work with your CMDB over the Model Context Protocol, see [Model Context Protocol (MCP)](admin/mcp.md).
- **UPSCAN add-on**: the new Windows inventory scanner scans computers in your network and exports them to i-doit up, see [UPSCAN](admin/upscan.md).
- **Zammad add-on**: the new add-on creates Zammad tickets from an object and shows on every object which tickets concern it, see [Zammad integration](admin/zammad.md).

The documentation now also covers [Data protection](user/gdpr.md).

For all changes of a release, see the [Version history](ref/version-history.md).

## Get started

- [Installation guide](installation/index.md) describes how to install i-doit up on your own server.
- [First login](user/login.md) shows how to sign in for the first time.
- [Quick tours](user/basics/quick-tours.md) introduce the interface step by step.
- [How to start](user/usecases/how-to-start.md) suggests a path for your first documentation.

## How this documentation is organized

The tabs at the top group the pages by task:

- **Installation guide** describes how to install i-doit up.
- **User guide** explains the daily work: objects, classes, and locations, the Finder, reports, Worlds and Islands, documents, Flows, imports, and use cases.
- **Admin guide** collects everything that needs administrative rights: CMDB configuration, users and access, tenant and subscription, data, and integrations such as add-ons, MCP, and n8n.
- **Developer guide** describes how to build add-ons.
- **Technical reference** lists the system requirements and the version history.

Each page is self-contained.
Follow the *Further readings* list at the bottom of every page to jump to related topics.

## Further readings

- [Objects](user/basics/objects.md)
- [Finder](user/finder/finder.md)
- [Class reference](user/basics/class-reference/index.md)
- [Model Context Protocol (MCP)](admin/mcp.md)
- [n8n integration](admin/n8n.md)
