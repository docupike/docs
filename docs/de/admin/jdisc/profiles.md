# JDisc-Sync- und Matching-Profile

Jeder JDisc-Sync verwendet zwei Profile: ein Sync-Profil und ein Matching-Profil.
Diese Seite beschreibt die Vorgabeprofile, wie Sie Sync-Profile und Matching-Profile bearbeiten und wie Sie Sync-Profile exportieren und importieren.
Wie Sie damit einen Sync starten, beschreibt [JDisc-Geräte synchronisieren](syncs.md).

## Wo Sie die Profile finden

Die JDisc-Einstellungen sind Teil der Einstellungen von i-doit up.
Öffnen Sie das Benutzermenü, wählen Sie **Einstellungen** und suchen Sie die Gruppe **JDisc** in der linken Seitenleiste:

-   **Sync-Profile** legt fest, welche JDisc-Geräte in welche Klasse von i-doit up synchronisiert werden.
    Dafür ist das Recht **Sync-Profile verwalten** nötig.
-   **Matching-Profile** legt fest, wie ein JDisc-Gerät als Objekt erkannt wird, das in i-doit up bereits existiert.
    Dafür ist das Recht **Matching-Profile verwalten** nötig.

Sie sehen nur die Bereiche, für die Sie das Recht haben.
Die Schaltflächen **Synchronisierungsprofile** und **Matching-Profile** auf einer Bridge-Seite öffnen dieselben Bereiche in einem neuen Tab.

## Vorgabeprofile

Wenn das Add-on eingerichtet wird, legt es zwei Profile an, damit der erste Sync ohne weitere Einrichtung funktioniert: **Preset Sync Profile** und **Preset Matching Profile**.
Beide sind in ihren Listen als **Vorgabe** markiert.
Es sind gewöhnliche Profile: Sie bearbeiten, duplizieren oder löschen sie wie jedes andere.
Wenn eine Liste kein Profil mehr enthält, zeigt sie **Vorgabeprofil anlegen**, das das Profil erneut anlegt.

Im **Preset Sync Profile** ist jede Einstellung eingeschaltet:

-   Jeder verfügbare Informationsbereich, mit den vorgeschlagenen Zuordnungen dieser Bereiche.
-   Jede Kategorie.
-   Jeder Benutzertyp auf dem Tab **Benutzer**.
-   Der Softwarefilter **Limit für Softwareobjekte** mit 100.

Was ein Update des Add-ons mitbringt, etwa neue Kategorien oder neue vorgeschlagene Zuordnungen, wird dem **Preset Sync Profile** einmal hinzugefügt.
Eine Kategorie, die Sie danach ausschalten, oder ein Bereich, den Sie danach abwählen, bleibt aus.

Das **Preset Matching Profile** vergleicht die Seriennummer, die MAC-Adressen und den Objekttitel mit Klasse, in dieser Reihenfolge, wobei die IP-Adressen zwischen Kandidaten entscheiden.

Software und Benutzer erzeugen viele Objekte, prüfen Sie also vor dem ersten Sync die Schätzung oder wählen Sie diese Bereiche im Profil ab.

### Welches Profil vorausgewählt ist

Der Dialog zum Starten eines Syncs, die Matching-Vorschau und **Jetzt synchronisieren** im Objekt-Widget wählen das Profil vor, das Sie zuletzt in diesem Browser gewählt haben.
Wurde es gelöscht oder haben Sie nie eines gewählt, ist das Vorgabeprofil vorausgewählt, und gibt es keines, das erste Profil.
Geplante Syncs behalten die Profile, mit denen sie gespeichert wurden.

## Sync-Profile

Ein Sync-Profil legt fest, welche JDisc-Geräte synchronisiert werden und in welcher Klasse von i-doit up jedes von ihnen landet.
Sie können mehrere haben, zum Beispiel eines für alle Geräte und eines nur für Server.
Der Bereich **Sync-Profile** listet Ihre Sync-Profile mit ihrer Beschreibung, ihren Informationsbereichen und der Anzahl ihrer Zuordnungen.
Klicken Sie auf **Neues Profil**, um eines anzulegen; die Symbole in einer Zeile bearbeiten, duplizieren, exportieren oder löschen ein Profil.
**Name** durchsucht die Profilnamen, und **Informationsbereiche** filtert die Liste.
Wenn Sie ein Profil löschen, das geplante Syncs verwenden, nennt die Rückfrage diese, und sie können nicht laufen, bis Sie darin ein anderes Profil wählen.

