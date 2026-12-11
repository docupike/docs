# DMS basics

DMS stores your documents, folders, and links and controls who can see and change them.
This page explains the two ways to work with DMS from i-doit up, the navigation of the full DMS, and the document status.
How to open DMS from i-doit up is described in [Documents (DMS)](../dms.md).

## Embedded view and full DMS

You work with DMS in two places:

-   **Embedded in i-doit up**: the page **DMS** under **Add-ons** and the island **Documents** of an object show DMS inside i-doit up.
    Here you browse folders, open a preview of a document, upload files, add links, and create folders.
    The embedded view has no selection, no favorites, and no status column.
    The column **Actions** offers **View details** and **Manage in DMS**.
-   **Full DMS**: the button **Manage in DMS** opens DMS in a new browser tab.
    The full DMS offers all functions described in this section, for example sharing, approvals, version history, and the editor.

The headline of the full DMS reads **Document Management System**.

## Navigation of the full DMS

The left sidebar of the full DMS has these sections:

-   **Home**
    -   **Files & Folders**: all folders and documents you have access to.
    -   **Templates**: your templates and the system templates, see [AI functions](ai.md).
    -   **Archive**: archived documents, see [Files and folders](files.md#archive-and-restore).
-   **Quick Access**
    -   **Recently Used**: documents you have used recently.
    -   **Shared with Me**: documents other users have shared with you.
    -   **Favorites**: documents you have marked as favorites.
-   **Action Required**
    -   **Approvals**: approval requests, see [Approvals](approvals.md).
        The number shows how many approvals wait for your decision.
    -   **Updates for Me**: recent activity on your documents.
-   **Tools**
    -   **Logs**: the recorded events on documents, newest first.

At the bottom, **Storage** shows how much storage space is used.
**Collapse sidebar** hides the sidebar, and **Open sidebar** shows it again.

Your avatar at the top right opens a menu with **Settings**.
Under **Settings**, you can change your **Profile**, the **Language** of DMS (**English** or **Deutsch**), and your settings under **Password & Security**.

![The DMS "Settings" page with the tabs "Profile", "Language" and "Password & Security" and the open "Profile" tab with "Full Name", "Email Address" and "Role".](../../img/user/dms/dms-settings-profile.png)

DMS administrators also see a section **Admin**.
Users who open DMS from i-doit up have the DMS role **user** and do not see this section.

## Files & Folders

**Files & Folders** lists the folders and documents of the current folder.

![The full DMS with the headline "Document Management System", the sidebar sections "Home", "Quick Access", "Action Required" and "Tools", and the empty "Files & Folders" list with the field "Filter…".](../../img/user/dms/dms-files-root.png)

A breadcrumb at the top shows the path, click a part of it to go back to that folder.

The toolbar offers:

-   **Upload**, **Link**, and **Folder** to add content, see [Files and folders](files.md).
    These buttons appear only if you may write in the current folder.
    Whether you may add content in the top folder **Files & Folders** depends on your access in DMS.
    If the buttons are missing there, open a folder that a DMS administrator or the owner of the folder has shared with you.
-   **Manage Access** for the current folder, if you own it, see [Share documents](sharing.md).
-   The field **Filter…** to filter the list by name.
-   The panel **Filter** to filter by **Status**, **Type**, and **Modified**.

Every row has an actions menu (**⋯**) with the actions you are allowed to use on this document.
Which actions you see depends on your access to the document, see [Share documents](sharing.md#access-roles).

### Favorites

To mark a document as a favorite, select **Add to Favorites** in its actions menu.
**Remove from Favorites** removes the mark.
Your favorites appear under **Quick Access** > **Favorites**.

### Select several documents

Select the check boxes of several rows to act on all of them at once.
The bar above the list then offers **Copy**, **Move**, **Share**, **Archive**, and **Delete**.

### File Info

**File Info** in the actions menu shows the details of a document, for example its type, size, status, and location.
For a link, the entry is called **Link Info**.

## Document status

A document can show one of these statuses:

| Status | Meaning |
| ------ | ------- |
| (none) | A new document that has not been sent for approval yet. |
| **In progress** | An approval is running. The document is locked, see [Approvals](approvals.md#locked-documents). |
| **Approved** | All approvers have approved the document. |
| **Rejected** | An approver has rejected the document. |
| **Draft** | An approval was canceled, or the file of an approved document was changed afterwards. |

When you replace the file of an approved document or save it in the editor, the status changes back to **Draft**.

## Further readings

-   [Documents (DMS)](../dms.md)
-   [Files and folders](files.md)
-   [Share documents](sharing.md)
-   [Approvals](approvals.md)
-   [Edit documents](editing.md)
-   [AI functions](ai.md)
