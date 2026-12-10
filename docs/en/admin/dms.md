# DMS add-on

<!-- REVIEW (`cpm358`, 2026-12-10): new, from the DMS add-on 2.0.0-rc.2 (DMS fact sheet by `cpm44`, section 4) and the documentation instance (i-doit up 4.0.0-rc.4, DMS 2.0.0-rc.2, 2026-12-10). Licensing of the DMS add-on in the shop is open (Martin). The registered manifest reports version 0.1.0 although the add-on is 2.0.0-rc.2. -->

The DMS add-on connects i-doit up with the i-doit DMS.
It adds the page **Add-ons > DMS**, the island **Documents**, and the widget **Documents** for all object classes.
How users work with documents is described in [Documents (DMS)](../user/dms.md).

## Enable the add-on

The DMS add-on appears on the **Add-on management** page as **DMS Add-on** by i-doit.
Enable it there, see [Add-on management](addons.md).

## Right Access DMS

The add-on brings one right: **Access DMS** in the rights section of the add-on.
Users without this right do not see the menu entry, the island, or the widget.

When the add-on is registered or enabled, the administrator role receives **Access DMS** automatically.
Assign the right to all other users, groups, or roles that work with documents, see [Rights and permissions](rights-and-permissions.md).

!!! note "Registration on the console"
    If the add-on is registered with the console command `docu:addons:register`, the administrator role does not receive the right automatically.
    Assign it by hand.

## Users in the DMS

i-doit up signs its users in to the DMS automatically.
On the first visit, the DMS creates an account for the user with the e-mail address of the i-doit up user.
These accounts are regular DMS users; administrator rights in i-doit up do not make a user an administrator in the DMS.

Access to documents and folders is managed in the DMS with **Manage access**, see the DMS documentation.

<!-- REVIEW (`cpm358`, 2026-12-10): "regular DMS users" is a conclusion from the code (`IsSuperAdmin` is not set in `sso.service.ts`), not checked in the DMS. -->

## Self-hosted instances

<!-- REVIEW (`cpm358`, 2026-12-10): the following is taken from the TechOps documentation of the DMS (`docs/techops-client-registration.md` in `v2.0.0-rc.2`). Whether self-hosted customers run the DMS themselves, and which commands they get, is open (Martin). -->

The add-on runs as its own service next to the DMS.
It needs a service token of the DMS:

1. Create the token in the DMS with `node dist/create-service-token --name i-doit-up-addon --if-missing`.
2. Pass it to the add-on with `node dist/set-service-token` (the token is read from standard input).

To share documents between Suite+ and i-doit up, connect the two instances in the DMS with `node dist/link-instances.js --suite-plus-instance-id … --idoit-up-instance-id …`.
The connection takes effect after about 60 seconds.

## Further readings

- [Documents (DMS)](../user/dms.md)
- [Add-on management](addons.md)
- [Rights and permissions](rights-and-permissions.md)
- [Suite+ bridge](suite-plus.md)
