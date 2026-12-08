# Approvals

<!--alex disable reject rejects-->

With an approval, one or more people review a document one after the other and approve or reject it.
This page describes how to send a document for approval, how to decide on an approval request, and what happens to the document during and after the approval.

## Send a document for approval

You can send a file for approval if you are its owner.
Links and folders cannot be sent for approval.

1.  In the actions menu of the document, select **Send for Approval**.
    The dialog **Send for approval** opens.
2.  Under **Approvers**, use **Search and add person…** to add the approvers.
3.  Put the approvers in the right order.
    Drag them, or use **Move up** and **Move down**.
4.  Optionally, enter a message under **Add a Message**.
5.  Click **Send**.

The approvers approve the document in the order you set.
You cannot change the order after you have sent the document.

You can add up to 10 approvers per approval.
If you add more, DMS shows **At most 10 approvers can be added.**

## Locked documents

Once you send a document for approval, it is locked until the approval ends.
While the document is locked:

-   Nobody can edit it in the editor or replace its file.
-   Nobody can rename, move, archive, or delete it.
-   It cannot be sent for approval again.

The status of the document is **In progress**.
The lock is released when the last approver approves the document or when an approver rejects it.

## Approval requests

**Action Required** > **Approvals** lists the approvals you are involved in.
The number next to **Approvals** shows how many approvals wait for your decision.

You can filter the list:

-   **Requests**: **Requested** shows approvals in which you are an approver, **Sent** shows approvals you have started.
-   **Status**: **In progress**, **Approved**, **Rejected**, or **Cancelled**.
-   **Search by document or initiator…** filters by document name or by the person who started the approval.

Each card shows the document, **Requested by**, the progress as **Step {current}/{total}**, and the approvers.
For each approver, the card shows whether they are the **Next Approver**, are **Awaiting** their turn, or have already decided.

## Approve or reject

**Approve** and **Reject** appear on the card only when it is your turn.

To approve:

1.  Click **Approve**.
    The dialog **Approve this step** opens.
2.  Optionally, enter a **Comment** for the next approver.
3.  Click **Approve**.

The approval moves on to the next approver.
The document stays locked until the last approver has approved it.

To reject:

1.  Click **Reject**.
    The dialog **Reject approval** opens.
2.  Enter a **Comment** that explains why you reject the document.
    The comment is required.
3.  Click **Reject**.

Rejecting ends the approval.
The status of the document changes to **Rejected**, and the lock is released.

## After the approval

When the last approver approves the document, its status changes to **Approved**.
DMS publishes the document and saves it as a new version in the [version history](files.md#version-history).

If you later replace the file of an approved document or save it in the editor, its status changes back to **Draft**.
To get a new approval, send the document for approval again.

## Further readings

-   [Documents (DMS)](../dms.md)
-   [DMS basics](basics.md)
-   [Files and folders](files.md)
-   [Share documents](sharing.md)
