# IP address management

i-doit up documents IP networks as **Network** objects.
A Network object holds the network definition (address, subnet mask, default router), its [DHCP scopes](dhcp-scopes.md), its subnetworks, and the table of all IP addresses inside the network.
The **Networks** page gives you a tree of all networks of the tenant, their usage, and the tools to assign and unassign addresses.

For the per-object category that records the addresses of a server, client, or other device, see [IP networking](ip-networking.md).

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`NetworkBundle`, `js/src/pages/Network`, translations `NetworkBundle/Resources/translations`) and the documentation instance (4.0.0-rc.4, 10.12.2026). The screenshots ipam-overview.png, ipam-donut.png, and ipam-network-detail.png must be retaken once the sample data contain a second network as subnetwork and the address range, sorting, and usage figures of the network view match the behaviour described here (findings in R3-G2). -->

## Open the Networks page

Open **Inventory > Networks** in the top bar.
The page has two areas:

- On the left the **Overview** sidebar with the tree **All networks**, the button **Add**, and a search (*Search in all networks*).
- On the right the content of the entry selected in the tree: for **All networks** or a section the overview of all networks, for a network its detail page.

![The Networks page: on the left the Overview sidebar with Add, the search and the tree "All networks" with the network "Clients Arbeitsplätze (10.0.16.0/22)". On the right the panel "Networks" with the buttons New network and Edit and a table with the columns Actions, Network definition, Description, Address range, Usage total and Usage %, and below it the panel "IP addresses usage details" with one table each for IPv4 and IPv6.](../../img/user/basics/ipam-overview.png)

## Rights

The Networks page has no right of its own.
What you see and change depends on your permissions for the Network objects and their categories:

- To see a network in the tree and its statistics you need read permission for the Network object.
    A section shows its information and statistics only if you have read permission for **all** networks in it; otherwise the page shows the banner *Permission required*.
- To create networks you need permission to create objects of the class **Network**.
- To assign or unassign addresses, or to create DHCP scopes, you need write permission for the network.

See [Rights and permissions](../../admin/rights-and-permissions.md) and [Permissions](../../admin/permissions.md).

## The tree: sections and networks

The tree always starts with **All networks**.
Below it you see sections and networks:

