# IP networking

The **IP networking** category records the IP addresses of an object, for example a client, a server, or a printer.
Each entry is one address with its subnet mask and the **Network** object it belongs to.
The network itself is described by the **Network definition** category on a Network object, see [IP address management](ipam.md).

<!-- REVIEW (`cpm358`, 2026-12-10): rewritten for i-doit up 4.0 from the code of `4.0.0-rc.5` (`categoryConfiguration/cmdb.ip_networking.json`, `cmdb.network_definition.json`, `cmdb.object_ip.json`, `Entity/Category/Network/IpNetworking.php`, `js/src/modules/Network`) and the documentation instance (4.0.0-rc.4, 10.12.2026). The former statement that the category **IP addresses** was "formerly IP List" and is a multi-value variant with a **Host** attribute is not supported by the code: **IP addresses** is the address table of a Network object. -->

## Where you find the category

**IP networking** is a multi-value category: one object can have any number of addresses.
It is assigned to classes that connect to a network, for example **Client**, **Server**, or **Printer**.
Open the object and choose **IP networking** in the category sidebar under **All categories**.

The category table shows one row per address.
Above the table you find **Add IPv4**, **Add IPv6**, **Delete**, **Columns**, and **Filters**.
Each row has an action to open the entry and an action to duplicate it.

![The IP networking category of the client PC-GF-001: the category sidebar on the left with IP networking selected, in the middle a table with one entry 10.0.16.10, subnet mask 255.255.252.0/22, network "Clients Arbeitsplätze (10.0.16.0/22)", configuration "Statically assigned" and version IPv4, above it the buttons Add IPv4, Add IPv6 and Delete, and on the right the widgets Documents, History and Information.](../../img/user/basics/ip-networking.png)

## Rights

There is no separate right for IP addresses.
To add or change entries you need write permission for the category **IP networking** on the object.
If i-doit up has to create a new Network object for the address (see [Add an IP address](#add-an-ip-address)), you also need permission to create objects of the class **Network**.
See [Rights and permissions](../../admin/rights-and-permissions.md).

## Attributes

| Attribute | Description |
|---|---|
| **IP address** | The address. Required. It must lie inside the selected network. |
| **Subnetmask** | Required. You can type the prefix length (`22`), the prefix length with a slash (`/22`), or the dotted mask (`255.255.252.0`). i-doit up shows it as `255.255.252.0/22`. When you select a network, the field is filled with the subnet mask of its network definition. |
| **Network** | The Network object the address belongs to. Required, unless i-doit up creates a matching network for you. The button next to the field opens a network browser. |
| **Select next free IP address** | Check box in the add dialog. Available after you have selected a network. On saving, i-doit up assigns the next free address of the network instead of the address you typed. |
| **Configuration** | Read-only. Shows how the address is used in its network: the **DHCP entry type** of the [DHCP scope](dhcp-scopes.md) the address lies in (**DHCP reserved**, **DHCP scope**, **DHCP excluded**), otherwise **Statically assigned**. |
| **Version** | Read-only. **IPv4** or **IPv6**, set by the button you used to add the entry. |
| **Network interface card** | Free text, for example the name of the network card. |
| **Port name** | Free text. |
| **Port speed** | Number. |
| **Port speed unit** | Unit of the port speed, selected from a list. |
| **MAC address** | Free text. |

## Add an IP address

1. Open the object and choose **IP networking** in the category sidebar.
2. Click **Add IPv4** or **Add IPv6**.
    The dialog **Add new IPv4 address** or **Add new IPv6 address** opens.
3. Select the **Network**.
    The **Subnetmask** is taken from the network definition.
4. Either type the **IP address**, or check **Select next free IP address**.
5. Optionally fill in **Network interface card**, **Port name**, **Port speed**, **Port speed unit**, and **MAC address**.
6. Click **Save**.

![The dialog "Add new IPv4 address" with the required fields IP address, Subnetmask and Network (with a button for the network browser next to it), the disabled check box "Select next free IP address", the fields Network interface card, Port name, Port speed, Port speed unit and MAC address, and the buttons Save and Cancel.](../../img/user/basics/ip-networking-add.png)

### Next free address

With **Select next free IP address**, i-doit up searches the network from the lowest address upwards and takes the first address that is

- not the network address and not the broadcast address,
- not used by another entry, and
- not inside a DHCP scope of the network.

After saving, a notification shows *The next free IPv4 address … has been assigned to this object.* with the button **Show**.
If the network has no free address left, the dialog shows *No free IP address available in this network* and the check box stays disabled.

### Without a network: automatic network creation

If you type an address and a subnet mask but leave **Network** empty, i-doit up looks for a Network object whose network definition contains the address:

- **No matching network:** the dialog shows *No suitable network found. A new object will be created.*
    On saving, i-doit up creates a Network object named after the network address and prefix (for example `10.0.20.0/24`) with a network definition, and assigns the address to it.
    A notification *A suitable network … has been created* offers the button **Show network**.
- **More than one matching network:** the dialog asks you to select one from the list.

If you are not allowed to create Network objects, saving fails with a message that you have to select an existing network.

## Network definition

The **Network definition** category belongs to Network objects and describes the network itself, not a single address.
The IP addresses of a network can only be managed after its network definition has been saved, see [IP address management](ipam.md#network-definition-is-a-prerequisite).

| Attribute | Description |
|---|---|
| **Section** | Required. The section of the IPAM tree the network belongs to. The default is **All networks**. Sections are created on the **Networks** page, see [IP address management](ipam.md#sections). |
| **Version** | Required. **IPv4** or **IPv6**. |
| **Network address** | Required. The first address of the network. If the address does not match the subnet mask, i-doit up shows *This network address is invalid for the given subnet mask.* and offers **Use proposed address**. |
| **Subnetmask** | Required. Same notations as in IP networking. |
| **Default router** | Optional. The address of the default gateway. It is marked with a router icon in the IP address table of the network. |
| **Supernet** | Hidden under **1 more attribute**. The Network object that contains this network. i-doit up sets it automatically from the address ranges of the networks. |

## IP addresses (on Network objects)

Network objects have the category **IP addresses**.
It is not a list you fill in by hand but the address table of the network: it shows every address of the network together with the object it is assigned to.
An address you add in **IP networking** on a device appears here automatically, and an address you assign here appears in the **IP networking** category of the device.
The table, its filters and the assign and unassign actions are described in [IP address management](ipam.md#the-ip-addresses-table).

## Limits and pitfalls

- **Version** cannot be selected in the dialog.
    To record an IPv6 address, use **Add IPv6**.
- **Configuration** cannot be edited.
    To mark addresses as DHCP-managed, create a [DHCP scope](dhcp-scopes.md) in the network.
- An address can only be used once per network: a second entry with the same address is rejected with *This IP address has already been taken.*

## Further readings

- [IP address management](ipam.md), the Networks page and the IP address table of a network
- [DHCP scopes](dhcp-scopes.md)
- [Objects](objects.md)
- [Categories and attributes](categories-and-attributes.md)
- [Classes](classes.md)
