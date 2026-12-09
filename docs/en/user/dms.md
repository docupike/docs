# Documents (DMS)

<!-- REVIEW (`cpm358`, 2026-12-10): new, written from the DMS add-on 2.0.0-rc.2 (DMS fact sheet by `cpm44`, repository `synetics/dms` at `v2.0.0-rc.2`) and checked on the documentation instance (i-doit up 4.0.0-rc.4 with DMS 2.0.0-rc.2, 2026-12-10). The i-doit up integration exists only in DMS 2.0.0-rc.2, not in the released DMS 1.2.1. The functions of the DMS itself (sharing, approvals, versions, templates) are described in the DMS documentation; whether i-doit up links to it is open. -->

With the DMS add-on, i-doit up stores documents such as contracts, manuals, and certificates and assigns them to objects.
The documents live in the i-doit DMS, the document management system that Suite+ also uses.
This page explains where you find the documents in i-doit up and how you assign them to an object.

## Requirements

- An administrator has installed and enabled the DMS add-on, see [DMS add-on](../admin/dms.md).
- You have the right **Access DMS**.
    Without it, i-doit up hides the menu entry, the widget, and the island and shows _You have no access to DMS. Ask an administrator for the "Access DMS" right._

## All documents: Add-ons > DMS

Open **Add-ons > DMS** in the main menu.
The page shows the DMS with **Files & Folders**:

![The DMS page in i-doit up. Below the main menu, the button "Manage in DMS" on the right; below that "Files & Folders" with the buttons Upload, Link, and Folder, a filter field, and a list of two PDF documents with the columns Name, AI, Modified, Type, Size, Authors, Access, and Actions.](../img/user/dms-page.png)

- **Upload** uploads one or more files.
- **Link** saves a link to a web page or an online document.
- **Folder** creates a folder.

Inside i-doit up, the DMS runs without its own navigation and header.
**Manage in DMS** opens the full DMS in a new browser tab, for example for templates, approvals, or the administration of the DMS.
You are signed in there automatically with your i-doit up user.

<!-- REVIEW: which functions of the full DMS (approvals, templates, admin pages) an i-doit up user can use depends on the DMS role; i-doit up users are created in the DMS as regular users (code `apps/i-doit-up-addon-backend/src/sso/sso.service.ts`, conclusion from code, not checked in the DMS). -->

## Documents of an object

### Island Documents

Open an object and click **Islands > Documents** in the left sidebar.
The island shows the documents assigned to the object:

![The island "Documents" on the object page of a server. Above the list are the buttons Upload, Link, Folder, and Assign documents, on the right a filter field and "2 Documents". The list shows two PDF files with modification date, type, size, author, and access.](../img/user/dms-island.png)

- Files, links, and folders that you create here with **Upload**, **Link**, or **Folder** are assigned to the object automatically.
- **Assign documents** assigns documents that already exist in the DMS.
- The eye icon opens a preview, the arrow icon opens the document.

### Widget Documents

The widget **Documents** lists the documents of the object in the widget area of every object page.
**Manage in DMS** opens the full DMS.
Without assigned documents, the widget shows _No documents assigned to this object._

![The widget "Documents" in the widget area of an object: two PDF files with their sizes and the button "Manage in DMS".](../img/user/dms-widget.png)

To show or hide the widget, see [Object details](basics/object-details.md).

<!-- REVIEW: on the documentation instance the widget showed new documents only after reloading the page (2026-12-10). -->

## Documents shared with Suite+

If your organization also uses Suite+, an administrator can connect the DMS of both products.
Then both sides work with the same documents:

- A document that you assign to an object in i-doit up also appears at the matching asset in Suite+, and the other way round.
    The object and the asset are matched by the reference that the [Suite+ bridge](../admin/suite-plus.md) stores.
- Who may see or change a document is decided in the DMS, not by the rights in i-doit up or Suite+.

<!-- REVIEW: from the DMS fact sheet, section 4.4 (`docs/techops-client-registration.md:66-89`, commits 0ba48a8, 81edfa8, 9e57f1b in `v2.0.0-rc.2`); not tested on an instance with Suite+. Whether customers can request the connection, and how, is open (Martin). Suite+ part of the documentation: `cpm44`. -->

## Further readings

- [DMS add-on](../admin/dms.md)
- [Worlds and islands](worlds-and-islands.md)
- [Object details](basics/object-details.md)
- [Suite+ bridge](../admin/suite-plus.md)