Der Editor zeigt jeweils einen Bereich, den Sie über die Tabs oben wählen:

-   **Allgemein**: der Name, der eindeutig sein muss, und eine optionale Beschreibung.
-   **Informationsbereiche**: die Informationsbereiche, je eine Karte.
-   **Gerätezuordnung**: in welche Klasse von i-doit up jeder JDisc-Gerätetyp synchronisiert wird.
-   **Kategorien**: welche Kategorien der Sync für jedes Gerät schreibt.
-   **Softwarefilter**: nur sichtbar, solange der Software-Bereich ausgewählt ist.
-   **Benutzer**: nur sichtbar, solange der Benutzer-Bereich ausgewählt ist.

Für die meisten Profile brauchen Sie nur **Allgemein** und **Informationsbereiche**: Die ausgewählten Bereiche bringen vorgeschlagene Zuordnungen mit, die in den meisten Fällen passen.
Ein Tab, der Aufmerksamkeit braucht, zeigt ein Warnzeichen mit der Anzahl der Probleme.
**Speichern** speichert das Profil, und Sie bleiben im Editor; die Schaltfläche ist nicht verfügbar, solange Probleme offen sind.
**Schließen**, oder **Abbrechen** bei ungespeicherten Änderungen, führt zurück zur Liste.
Verlassen Sie den Editor über das Menü, bleiben Ihre Änderungen für diesen Browser-Tab erhalten; wenn Sie das Profil wieder öffnen, wählen Sie **Änderungen wiederherstellen** oder **Verwerfen**.

Die Gerätetypen, Anzahlen und Benutzer, die der Editor zeigt, werden alle 6 Stunden über eine Online-Bridge aus JDisc gelesen.
**Vorschaudaten aus** nennt die Bridge, von der die Vorschauen lesen, und wählt sie bei mehreren Online-Bridges aus.
Ohne Online-Bridge zeigt das Feld, dass keine Bridge online ist.
**Daten neu laden** liest die Daten erneut.

### Informationsbereiche

Jeder Informationsbereich ist ein fester Satz von Regeln für eine Gruppe von JDisc-Gerätetypen, zum Beispiel **Server und Clients**, **Virtualisierung**, **Netzwerkgeräte**, **Speichersysteme**, **Drucker und Peripherie**, **Mobilgeräte**, **Telefonie**, **Strom und Gebäudetechnik**, **Audio, Video und Überwachung**, **Appliances** und **Industrie- und Gebäudeautomation**.
Klicken Sie auf eine Karte, um sie auszuwählen, und erneut, um sie abzuwählen.
Ein Badge auf jeder Karte nennt, wie viele Zuordnungen der Bereich hinzufügt und wie viele Geräte dieser Typen JDisc hat.
**Zuordnungen anzeigen** listet die Gerätetypen des Bereichs und die Klasse, die jeder erhält.

| Bereich | Synchronisiert als (Beispiele) |
| --- | --- |
| **Server und Clients** | Server, Blade server, Client, Blade chassis |
| **Virtualisierung** | Virtual machine, Virtualization host, Cluster |
| **Netzwerkgeräte** | Switch, Router, Firewall, Wireless access point, Stack, Patch panel |
| **Speichersysteme** | Storage, Tape library, FC switch |
| **Drucker und Peripherie** | Printer, Multifunktionsgeräte, Scanner, USV, Keyboard, Mouse, Appliance |
| **Mobilgeräte** | Cellular phone, die Klasse Tablet des Add-ons, Client |
| **Telefonie** | VoIP phone, Phone, Telephone system |
| **Strom und Gebäudetechnik** | Power distribution unit, Power source, Air conditioning system, Rack |
| **Audio, Video und Überwachung** | Video surveillance system, Display, TV, Projector, Speaker |
| **Appliances** | Appliance, Firewall |
| **Industrie- und Gebäudeautomation** | Appliance |

Einige Bereiche tun mehr, als Geräte zuzuordnen:

-   **Software und Softwarezuweisungen** synchronisiert die installierten Anwendungen als Objekte **Application** und ordnet sie den Geräten zu.
    Die Auswahl wählt auch **Server und Clients** und **Virtualisierung** aus.
