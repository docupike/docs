---
title: Workplace documentation
description: How to document a complete workplace
lang: en
---

# A complete Workplace documentation

In this use case, we create a building, assign rooms to it, and fully document an employee's workplace: the person, the workplace, the client with its technical data, a monitor, and a docking station in a class of its own.

<!-- REVIEW (`cpm358`, 2026-12-10): revised for i-doit up 4.0 and checked on the documentation instance with its sample data (building Hauptverwaltung Hamburg, client PC-GF-001, person Anna Müller, workplace WP-EK-01). New screenshots were taken read-only: dialogs were opened and closed with Cancel, nothing was saved. Images that need saved data or an uploaded file (bulk edit, CSV import, Purpose list, Invoices, Accounting and Display of a monitor; the sample monitors have no display data) could not be reproduced and still show the predecessor version (product name "docupike"); they are marked in the text. -->

## Step 1: Create buildings and rooms

To add devices, contracts, people, and other assets to buildings and rooms later, create the buildings and rooms first.
If you want to document only devices, you can skip this step or do it later.

Relationships between objects can be added, changed, or removed in i-doit up at any time.

### Create a building

Open **Inventory > Finder**.
The sidebar lists all classes in which you can create objects.
In i-doit up, an object represents an asset: a building, a notebook, a person, or a contract.
The class of an object decides which categories, and therefore which information, are available.

![The object page of the building Hauptverwaltung Hamburg with the category General opened. The sidebar lists the categories of the class Building, including Address and contact, Building information, Location, Location (linked objects), and Location details.](../../img/screenshots/create-buildings-rooms-and-workplaces/image001.png)
**Building object:** For buildings, for example, the address and the objects located in the building are available as categories.

![The object page of the client PC-GF-001 with the category list of the class Client: Access, Accounting, Assigned licenses, Contacts, Contracts, CPU, Display, Form factor, General, Graphics card, Host name, IP networking, Location, Memory, Model, and Warranty.](../../img/screenshots/create-buildings-rooms-and-workplaces/image002.png)
**Client object:** Contacts and contracts can also be linked to clients, but the focus is on technical information.

!!! tip
    Each class can be customized. Administrators add or remove categories in **Settings > CMDB Configuration > Classes**, see [Classes](../../admin/custom-classes.md).

We now create a building called "Branch":

1. In the Finder, select the class **Building**.
2. Click **New object**.
3. Enter the name `Branch` and save.

![The dialog "Create new object" with the name Branch entered, the class Building, and the Number of objects 1 (max. 100), and the buttons Save and Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image003.png)

### Create and assign rooms

