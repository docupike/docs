# Documents (DMS)

The DMS add-on brings the document management system DMS into i-doit up.
You store, share, and approve documents in DMS and assign them to the objects of your CMDB.
This page describes where DMS appears in i-doit up, how you assign documents to an object, and what you see as an i-doit up user.

## What DMS is

DMS is the document management system of i-doit GmbH.
It keeps documents in folders, with versions, access rights, and approval workflows.
The DMS add-on embeds DMS in i-doit up, so you can work with documents without leaving i-doit up.

The DMS add-on adds four things to i-doit up:

-   The menu item **DMS** under **Add-ons**, which shows your documents.
-   The widget **Documents** on objects, which lists the documents of the object.
-   The Island **Documents**, where you assign documents to an object.
-   The button **Manage in DMS**, which opens the full DMS in a new browser tab.

The labels of the add-on are always English, also on a German user interface.
This applies to the group **Islands**, the Island **Documents**, the widget **Documents**, and the button **Manage in DMS**.
The embedded DMS view follows the language of your DMS account, see [Who sees what](#who-sees-what).

## Open DMS from the menu

Open **DMS** under **Add-ons**.
The page shows DMS embedded in i-doit up, with your files and folders.

![The "Add-ons" menu in the i-doit up top bar, opened with the entry "DMS".](../img/user/dms/up-addons-menu.png)

![The page "DMS" in i-doit up with the embedded list of files and folders.](../img/user/dms/up-dms-page.png)

When you reload the page, DMS opens the folder you were in before.

## The widget Documents on objects

The widget **Documents** is available on objects of all classes.
It lists the documents assigned to the object, up to 25 documents.

-   Click the title of a document to open the file in a new browser tab.
-   Next to each document, the widget shows its file size.
-   Documents you may not open are shown in grey with **No access** instead of the size.
    The tooltip reads **You have no access to this document**.
-   Without assigned documents, the widget shows **No documents assigned to this object.**

At the bottom of the widget, the button **Manage in DMS** opens the full DMS.

## Assign documents to an object

The Island **Documents** is available for objects of all classes.

1.  Open the object.
2.  In the left sidebar of the object, expand the group **Islands**.
    The entry **Documents** appears only after you expand the group.
3.  Click **Documents**.

    ![The left sidebar of the object "Server" with the expanded group "Islands" and its entry "Documents".](../img/user/dms/up-object-islands-group.png)

The page **Documents** shows the documents of the object in a table with the columns **Name**, **AI**, **Modified**, **Type**, **Size**, **Authors**, **Access**, and **Actions**.
In the column **Actions**, **View details** shows the details of a document and **Manage in DMS** opens it in the full DMS.
The toolbar above the table offers **Upload**, **Link**, **Folder**, and **Assign documents**.

![The Island "Documents" of the object "Server" with two assigned documents and the widget "Documents" on the right.](../img/user/dms/up-island-documents.png)


-   To assign existing documents, click **Assign documents**.
    The dialog **Documents for this object** opens.
    Select the documents and click **Save**, or click **Close** to cancel.

    ![The dialog "Documents for this object" with the list of documents and the buttons "Close" and "Save".](../img/user/dms/up-assign-documents-dialog.png)

    Assigning a document only needs view access to it.
-   To add a new document, click **Upload**.
    A document that you upload here is assigned to the object automatically.

If some documents cannot be assigned, a message shows how many were saved and how many were skipped.
You may not have access to the skipped documents.

The group **Islands** only appears for users with the right **Access all Islands**, see [Worlds and Islands](worlds-and-islands.md).

## Open the full DMS

The button **Manage in DMS** opens the full DMS in a new browser tab.
You find it on the page **DMS** and in the widget **Documents**.
The tooltip reads **Open DMS to access additional tools for organizing and managing your documents**.

While DMS opens, the button shows **Opening DMS…**.
You are signed in to DMS automatically with your i-doit up account, without a separate login.
The full DMS offers all functions, for example sharing, approvals, version history, and editing documents.

## Who sees what

-   Access to documents is managed in DMS, not in i-doit up.
    Your rights and permissions in i-doit up are not transferred to DMS.
-   Every i-doit up user receives the DMS role **user**, also i-doit up administrators.
    The administration of DMS is not available through i-doit up.
-   DMS creates your DMS account the first time you open DMS from i-doit up, with your name and e-mail address.
-   The language of DMS is at first the default language that a DMS administrator sets.
    You can change it in DMS under **Settings**.
-   You need an e-mail address in your i-doit up user account.
    Without an e-mail address, you cannot sign in to DMS.

If DMS does not open or shows an error, contact your administrator, see [DMS add-on](../admin/dms.md#troubleshooting).

## Further readings

-   [DMS basics](dms/basics.md)
-   [Files and folders](dms/files.md)
-   [Share documents](dms/sharing.md)
-   [Approvals](dms/approvals.md)
-   [Edit documents](dms/editing.md)
-   [AI functions](dms/ai.md)
-   [DMS add-on](../admin/dms.md)
-   [Worlds and Islands](worlds-and-islands.md)
