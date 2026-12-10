# Objektdetailseite

Die **Objektdetailseite** zeigt ein Objekt mit allen seinen Kategorien.
Hier lesen und bearbeiten Sie die Attributwerte, sehen den Verlauf und die Dokumente des Objekts und ändern seinen Dokumentationsstatus.
Diese Seite erklärt den Aufbau der Seite, die Aktionen in der Kopfzeile und wie Sie Kategorien, Attribute und Widgets an Ihre Arbeit anpassen.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/ObjectDetails`, `modules/Finder/containers/Actions`, `shared/modules/Ranking`, `widgets/`, Übersetzungen `l10n/static/messages.en.json`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, Objekt SRV-RZ01-U01, 10.12.2026). Screenshots von der Doku-Instanz. -->

## Ein Objekt öffnen

- Klicken Sie im [Finder](../finder/finder.md) oder unter [Standorte](locations.md) auf das Pfeilsymbol am Anfang der Zeile des Objekts.
- Nachdem Sie ein einzelnes Objekt angelegt haben, klicken Sie in der Benachrichtigung auf **Öffnen**, siehe [Objekt erstellen](create-object.md).

Die Adresse der Seite hat die Form `/object/{object-id}`.
Wenn Sie eine Kategorie wählen, wird deren ID angehängt, zum Beispiel `/object/{object-id}/cmdb.cpu`.
Sie können diese Adresse als Lesezeichen speichern oder weitergeben.

Mit dem Zurück-Pfeil **←** oben links kehren Sie zur Liste zurück, aus der Sie gekommen sind.

Beim ersten Öffnen eines Objekts erklärt die **Schnellstart** die Seite in drei Schritten.
Mit **Weiter** blättern Sie weiter, mit **Tour überspringen** schließen Sie sie; siehe [Schnelltouren](quick-tours.md).

## Aufbau

![Die Objektseite des Servers SRV-RZ01-U01. Oben der Zurück-Pfeil, das Klassensymbol mit dem Namen und der Klasse Server, der Button Edit mit einem Pfeil für weitere Aktionen, der Status Active und das Feld „Search in SRV-RZ01-U01“. Links die Seitenleiste Overview mit Favorites, Islands mit Documents und All categories, jede Kategorie mit der Zahl ihrer Einträge. In der Mitte die Kategorie General mit den Attributen Name, System ID, Lifecycle stage, Purpose, Tags und Description, darunter „8 more attributes“ mit dem Button Show. Rechts der Widget-Bereich „Widgets (3)“ mit den Widgets Documents (zwei PDF-Dateien und der Button Manage in DMS), History und Information und unten das Zahnradsymbol.](../../img/user/basics/object-details.png)

Die Seite hat eine Kopfzeile und drei Spalten: links die Kategorie-Seitenleiste, in der Mitte den Inhalt der Kategorie und rechts den Widget-Bereich.

### Kopfzeile

| Element | Beschreibung |
|---|---|
| **←** | Zurück zur Liste, aus der Sie gekommen sind. |
| Klassensymbol, Name, Klasse | Der Name des Objekts und darunter seine Klasse. |
| **Bearbeiten** | Öffnet die Bearbeitungsansicht des Objekts. Der Pfeil daneben öffnet weitere Aktionen, siehe [Aktionen im Menü Edit](#aktionen-im-menu-edit). |
| Status | Der Dokumentationsstatus des Objekts, zum Beispiel **Aktiv**, siehe [Dokumentationsstatus und Lebenszyklus](#dokumentationsstatus-und-lebenszyklus). |
| **Suche in _Name_** | Durchsucht die Kategorien und Attribute dieses Objekts, siehe [Im Objekt suchen](#im-objekt-suchen). |
| **Widgets** | Nur sichtbar, solange der Widget-Bereich ausgeblendet ist. Blendet den Widget-Bereich wieder ein. |

### Seitenleiste Overview

Die Seitenleiste listet alles, was Sie zu diesem Objekt öffnen können:

- **Favoriten**: Ihre Lieblingsattribute für Objekte dieser Klasse, siehe [Favoriten](favorites.md#lieblingsattribute).
- **Inseln**: Inseln von Add-ons, die für dieses Objekt verfügbar sind, zum Beispiel **Dokumente** des [DMS-Add-ons](../dms.md).
- **Alle Kategorien**: alle Kategorien der Klasse, neben dem Namen die Zahl der Einträge.
    Kategorien, die zu einer Gruppe gehören, zum Beispiel **Speicher** oder **Software**, stehen unter dem Gruppennamen.
- **Werkzeuge**: **Verlauf**, **Berechtigungen** und **Beziehungen**, siehe [Objekt-Tools](object-tools.md).

Im Kopf der Seitenleiste stehen zwei Symbole:

- Das Zahnrad **Kategorien bearbeiten** öffnet einen Dialog, in dem Sie wählen, welche Kategorien die Seitenleiste zeigt, siehe [Kategorien ein- und ausblenden](#kategorien-ein-und-ausblenden).
- Die Lupe **Suche** öffnet das Feld _In allen Kategorien suchen_, das die Seitenleiste nach Kategorienamen filtert.

### Inhalt der Kategorie

In der Mitte steht die Kategorie, die Sie in der Seitenleiste gewählt haben.
Wie sie aussieht, hängt von der Art der Kategorie ab, siehe [Einwertige Kategorien](#einzelwert-kategorien) und [Mehrwertige Kategorien](#mehrwert-kategorien).

### Widget-Bereich

Der Widget-Bereich rechts fasst das Objekt zusammen.
Standardmäßig zeigt er die Widgets **Verlauf** und **Information** und, wenn das DMS-Add-on installiert ist, **Documents**.
Siehe [Widgets](#widgets).

## Aktionen im Menü Edit

Klicken Sie auf den Pfeil neben **Bearbeiten**, um das Menü mit allen Aktionen für dieses Objekt zu öffnen.

![Das geöffnete Menü des Buttons Edit des aktiven Servers SRV-RZ01-U01, oberer Teil: unter der Überschrift Edit die Einträge Edit, Duplicate und Change class.](../../img/user/basics/object-details-edit-menu.png)

| Eintrag | Was er tut |
|---|---|
| **Bearbeiten** | Öffnet die Bearbeitungsansicht, in der Sie die Attributwerte des Objekts ändern; dieselbe Ansicht öffnet sich bei der Massenbearbeitung im Finder, siehe [Massenaktionen](../finder/bulk-actions.md). |
| **Duplizieren** | Öffnet den Dialog **Duplikat von _Name_**, der eine Kopie des Objekts anlegt. Mit **Alle Objektkategorien duplizieren** entscheiden Sie, ob auch die Kategorien kopiert werden. Manche Kategorien lassen sich aus technischen Gründen nicht kopieren; der Dialog weist darauf hin. |
| **Klasse ändern** | Gibt dem Objekt eine andere Klasse. Kategorien, die die neue Klasse nicht hat, werden nicht gelöscht; ihr Inhalt bleibt verborgen, bis die Kategorien der Klasse zugewiesen werden. |
| **Wiederherstellen** | Setzt den Dokumentationsstatus auf **Aktiv**. Nur bei archivierten oder gelöschten Objekten. |
| **Archivieren** | Setzt den Dokumentationsstatus auf **Archiviert**. |
| **Löschen** | Setzt den Dokumentationsstatus auf **Gelöscht**. |

Unter der Überschrift **Status ändern** bietet das Menü die Status an, die das Objekt noch nicht hat:

| Aktueller Status | Einträge unter **Status ändern** |
|---|---|
| **Aktiv** | **Archivieren**, **Löschen** |
| **Archiviert** | **Wiederherstellen**, **Löschen** |
| **Gelöscht** | **Wiederherstellen**, **Archivieren** |

Bevor i-doit up den Status ändert, fragt es nach, zum Beispiel _Objekt archivieren?_ mit dem Button **Ja, archivieren**.

Um den Status zu ändern, brauchen Sie die Berechtigung für den Objektlebenszyklus (**Objektlebenszyklus: Erstellen, Archivieren, Wiederherstellen und Löschen**), siehe [Berechtigungen](../../admin/permissions.md).
Archivierte Objekte lassen sich nicht bearbeiten; stellen Sie sie zuerst wieder her.

## Dokumentationsstatus und Lebenszyklus

i-doit up kennt zwei verschiedene Werte, die man leicht verwechselt:

| Wert | Wo Sie ihn sehen | Werte | Geändert mit |
|---|---|---|---|
| **Dokumentationsstatus** | Kopfzeile der Objektseite, Spalte **Dokumentationsstatus** im Finder | **Aktiv**, **Archiviert**, **Gelöscht** | **Wiederherstellen**, **Archivieren**, **Löschen** im Menü **Bearbeiten** |
| **Lebenszyklus** (_Lebenszyklusphase_) | Attribut in der Kategorie **Allgemein** (Pflichtfeld) | Zum Beispiel _In Betrieb_, _Geplant_, _Bestellt_, _Gelagert_, _Defekt_, _Verschrottet_ | Bearbeiten des Attributs |

Der Dokumentationsstatus sagt, ob der Datensatz in der CMDB in Gebrauch ist.
Der Lebenszyklus beschreibt das reale Gerät oder den realen Gegenstand, zum Beispiel ob ein Server in Betrieb oder im Lager ist.

## Einwertige Kategorien { #einzelwert-kategorien }

Eine einwertige Kategorie enthält pro Objekt genau einen Satz Werte, zum Beispiel **Allgemein**, **Formfaktor** oder **Modell**.
In der Mitte stehen die Attribute als Formular:

- Über dem Feld steht die Bezeichnung des Attributs.
    Pflichtattribute sind mit **Erforderlich** gekennzeichnet.
- Um einen Wert zu ändern, klicken Sie in das Feld oder auf das Stiftsymbol **Bearbeiten**, das erscheint, wenn Sie auf das Feld zeigen.
- Der Stern **Zu Favoriten hinzufügen** neben dem Feld nimmt das Attribut in Ihre Favoriten auf, siehe [Favoriten](favorites.md#lieblingsattribute).

Hat eine Kategorie ausgeblendete Attribute, steht am Ende des Formulars _8 weitere Attribute_ (mit der tatsächlichen Zahl) und der Button **Anzeigen**.
**Anzeigen** zeigt die ausgeblendeten Attribute unter den anderen an, **Ausblenden** klappt sie wieder ein.

![Die Kategorie General mit den Attributen Name, System ID, Lifecycle stage, Purpose, Tags und Description. Darunter die Zeile „8 more attributes“ mit dem Button Hide und die eingeblendeten Attribute Object ID, Last change, Documentation state und Tenant.](../../img/user/basics/object-details-single-value.png)

### Angezeigte Attribute wählen

Das Zahnrad **Attribute konfigurieren** neben dem Namen der Kategorie öffnet den Dialog **Attribute bearbeiten**:

![Der Dialog „Edit attributes“ mit einem Suchfeld, den angehakten Attributen Name, System ID, Lifecycle stage, Purpose, Tags und Description unter „Attributes (6)“, den nicht angehakten Attributen Object ID, Documentation state, Class, Created by, Created, Changed by, Last change und Tenant unter „Hidden Attributes (8)“ und den Buttons Confirm und Cancel.](../../img/user/basics/object-details-edit-attributes.png)

1. Klicken Sie auf das Zahnrad neben dem Namen der Kategorie.
2. Haken Sie die Attribute an, die Sie im Formular sehen möchten; entfernen Sie den Haken bei denen, die hinter **Anzeigen** verschwinden sollen.
3. Klicken Sie auf **Bestätigen**.

i-doit up speichert die Auswahl für Ihr Benutzerkonto, für diese Kategorie in allen Objekten derselben Klasse.
Andere Benutzer sind nicht betroffen.

## Mehrwertige Kategorien { #mehrwert-kategorien }

Eine mehrwertige Kategorie enthält beliebig viele Einträge pro Objekt, zum Beispiel **CPU**, **Speicher**, **IP-Netzwerk** oder **Kontakte**.
In der Mitte stehen die Einträge als Tabelle:

![Die mehrwertige Kategorie CPU mit den Buttons New entry, Delete (deaktiviert), Columns und Filters und einer Tabelle mit zwei Einträgen und den Spalten Vendor, Model, Clock speed, Cores und Threads. Jeder Spaltenkopf hat einen Stern.](../../img/user/basics/object-details-multi-value.png)

| Element | Beschreibung |
|---|---|
| **Neuer Eintrag** | Fügt einen Eintrag hinzu. Manche Kategorien haben stattdessen eigene Buttons, zum Beispiel **IPv4 hinzufügen** und **IPv6 hinzufügen** in **IP-Netzwerk**. |
| **Löschen** | Löscht die ausgewählten Einträge. Deaktiviert, solange keine Zeile ausgewählt ist. i-doit up fragt nach (_Eintrag löschen?_); das Löschen lässt sich nicht rückgängig machen. |
| **Spalten** | Wählt die Spalten der Tabelle, siehe [Preset-Konfiguration](../finder/preset-configuration.md). |
| **Filter** | Filtert die Einträge. |
| Stern im Spaltenkopf | Nimmt das Attribut in Ihre Favoriten auf. |
| Pfeilsymbol in einer Zeile | Öffnet den Eintrag. |

Hat die Kategorie noch keine Einträge, weist die Tabelle darauf hin, dass das Objekt in dieser Kategorie noch keine Einträge hat, und bietet an, einen anzulegen.
Die Zahl der Einträge und die Seitennavigation stehen unter der Tabelle.

## Kategorien ein- und ausblenden

Sie entscheiden, welche Kategorien die Seitenleiste zeigt:

![Der Dialog „Edit categories“ mit einem Suchfeld und der Liste „Categories (19)“, in der alle Kategorien des Servers angehakt sind, zum Beispiel Access, Accounting, Assigned licenses, Contacts, CPU und General, und den Buttons Confirm und Cancel.](../../img/user/basics/object-details-edit-categories.png)

1. Klicken Sie in der Seitenleiste auf das Zahnrad **Kategorien bearbeiten** neben **Übersicht**.
2. Entfernen Sie den Haken bei den Kategorien, die Sie nicht brauchen. Mit dem Suchfeld finden Sie eine Kategorie schnell.
3. Klicken Sie auf **Bestätigen**.

i-doit up speichert die Auswahl für Ihr Benutzerkonto und wendet sie auf alle Objekte derselben Klasse an.
Die Kategorien und ihre Daten bleiben unverändert; sie sind nur in Ihrer Seitenleiste ausgeblendet.
Welche Kategorien eine Klasse überhaupt hat, legt ein Administrator fest, siehe [Klassen und Kollektionen verwalten](../../admin/class-collection-management.md).

## Im Objekt suchen

Klicken Sie in der Kopfzeile in **Suche in _Name_** und geben Sie einen Begriff ein.
i-doit up durchsucht die Kategorien und Attributwerte dieses Objekts und listet die Treffer unter **Ergebnisse**; ein Klick auf einen Treffer öffnet ihn.
Gibt es keinen Treffer, steht dort _Keine Ergebnisse für „Begriff“ gefunden. Versuchen Sie, Ihre Suche anzupassen._
Bevor Sie etwas eingeben, zeigt die Liste unter **Kürzlich gesucht** Ihre letzten fünf Suchen in diesem Objekt.

## Widgets

![Der Widget-Bereich des Servers SRV-RZ01-U01 mit der Überschrift „Widgets (3)“. Das Widget Documents listet zwei PDF-Dateien mit ihrer Größe und den Button „Manage in DMS“. Das Widget History zeigt drei Änderungen „Set data“ von admin mit Datum und Uhrzeit und den Link „View complete history“. Das Widget Information zeigt Name, Class, Link und Contact. Jedes Widget hat links einen Ziehgriff und rechts einen Pfeil. Unten das Zahnradsymbol „Configure widgets“.](../../img/user/basics/object-details-widgets.png)

| Widget | Inhalt |
|---|---|
| **Documents** | Die dem Objekt zugeordneten Dokumente mit dem Button **Manage in DMS**. Nur mit dem DMS-Add-on, siehe [Dokumente (DMS)](../dms.md). |
| **Verlauf** | Die letzten Änderungen am Objekt mit Art, Benutzer und Zeitpunkt. **Vollständigen Verlauf anzeigen** öffnet [Tools > History](object-tools.md#verlauf-history). |
| **Information** | Eckdaten wie **Name**, **Klasse**, **Link** und **Kontakt**. |
| **suite plus** | Nur auf Mandanten mit der [Suite+-Brücke](../../admin/suite-plus.md). Zeigt **Open in Suite+**, wenn das Objekt ein passendes Asset in Suite+ hat, sonst _Object is not available in Suite+_. |

Sie entscheiden, welche Widgets Sie sehen und in welcher Reihenfolge.
i-doit up speichert Ihre Wahl für Ihr Benutzerkonto; sie gilt für jedes Objekt.

- **Reihenfolge ändern:** Ziehen Sie ein Widget an seinem Griff (_Ziehen, um die Reihenfolge zu ändern_) an eine neue Position.
- **Widgets ein- oder ausblenden:** Klicken Sie auf das Zahnrad **Widgets konfigurieren** unter den Widgets, haken Sie die Widgets an, die Sie sehen möchten, und klicken Sie auf **Speichern**.
    **Auf Standard zurücksetzen** stellt die Standard-Widgets und ihre Reihenfolge wieder her.

    ![Der Dialog „Configure widgets“ mit dem Text „Choose which widgets are shown. To change their order, drag a widget by its handle in the widget area.“, den angehakten Kästchen Documents, History und Information und den Buttons Save, Cancel und Reset to default.](../../img/user/basics/object-details-configure-widgets.png)

- **Ganzen Bereich ausblenden:** Klicken Sie auf die Lasche in der Mitte des linken Rands des Widget-Bereichs (_Widgets ausblenden_).
    Solange der Bereich ausgeblendet ist, zeigt die Kopfzeile den Button **Widgets**, der ihn wieder einblendet.

Blenden Sie alle Widgets aus, zeigt der Bereich _Alle Widgets sind ausgeblendet_ und das Zahnrad, mit dem Sie sie wieder einblenden.

## Rechte und Berechtigungen

Die Objektseite hat kein eigenes Recht.
Was Sie sehen und ändern, hängt von Ihren Berechtigungen ab:

- Um das Objekt und seine Kategorien zu sehen, brauchen Sie die Berechtigung **Lesen** für das Objekt, seine Klasse oder seinen Standort.
- Um Werte zu ändern, brauchen Sie die Berechtigung **Bearbeiten**; für neue Einträge in mehrwertigen Kategorien die Berechtigung **Erstellen**.
- Für **Archivieren**, **Löschen** und **Wiederherstellen** brauchen Sie die Berechtigung für den Objektlebenszyklus.
- **Werkzeuge > Berechtigungen** erfordert das Recht **Berechtigungen verwalten**.

Berechtigungen lassen sich auch auf einzelne Kategorien und Attribute beschränken (**Kategoriebereich**).
Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md) und [Berechtigungen](../../admin/permissions.md).

## Weiterführende Informationen

- [Objekte](objects.md)
- [Objekt-Tools](object-tools.md)
- [Favoriten](favorites.md)
- [Kategorien und Attribute](categories-and-attributes.md)
- [IP-Vernetzung](ip-networking.md)
- [Dokumente (DMS)](../dms.md)