- A **network** appears in the tree as soon as it has a [network definition](ip-networking.md#network-definition).
    Networks that lie inside another network appear below it as subnetworks.
- A **section** is a folder for networks, for example per site or per purpose.
    Every network belongs to exactly one section; the default is **All networks**.

### Sections

Use **Add > Section** to create a section.
The dialog **Create new section** asks only for a **Name**.
You assign a network to a section with the attribute **Section** of its network definition.

A section that still contains networks cannot be deleted: i-doit up shows *Section cannot be deleted because it contains at least one network.*
Move or archive the networks first.

![The Add menu of the Overview sidebar with the entries Section and Network.](../../img/user/basics/ipam-add-menu.png)

## All networks overview

Selecting **All networks** (or a section) shows two panels.

### Networks

A table of all networks in the selected entry:

| Column | Description |
|---|---|
| **Actions** | Opens the network detail page; a second icon opens it in a new tab. |
| **Network definition** | Network address and prefix, for example `10.0.16.0/22`. |
| **Description** | Description of the Network object. |
| **Address range** | First and last address of the network. |
| **Usage total** | Used addresses and size of the network, for example `3/1K`. |
| **Usage %** | Used addresses as a percentage. |

Above the table:

- **New network +** opens the dialog **Create new network**, see [Create a network](#create-a-network).
- **Edit ⌄** acts on the selected rows: **Edit**, **Change class**, and under *Change state* **Restore**, **Archive**, and **Delete**.
    The number in brackets shows how many selected rows the action applies to.

![The Edit menu of the Networks table with one network selected: under "Edit" the entries Edit (1) and Change class (1), under "Change state" Restore (0), Archive (1) and Delete (1).](../../img/user/basics/ipam-edit-menu.png)

When you archive a network, i-doit up explains the consequences before you confirm:

- the network is no longer visible in the network view,
- its subnets become subnets of the parent network or of **All networks**,
- its address range is free to use.

When you restore it, the subnets are determined again and the range is reserved again.
If the range is used by another network in the meantime, the network cannot be restored (*Cannot restore network*, with **Show conflicts**).

### IP addresses usage details

Below the table, the panel **IP addresses usage details** shows the usage of all networks of the selection in two tables, **Usage of IPv4 addresses** and **Usage of IPv6 addresses**.
Each table has the rows **Total**, **In DHCP scopes**, and **Not in DHCP scopes** and the columns **IP addresses**, **Total**, **Used**, and **Usage %**.
Use **Hide** and **Show** to collapse and expand the panel.

## Create a network

1. Click **Add > Network** in the sidebar, or **New network +** above a networks table.
2. In the dialog **Create new network**, fill in:
    - **Name**: the object name, for example `Clients 10.0.20.0/24`.
    - **Class**: preset to **Network**.
    - **Section**: preset to **All networks**.
    - **Version**: **IPv4** or **IPv6**.
    - **Network address** and **Subnetmask**.
    - Optionally the **Default router** and, under **1 more attribute**, the **Supernet**.
3. Click **Save**.

The notification *Network created* offers **Show** to open the new network.
i-doit up places the network in the tree by its address range: if it lies inside another network of the section, it becomes its subnetwork, and the attribute **Supernet** is set automatically.
When you start from a networks table, **Section** and **Version** are preset from where you started.
On a page with the button **New network +**, the key `n` opens the same dialog.

![The dialog "Create new network" with the fields Name, Class (preset to Network), Section (preset to All networks), Version (IPv4), Network address, Subnetmask and Default router, the collapsed area "1 more attribute" and the buttons Save and Cancel.](../../img/user/basics/ipam-create-network.png)

## Network detail page

Click a network in the tree, or the arrow in the **Actions** column, to open its detail page.
The header shows the object name, the class, and the address range, for example *Network (10.10.10.0 - 10.10.10.255)*.
The range runs from the network address to the last address of the network, as given by the network address and the subnet mask.
The icon next to the name opens the object's [details page](object-details.md) with all categories.

The detail page has three tabs:

- **IP addresses**: the address table of the network, see below.
- **DHCP scopes**: the [DHCP scopes](dhcp-scopes.md) of the network.
- **Networks**: the subnetworks (panel **Subnetworks**) with the same columns as the overview and the buttons **New network +** and **Edit ⌄**.

Below each tab, the panel **Usage details** shows the table **Usage of IP addresses** (rows **Total**, **In DHCP scopes**, **Not in DHCP scopes**) next to a donut chart of the same values.
Use **Hide** and **Show** to collapse and expand the panel.

![The panel "Usage details" of a network: the table "Usage of IP addresses" with the rows Total, In DHCP scopes and Not in DHCP scopes, each with total, used, and usage in percent, and next to it a donut chart of the same values with the legend "Not in DHCP scopes".](../../img/user/basics/ipam-donut.png)

![The detail page of the network "Clients Arbeitsplätze (10.0.16.0/22)" with the tab IP addresses: the buttons Add and Unassign, the filter "All IP addresses" and "Expand ranges", a table with the default router 10.0.16.1 (router icon), the addresses 10.0.16.10 and 10.0.16.11 assigned statically to PC-GF-001 and NB-MOBIL-001, and grouped free ranges; below it the panel "Usage details" with table and donut chart.](../../img/user/basics/ipam-network-detail.png)

## Network definition is a prerequisite

The IP addresses of a network can only be managed after its network definition has been saved.
As long as the **Network definition** category is empty, the tabs show *Missing network definition* with the text *Please enter network definition first to be able to create IP addresses.* and a button **Add** that opens the network definition.
The attributes of the network definition are listed in [IP networking](ip-networking.md#network-definition).

## The IP addresses table

The same table appears in the tab **IP addresses** of the detail page and in the category **IP addresses** of the Network object.

| Column | Description |
|---|---|
| (check box) | Selects rows for **Unassign**. |
| **Actions** | The pencil opens the dialog **Edit IP assignment**. |
| **IP address** | The address, or a range of free addresses such as `10.0.16.12 - 10.0.19.254` with the number of addresses (`1011 IPs`). The default router is marked with a router icon. |
| **Configuration** | A colored bar and the status, for example **Statically assigned**, a DHCP entry type, or **Not configured** for free addresses. |
| **Objects** | The object the address is assigned to, with a link to it. |

Controls above the table:

- **Add +** opens the dialog **Add IP address**.
- **Unassign** removes the assignment of the selected addresses. It is disabled until you select an assigned address.
- **All IP addresses ⌄** filters the table: **All IP addresses**, **Assigned IP addresses**, **Unassigned IP addresses**.
- **Expand ranges** shows every free address as its own row; **Group ranges** groups consecutive free addresses into one row again.

The table is sorted numerically by IP address, for example 10.0.16.2 before 10.0.16.10.
It covers the whole network, up to the last usable address.
The number of results is shown below the table, with paging and a selector for the page size.

### Assign an address

1. In the row of a free address, click the pencil in the **Actions** column.
2. In the dialog **Edit IP assignment**, select the **Object**.
    The button next to the field opens an object browser.
    **IP address** is prefilled with the address of the row.
3. Click **Save**.

The notification *IP address … assigned successfully* confirms the assignment.
The address now appears in the [IP networking](ip-networking.md) category of the object.

### Add an address for an object

1. Click **Add +** above the table.
2. In the dialog **Add IP address**, select the **Object**.
3. Type the **IP address**, or check **Select next free IP address**.
4. Click **Save**.

![The dialog "Add IP address" with the required fields Object (with a button for the object browser) and IP address, the check box "Select next free IP address" and the buttons Save and Cancel.](../../img/user/basics/ipam-add-ip.png)

### Unassign addresses

1. Select the addresses with their check boxes.
2. Click **Unassign**.
3. Confirm the dialog **Unassign IP address** with **Confirm**.
    The dialog explains that the linked object is removed and the address becomes unassigned.

For archived networks, **Unassign** is disabled (*Restore this object to be able to make changes.*).

## Categories of a Network object

On the object's details page, a Network object has these categories:

| Category | Content |
|---|---|
| **General** | Name, description and the other general attributes. |
| **Network definition** | Section, version, network address, subnet mask, default router, supernet. See [IP networking](ip-networking.md#network-definition). |
| **IP addresses** | The address table described above. |
| **DHCP scopes** | See [DHCP scopes](dhcp-scopes.md). |
| **Subnetworks** | The networks inside this network, with **New network** and **Edit**. |

## Limits and pitfalls

- A network appears in the tree only with a saved network definition.
    Objects of other classes, for example a class *Supernetwork* you created yourself, do not appear on the Networks page even if their name looks like a network.
- An address can only be assigned once per network.
- The statistics count used addresses against the size of the network; network and broadcast address are not counted as usable.
    The overview, the panel **Usage details**, and the column **Usage total** show the same figures for a network.

## Further readings

- [IP networking](ip-networking.md), the per-object category and the network definition
- [DHCP scopes](dhcp-scopes.md)
- [Object details page](object-details.md)
- [Objects](objects.md)
- [Categories and attributes](categories-and-attributes.md)
