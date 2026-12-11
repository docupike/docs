# UPSCAN

UPSCAN ist eine Windows-Desktop-Anwendung, die Computer in Ihrem Netzwerk scannt und deren Inventardaten sammelt.
Mit i-doit up verbindet sich UPSCAN über ein [App-Token](app-tokens.md).
Diese Seite beschreibt, wie Sie UPSCAN starten, mit i-doit up verbinden, Computer scannen, die Ergebnisse ansehen und sie nach i-doit up oder als Text exportieren.

## Voraussetzungen

- **Windows-Computer:** UPSCAN läuft unter Windows.
    Der Computer braucht Netzwerkzugriff auf die Computer, die Sie scannen möchten, und auf Ihre i-doit up Instanz.
- **App-Token:** Sie brauchen ein App-Token aus i-doit up, siehe [App-Token erstellen](app-tokens.md#app-token-erstellen).
    UPSCAN arbeitet mit den Rechten des Benutzers, dem das Token gehört.
- **Anmeldung an den gescannten Computern:** UPSCAN meldet sich an jedem Computer an, den es scannt.
    Sie brauchen dafür eine Anmeldung an diesen Computern, zum Beispiel ein lokales Administratorkonto.

## UPSCAN starten

UPSCAN wird als Ordner geliefert, der die Programmdatei `UpScan.exe` enthält.

Um UPSCAN zu starten, führen Sie `UpScan.exe` aus diesem Ordner auf einem Windows-Computer aus.

UPSCAN speichert seine Einstellungen und Scan-Ergebnisse in der Datei `UpScan.db3` im selben Ordner.

Das Hauptfenster hat im Menüband vier Reiter:

- **Inventar:** Computer ermitteln, scannen und die Ergebnisse exportieren.
- **Berichte:** Berichte zu den Scans öffnen.
- **Einstellungen:** festlegen, was und wie UPSCAN scannt.
- **Administration:** UPSCAN mit i-doit up verbinden.

## UPSCAN mit i-doit up verbinden

1. Öffnen Sie den Reiter **Administration** und klicken Sie auf **Konfiguration öffnen**.
    Der Dialog **Konfiguration für i-doit up** öffnet sich im Reiter **API**.
2. Geben Sie unter **URL** die Adresse Ihrer i-doit up Instanz ein.
3. Fügen Sie unter **Token** das App-Token ein.
4. Klicken Sie auf **Mandanten lesen**.
    UPSCAN lädt die Mandanten Ihrer Instanz in die Liste **Mandant**.
5. Wählen Sie unter **Mandant** den Mandanten aus.
6. Klicken Sie auf **Verbindung testen**.
    Stimmen URL und Token, zeigt UPSCAN die Meldung **Verbindung erfolgreich**.
7. Klicken Sie auf **OK**, um die Konfiguration zu speichern.

Unter dem Token zeigt der Dialog die Adressen, die UPSCAN aus der URL ableitet, zum Beispiel die Adresse der Mandantenliste `/api/v2/tenant`.
Diese Adressen können Sie nicht bearbeiten.

![Der Dialog "Konfiguration für i-doit up" in UPSCAN im Reiter "API". Die Felder "URL" und "Token" sind ausgefüllt, die Liste "Mandant" zeigt "Default". Darunter stehen die abgeleiteten Adressen "URL zum Importieren", "URL zum Abfragen", "URL für Batch" und "URL für die Mandanten". Vor dem Dialog ist die Meldung "Verbindung erfolgreich" mit dem Button "OK" geöffnet. Unten stehen die Buttons "Mandanten lesen", "Verbindung testen", "OK" und "Abbrechen".](../img/admin/upscan-connection-test.png)

## Scan einrichten

Öffnen Sie den Reiter **Einstellungen** und klicken Sie auf **Scan-Einstellungen**.
Der Dialog **SCAN - INVENTAR EINSTELLUNGEN** hat vier Reiter.

### Ping Einstellung

Der Reiter **Ping Einstellung** enthält die Felder **Threads**, **Time Out** und **SNMP String**.
Voreingestellt sind 20, 100 und `public`.

![Der Dialog "SCAN - INVENTAR EINSTELLUNGEN" in UPSCAN im Reiter "Ping Einstellung" mit den Feldern "Threads" (20), "Time Out" (100) und "SNMP String" (public). Dahinter ist der Dialog "Import/Export Parameter" geöffnet.](../img/admin/upscan-scan-settings-ping.png)

### IP Einstellung

Im Reiter **IP Einstellung** legen Sie fest, welche IP-Adressen UPSCAN durchsucht.

1. Geben Sie unter **IP Range** die erste und die letzte Adresse des Bereichs ein.
2. Klicken Sie auf den Button zum Hinzufügen.
    Der Bereich erscheint in der Liste **IP Address**.

Mit den Buttons neben **IP Range** fügen Sie Bereiche hinzu, bearbeiten und löschen sie.

![Der Reiter "IP Einstellung" in den Scan-Einstellungen von UPSCAN. Das Feld "IP Range" mit Start- und Endadresse und daneben drei Buttons. Darunter die Liste "IP Address" mit einem Bereich. Die Adressen sind ausgeblendet.](../img/admin/upscan-scan-settings-ip.png)

### Benutzer

Im Reiter **Benutzer** tragen Sie die Anmeldungen ein, die UPSCAN an den gescannten Computern verwendet.

1. Geben Sie unter **Login** den Anmeldenamen und unter **Password** das Passwort ein.
2. Klicken Sie auf den Button zum Hinzufügen.
    Der Benutzer erscheint in der Liste darunter.

UPSCAN speichert die Anmeldungen in seiner Datenbankdatei.
Die Liste darf nicht leer sein: Ist sie leer, zeigt UPSCAN beim Schließen des Dialogs die Meldung **The Users list ist empty**.

![Der Reiter "Benutzer" in den Scan-Einstellungen von UPSCAN. Die Felder "Login" und "Password" mit drei Buttons daneben. Darunter eine Liste mit den Spalten "Login" und "Password" und einem Eintrag mit ausgeblendetem Anmeldenamen und maskiertem Passwort.](../img/admin/upscan-scan-settings-users.png)

### Informationen

Im Reiter **Informationen** wählen Sie aus, welche Daten UPSCAN sammelt:
**OperatingSystem**, **Processors**, **DiskDrives**, **LogicalDisks**, **ComputerSystem**, **NetworkAdapters**, **DiskPartitions** und **Softwares**.
**OperatingSystem** ist immer ausgewählt.
Ist die Liste leer, zeigt UPSCAN beim Schließen des Dialogs die Meldung **The Information list ist empty**.

![Der Reiter "Informationen" in den Scan-Einstellungen von UPSCAN. Unter "Informationen - Liste" stehen acht Kontrollkästchen. "OperatingSystem" ist ausgewählt und ausgegraut, die anderen sieben Einträge sind ausgewählt.](../img/admin/upscan-scan-settings-information.png)

## Computer scannen

Der Scan läuft im Reiter **Inventar** in zwei Schritten: Zuerst ermittelt UPSCAN die Computer, dann sammelt es deren Inventardaten.

1. Öffnen Sie den Reiter **Inventar** und klicken Sie auf **Systeme ermitteln**.
    UPSCAN durchsucht die IP-Bereiche und listet jeden gefundenen Computer auf.
    Die Liste zeigt zu jedem Computer **Host name**, **Netbios Name** und **Ip Computer**.
    Die Statusleiste zeigt, wie viele Computer UPSCAN gefunden und angepingt hat.

    ![Der Reiter "Inventar" in UPSCAN nach "Systeme ermitteln". Die Liste enthält einen Computer, Hostname, NetBIOS-Name und IP-Adresse sind ausgeblendet. Die Gruppe "Statistik" zeigt "neu: 1" und "nicht gescannt: 1". Der Detailbereich rechts zeigt "No data to display".](../img/admin/upscan-systems-found.png)

2. Klicken Sie mit der rechten Maustaste auf den Computer in der Liste und wählen Sie den Benutzer für den Scan aus.
    Ohne ausgewählten Benutzer zeigt **Inventar starten** die Meldung **Please select the user(s) to scan**.

    ![Die Computerliste in UPSCAN mit einem Kontextmenü am ausgewählten Computer. Das Kontextmenü enthält den Benutzer aus den Scan-Einstellungen, der Benutzername ist ausgeblendet.](../img/admin/upscan-select-user.png)

3. Klicken Sie auf **Inventar starten**.
    Die Spalte **Progress** zeigt den Fortschritt je Computer.
    Nach dem Scan zeigt die Statusleiste unter **Abgeschlossen in** die Dauer und die Anzahl der gescannten Computer.

Die Gruppe **Statistik** im Menüband zählt die Computer als **neu**, **aktualisiert**, **alt**, **nicht gescannt** und **gescannt**.

## Inventar ansehen

Wählen Sie einen gescannten Computer in der Liste aus.
Der Detailbereich rechts zeigt die gesammelten Daten, gruppiert in **Computer System**, **Operating System**, **Processors**, **Network Adapters**, **Disk Drives**, **Disk Partitions**, **Logical Disks** und **Softwares**.
Klicken Sie auf eine Gruppe, um ihre Daten anzuzeigen.

![Der Reiter "Inventar" in UPSCAN nach einem Scan. Der Computer in der Liste hat einen vollen Fortschrittsbalken, die Gruppe "Statistik" zeigt "gescannt: 1". Rechts ist die Gruppe "Computer System" geöffnet und zeigt zum Beispiel "Manufacturer", "Model", "Logical Processors" und "System Type". Computername und Domäne sind ausgeblendet.](../img/admin/upscan-inventory-scanned.png)

Die Gruppe **Softwares** listet die installierte Software mit **Name**, **Install Location** und **Publisher**.
Die Statusleiste zeigt die Anzahl der Software-Einträge.

![Die Gruppe "Softwares" in UPSCAN für einen gescannten Computer. Die Liste zeigt installierte Software wie Microsoft SQL Server 2022 und VMware Tools mit den Spalten "Name", "Install Location" und "Publisher". Die Statusleiste zeigt "Softwares Anzahl: 31".](../img/admin/upscan-inventory-software.png)

### Historie

Der Unterreiter **Historie** unter dem Menüband listet die früheren Scans.
Jeder Scan eines Computers hat eine eigene Zeile.

![Der Unterreiter "Historie" in UPSCAN. Die Liste enthält vier Zeilen zu früheren Scans mit Statussymbolen, Hostnamen, NetBIOS-Namen und IP-Adressen sind ausgeblendet.](../img/admin/upscan-history.png)

## Export nach i-doit up

UPSCAN legt aus den gescannten Computern Objekte in i-doit up an.
Dafür braucht UPSCAN eine funktionierende Verbindung mit App-Token und Mandant, siehe [UPSCAN mit i-doit up verbinden](#upscan-mit-i-doit-up-verbinden).
UPSCAN legt die Objekte in dem Mandanten an, den Sie unter **Mandant** ausgewählt haben.

### UPSCAN-Typen Klassen zuordnen

UPSCAN verwendet das Modell eines Computers als dessen Typ, zum Beispiel `VMware20,1`.
Bevor UPSCAN einen Computer exportieren kann, braucht sein Typ eine Klasse in i-doit up.
Sie ordnen jedem UPSCAN-Typ einmal eine Klasse zu, UPSCAN speichert die Zuordnung.

Hat ein Typ noch keine Klasse, fragt UPSCAN beim Export danach.
Der Dialog **Zuordnung UPSCAN <--> i-doit up** zeigt die Meldung **Der Typ &lt;VMware20,1&gt; in UPSCAN hat keinen Typ in i-doit up.**
Wählen Sie in der Spalte **Typ i-doit up** die Klasse aus und klicken Sie auf **OK**.
Die Liste enthält die Klassen Ihrer i-doit up Instanz.

![Der Dialog "Zuordnung UPSCAN <--> i-doit up" vor dem Inventar von UPSCAN. Die Meldung lautet "Der Typ <VMware20,1> in UPSCAN hat keinen Typ in i-doit up.". In der Zeile "VMware20,1" der Spalte "Typ UPSCAN" ist in der Spalte "Typ i-doit up" eine Liste mit Klassen wie "UPS", "VLAN" und "Workplace" geöffnet. Unten stehen die Buttons "Lesen von i-doit up", "OK" und "Abbrechen". Der Computer in der Liste ist ausgeblendet.](../img/admin/upscan-export-type-prompt.png)

Um die gespeicherten Zuordnungen anzusehen oder zu ändern, öffnen Sie den Reiter **Administration** und klicken Sie auf **Zuordnung öffnen**.
Der Dialog listet jeden UPSCAN-Typ mit seiner Klasse auf.
Klicken Sie auf die Klasse eines Typs, um eine andere Klasse auszuwählen, und klicken Sie dann auf **OK**.

UPSCAN liest die Liste der Klassen einmal aus i-doit up und behält sie, bis Sie UPSCAN schließen.
Wenn Sie in i-doit up Klassen hinzufügen oder umbenennen, klicken Sie in diesem Dialog auf **Lesen von i-doit up**.
UPSCAN liest die Liste der Klassen dann neu.
Die gespeicherten Zuordnungen bleiben erhalten.

![Der Dialog "Zuordnung UPSCAN <--> i-doit up", geöffnet aus dem Reiter "Administration". Der Typ "VMware20,1" ist der Klasse "Server" zugeordnet, die Liste der Klassen ist mit Einträgen wie "Rack mount", "Router", "SaaS" und "Server" geöffnet.](../img/admin/upscan-export-mapping.png)

### Computer exportieren

1. Wählen Sie im Reiter **Inventar** die gescannten Computer in der Liste aus.
2. Klicken Sie auf **Ausgewählte exportieren** und wählen Sie **nach i-doit up**.
    Hat der Typ eines Computers noch keine Klasse, fragt UPSCAN zuerst danach, siehe [UPSCAN-Typen Klassen zuordnen](#upscan-typen-klassen-zuordnen).
3. Ist der Export abgeschlossen, zeigt UPSCAN die Meldung **Die ausgewählten Objekte konnten nach i-doit up importiert werden.**

![Der Reiter "Inventar" in UPSCAN mit der Meldung "Die ausgewählten Objekte konnten nach i-doit up importiert werden." und dem Button "OK". Hostnamen, NetBIOS-Namen und IP-Adressen in der Liste sind ausgeblendet, ebenso Computername und Domäne im Detailbereich.](../img/admin/upscan-export-success.png)

### Was UPSCAN in i-doit up anlegt

Für jeden exportierten Computer legt UPSCAN ein Objekt der zugeordneten Klasse an.
Der Objektname ist der Computername ohne Domäne.
UPSCAN füllt diese Kategorien des Objekts:

- **CPU**: Hersteller, Modell, Taktfrequenz, Kerne und Threads.
- **Model**: Hersteller und Modell.
- **Devices**: die physischen Festplatten mit Größe, Anschlussart, Hersteller und Modell.
- **Volumes**: die Laufwerke mit Laufwerksbuchstabe, Größe, Dateisystem und Datenträgername.
- **IP networking**: die IPv4- und IPv6-Adressen mit ihren Netzen.
- **Installed OS**: das Betriebssystem mit seinem Installationsdatum.
- **Installed software**: die installierte Software.

Die Kategorien **Host name** und **Memory** bleiben leer.

Außerdem legt UPSCAN die Objekte an, auf die diese Einträge verweisen:

- Ein Objekt der Klasse **Operating system** für das Betriebssystem, mit Betriebssystemtyp, Edition und Version.
- Ein Objekt der Klasse **Application** für jede installierte Software, mit Hersteller und Version.
- Ein Objekt der Klasse **Network** für jedes IP-Netz, mit der Netzdefinition und der zugewiesenen IP-Adresse.

UPSCAN legt pro Software-Name ein Objekt der Klasse **Application** an.
Steht derselbe Name mehrfach in der Softwareliste eines Computers, erscheint er in i-doit up nur einmal.
Die Zahl der Applikationen kann daher kleiner sein als die Zahl der Software-Einträge in UPSCAN.

![Das Objekt des exportierten Computers in i-doit up, Klasse "Server", in der Kategorie "Installed software". Die Liste zeigt die Software aus dem Scan, etwa "vs_communityx64msi", "Microsoft SQL Server 2022" und "VMware Tools", mit dem Installationsdatum. In der Kategorienliste links haben "CPU", "General", "IP networking", "Model" und "Devices" Einträge. Objektname und Benutzernamen sind ausgeblendet.](../img/admin/upscan-export-object.png)

### Computer erneut exportieren

Wenn Sie einen Computer erneut exportieren, aktualisiert UPSCAN das vorhandene Objekt in i-doit up.
UPSCAN legt kein zweites Objekt an.
Auch die Objekte für Betriebssystem, Software und Netze legt UPSCAN nicht noch einmal an.

## Inventar als Text exportieren

1. Wählen Sie im Reiter **Inventar** die Computer in der Liste aus.
2. Klicken Sie auf **Ausgewählte exportieren** und wählen Sie **Als Text**.
    Das Fenster **Preview Export zum** öffnet sich.
    Es zeigt die Daten in den Reitern **Infrastruktur** und **Infrastrukturip**.
3. Klicken Sie auf den Button **Export**.

UPSCAN schreibt die Dateien `Infrastruktur.txt` und `Infrastrukturip.txt` in seinen Programmordner.
Die Dateien sind Textdateien mit Semikolon als Trennzeichen und einer Kopfzeile.
`Infrastruktur.txt` enthält Spalten wie **Objektname**, **Hersteller** und **Seriennummer**.
`Infrastrukturip.txt` enthält die Netzwerkdaten, zum Beispiel **IPAdresse**, **MACAdresse**, **SubnetNetzMaske**, **Gateway** und **DNSServer**.

![Das Fenster "Preview Export zum" in UPSCAN im Reiter "Infrastruktur". Es zeigt eine Zeile mit den Spalten "Objektname", "Notiz", "Lieferant", "Hersteller", "Inventarnummer" und "Seriennummer". Objektname und Seriennummer sind ausgeblendet.](../img/admin/upscan-export-text.png)

## Berichte

Öffnen Sie den Reiter **Berichte** und klicken Sie auf **Berichte**.
Der Dialog **Bitte wählen Sie einen Bericht** bietet vier Berichte an:

- **ausführlicher allgemeiner Bericht**
- **ausführlicher Verlaufsbericht**
- **Bericht zu Änderungen seit dem letzten Scan**
- **Bericht Statistik**

![Der Dialog "Bitte wählen Sie einen Bericht" in UPSCAN. Unter "Bericht - Liste" stehen vier Optionen: "ausführlicher allgemeiner Bericht", "ausführlicher Verlaufsbericht", "Bericht zu Änderungen seit dem letzten Scan" und "Bericht Statistik".](../img/admin/upscan-reports.png)

## Weiterführende Informationen

- [App-Tokens](app-tokens.md): das Token erstellen, das UPSCAN verwendet.
- [Rechte und Berechtigungen](rights-and-permissions.md): steuern, was UPSCAN mit seinem App-Token tun darf.
- [Mandanten](tenants.md)
