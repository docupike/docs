# Files and folders

In DMS, you upload files, save links to web pages, and organize both in folders.
This page describes how to add, change, archive, and delete documents and how to work with the version history.
The interface of DMS is described in [DMS basics](basics.md).

## Upload files

1.  Open the folder in which you want to store the files.
2.  Click **Upload**.
    The dialog **Upload Files** opens.
3.  Drag the files into the dialog, or click **or browse** to select them.
    You can upload several files at once.

    ![The dialog "Upload Files" with the drop area for files.](../../img/user/dms/dms-upload-dialog.png)

4.  Click **Upload**.

The dialog shows the maximum size per file.
Files that exceed it are marked with **Exceeds {limit} limit** and are skipped.

You can also drag files from your computer directly onto the list.
The message **Drop files to upload** appears, and the files are uploaded to the current folder.

**Upload**, **Link**, and **Folder** only appear if you may write in the current folder.
Whether you may add content in the top folder **Files & Folders** depends on your access in DMS.
If the buttons are missing there, open a folder that a DMS administrator or the owner of the folder has shared with you.

## Add links

A link saves a reference to a web page or online document in the file list.

1.  Click **Link**.
    The dialog **Add Link** opens.
2.  Enter the **URL**, for example `https://example.com`.
3.  Enter a **Title**, the name shown in the file list.
4.  Click **Add link**.

The actions menu of a link offers **Open Link**, **Copy URL**, **Edit Link**, and **Link Info**.
A link has no file, so download, replace, and version history are not available for it.

## Create folders

1.  Click **Folder**.
    The dialog **New folder** opens.
2.  Enter the **Folder name**.
3.  Optionally, search for people under **Share this folder with people** and add them.
4.  Click **Create**.

People you add to a folder also get access to everything inside it, now and in the future.

## Open, preview, and download

The actions menu of a document offers:

-   **Open File**: opens a submenu with these entries:
    -   **Preview**: shows a preview of the file in DMS.
    -   **Open in Editor**: opens a Word document (.docx) in the editor, see [Edit documents](editing.md).
        Only Word documents offer this entry.
-   **Download**: downloads the file.

## Rename, copy, and move

-   **Rename** changes the name of a document.
-   **Copy / Move** offers **Copy**, **Move**, and **Duplicate**.
    **Copy** and **Move** put the document into another folder.
    **Duplicate** creates a copy of the document.

To rename, copy, or duplicate a document, you need the role **Edit**.
To move a document, you need the role **Owner**.
See [Share documents](sharing.md#access-roles).

## Replace a file

**Replace File** replaces the file of an existing document.

1.  Select **Replace File** in the actions menu.
2.  Choose the replacement:
    -   Under **Select Replacement**, select a previous version of the document.
    -   Under **or Upload Replacement**, drag a new file into the dialog or click **browse**.
3.  Click **Replace File**.

The document takes over the name of the replacement file.

Metadata, version history, and access permissions are kept.
The previous file stays available in the version history.
If the document was **Approved**, its status changes back to **Draft**.

To replace a file, you need the role **Edit**.

## Version history

**Version History** in the actions menu lists every version of a document with **Version Number** and **Modified by**.
The current version is marked with **Current Version**.

For each version, you can:

-   **Open Preview**: show the file of this version.
-   **Download this version's file**: download the file of this version.
-   **Restore version**: make this version the current one.
    DMS adds the restored state as the newest version, so no version is lost.

A new version is created when you replace the file, save the document in the editor, restore a version, or when an approval is completed.

## Archive and restore

**Archive** in the actions menu moves a document to the archive.
Archived documents appear under **Home** > **Archive**.

In the archive, **Restore** brings a document back, and **Delete** deletes it.

To archive a document, you need the role **Owner**.

## Delete

**Delete** in the actions menu deletes a document after a confirmation.
When you delete a folder, DMS tells you how many items it contains.
The folder, all subfolders, and all files inside are deleted permanently.

To delete, you need the role **Owner**.
While an approval is running, a document cannot be renamed, replaced, archived, or deleted, see [Approvals](approvals.md#locked-documents).

## Further readings

-   [Documents (DMS)](../dms.md)
-   [DMS basics](basics.md)
-   [Share documents](sharing.md)
-   [Approvals](approvals.md)
-   [Edit documents](editing.md)