-   **Benutzer** synchronisiert die Benutzer, die JDisc kennt, als Personen.
-   **Cloud** und **Container** brauchen Klassen, die das Add-on anlegt, siehe [JDisc-Objekte und Widget](objects.md#klassen-und-kategorien).
-   **Verkabelung und Ports** synchronisiert die Netzwerkports der Geräte und die Kabelverbindungen zwischen ihnen.

i-doit up hat für viele kleine Geräte und Zubehörteile keine Klasse, daher erhalten mehrere von ihnen die allgemeine Klasse **Appliance**.
Ändern Sie die Klasse einer solchen Zuordnung, wenn Sie eine bessere haben, oder wählen Sie den Bereich ab, wenn Sie diese Geräte nicht in i-doit up haben möchten.

![Der Reiter "Informationsbereiche" des Vorgabe-Sync-Profils mit einer Karte je Bereich, jeweils mit der Zahl der Zuordnungen, der Zahl der Geräte in JDisc, "Zuordnungen anzeigen" und einem Häkchen für einen gewählten Bereich.](../../img/admin/jdisc/jdisc-sync-profile-info-domains-counts.png)

### Gerätezuordnung

Für jeden Gerätetyp eines ausgewählten Bereichs erscheint eine Zuordnung zur am besten passenden Klasse von i-doit up, zum Beispiel Server zu Server oder Printer zu Printer.
Jede Zuordnung zeigt den JDisc-Gerätetyp, seinen Informationsbereich, den Betriebssystemfilter, die Klasse von i-doit up, den Standort und die Lebenszyklusphase.

-   Zuordnungen mit **Vorgeschlagen** stammen aus den ausgewählten Informationsbereichen.
    Sie lassen sich nicht bearbeiten oder entfernen, aber **Als eigene Zuordnung duplizieren** legt darüber eine bearbeitbare Kopie an, und die vorgeschlagene Zuordnung wird als **Ersetzt** markiert.
-   Eigene Zuordnungen sind die, die Sie hinzufügen oder duplizieren.
    Sie ändern sie in der Tabelle über den Stift oder per Doppelklick oder in einem Dialog mit **Zuordnung bearbeiten**, und Sie können sie frei duplizieren, verschieben und entfernen.
-   **Zuordnung hinzufügen** ordnet einen beliebigen JDisc-Gerätetyp zu, nicht nur die vorgeschlagenen, auch außerhalb der ausgewählten Bereiche (Bereich **Andere Gerätetypen**).
-   **Auf vorgeschlagene Zuordnung zurücksetzen** ersetzt alle Zuordnungen durch die Vorschläge für die ausgewählten Bereiche.

Die Liste wird von oben nach unten geprüft, und die erste passende Zuordnung bestimmt die Klasse.
Setzen Sie Zuordnungen ohne Filter unter die gefilterten desselben Gerätetyps, zum Beispiel:

-   Desktop, Filter `^Linux.*`, zu Server.
-   Desktop, Filter `^Windows.*`, zu Client.
-   Desktop, ohne Filter, zu Client für alle übrigen Desktops.

Der Betriebssystemfilter ist ein regulärer Ausdruck, der ohne Rücksicht auf Groß- und Kleinschreibung mit dem Betriebssystemnamen verglichen wird, den JDisc meldet.
**In JDisc gefundene Betriebssysteme** schlägt die Namen vor, die JDisc für den Gerätetyp meldet.
Ein leerer Filter passt zu jedem Betriebssystem.
Gerätetypen ohne Zuordnung werden nicht synchronisiert.

Die Spalte **Hinweise** markiert Zuordnungen, die Aufmerksamkeit brauchen:

-   **Ersatzklasse**: Keine Klasse von i-doit up passt, daher verwendet die Zuordnung Client.
    Prüfen Sie diese Zuordnungen.
-   **JDisc unbekannt**: Keine Bridge kennt den Gerätetyp der Zuordnung, zum Beispiel weil er bei einem JDisc-Update umbenannt wurde.
    Syncs lassen die Zuordnung aus.
-   **Greift nie**: Eine Zuordnung darüber hat denselben Gerätetyp und denselben oder keinen Filter.
-   **Ersetzt**: Eine eigene Zuordnung darüber übernimmt die Geräte dieser vorgeschlagenen Zuordnung.
-   **Keine Software**: Die Klasse hat keine Kategorie **Installed software**, daher werden die Geräte ohne Software synchronisiert.
-   **Standort fehlt** oder **Lebenszyklusphase fehlt**: Der gewählte Standort oder die gewählte Lebenszyklusphase existiert in i-doit up nicht mehr.

Eine Zuordnung kann auch den **Standort** und die **Lebenszyklusphase** der Objekte setzen, die sie synchronisiert.
Beides wird gesetzt, wenn der Sync ein Objekt anlegt, und vorhandene Objekte behalten, was Sie in i-doit up gesetzt haben.
Wählen Sie **Bei jeder Synchronisierung auch bei vorhandenen Objekten überschreiben**, um den Wert auch in vorhandene Objekte zu schreiben.

JDisc führt Container und Pods als eigene Gerätetypen.
Das Add-on synchronisiert sie nicht als Objekte: Container werden zu Einträgen der Kategorie **Containers** auf ihrem Host, und Pods werden zu Einträgen der Kategorie **Pods** auf ihrem Kubernetes-Workload.
Geräte, die JDisc nicht identifizieren konnte, etwa _Unidentified Device_, _Unknown SNMP Device_ oder _Unassigned Device_, erhalten keine vorgeschlagene Zuordnung.
Geben Sie JDisc die Zugangsdaten für diese Geräte, damit sie nach der nächsten Discovery ihren richtigen Gerätetyp erhalten.

### CMDB-Struktur prüfen

Der Sync schreibt eine Kategorie nur in Objekte, deren Klasse sie hat.
**CMDB-Struktur prüfen** auf dem Tab **Gerätezuordnung** listet die Klassen, in die das Profil schreibt, mit den Kategorien, die ihnen fehlen.
**Zuweisen** fügt einer Klasse die fehlenden Kategorien hinzu, **Alle zuweisen** jeder aufgeführten Klasse.
Das Zuweisen fügt nur Kategorien hinzu und erfordert das i-doit-up-Recht, Klassen zu verwalten, siehe [Benutzerdefinierte Klassen erstellen](../custom-classes.md).
Das Add-on ändert die Kategorien einer vorhandenen Klasse nie von selbst.

### Kategorien

Der Tab **Kategorien** legt fest, welche Kategorien der Sync für jedes Gerät schreibt, zum Beispiel Modell, CPU, Arbeitsspeicher, Hostadresse, Hostname, Netzwerkports und Betriebssystem.
Das Info-Symbol jeder Kategoriekarte nennt, was die Kategorie aus JDisc übernimmt.
**General** mit dem Titel, der Lebenszyklusphase und dem Tag **JDisc** wird immer geschrieben, und **Installierte Software** folgt dem Software-Bereich.

| Kategorie | Aus JDisc |
| --- | --- |
| **Modell** | Hersteller, Modell, Seriennummer, Firmware |
| **CPU** | Hersteller, Modell, Taktfrequenz, Kerne und Threads jedes Prozessors |
| **Speicher** | Hersteller, Modell und Größe jedes Moduls |
| **Hostadresse** | IP-Adressen mit Subnetz und MAC-Adresse |
| **Hostname** | Der Computername |
| **Grafikkarte** | Der Grafikcontroller mit dem meisten Speicher; alle Karten in **Graphics adapters** |
| **Speichergeräte** | Die physischen Datenträger; ihre Partitionen in **Disk partitions** |
| **Volumes** | Name, Einhängepunkt, Dateisystem, Größe |
| **Garantie** | Beginn und Laufzeit der Support-Ansprüche |
| **Buchhaltung** | Die Asset-Kennung als Inventarnummer |
| **Netzwerkports** | Die Schnittstellen mit MAC-Adresse, Typ, Geschwindigkeit, Status und VLANs |
| **Kabelverbindungen** | Welcher Port mit welchem Port welches Geräts verbunden ist, mit dem Protokoll, zum Beispiel LLDP oder CDP |
| **Betriebssystem** | Ein Objekt der Klasse Operating system je Familie und Version, in **Installed OS** mit Installationsdatum, Patchstand und Kernel |
| **Netze** | Die IPv4- und IPv6-Netze als Objekte der Klasse Network |
| **WLAN-Netze** | SSID und Verschlüsselung |
| **Benutzerkonten** | Die lokalen und die Systemkonten des Geräts |
| **Dienste**, **Prozesse**, **Lauschende Ports** | Was auf dem Gerät läuft |
| **Sicherheitsstatus** | TPM, Secure Boot, Boot-Modus |
| **Installierte Patches**, **Zertifikate**, **Geplante Aufgaben** | So, wie JDisc sie meldet |
| **Mobilfunk** | Modems mit IMEI und SIM-Karte |
| **VM-Host und gehostete VMs** | Verknüpfungen zwischen virtuellen Maschinen und ihren Hosts |
| **Gerätebeziehungen** | Angeschlossene Geräte wie Management-Controller sowie Stack-Mitglieder |
| **Datenbankinstanzen**, **Datenbanken** | Datenbankinstanzen und jede Datenbank als Objekt der Klasse Database schema |
| **Kontakte (Hauptbenutzer)** | Die Hauptbenutzer des Geräts als Kontakte mit der Rolle User |
| **Cloud-Ressource**, **Kubernetes**, **Container**, **Cluster**, **VLANs** | Cloud-Ressourcen, Kubernetes-Cluster mit Namespaces, Workloads und Pods, Container, Cluster und VLANs |

Neue Profile beginnen mit **Modell**, **CPU**, **Speicher**, **Hostadresse** und **Hostname**.
Eine Kategorie wird nur in Objekte geschrieben, deren Klasse sie hat, und das Sync-Protokoll zählt die ausgelassenen Geräte.
Eine Kategorie abzuwählen, löscht nichts, was bereits in i-doit up steht; der Sync schreibt sie nur nicht mehr.
Listen wie CPU, Speicher, Netzwerkports und Installierte Software werden abgeglichen: Einträge, die das Gerät nicht mehr hat, werden entfernt, aber nur Einträge, die der Sync geschrieben hat.

Einige Kategorien legen eigene Objekte an:

-   **Betriebssystem** legt je Familie und Version ein Objekt der Klasse Operating system an.
-   **Netze** legt je Netz, das JDisc kennt, ein Objekt der Klasse Network an.
-   **Kubernetes** legt bei Syncs aller Geräte Objekte für die Kubernetes-Cluster, -Namespaces und -Workloads an, die JDisc kennt.
-   **Kontakte (Hauptbenutzer)** schreibt die Hauptbenutzer eines Geräts als Kontakte mit der Rolle User.
    Dafür ist der Benutzer-Bereich nötig.
-   **Benutzerkonten** schreibt die lokalen und die Systemkonten eines Geräts als Einträge auf das Gerät selbst.

Wenn die Abfrage in JDisc eingeschaltet ist, findet JDisc End-of-Life-Daten für Betriebssysteme und Anwendungen.
Der Sync schreibt die Felder _End of active support_, _End of security support_, _End of extended support_ und _Support status_ (Supported, Security only, End of life oder Unknown) in **Installed OS** und **Installed software**.
Der Status wird für den Tag des Syncs berechnet.

### Softwarefilter

Wenn der Software-Bereich ausgewählt ist, begrenzen drei Filter auf dem Tab **Softwarefilter** die Anwendungen:

1.  **Whitelist** behält die passenden Namen, zum Beispiel `Microsoft *`.
    Eine leere Liste behält alle Anwendungen.
2.  **Blacklist** entfernt die passenden Namen, zum Beispiel `lib*` oder `*-dev`, um Linux-Bibliotheken und Entwicklungspakete auszulassen.
3.  **Limit für Softwareobjekte** behält nur die angegebene Anzahl der übrigen Anwendungen, die auf den meisten Geräten installierten zuerst.
    Lassen Sie das Feld für kein Limit leer, oder geben Sie 1 bis 10.000 ein.

Die Filter wirken in dieser Reihenfolge.
Ausgelassene Anwendungen werden weder als Objekte **Application** angelegt noch einem Gerät zugeordnet.
Ein vorhandenes Objekt **Application** mit demselben Titel wird verwendet, statt ein neues anzulegen.
Um viele Werte auf einmal hinzuzufügen, klicken Sie auf den Pfeil von **Hinzufügen**, dann auf **Mehrere hinzufügen**, und fügen Sie die Werte zeilenweise ein.

### Benutzer

Wenn der Benutzer-Bereich ausgewählt ist, legt der Tab **Benutzer** fest, welche Arten von JDisc-Benutzern der Sync als Personen schreibt, zum Beispiel Benutzer von Microsoft Entra ID, Verzeichnisbenutzer (Active Directory, LDAP) oder die Benutzer eines Cloud-Diensts wie Amazon Web Services.
Ein Badge auf jeder Karte nennt, wie viele aktivierte Benutzer dieses Typs JDisc hat.
**Benutzer vorab ansehen** listet die Benutzer, die der Sync schreiben würde.

-   Ein Benutzer wird über die E-Mail-Adresse, dann über den Namen als vorhandene Person erkannt.
-   Deaktivierte Benutzer werden nicht angelegt, und ein früher geschriebener Benutzer erhält den Status Disabled.
-   Benutzer werden nur bei einem Sync aller Geräte synchronisiert.
-   Lokale und Systemkonten sind keine Personen; sie sind Einträge der Kategorie **Benutzerkonten** auf ihrem Gerät.

## Sync-Profile exportieren und importieren

Sync-Profile lassen sich in einer Datei speichern und in dasselbe oder ein anderes i-doit up einlesen, zum Beispiel um sie von einem Test- in ein Produktivsystem zu übertragen.
Dafür brauchen Sie das Recht **Sync-Profile verwalten**.

-   **Export**: Wählen Sie die Profile in der Liste **Sync-Profile** aus und klicken Sie auf **Auswahl exportieren**, oder verwenden Sie das Export-Symbol einer Zeile.
    Die Datei enthält nur die Einstellungen der Profile.
-   **Import**: Klicken Sie auf **Importieren** und wählen Sie die Datei, eine `.json`-Datei mit bis zu 1 MB.
    Bevor etwas gespeichert wird, listet der Dialog jedes Profil der Datei mit dem auf, was der Import tun wird: **Neu**, ein neuer Name, **Ersetzt vorhandenes** oder **Nicht importierbar** mit dem Grund.

Existiert ein Profil mit demselben Namen, wählen Sie **Als neue Profile importieren** oder **Vorhandene Profile ersetzen**.
Beim Ersetzen bleiben der Name des vorhandenen Profils, seine Eigenschaft als Vorgabe und seine geplanten Syncs erhalten.
Wird ein Profil ersetzt, nennt der Dialog auch, wie viele geplante Syncs es verwenden.
Nach dem Import zeigt er für jedes Profil das Ergebnis: **Angelegt**, **Ersetzt** oder **Nicht importiert**; ein Profil, das nicht importiert werden kann, behält **Nicht importierbar**.
Klassen werden über ihre ID oder ihren Titel wiedergefunden, Standorte und Lebenszyklusphasen über ihren Titel.
Ein importiertes Profil wird nie zur Vorgabe.
Eine Liste fasst bis zu 200 Profile.
Matching-Profile lassen sich nicht exportieren oder importieren.

## Matching-Profile

Ein Matching-Profil legt fest, ob ein JDisc-Gerät ein Objekt ist, das in i-doit up bereits existiert.
Ist das der Fall, wird das vorhandene Objekt aktualisiert, sonst wird ein neues Objekt angelegt.
So werden Dubletten vermieden.

Der Bereich **Matching-Profile** listet die Matching-Profile mit der Spalte **Abgleich**, die die Merkmale in der Reihenfolge zeigt, in der sie geprüft werden.
**Abgleichsmerkmale** filtert die Liste.
Der Editor ist eine Seite mit diesen Abschnitten: **Allgemein**, **Abgleichsmerkmale**, **Gerätefamilien**, **Blacklist** und **Weitere Optionen**.

### Abgleichsmerkmale

Die eingeschalteten Merkmale werden von oben nach unten geprüft:

| Merkmal | Gut zu wissen |
| --- | --- |
| Seriennummer | Sehr zuverlässig bei physischer Hardware, bei virtuellen Maschinen oft fehlend oder instabil. |
| MAC-Adresse | Zuverlässig bei physischen Netzwerkkarten. Virtuelle, VPN-, Docker- und Hyper-V-Adapter werden ignoriert. |
| Objekttitel + Objektklasse | Der Gerätename und seine Klasse in i-doit up müssen beide übereinstimmen. Ein kurzer Name passt zu seinem vollständigen Namen, zum Beispiel `srv01` und `srv01.example.com`. |
| IP-Adresse | Ändert sich mit der Zeit und wird wiederverwendet, daher dient sie nur zur Entscheidung zwischen Kandidaten und passt nie allein. |

Das erste Merkmal, das genau ein Objekt findet, entscheidet.
Findet es mehrere Objekte, grenzen die folgenden Merkmale sie ein.
Bleiben dann noch mehrere Objekte übrig, entscheidet das Objekt, das sich das Add-on für das Gerät gemerkt hat.
Ohne einen solchen Eintrag ist das Gerät **Mehrdeutig** und wird übersprungen.
Ändern Sie die Reihenfolge mit den Pfeil-Schaltflächen oder per Ziehen, und schalten Sie Merkmale über das Kontrollkästchen ein oder aus.
Mindestens ein Merkmal muss eingeschaltet sein.

### Gerätefamilien

-   **Hardware und virtuelle Maschinen** werden über die Reihenfolge der Abgleichsmerkmale abgeglichen, dann über das Objekt, das sich das Add-on für das Gerät gemerkt hat.
    LXC-Container werden wie virtuelle Maschinen abgeglichen.
-   **Cloud-Ressourcen** werden über die ID abgeglichen, die ihnen der Cloud-Anbieter gibt, solange **Cloud-Ressourcen über ihre JDisc-Ressourcen-ID erkennen** eingeschaltet ist, was der Standard ist.
-   **Kubernetes-Dienste** werden über ihre Kubernetes-UID abgeglichen, solange **Kubernetes-Dienste über ihre JDisc-Ressourcen-ID erkennen** eingeschaltet ist, was der Standard ist.

### Blacklist und weitere Optionen

Platzhalterwerte wie "To be filled by O.E.M." oder "N/A", unvollständige oder Multicast-MAC-Adressen und Loopback-Adressen werden immer ignoriert.
Ergänzen Sie Werte, die viele Ihrer Geräte gemeinsam haben, denn sie würden verschiedene Geräte fälschlich zusammenführen:

-   **Seriennummern-Blacklist**: bis zu 500 Seriennummern.
-   **MAC-Adressen-Blacklist**: bis zu 500 MAC-Adressen in jeder üblichen Schreibweise.

Unter **Weitere Optionen** schalten Sie **Private IP-Adressen ignorieren** ein, wenn dieselben privaten Bereiche (10.x, 172.16 bis 31.x, 192.168.x) an mehreren Standorten verwendet werden.

### Matching-Vorschau

**Vorschau** neben dem Titel des Profils zeigt, was ein Sync mit den aktuellen Einstellungen tun würde, einschließlich ungespeicherter Änderungen, ohne etwas in i-doit up zu ändern.
Wählen Sie ein Sync-Profil, bei mehreren Online-Bridges auch eine Bridge, und klicken Sie auf **Vorschau ausführen**.
Ohne Online-Bridge meldet der Dialog, dass keine Bridge online ist.
**Ergebnis** zeigt je Gerät, ob der Sync ein vorhandenes Objekt **Aktualisieren**, ein neues **Anlegen** oder es als **Mehrdeutig** überspringen würde.
**Erkannt über** und **Abgleichswert** nennen das Merkmal und den Wert, die das Objekt gefunden haben.
**Nur was Aufmerksamkeit braucht** behält die Geräte, deren Klasse abweicht (**Klasse weicht ab**), und die mehrdeutigen, und **Grund** nennt, was zu ändern ist.
Bei einem mehrdeutigen Gerät öffnet **… im Finder zeigen** die passenden Objekte im Finder.

![Der Dialog "Abgleich prüfen" mit dem Sync-Profil, den Filtern "Suche", "Ergebnis" und "Typ" und einer Tabelle der JDisc-Geräte mit dem Ergebnis "Aktualisieren", dem Merkmal und Wert, über die sie abgeglichen wurden, und dem Objekt und der Klasse in i-doit up.](../../img/admin/jdisc/jdisc-matching-preview-result.png)

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [JDisc-Geräte synchronisieren](syncs.md)
-   [JDisc-Objekte und Widget](objects.md)
-   [JDisc-Rechte](rights.md)
