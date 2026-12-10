---
title: Arbeitsplatzdokumentation
description: Wie Sie einen vollständigen Arbeitsplatz dokumentieren
lang: de
---

# Eine vollständige Arbeitsplatzdokumentation

In diesem Anwendungsfall legen wir ein Gebäude an, ordnen ihm Räume zu und dokumentieren den Arbeitsplatz eines Mitarbeiters vollständig: die Person, den Arbeitsplatz, den Client mit seinen technischen Daten, einen Monitor und eine Dockingstation in einer eigenen Klasse.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet und geprüft auf der Doku-Instanz mit ihren Musterdaten (Gebäude Hauptverwaltung Hamburg, Client PC-GF-001, Person Anna Müller, Arbeitsplatz WP-EK-01). Neue Screenshots entstanden rein lesend: Dialoge wurden geöffnet und mit Cancel geschlossen, nichts wurde gespeichert. Bilder, die gespeicherte Daten oder eine hochgeladene Datei brauchen (Massenbearbeitung, CSV-Import, Liste Purpose, Invoices, Accounting und Display eines Monitors; die Muster-Monitore haben keine Display-Daten), ließen sich nicht nachstellen und zeigen weiter die Vorgängerversion (Produktname „docupike“); sie sind im Text gekennzeichnet. -->

## Schritt 1: Gebäude und Räume anlegen

Damit Sie Geräte, Verträge, Personen und andere Assets später Gebäuden und Räumen zuordnen können, legen Sie zuerst die Gebäude und Räume an.
Wenn Sie nur Geräte dokumentieren möchten, können Sie diesen Schritt überspringen oder später nachholen.

Beziehungen zwischen Objekten lassen sich in i-doit up jederzeit hinzufügen, ändern oder entfernen.

### Gebäude anlegen

Öffnen Sie **Inventar > Finder**.
Die Seitenleiste listet alle Klassen, in denen Sie Objekte anlegen können.
In i-doit up steht ein Objekt für ein Asset: ein Gebäude, ein Notebook, eine Person oder einen Vertrag.
Die Klasse eines Objekts entscheidet, welche Kategorien und damit welche Informationen zur Verfügung stehen.

![Die Objektseite des Gebäudes Hauptverwaltung Hamburg mit geöffneter Kategorie General. Die Seitenleiste listet die Kategorien der Klasse Building, darunter Address and contact, Building information, Location, Location (linked objects) und Location details.](../../img/screenshots/create-buildings-rooms-and-workplaces/image001.png)
**Gebäudeobjekt:** Bei Gebäuden stehen zum Beispiel die Adresse und die im Gebäude befindlichen Objekte als Kategorien zur Verfügung.

![Die Objektseite des Clients PC-GF-001 mit der Kategorieliste der Klasse Client: Access, Accounting, Assigned licenses, Contacts, Contracts, CPU, Display, Form factor, General, Graphics card, Host name, IP networking, Location, Memory, Model und Warranty.](../../img/screenshots/create-buildings-rooms-and-workplaces/image002.png)
**Client-Objekt:** Auch bei Clients lassen sich Kontakte und Verträge verknüpfen, der Schwerpunkt liegt aber auf technischen Informationen.

!!! tip
    Jede Klasse lässt sich anpassen. Administratoren fügen unter **Einstellungen > CMDB-Konfiguration > Klassen** Kategorien hinzu oder entfernen sie, siehe [Klassen](../../admin/custom-classes.md).

Wir legen jetzt ein Gebäude namens „Branch“ an:

1. Wählen Sie im Finder die Klasse **Gebäude**.
2. Klicken Sie auf **Neues Objekt**.
3. Geben Sie den Namen `Branch` ein und speichern Sie.

![Der Dialog „Create new object“ mit dem eingegebenen Namen Branch, der Klasse Building und Number of objects 1 (max. 100) sowie den Buttons Save und Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image003.png)

### Räume anlegen und zuordnen

