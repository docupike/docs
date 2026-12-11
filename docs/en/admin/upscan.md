# UPSCAN

<!--alex disable die-->

UPSCAN is a Windows desktop application that scans computers in your network and collects their inventory data.
It connects to i-doit up with an [app token](app-tokens.md).
This page explains how to start UPSCAN, connect it to i-doit up, scan computers, view the results, and export them to i-doit up or as text.

The user interface of UPSCAN is in German.
This page quotes its labels in German and explains them in English on first use.

## Requirements

- **Windows computer:** UPSCAN runs on Windows.
    The computer needs network access to the computers you want to scan and to your i-doit up instance.
- **App token:** You need an app token from i-doit up, see [Create an app token](app-tokens.md#create-an-app-token).
    UPSCAN works with the rights of the user that owns the token.
- **Login for the scanned computers:** UPSCAN logs on to each computer it scans.
    You need a login for these computers, for example a local administrator account.

## Start UPSCAN

UPSCAN comes as a folder that contains the program file `UpScan.exe`.

To start UPSCAN, run `UpScan.exe` from this folder on a Windows computer.

UPSCAN saves its settings and scan results in the file `UpScan.db3` in the same folder.

The main window has four tabs in its ribbon:

- **Inventar** (inventory): find computers, scan them, and export the results.
- **Berichte** (reports): open reports about the scans.
- **Einstellungen** (settings): set up what UPSCAN scans and how.
- **Administration**: connect UPSCAN to i-doit up.

## Connect UPSCAN to i-doit up

1. Open the tab **Administration** and click **Konfiguration öffnen** (open configuration).
    The dialog **Konfiguration für i-doit up** (configuration for i-doit up) opens on the tab **API**.
2. In **URL**, enter the address of your i-doit up instance.
3. In **Token**, paste the app token.
4. Click **Mandanten lesen** (read tenants).
    UPSCAN loads the tenants of your instance into the list **Mandant** (tenant).
5. Select the tenant in **Mandant**.
6. Click **Verbindung testen** (test connection).
    If URL and token are correct, UPSCAN shows the message **Verbindung erfolgreich** (connection successful).
7. Click **OK** to save the configuration.

Below the token, the dialog shows the addresses that UPSCAN derives from the URL, for example the address of the tenant list `/api/v2/tenant`.
You cannot edit them.

![The dialog "Konfiguration für i-doit up" in UPSCAN on the tab "API". The fields "URL" and "Token" are filled in, the list "Mandant" shows "Default". Below are four derived addresses, starting with "URL zum Importieren" and "URL zum Abfragen". In front of the dialog, the message "Verbindung erfolgreich" with an "OK" button is open. At the bottom are the buttons "Mandanten lesen", "Verbindung testen", "OK", and "Abbrechen".](../img/admin/upscan-connection-test.png)

## Set up the scan

Open the tab **Einstellungen** and click **Scan-Einstellungen** (scan settings).
The dialog **SCAN - INVENTAR EINSTELLUNGEN** (scan and inventory settings) has four tabs.

### Ping Einstellung

The tab **Ping Einstellung** (ping setting) contains the fields **Threads**, **Time Out**, and **SNMP String**.
By default, they are set to 20, 100, and `public`.

![The dialog "SCAN - INVENTAR EINSTELLUNGEN" in UPSCAN on the tab "Ping Einstellung" with the fields "Threads" (20), "Time Out" (100), and "SNMP String" (public). Behind it, the dialog "Import/Export Parameter" is open.](../img/admin/upscan-scan-settings-ping.png)

### IP Einstellung

On the tab **IP Einstellung** (IP setting), you define which IP addresses UPSCAN searches.

1. In **IP Range**, enter the first and the last address of the range.
2. Click the button to add the range.
    The range appears in the list **IP Address**.

The buttons next to **IP Range** add, edit, and delete ranges.

![The tab "IP Einstellung" in the UPSCAN scan settings. The field "IP Range" with the start and end address and three buttons next to it. Below is the list "IP Address" with one range. The addresses are hidden.](../img/admin/upscan-scan-settings-ip.png)

### Benutzer

On the tab **Benutzer** (users), you enter the logins that UPSCAN uses on the scanned computers.

1. Enter the login in **Login** and the password in **Password**.
2. Click the button to add the user.
    The user appears in the list below.

UPSCAN saves the logins in its database file.
The list must not be empty: if it is, UPSCAN shows the message **The Users list ist empty** when you close the dialog.

![The tab "Benutzer" in the UPSCAN scan settings. The fields "Login" and "Password" with three buttons next to them. Below is a list with the columns "Login" and "Password" and one entry with a hidden login and a masked password.](../img/admin/upscan-scan-settings-users.png)

### Informationen

On the tab **Informationen** (information), you select which data UPSCAN collects:
**OperatingSystem**, **Processors**, **DiskDrives**, **LogicalDisks**, **ComputerSystem**, **NetworkAdapters**, **DiskPartitions**, and **Softwares**.
**OperatingSystem** is always selected.
If the list is empty, UPSCAN shows the message **The Information list ist empty** when you close the dialog.

![The tab "Informationen" in the UPSCAN scan settings. Under "Informationen - Liste" are eight checkboxes. "OperatingSystem" is selected and grayed out, the other seven entries are selected.](../img/admin/upscan-scan-settings-information.png)

## Scan computers

The scan runs in two steps on the tab **Inventar**: first UPSCAN finds the computers, then it collects their inventory data.

1. Open the tab **Inventar** and click **Systeme ermitteln** (find systems).
    UPSCAN searches the IP ranges and lists every computer it finds.
    The list shows **Host name**, **Netbios Name**, and **Ip Computer** of each computer.
    The status bar shows how many computers UPSCAN found and pinged.

    ![The tab "Inventar" in UPSCAN after "Systeme ermitteln". The list contains one computer, its host name, NetBIOS name, and IP address are hidden. The group "Statistik" shows "neu: 1" and "nicht gescannt: 1". The detail area on the right shows "No data to display".](../img/admin/upscan-systems-found.png)

2. Right-click the computer in the list and select the user for the scan.
    Without a selected user, **Inventar starten** shows the message **Please select the user(s) to scan**.

    ![The UPSCAN computer list with a context menu on the selected computer. The context menu contains the user from the scan settings, the user name is hidden.](../img/admin/upscan-select-user.png)

3. Click **Inventar starten** (start inventory).
    The column **Progress** shows the progress of each computer.
    When the scan is complete, the status bar shows the duration in **Abgeschlossen in** (completed in) and the number of scanned computers.

The group **Statistik** (statistics) on the ribbon counts the computers as **neu** (new), **aktualisiert** (updated), **alt** (old), **nicht gescannt** (not scanned), and **gescannt** (scanned).

## View the inventory

Select a scanned computer in the list.
The detail area on the right shows the collected data, grouped into **Computer System**, **Operating System**, **Processors**, **Network Adapters**, **Disk Drives**, **Disk Partitions**, **Logical Disks**, and **Softwares**.
Click a group to show its data.

![The tab "Inventar" in UPSCAN after a scan. The computer in the list has a full progress bar, the group "Statistik" shows "gescannt: 1". On the right, the group "Computer System" is open and shows, for example, "Manufacturer", "Model", "Logical Processors", and "System Type". Computer name and domain are hidden.](../img/admin/upscan-inventory-scanned.png)

The group **Softwares** lists the installed software with **Name**, **Install Location**, and **Publisher**.
The status bar shows the number of software entries.

![The group "Softwares" in UPSCAN for a scanned computer. The list shows installed software such as Microsoft SQL Server 2022 and VMware Tools with the columns "Name", "Install Location", and "Publisher". The status bar shows "Softwares Anzahl: 31".](../img/admin/upscan-inventory-software.png)

### History

The sub-tab **Historie** (history) below the ribbon lists the earlier scans.
Each scan of a computer has its own row.

![The sub-tab "Historie" in UPSCAN. The list contains four rows for earlier scans with status icons, host names, NetBIOS names, and IP addresses are hidden.](../img/admin/upscan-history.png)

## Export to i-doit up

UPSCAN creates objects in i-doit up from the scanned computers.
It needs a working connection with app token and tenant, see [Connect UPSCAN to i-doit up](#connect-upscan-to-i-doit-up).
UPSCAN creates the objects in the tenant that you selected in **Mandant**.

### Map UPSCAN types to classes

UPSCAN uses the model of a computer as its type, for example `VMware20,1`.
Before UPSCAN can export a computer, its type needs a class in i-doit up.
You map each UPSCAN type to a class once, and UPSCAN saves the mapping.

If a type has no class yet, UPSCAN asks for it during the export.
The dialog **Zuordnung UPSCAN <--> i-doit up** (mapping UPSCAN to i-doit up) shows the message **Der Typ &lt;VMware20,1&gt; in UPSCAN hat keinen Typ in i-doit up.** (the type in UPSCAN has no type in i-doit up).
Select the class in the column **Typ i-doit up** (i-doit up type) and click **OK**.
The list contains the classes of your i-doit up instance.

![The dialog "Zuordnung UPSCAN <--> i-doit up" in front of the UPSCAN inventory. The message reads "Der Typ <VMware20,1> in UPSCAN hat keinen Typ in i-doit up.". The row "VMware20,1" in the column "Typ UPSCAN" has an open list in the column "Typ i-doit up" with classes such as "UPS", "VLAN", and "Workplace". At the bottom are the buttons "Lesen von i-doit up", "OK", and "Abbrechen". The computer in the list is hidden.](../img/admin/upscan-export-type-prompt.png)

To view or change the saved mappings, open the tab **Administration** and click **Zuordnung öffnen** (open mapping).
The dialog lists every UPSCAN type with its class.
Click the class of a type to select another class, then click **OK**.

UPSCAN reads the list of classes from i-doit up once and keeps it until you close UPSCAN.
If you add or rename classes in i-doit up, click **Lesen von i-doit up** (read from i-doit up) in this dialog.
UPSCAN then reads the list of classes again.
The saved mappings stay.

![The dialog "Zuordnung UPSCAN <--> i-doit up" opened from the tab "Administration". The type "VMware20,1" is mapped to the class "Server", and the list of classes is open with entries such as "Rack mount", "Router", "SaaS", and "Server".](../img/admin/upscan-export-mapping.png)

### Export computers

1. On the tab **Inventar**, select the scanned computers in the list.
2. Click **Ausgewählte exportieren** (export selected) and select **nach i-doit up** (to i-doit up).
    If the type of a computer has no class yet, UPSCAN asks for it first, see [Map UPSCAN types to classes](#map-upscan-types-to-classes).
3. When the export is complete, UPSCAN shows the message **Die ausgewählten Objekte konnten nach i-doit up importiert werden.** (the selected objects were imported into i-doit up).

![The tab "Inventar" in UPSCAN with the message "Die ausgewählten Objekte konnten nach i-doit up importiert werden." and an "OK" button. Host names, NetBIOS names, and IP addresses in the list are hidden, as well as computer name and domain in the detail area.](../img/admin/upscan-export-success.png)

### What UPSCAN creates in i-doit up

For each exported computer, UPSCAN creates an object of the mapped class.
The object name is the computer name without the domain.
UPSCAN fills these categories of the object:

- **CPU**: manufacturer, model, clock speed, cores, and threads.
- **Model**: manufacturer and model.
- **Devices**: the physical disks with size, connection type, manufacturer, and model.
- **Volumes**: the drives with drive letter, size, file system, and volume name.
- **IP networking**: the IPv4 and IPv6 addresses with their networks.
- **Installed OS**: the operating system with its installation date.
- **Installed software**: the installed software.

The categories **Host name** and **Memory** stay empty.

UPSCAN also creates the objects that these entries point to:

- An object of the class **Operating system** for the operating system, with OS type, edition, and version.
- An object of the class **Application** for each installed software, with manufacturer and version.
- An object of the class **Network** for each IP network, with the network definition and the assigned IP address.

UPSCAN creates one application per software name.
If the same name appears more than once in the software list of a computer, i-doit up shows it only once.
The number of applications can therefore be lower than the number of software entries in UPSCAN.

![The object of the exported computer in i-doit up, class "Server", on the category "Installed software". The list shows the software from the scan, such as "vs_communityx64msi", "Microsoft SQL Server 2022", and "VMware Tools", with the installation date. In the category list on the left, "CPU", "General", "IP networking", "Model", and "Devices" have entries. Object name and user names are hidden.](../img/admin/upscan-export-object.png)

### Export a computer again

If you export a computer again, UPSCAN updates the existing object in i-doit up.
It does not create a second object.
The objects for operating system, software, and networks are not created again either.

## Export the inventory as text

1. On the tab **Inventar**, select the computers in the list.
2. Click **Ausgewählte exportieren** (export selected) and select **Als Text** (as text).
    The window **Preview Export zum** (export preview) opens.
    It shows the data on the tabs **Infrastruktur** (infrastructure) and **Infrastrukturip** (infrastructure IP).
3. Click the button **Export**.

UPSCAN writes the files `Infrastruktur.txt` and `Infrastrukturip.txt` to its program folder.
The files are text files with semicolons as separators and a header row.
`Infrastruktur.txt` contains columns such as **Objektname** (object name), **Hersteller** (manufacturer), and **Seriennummer** (serial number).
`Infrastrukturip.txt` contains the network data, for example **IPAdresse** (IP address), **MACAdresse** (MAC address), **SubnetNetzMaske** (subnet mask), **Gateway**, and **DNSServer** (DNS server).

![The window "Preview Export zum" in UPSCAN on the tab "Infrastruktur". It shows one row with the columns "Objektname", "Notiz", "Lieferant", "Hersteller", "Inventarnummer", and "Seriennummer". Object name and serial number are hidden.](../img/admin/upscan-export-text.png)

## Reports

Open the tab **Berichte** and click **Berichte**.
The dialog **Bitte wählen Sie einen Bericht** (please select a report) offers four reports:

- **ausführlicher allgemeiner Bericht** (detailed general report)
- **ausführlicher Verlaufsbericht** (detailed history report)
- **Bericht zu Änderungen seit dem letzten Scan** (report on changes since the last scan)
- **Bericht Statistik** (statistics report)

![The dialog "Bitte wählen Sie einen Bericht" in UPSCAN. Under "Bericht - Liste" are four options: "ausführlicher allgemeiner Bericht", "ausführlicher Verlaufsbericht", "Bericht zu Änderungen seit dem letzten Scan", and "Bericht Statistik".](../img/admin/upscan-reports.png)

## Further readings

- [App tokens](app-tokens.md), create the token that UPSCAN uses.
- [Rights and permissions](rights-and-permissions.md), control what UPSCAN may do with its app token.
- [Tenants](tenants.md)

<!-- cspell:ignore Abbrechen Abfragen Abgeschlossen Adresse Als Anzahl Ausgewählte Benutzer Bericht Berichte EINSTELLUNGEN Einstellung Einstellungen Hersteller Historie INVENTAR Importieren Informationen Infrastruktur Infrastrukturip Inventar Inventarnummer Konfiguration Lieferant Liste Mandant Mandanten Maske Netbios Netz Notiz Objekte Objektname Seriennummer Sie Statistik Systeme Verbindung Verlaufsbericht Zuordnung aktualisiert allgemeiner ausführlicher ausgewählten communityx einen erfolgreich ermitteln exportieren für gescannt importiert ist keinen konnten lesen letzten nach neu nicht seit starten testen werden wählen zum Änderungen öffnen -->