Next, create the rooms of the building, either one by one in the Finder or with a CSV import (see [Variant 2](#variant-2-create-rooms-via-csv)).

In the Finder, select the class **Room**.

![The Finder with the class Room selected; the table lists the rooms of the sample data.](../../img/screenshots/create-buildings-rooms-and-workplaces/image004.png)

1. Click **New object**, enter a name, and set **Number of objects** to the number of rooms, for example 5 (up to 100 objects at once). Rename the rooms afterwards if necessary.
2. Tick all new rooms in the table and click **Edit**.
3. In the bulk editing, select the category **Location** and select the building "Branch" as location for all rooms, see [Bulk actions](../finder/bulk-actions.md).

![Bulk editing of the category Location for several rooms (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image005.png)

To check the result, open **Inventory > Locations**.

![The menu Inventory in the top navigation with the entries Finder, Locations, and Networks.](../../img/screenshots/create-buildings-rooms-and-workplaces/image006.png)

The building is now shown in the location tree with its rooms.

![The Locations view with the building Hauptverwaltung Hamburg selected in the location tree.](../../img/screenshots/create-buildings-rooms-and-workplaces/image007.png)

More about location trees: [Locations](locations.md).

### Variant 2: Create rooms via CSV

You can also import the rooms from a CSV file, for example with one column for the name and one for the location.
The import is started in the Finder with the icon **Import from CSV file**; the six steps are described in [Import data](import-data.md).

1. Upload the file and set header and separator.

    ![Step 2 of the CSV import with header and separator settings (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image008.png)

2. Select the class **Room**.

    ![Class selection in the CSV import (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image009.png)

3. Map the first column to the attribute **Name** (category **General**) and the second column to **Location** (category **Location**).

    ![Attribute mapping in the CSV import (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image010.png)

4. Since these are new objects, answer _Do you want to update data of already existing objects?_ with **No**, check the preview, and click **Start import**.

Then check the result in **Inventory > Locations**.

![The menu Inventory with the entry Locations.](../../img/screenshots/create-buildings-rooms-and-workplaces/image011.png)

![The location tree with the building and its rooms.](../../img/screenshots/create-buildings-rooms-and-workplaces/image012.png)

## Step 2: Create persons

Now we add people. Like rooms and buildings, they can be created one by one in the class **Person**.
Often, however, you want to create many people at once, for example from an export of a customer management system, the Active Directory, or a spreadsheet.

In this example, we import the following list of people:

| **Employee ID** | **Name**             | **Job Title**      | **Business e-mail**        | **Telephone**  |
| --------------- | -------------------- | ------------------ | -------------------------- | -------------- |
| `E001`          | `Ambrose Tretgall`   | CEO                | `tretgall@example.com`     | `+49 40 1234567` |
| `E002`          | `Audrey Blondcrew`   | CFO                | `blondcrew@example.com`    | `+49 40 1234567` |
| `E003`          | `Channing Wheatend`  | CMO                | `wheatend@example.com`     | `+49 40 1234567` |
| `E004`          | `Clarissa Baudstaff` | IT Manager         | `baudstaff@example.com`    | `+49 40 1234567` |
| `E005`          | `Davin Silvercocke`  | Sales Accountant   | `silvercocke@example.com`  | `+49 40 1234567` |
| `E006`          | `Dorian Glewrodger`  | Sales Accountant   | `glewrodger@example.com`   | `+49 40 1234567` |
| `E007`          | `Ethan Groomstone`   | Sales Accountant   | `groomstone@example.com`   | `+49 40 1234567` |
| `E008`          | `George Smith`       | Senior IT Engineer | `smith@example.com`        | `+49 40 1234567` |
| `E009`          | `Fabian Prickflour`  | IT Engineer        | `prickflour@example.com`   | `+49 40 1234567` |
| `E010`          | `Fenton Wrightley`   | Sales Accountant   | `wrightley@example.com`    | `+49 40 1234567` |

### Create persons via CSV import

In the Finder, select the class **Person** and click the icon **Import from CSV file**.

![The Finder with the class Person selected; next to New object and Edit is the icon Import from CSV file.](../../img/screenshots/create-buildings-rooms-and-workplaces/image013.png)

Upload the CSV file.
With the correct separator, the preview shows the data in columns:

![CSV preview with the correct separator (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image014.png)

If you select the wrong separator, all values appear in one column. In this case, check the file or select the other separator.

![CSV preview with the wrong separator (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image015.png)

Then map the columns to the attributes of the class Person:

![Attribute mapping for persons (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image016.png)

## Step 3: Document the workplace

Create the workplace in the class **Workplace**: in the Finder, select the class, click **New object**, and enter a name, for example `Workplace Smith`.
Then open the category **Location** of the workplace and select the room.

Alternatively, start from the room: in **Inventory > Locations**, select the room and click **Add object**.
The dialog **Add objects** places existing objects in the room: tick the workplace and click **Move**. With **New object** in the dialog you can create a missing object first.

![The dialog "Add objects" for the room Büro GF 01 with the hint "Select objects you want to add to the current location.", a search field, the class list with All objects (221), and the object table with the button New object. At the bottom the buttons Move and Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image017.png)

Users, administrators, and other important contacts are entered in the category **Contacts**:
click **New entry**, select the person "George Smith" in **Name**, select the role "User" in **Role**, and save.

![The dialog "New entry" of the category Contacts with the fields Name (REQUIRED, "Select object") and Role ("Select role") and the buttons Save and Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image018.png)

!!! note "Contacts of a workplace"
    In the default configuration, the class **Workplace** contains only the categories **General** and **Location**.
    To enter contacts for the workplace itself, an administrator adds the category **Contacts** to the class (**Settings > CMDB Configuration > Classes > Workplace > Add category**).
    Otherwise, enter the person in the category **Contacts** of each device, as shown above for a client.

### Linked objects

The link works in both directions.
If you open the person "George Smith", the category **Contacts (linked objects)** lists all objects in which George Smith is entered as a contact.

![The person Anna Müller with the category Contacts (linked objects): a table of 93 objects, such as wireless access points, switches, clients, and routers, with the columns Name, Class, Role, and Location.](../../img/screenshots/create-buildings-rooms-and-workplaces/image019.png)

If you open the room in which the workplace is located, the category **Location (linked objects)** lists the workplace.
This is a physical relationship, so it appears there and not in **Contacts (linked objects)**.
In **Inventory > Locations**, the same objects are listed when you select the room.

![The Locations view with the room Büro GF 01 selected: the table lists the seven objects placed in it, three printers, a cellular phone, a monitor, the client PC-GF-001, and a VoIP phone.](../../img/screenshots/create-buildings-rooms-and-workplaces/image020.png)

!!! warning "Workplace is not a location class"
    In the default configuration, **Workplace** is not a location class: a workplace can be placed in a room, but devices cannot be placed _in_ a workplace.
    To assign client, monitor, and docking station to the workplace via the category **Location**, an administrator first sets **Location Class** of the class Workplace to **Is used as location** (**Settings > CMDB Configuration > Classes > Workplace**), see [Locations](locations.md#use-another-class-as-a-location).
    Without this setting, place the devices in the room and link the person in the category **Contacts** of each device.

<!-- REVIEW (`cpm358`, 2026-12-10): on the 4.0 instance the class Workplace has Location Class "Disable" and only the categories General and Location, so the previous text (devices placed in the workplace, category "Location (linked objects)" of the workplace) does not work without changing the class. Please decide whether Workplace should be a location class by default. -->

### Create workplace devices

Now we add the devices.
In the Finder, select the class **Client**.

![The Finder with the class Client selected.](../../img/screenshots/create-buildings-rooms-and-workplaces/image021.png)

Create a new client with **New object**.

The category **General** contains general information about the object and is available in every class.
In addition to the name, you can assign tags or add a description.

**Customize visible fields**

With the gear icon next to the category name, you open the dialog **Edit attributes** and choose which attributes are shown in the category.
Tick or untick the attributes and click **Confirm**.
This way the view can be limited to the necessary minimum.

![The dialog "Edit attributes" of the category General with a search field, the ticked Attributes (6) Name, System ID, Lifecycle stage, Purpose, Tags, and Description, and the unticked Hidden Attributes (8) Object ID, Documentation state, Class, Created by, Created, Changed by, Last change, and Tenant. At the bottom Confirm and Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image022.png)

Attributes that are not shown are collected below the visible ones (_… more attributes_, **Show**).
For example, you can show the attributes **Object ID**, **Created by**, and **Changed by**:

!!! info
    **Object ID:** Generated automatically once; identifies the object.
    **Created by:** The user who created the object.
    **Changed by:** The user who last changed the object.

![The category General of the client PC-GF-001.](../../img/screenshots/create-buildings-rooms-and-workplaces/image023.png)

As name, we enter a designation for the notebook, for example "Notebook Smith".
In **System ID** you can enter your own identification number, if available.

If necessary, select a purpose in the attribute **Purpose**. New values for such lists can be added directly in the field.

![Adding a new value to the list of the attribute Purpose (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image024.png)

All objects can be tagged to group them and to evaluate them specifically.

### Documentation of general information

The sidebar of the object page lists the categories of the class.

![The client PC-GF-001 with the category Accounting: Inventory number, Currency, Cost center, Purchased at, Cost unit, Recurring, Investment cost, and Annual operation expense.](../../img/screenshots/create-buildings-rooms-and-workplaces/image025.png)

In the category **Accounting**, enter financial information about the device, for example the inventory number, the cost center, the cost unit, the investment costs, the operating costs, and the purchase.

Other useful categories for clients:

![The client PC-GF-001 with the category Warranty: Warranty start date, Warranty period amount, Warranty period unit, Warranty ends, and Vendor contact.](../../img/screenshots/create-buildings-rooms-and-workplaces/image026.png)

**Warranty:** Records warranty claims and periods.

![A new entry in the category Invoices (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image027.png)

**Invoices:** Records invoices for the device. In the default configuration this category is not assigned to the class Client; an administrator adds it with **Add category** in **Settings > CMDB Configuration > Classes > Client**.

## Documentation of technical information

Devices and systems also need technical information.
For our notebook, we record the CPU, memory, storage, and graphics card.

### CPU

In the category **CPU**, add physical CPUs with **New entry**.
Besides vendor and model, you can document the clock speed, the number of cores, and the threads.

![The client PC-GF-001 with the category CPU: one entry Intel Core i5-12500 with clock speed, cores, and threads.](../../img/screenshots/create-buildings-rooms-and-workplaces/image028.png)

### Memory

In the category **Memory**, document size and type of the RAM, the slot, and vendor and model.

![The dialog "New entry" of the category Memory with the fields Size, Size (unit) with GB, Type, Slot, Vendor, Model ("Choose Vendor first"), and Number of entries (REQUIRED, max. 100), and the buttons Save and Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image029.png)

Add one entry per installed module and enter its slot.

![The client PC-GF-001 with the category Memory: two entries of 8 GB DDR4 each.](../../img/screenshots/create-buildings-rooms-and-workplaces/image030.png)

## Document periphery

In the same way, add a monitor in the class **Monitor**.
Select the room (or the workplace, if it is a location class) in the category **Location** and enter the technical data in the category **Display**.

![The category Display of a monitor (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image031.png)

If you want to evaluate the costs of monitors later, also fill in the category **Accounting**.
In the default configuration, the class Monitor contains only the categories General, Form factor, Location, Model, and Display; an administrator adds **Accounting** with **Add category**.

![The category Accounting of a monitor (predecessor version).](../../img/screenshots/create-buildings-rooms-and-workplaces/image032.png)

## Create a new class for docking stations

You can create your own classes for specific devices or systems.
In this example, we create a class for docking stations and add a device of this class to the workplace.
This requires the right to manage classes, see [Classes](../../admin/custom-classes.md).

Open the settings with the avatar at the top right and **Settings**.

![The user menu at the top right with the entries Give feedback, Settings, and Logout.](../../img/screenshots/create-buildings-rooms-and-workplaces/image033.png)

1. In the sidebar, open **CMDB Configuration > Classes** and click **New class**.
2. Enter the name `Docking station` and select a collection, for example "Infrastructure". The collection can be changed later; classes without a collection are not shown in the Finder.

    ![The dialog "Create new class" with the name Docking station entered, the empty field Collection, and the warning "No Collection selected: Classes without any collections remain hidden in the system and users are unable to use the class."](../../img/screenshots/create-buildings-rooms-and-workplaces/image034.png)

3. Docking stations need investment costs and a fixed location. Add the categories **Location** and **Accounting** with **Add category**.
4. Leave **Location Class** on **Disable**. This setting is only needed if the class should contain other objects, for example floors, racks, or workshops.

![The class Workplace in Settings > CMDB Configuration > Classes with the tabs Details and Statistics, the field Location Class, the collections, the table columns, and the containing categories General and Location.](../../img/screenshots/create-buildings-rooms-and-workplaces/image035.png)

Then switch back to the Finder and select the collection "Infrastructure".
There you find the new class **Docking station** and create a device.
Enter the investment costs and select the location in the category **Location**.

If the class Workplace is a location class, George Smith's workplace now lists the notebook, the monitor, and the docking station in the category **Location (linked objects)**.

## Further readings

- [Locations](locations.md)
- [Import data](import-data.md)
- [Quick edit in lists](quick-edit-in-lists.md)
- [Classes](../../admin/custom-classes.md)