Als Nächstes legen Sie die Räume des Gebäudes an, entweder einzeln im Finder oder per CSV-Import (siehe [Variante 2](#variante-2-raume-per-csv-anlegen)).

Wählen Sie im Finder die Klasse **Raum**.

![Der Finder mit der gewählten Klasse Room; die Tabelle listet die Räume der Musterdaten.](../../img/screenshots/create-buildings-rooms-and-workplaces/image004.png)

1. Klicken Sie auf **Neues Objekt**, geben Sie einen Namen ein und setzen Sie **Anzahl der Objekte** auf die Anzahl der Räume, zum Beispiel 5 (bis zu 100 Objekte auf einmal). Benennen Sie die Räume danach bei Bedarf um.
2. Haken Sie alle neuen Räume in der Tabelle an und klicken Sie auf **Bearbeiten**.
3. Wählen Sie in der Massenbearbeitung die Kategorie **Standort** und wählen Sie für alle Räume das Gebäude „Branch“ als Standort, siehe [Massenaktionen](../finder/bulk-actions.md).

![Massenbearbeitung der Kategorie Location für mehrere Räume (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image005.png)

Um das Ergebnis zu prüfen, öffnen Sie **Inventar > Standorte**.

![Das Menü Inventory in der oberen Navigation mit den Einträgen Finder, Locations und Networks.](../../img/screenshots/create-buildings-rooms-and-workplaces/image006.png)

Das Gebäude erscheint jetzt mit seinen Räumen im Standortbaum.

![Die Ansicht Locations mit dem im Standortbaum gewählten Gebäude Hauptverwaltung Hamburg.](../../img/screenshots/create-buildings-rooms-and-workplaces/image007.png)

Mehr zu Standortbäumen: [Standorte](locations.md).

### Variante 2: Räume per CSV anlegen

Sie können die Räume auch aus einer CSV-Datei importieren, zum Beispiel mit einer Spalte für den Namen und einer für den Standort.
Den Import starten Sie im Finder über das Symbol **Import aus CSV-Datei**; die sechs Schritte sind unter [Daten importieren](import-data.md) beschrieben.

1. Laden Sie die Datei hoch und legen Sie Kopfzeile und Trennzeichen fest.

    ![Schritt 2 des CSV-Imports mit den Einstellungen für Kopfzeile und Trennzeichen (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image008.png)

2. Wählen Sie die Klasse **Raum**.

    ![Klassenauswahl im CSV-Import (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image009.png)

3. Ordnen Sie die erste Spalte dem Attribut **Name** (Kategorie **Allgemein**) und die zweite Spalte **Standort** (Kategorie **Standort**) zu.

    ![Attributzuordnung im CSV-Import (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image010.png)

4. Da es sich um neue Objekte handelt, beantworten Sie _Möchten Sie Daten von bereits vorhandenen Objekten aktualisieren?_ mit **Nein**, prüfen die Vorschau und klicken auf **Import starten**.

Prüfen Sie das Ergebnis anschließend unter **Inventar > Standorte**.

![Das Menü Inventory mit dem Eintrag Locations.](../../img/screenshots/create-buildings-rooms-and-workplaces/image011.png)

![Der Standortbaum mit dem Gebäude und seinen Räumen.](../../img/screenshots/create-buildings-rooms-and-workplaces/image012.png)

## Schritt 2: Personen anlegen

Jetzt fügen wir Personen hinzu. Wie Räume und Gebäude lassen sie sich einzeln in der Klasse **Person** anlegen.
Oft möchten Sie aber viele Personen auf einmal anlegen, zum Beispiel aus einem Export eines Kundenverwaltungssystems, des Active Directory oder einer Tabellenkalkulation.

In diesem Beispiel importieren wir die folgende Personenliste:

| **Personalnummer** | **Name**             | **Funktion**       | **Geschäftliche E-Mail**   | **Telefon**    |
| ------------------ | -------------------- | ------------------ | -------------------------- | -------------- |
| `E001`             | `Ambrose Tretgall`   | CEO                | `tretgall@example.com`     | `+49 40 1234567` |
| `E002`             | `Audrey Blondcrew`   | CFO                | `blondcrew@example.com`    | `+49 40 1234567` |
| `E003`             | `Channing Wheatend`  | CMO                | `wheatend@example.com`     | `+49 40 1234567` |
| `E004`             | `Clarissa Baudstaff` | IT Manager         | `baudstaff@example.com`    | `+49 40 1234567` |
| `E005`             | `Davin Silvercocke`  | Sales Accountant   | `silvercocke@example.com`  | `+49 40 1234567` |
| `E006`             | `Dorian Glewrodger`  | Sales Accountant   | `glewrodger@example.com`   | `+49 40 1234567` |
| `E007`             | `Ethan Groomstone`   | Sales Accountant   | `groomstone@example.com`   | `+49 40 1234567` |
| `E008`             | `George Smith`       | Senior IT Engineer | `smith@example.com`        | `+49 40 1234567` |
| `E009`             | `Fabian Prickflour`  | IT Engineer        | `prickflour@example.com`   | `+49 40 1234567` |
| `E010`             | `Fenton Wrightley`   | Sales Accountant   | `wrightley@example.com`    | `+49 40 1234567` |

### Personen per CSV-Import anlegen

Wählen Sie im Finder die Klasse **Person** und klicken Sie auf das Symbol **Import aus CSV-Datei**.

![Der Finder mit der gewählten Klasse Person; neben New object und Edit steht das Symbol Import from CSV file.](../../img/screenshots/create-buildings-rooms-and-workplaces/image013.png)

Laden Sie die CSV-Datei hoch.
Mit dem richtigen Trennzeichen zeigt die Vorschau die Daten in Spalten:

![CSV-Vorschau mit dem richtigen Trennzeichen (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image014.png)

Wählen Sie das falsche Trennzeichen, stehen alle Werte in einer Spalte. Prüfen Sie dann die Datei oder wählen Sie das andere Trennzeichen.

![CSV-Vorschau mit dem falschen Trennzeichen (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image015.png)

Ordnen Sie anschließend die Spalten den Attributen der Klasse Person zu:

![Attributzuordnung für Personen (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image016.png)

## Schritt 3: Den Arbeitsplatz dokumentieren

Legen Sie den Arbeitsplatz in der Klasse **Arbeitsplatz** an: Wählen Sie im Finder die Klasse, klicken Sie auf **Neues Objekt** und geben Sie einen Namen ein, zum Beispiel `Workplace Smith`.
Öffnen Sie dann die Kategorie **Standort** des Arbeitsplatzes und wählen Sie den Raum.

Alternativ starten Sie beim Raum: Wählen Sie unter **Inventar > Standorte** den Raum und klicken Sie auf **Objekt hinzufügen**.
Der Dialog **Objekte hinzufügen** platziert vorhandene Objekte im Raum: Haken Sie den Arbeitsplatz an und klicken Sie auf **Umziehen**. Mit **Neues Objekt** im Dialog legen Sie ein fehlendes Objekt vorher an.

![Der Dialog „Add objects“ für den Raum Büro GF 01 mit dem Hinweis „Select objects you want to add to the current location.“, einem Suchfeld, der Klassenliste mit All objects (221) und der Objekttabelle mit dem Button New object. Unten die Buttons Move und Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image017.png)

Benutzer, Administratoren und andere wichtige Kontakte erfassen Sie in der Kategorie **Kontakte**:
Klicken Sie auf **Neuer Eintrag**, wählen Sie unter **Name** die Person „George Smith“ und unter **Rolle** die Rolle „Benutzer“ und speichern Sie.

![Der Dialog „New entry“ der Kategorie Contacts mit den Feldern Name (REQUIRED, „Select object“) und Role („Select role“) und den Buttons Save und Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image018.png)

!!! note "Kontakte eines Arbeitsplatzes"
    In der Standardkonfiguration enthält die Klasse **Arbeitsplatz** nur die Kategorien **Allgemein** und **Standort**.
    Um Kontakte für den Arbeitsplatz selbst zu erfassen, fügt ein Administrator der Klasse die Kategorie **Kontakte** hinzu (**Einstellungen > CMDB-Konfiguration > Klassen > Arbeitsplatz > Kategorie hinzufügen**).
    Andernfalls tragen Sie die Person in der Kategorie **Kontakte** jedes Geräts ein, wie oben für einen Client gezeigt.

### Verknüpfte Objekte

Die Verknüpfung wirkt in beide Richtungen.
Öffnen Sie die Person „George Smith“, listet die Kategorie **Kontakte (verknüpfte Objekte)** alle Objekte, in denen George Smith als Kontakt eingetragen ist.

![Die Person Anna Müller mit der Kategorie Contacts (linked objects): eine Tabelle mit 93 Objekten, etwa WLAN-Access-Points, Switches, Clients und Routern, mit den Spalten Name, Class, Role und Location.](../../img/screenshots/create-buildings-rooms-and-workplaces/image019.png)

Öffnen Sie den Raum, in dem der Arbeitsplatz steht, listet die Kategorie **Standort (verknüpfte Objekte)** den Arbeitsplatz.
Das ist eine physische Beziehung; deshalb erscheint sie dort und nicht unter **Kontakte (verknüpfte Objekte)**.
Unter **Inventar > Standorte** sehen Sie dieselben Objekte, wenn Sie den Raum wählen.

![Die Ansicht Locations mit dem gewählten Raum Büro GF 01: Die Tabelle listet die sieben darin platzierten Objekte – drei Drucker, ein Mobiltelefon, einen Monitor, den Client PC-GF-001 und ein VoIP-Telefon.](../../img/screenshots/create-buildings-rooms-and-workplaces/image020.png)

!!! warning "Workplace ist keine Standortklasse"
    In der Standardkonfiguration ist **Arbeitsplatz** keine Standortklasse: Ein Arbeitsplatz lässt sich in einem Raum platzieren, Geräte lassen sich aber nicht _in_ einem Arbeitsplatz platzieren.
    Um Client, Monitor und Dockingstation über die Kategorie **Standort** dem Arbeitsplatz zuzuordnen, setzt ein Administrator zuerst **Standortklasse** der Klasse Workplace auf **Wird als Standort verwendet** (**Einstellungen > CMDB-Konfiguration > Klassen > Arbeitsplatz**), siehe [Standorte](locations.md#eine-andere-klasse-als-standort-verwenden).
    Ohne diese Einstellung platzieren Sie die Geräte im Raum und verknüpfen die Person in der Kategorie **Kontakte** jedes Geräts.

<!-- REVIEW (`cpm358`, 2026-12-10): Auf der 4.0-Instanz hat die Klasse Workplace Location Class „Disable“ und nur die Kategorien General und Location; der bisherige Text (Geräte im Arbeitsplatz platziert, Kategorie „Location (linked objects)“ des Arbeitsplatzes) funktioniert daher nicht ohne Änderung der Klasse. Bitte entscheiden, ob Workplace standardmäßig eine Standortklasse sein soll. -->

### Arbeitsplatzgeräte anlegen

Jetzt fügen wir die Geräte hinzu.
Wählen Sie im Finder die Klasse **Client**.

![Der Finder mit der gewählten Klasse Client.](../../img/screenshots/create-buildings-rooms-and-workplaces/image021.png)

Legen Sie mit **Neues Objekt** einen neuen Client an.

Die Kategorie **Allgemein** enthält allgemeine Informationen zum Objekt und steht in jeder Klasse zur Verfügung.
Neben dem Namen können Sie Tags vergeben oder eine Beschreibung ergänzen.

**Sichtbare Felder anpassen**

Mit dem Zahnradsymbol neben dem Kategorienamen öffnen Sie den Dialog **Attribute bearbeiten** und wählen, welche Attribute in der Kategorie angezeigt werden.
Haken Sie die Attribute an oder ab und klicken Sie auf **Bestätigen**.
So lässt sich die Ansicht auf das nötige Minimum beschränken.

![Der Dialog „Edit attributes“ der Kategorie General mit einem Suchfeld, den angehakten Attributes (6) Name, System ID, Lifecycle stage, Purpose, Tags und Description sowie den nicht angehakten Hidden Attributes (8) Object ID, Documentation state, Class, Created by, Created, Changed by, Last change und Tenant. Unten Confirm und Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image022.png)

Nicht angezeigte Attribute werden unter den sichtbaren gesammelt (_… weitere Attribute_, **Zeigen**).
Sie können zum Beispiel die Attribute **Objekt-ID**, **Erstellt von** und **Geändert von** einblenden:

!!! info
    **Objekt-ID:** Wird einmalig automatisch vergeben und kennzeichnet das Objekt.
    **Erstellt von:** Der Benutzer, der das Objekt angelegt hat.
    **Geändert von:** Der Benutzer, der das Objekt zuletzt geändert hat.

![Die Kategorie General des Clients PC-GF-001.](../../img/screenshots/create-buildings-rooms-and-workplaces/image023.png)

Als Namen vergeben wir eine Bezeichnung für das Notebook, zum Beispiel „Notebook Smith“.
Unter **System-ID** können Sie eine eigene Identifikationsnummer eintragen, falls vorhanden.

Bei Bedarf wählen Sie im Attribut **Zweck** einen Verwendungszweck. Neue Werte für solche Listen lassen sich direkt im Feld hinzufügen.

![Einen neuen Wert zur Liste des Attributs Purpose hinzufügen (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image024.png)

Alle Objekte lassen sich mit Tags versehen, um sie zu gruppieren und gezielt auszuwerten.

### Allgemeine Informationen dokumentieren

Die Seitenleiste der Objektseite listet die Kategorien der Klasse.

![Der Client PC-GF-001 mit der Kategorie Accounting: Inventory number, Currency, Cost center, Purchased at, Cost unit, Recurring, Investment cost und Annual operation expense.](../../img/screenshots/create-buildings-rooms-and-workplaces/image025.png)

In der Kategorie **Buchhaltung** erfassen Sie kaufmännische Informationen zum Gerät, zum Beispiel Inventarnummer, Kostenstelle, Kostenträger, Investitionskosten, Betriebskosten und Kaufdatum.

Weitere nützliche Kategorien für Clients:

![Der Client PC-GF-001 mit der Kategorie Warranty: Warranty start date, Warranty period amount, Warranty period unit, Warranty ends und Vendor contact.](../../img/screenshots/create-buildings-rooms-and-workplaces/image026.png)

**Garantie:** Erfasst Garantieansprüche und -zeiträume.

![Ein neuer Eintrag in der Kategorie Invoices (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image027.png)

**Rechnungen:** Erfasst Rechnungen zum Gerät. In der Standardkonfiguration ist diese Kategorie der Klasse Client nicht zugeordnet; ein Administrator fügt sie unter **Einstellungen > CMDB-Konfiguration > Klassen > Client** mit **Kategorie hinzufügen** hinzu.

## Technische Informationen dokumentieren

Geräte und Systeme brauchen auch technische Informationen.
Für unser Notebook erfassen wir CPU, Arbeitsspeicher, Festplatte und Grafikkarte.

### CPU

In der Kategorie **CPU** fügen Sie physische CPUs mit **Neuer Eintrag** hinzu.
Neben Hersteller und Modell können Sie Taktfrequenz, Anzahl der Kerne und Threads dokumentieren.

![Der Client PC-GF-001 mit der Kategorie CPU: ein Eintrag Intel Core i5-12500 mit Taktfrequenz, Kernen und Threads.](../../img/screenshots/create-buildings-rooms-and-workplaces/image028.png)

### Memory

In der Kategorie **Speicher** dokumentieren Sie Größe und Typ des Arbeitsspeichers, den Steckplatz sowie Hersteller und Modell.

![Der Dialog „New entry“ der Kategorie Memory mit den Feldern Size, Size (unit) mit GB, Type, Slot, Vendor, Model („Choose Vendor first“) und Number of entries (REQUIRED, max. 100) sowie den Buttons Save und Cancel.](../../img/screenshots/create-buildings-rooms-and-workplaces/image029.png)

Legen Sie für jedes eingebaute Modul einen eigenen Eintrag mit seinem Steckplatz an.

![Der Client PC-GF-001 mit der Kategorie Memory: zwei Einträge mit je 8 GB DDR4.](../../img/screenshots/create-buildings-rooms-and-workplaces/image030.png)

## Peripherie dokumentieren

Auf dieselbe Weise legen Sie einen Monitor in der Klasse **Anzeige** an.
Wählen Sie in der Kategorie **Standort** den Raum (oder den Arbeitsplatz, wenn er eine Standortklasse ist) und erfassen Sie die technischen Daten in der Kategorie **Anzeige**.

![Die Kategorie Display eines Monitors (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image031.png)

Wenn Sie die Kosten der Monitore später auswerten möchten, füllen Sie auch die Kategorie **Buchhaltung** aus.
In der Standardkonfiguration enthält die Klasse Monitor nur die Kategorien General, Form factor, Location, Model und Display; ein Administrator fügt **Buchhaltung** mit **Kategorie hinzufügen** hinzu.

![Die Kategorie Accounting eines Monitors (Vorgängerversion).](../../img/screenshots/create-buildings-rooms-and-workplaces/image032.png)

## Eine neue Klasse für Dockingstationen anlegen

Sie können eigene Klassen für bestimmte Geräte oder Systeme anlegen.
In diesem Beispiel legen wir eine Klasse für Dockingstationen an und fügen dem Arbeitsplatz ein Gerät dieser Klasse hinzu.
Dafür brauchen Sie das Recht, Klassen zu verwalten, siehe [Klassen](../../admin/custom-classes.md).

Öffnen Sie die Einstellungen über den Avatar oben rechts und **Einstellungen**.

![Das Benutzermenü oben rechts mit den Einträgen Give feedback, Settings und Logout.](../../img/screenshots/create-buildings-rooms-and-workplaces/image033.png)

1. Öffnen Sie in der Seitenleiste **CMDB-Konfiguration > Klassen** und klicken Sie auf **Neue Klasse**.
2. Geben Sie den Namen `Docking station` ein und wählen Sie eine Collection, zum Beispiel „Infrastruktur“. Die Collection lässt sich später ändern; Klassen ohne Collection werden im Finder nicht angezeigt.

    ![Der Dialog „Create new class“ mit dem eingegebenen Namen Docking station, dem leeren Feld Collection und der Warnung „No Collection selected: Classes without any collections remain hidden in the system and users are unable to use the class.“](../../img/screenshots/create-buildings-rooms-and-workplaces/image034.png)

3. Dockingstationen brauchen Investitionskosten und einen festen Standort. Fügen Sie mit **Kategorie hinzufügen** die Kategorien **Standort** und **Buchhaltung** hinzu.
4. Lassen Sie **Standortklasse** auf **Deaktivieren**. Diese Einstellung ist nur nötig, wenn die Klasse andere Objekte enthalten soll, zum Beispiel Etagen, Schränke oder Werkstätten.

![Die Klasse Workplace unter Settings > CMDB Configuration > Classes mit den Reitern Details und Statistics, dem Feld Location Class, den Collections, den Tabellenspalten und den enthaltenen Kategorien General und Location.](../../img/screenshots/create-buildings-rooms-and-workplaces/image035.png)

Wechseln Sie dann zurück in den Finder und wählen Sie die Collection „Infrastruktur“.
Dort finden Sie die neue Klasse **Docking station** und legen ein Gerät an.
Erfassen Sie die Investitionskosten und wählen Sie in der Kategorie **Standort** den Standort.

Ist die Klasse Workplace eine Standortklasse, listet der Arbeitsplatz von George Smith jetzt in der Kategorie **Standort (verknüpfte Objekte)** das Notebook, den Monitor und die Dockingstation.

## Weiterführende Informationen

- [Standorte](locations.md)
- [Daten importieren](import-data.md)
- [Schnellbearbeitung in Listen](quick-edit-in-lists.md)
- [Klassen](../../admin/custom-classes.md)
