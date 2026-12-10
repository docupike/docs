# DHCP scopes

The **DHCP scopes** category records the address ranges of a network that are managed by DHCP: ranges a DHCP server hands out, reserves, or must not use.
i-doit up uses the scopes in three places: the **Configuration** column of the IP address table, the selection of the next free address, and the *In DHCP scopes / Not in DHCP scopes* figures of the usage statistics.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 from the code of `4.0.0-rc.5` (`Entity/Category/Network/DhcpConfiguration.php`, `DhcpStatusEnumType.php`, `Repository/IpNetworkingRepository.php`, translations `network.dhcp-range.*`) and the documentation instance (4.0.0-rc.4, 10.12.2026). The sample data contain no DHCP scope; a screenshot of a filled scope table and of the grouped scope rows in the IP address table needs a scope to be created and is still missing. -->

## Where you find it

DHCP scopes are a category of the class **Network**.
You reach them in two ways; both show the same data and offer the same actions:

- On the object's [details page](object-details.md): category **DHCP scopes** under **All categories**.
- On the [Networks page](ipam.md): tab **DHCP scopes** of the network detail page (**Inventory > Networks**, then select the network).

![The DHCP scopes category of the network "Clients Arbeitsplätze (10.0.16.0/22)": the category sidebar with DHCP scopes selected, in the middle the empty table with the columns Title, IP range and DHCP entry type, the buttons New entry, Delete, Columns and Filters, and the hint "Define DHCP scopes – There are no DHCP scopes for this object defined yet. Let's create one." with the button New entry.](../../img/user/basics/dhcp-scopes.png)

## Rights

To create, change or delete DHCP scopes you need write permission for the category **DHCP scopes** of the Network object.
See [Rights and permissions](../../admin/rights-and-permissions.md).

## Attributes

| Attribute | Description |
|---|---|
| **Title** | Required. Name of the scope, for example *Clients* or *VoIP phones*. |
| **IP range** | Required. First and last address of the scope (**IP range from**, **IP range to**). Both must lie inside the network. |
| **DHCP entry type** | Required. The role of the range: **DHCP reserved**, **DHCP scope**, or **DHCP excluded**. |

## Create a DHCP scope

The network needs a saved [network definition](ip-networking.md#network-definition) first.

1. Open the network and go to **DHCP scopes**.
2. Click **New entry**.
3. Enter a **Title**.
4. Click the button next to **IP range**.
    The dialog **Select IP range** opens (*Type or select IP range.*).
5. Type the addresses in **IP range from** and **IP range to**, or select them in the address list:
    - **List** shows the addresses of the network with their **Configuration** and assigned **Objects**.
    - **Map** shows the network as a map of segments; use **Previous segment** and **Next segment** to move through larger networks.
    - **Clear selection** removes the selected range.

    Both views cover the whole network, sorted numerically, from the network address to the broadcast address.
    These two addresses are marked as such and cannot be part of a scope.
6. Click **Save** in the dialog **Select IP range**.
7. Select the **DHCP entry type**.
8. Click **Save**.

![The dialog "New entry" for a DHCP scope with the field Title, the opened list "DHCP entry type" with the entries DHCP reserved, DHCP scope and DHCP excluded, and the buttons Save and Cancel.](../../img/user/basics/dhcp-scopes-new-entry.png)

![The dialog "Select IP range" with the tabs List and Map, the fields "IP range from" and "IP range to", the button "Clear selection" and a list of the addresses of the network with the columns IP address, Configuration and Objects; the addresses 10.0.16.10 and 10.0.16.11 are statically assigned to PC-GF-001 and NB-MOBIL-001. Below the list "Nothing is selected", at the bottom Save and Cancel.](../../img/user/basics/dhcp-scopes-range.png)

### Validation

i-doit up checks the range when you save and marks the field:

| Message | Reason |
|---|---|
| *Start address should be before end address* | **IP range from** is higher than **IP range to**. |
| *IP address is not in network …* | An address lies outside the network. |
| *Network address can not be selected.* / *Broadcast address can not be selected.* | The range starts or ends on the network or broadcast address. |
| *There are collisions of the DHCP scope with other DHCP scopes of this network* | The range overlaps another scope of the same network. |

If saving fails, the dialog shows *Entry could not be saved. Please, check the highlighted fields.*

## Edit or delete a scope

- **Edit:** open the entry from the table and change its attributes.
- **Delete:** select the rows with their check boxes, click **Delete**, and confirm.

## Effect on the network

- **IP address table:** addresses inside a scope show the DHCP entry type of the scope in the **Configuration** column, see [IP address management](ipam.md#the-ip-addresses-table).
- **IP networking:** the read-only attribute **Configuration** of an address on a device shows the same DHCP entry type, see [IP networking](ip-networking.md#attributes).
- **Next free address:** **Select next free IP address** skips every address inside a DHCP scope of the network.
- **Usage statistics:** the panels **Usage details** and **IP addresses usage details** split the addresses into **Total**, **In DHCP scopes**, and **Not in DHCP scopes**.

## Further readings

- [IP address management](ipam.md)
- [IP networking](ip-networking.md)
- [Object details page](object-details.md)
- [Categories and attributes](categories-and-attributes.md)
