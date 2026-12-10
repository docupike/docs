# Notifications

After many actions, i-doit up shows a **notification** in the bottom-left corner of the page: a short message that confirms the action, offers a follow-up action, or reports an error.
This page explains how notifications behave and lists the most common ones.

For the record of changes see the *History* section in the [Top bar reference](top-bar.md#history) and [Object Tools](object-tools.md).

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`js/src/modules/NotificationPopups`, `components/NotificationPopup.js`, `scss/modules/NotificationPopup.scss`, the sagas that create the notifications) and the translation files. Corrected: notifications do not close automatically after a few seconds. No screenshot: every notification on this page is the result of a write operation, which is not allowed on the documentation instance. A screenshot (for example "New object has been created." with Filter and Open) should be taken on a test instance. -->

## Structure of a notification

A notification has:

- an **icon**: usually a green check mark for success, a red warning sign for errors;
- a **headline** in bold;
- an optional **text** with details;
- optional **buttons** for a follow-up action, for example **Open** or **Show**;
- a **×** button to close it.

## Behavior

- Notifications appear at the bottom left, one below the other, the newest at the bottom.
- They stay on screen until you close them: either with **×**, or by clicking anywhere on the page outside the notifications.
    Clicking outside closes all open notifications at once.
- Buttons inside a notification can be clicked as long as it is open; many of them also close the notification.
- Some notifications are shown only once, even if the cause repeats, for example *Connection error* during a network outage.

## Common notifications

### Objects

| Action | Headline | Text | Buttons |
|---|---|---|---|
| One object created with **New object +** | *New object has been created.* | *A new object has been created successfully.* | **Filter**, **Open** |
| Several objects created | *New objects have been created.* | *… new objects have been created successfully.* | **Filter** |
| Object duplicated | *An object has been duplicated.* | *A new object "…" has been created successfully.* | **Open** |
| Objects archived or restored in the Finder or the location view | for example *2 objects were archived*, for a single object its name, for example *PC-GF-001 was archived* | *See your archived entries by setting the filter for attribute "state" or click on show.* | **Show** |
| Objects deleted in the Finder or the location view | for example *2 objects were deleted* | — | — |
| Networks archived, deleted, or restored on the Networks page | for example *Clients 10.0.20.0/24 was archived* (one network) or *2 objects were archived* | for archive and restore: *See your archived entries by setting the filter for attribute "state".* | — |

**Filter** sets a temporary filter *Recent* in the Finder that shows only the objects you just created.
**Open** opens the details page of the object.
**Show** sets a filter on the state, so that the table shows the archived or restored objects.
See [Create an object](create-object.md) and [Bulk actions](../finder/bulk-actions.md).

### Category entries

| Action | Headline |
|---|---|
| New entry saved in a multi-value category | *Entry created* |
| Entries deleted | *Entry successfully deleted.* or *… entries successfully deleted.* |

### Networks and IP addresses

| Action | Headline | Text | Buttons |
|---|---|---|---|
| Address assigned in the IP address table | *IP address … assigned successfully* | *IP address … was assigned to object … successfully* | — |
| Address added with **Add +** in the IP address table | *IPv4 address added successfully* | *IPv4 address … has been assigned to object …* | — |
| Next free address assigned in **IP networking** | *New IPv4 address added successfully* | *The next free IPv4 address … has been assigned to this object.* | **Show** |
| Network created automatically for a new address | *New IPv4 address added successfully* | *A suitable network … has been created* | **Show network** |
| Addresses unassigned | *IP address unassigned successfully.* | — | — |
| Network created | *Network created* | *Network "…" was created successfully.* | **Show** |

See [IP address management](ipam.md) and [IP networking](ip-networking.md).

### Errors

| Situation | Headline | Text | Buttons |
|---|---|---|---|
| Missing permission for an action | *Permissions denied* | *Sorry, but you don't have permission to perform this action on this object.* (or *… on this category.*) | — |
| Server error | *Server error* | *The operation failed due to server errors. Please contact the Support-Team.* | **Contact support** |
| Server not reachable | *Connection error* | *The server could not be reached. Please check your network connection and try again.* | — |

## Messages inside dialogs

Errors in a form are not shown as a notification but inside the dialog.
For example, saving a dialog with missing or invalid values shows the banner *An error occurred, please check the marked fields*, and the affected fields are marked.

## Further readings

- [Top bar reference](top-bar.md), global History
- [Object Tools](object-tools.md), History of an object
- [Bulk actions](../finder/bulk-actions.md)
- [Create an object](create-object.md)
- [Empty states](empty-states.md)
