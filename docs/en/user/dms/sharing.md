# Share documents

In DMS, every document and folder has its own list of people with access.
This page describes the access roles, how to share documents and folders, and how access is inherited from folders.

## Access roles

DMS knows three roles:

| Role | What the person can do |
| ---- | ---------------------- |
| **View** | Open, preview, and download the document. |
| **Edit** | Everything of **View**, plus rename, copy, duplicate, replace the file, and edit the document in the editor. |
| **Owner** | Everything of **Edit**, plus share, manage access, move, archive, delete, and send the document for approval. |

The person who created a document is its owner.

Access to a folder applies to everything inside it.
If you have access to a folder, you have the same access to its subfolders and documents.

## Share a document or folder

1.  In the actions menu of the document or folder, select **Share**.
2.  Under **Enter a name or email address**, search for a person and select them.
3.  Click **Share**.

At the top, the dialog shows the link to the document with the button **Copy Link**.
Under **People with Access**, you see everyone who has access, with their role.
Select **View**, **Edit**, or **Owner** to change the role of a person.
**Remove Access** removes the person from the list.

**Email new collaborators** is selected by default.
DMS then informs the people you added by e-mail.

When you share a folder, DMS shows a warning: anyone you add also gets access to everything inside this folder, now and in the future.

You can share several documents at once.
Select them in the list and click **Share** in the bar above the list.

## Share with everyone in the organization

Under **Everyone in this organisation**, you choose the access for all users of your organization:

-   **No access**: only the people in the list have access.
-   **Can view**: every user of the organization can find and open the document.
-   **Can edit**: every user of the organization can also change the document.

In the dialog **Share**, these options are called **No access**, **View**, and **Edit**.

Users of other organizations never see the document.
For a folder, the setting applies to everything inside this folder, now and in the future.

![The "Manage Access" dialog for "Files & Folders" with the setting "Everyone in this organisation" set to "No access", the field "Search and add user" and the buttons "Save" and "Cancel".](../../img/user/dms/dms-manage-access-root.png)

## Inherited access

Under **Inherited from folders**, the dialog lists people who have access through a parent folder.
You cannot change this access on the document.
To change it, open the access of the parent folder.

## Manage access

**Manage Access** in the actions menu shows the document or folder with **Last modified**, **Responsible Person**, and **Status**.
Below, under **Access**, it lists the people with access in a compact list.
Here you can:

-   Set **Can view**, **Can edit**, or **Owner** for each person.
-   Remove a person with the delete button next to the person.
-   Add people with **Search and add user**.
-   Change the setting for **Everyone in this organisation**.

Click **Save** to apply the changes.
The responsible person is not listed under **Access** and cannot be changed in this dialog.

![The "Manage Access" dialog for the document "Doc test policy.docx" with "Last modified", "Responsible Person" and "Status", the setting "Everyone in this organisation" set to "No access", and one person with the role "Can view".](../../img/user/dms/dms-manage-access-document.png)

To manage the access of the current folder, click **Manage Access** in the toolbar.
You need the role **Owner** for the folder.

## Copy a link

**Copy Link** in the actions menu copies a link to the document.
The link does not grant access.
Only people who already have access can open the document with it.
If a person without access opens the link, DMS shows **Files & Folders** without the document.

## Further readings

-   [Documents (DMS)](../dms.md)
-   [DMS basics](basics.md)
-   [Files and folders](files.md)
-   [Approvals](approvals.md)
