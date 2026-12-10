# Benutzerdefinierte Klassen erstellen

<!-- REVIEW (`cpm358`, 2026-12-10): neu geschrieben aus dem Code von `4.0.0-rc.5` (`js/src/modules/CmdbConfiguration`, `routes/settings/cmdb.yaml`, `AdvancedSecurityBundle/config/default/rights.yaml`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die Doku-Instanz hat keine benutzerdefinierte Klasse, daher sind die Felder Title und Icon einer benutzerdefinierten Klasse nur aus `ClassificationForm.js` beschrieben. Dialoge wurden geöffnet und mit Cancel geschlossen; nichts wurde gespeichert. Korrektur: Das Recht „Klassen verwalten“ gehört zu den Rechten CMDB, nicht zu den Rechten Administration. -->

Die Klassen, die i-doit up mitbringt, decken die meisten Anforderungen der IT-Dokumentation ab.
Fehlt im Standardmodell ein Konzept, kann ein Administrator eine **benutzerdefinierte Klasse** anlegen: einen neuen Objekttyp mit eigenem Symbol, eigenen Kategorien und eigenen Kollektionszugehörigkeiten.
Diese Seite beschreibt, wie Sie eine Klasse anlegen und welche Einstellungen eine Klasse hat.
Das Löschen von Klassen und die Verwaltung von Kollektionen beschreibt [Klassen und Kollektionen verwalten](class-collection-management.md).

## Voraussetzungen

- **Recht:** Sie benötigen das Recht **Klassen verwalten** (_Manage Classes_) in den Rechten **CMDB**, siehe [Rechte und Berechtigungen](rights-and-permissions.md).
    Die Seite **Einstellungen > CMDB-Konfiguration > Klassen** ist nur mit diesem Recht erreichbar.
- **Lizenz:** Neue Klassen sind durch die Metrik **Benutzerdefinierte Klassen** begrenzt, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).
    Ist das Limit erreicht, ist **Neue Klasse** deaktiviert.

## Klassenliste öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **CMDB-Konfiguration > Klassen**.
Den Aufbau der Liste beschreibt [Klassen und Kollektionen verwalten](class-collection-management.md#klassen).

## Klasse anlegen

1. Klicken Sie über der Liste auf **Neue Klasse +**.
    Der Dialog **Neue Klasse erstellen** öffnet sich.
2. Geben Sie den **Name** ein.
3. Wählen Sie unter **Kollektion** eine oder mehrere [Kollektionen](../user/basics/collections.md) aus.
4. Klicken Sie auf **Speichern**.

![Der Dialog „Create new class“ mit dem Pflichtfeld Name („Type a name“), dem Feld Collection („Select collection“) und dem dunklen Banner „No Collection selected: Classes without any collections remain hidden in the system and users are unable to use the class.“ Der Button Save ist deaktiviert, daneben steht Cancel.](../img/admin/cmdb-class-new.png)

**Speichern** bleibt deaktiviert, solange der Name leer ist.
Solange keine Kollektion ausgewählt ist, warnt das Banner **Keine Kollektion ausgewählt**, dass die Klasse verborgen bleibt und Benutzer sie nicht verwenden können.
Sie können die Klasse trotzdem speichern und Kollektionen später hinzufügen.

Nach dem Speichern wählt i-doit up die neue Klasse in der Liste aus und zeigt ihre Details.
Neue Klassen erscheinen im [Finder](../user/finder/finder.md), sobald sie mindestens einer Kollektion angehören.

## Klassendetails

Wählen Sie eine Klasse in der Liste aus, um ihre Details zu sehen.
Der Reiter **Details** enthält die Einstellungen der Klasse, der Reiter **Statistiken** zeigt, wie viele Objekte sie verwenden.

![Die Klasse Server in den Einstellungen. Die Liste links zeigt die Klassen mit Symbol und Anzahl der Kategorien; Server ist ausgewählt. Die Details zeigen den Button Delete, die Reiter Details und Statistics, die Felder Location Class („Disable“) und Collections („Hardware“), den Abschnitt „Table columns“ mit den Buttons Edit und Reset default und einer Vorschautabelle sowie die Liste „Containing categories (19)“ mit dem Button Add category. Die Vorschautabelle ist von einer Ladeanzeige überdeckt.](../img/admin/cmdb-classes.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Auf der Doku-Instanz bleibt die Vorschau der Tabellenspalten im Headless-Browser von einer Ladeanzeige überdeckt (mehrere Versuche, 30 Sekunden). In einem normalen Browser prüfen und den Screenshot neu aufnehmen, falls es ein Artefakt ist; sonst ist es ein Fehler, siehe Befunde. -->

| Feld | Beschreibung |
|---|---|
| **Titel** | Nur bei benutzerdefinierten Klassen, Pflichtfeld. Der Name der Klasse. |
| **Symbol** | Nur bei benutzerdefinierten Klassen. Das Symbol neben dem Klassennamen, ausgewählt aus einer vorgegebenen Liste. |
| **Standortklasse** | **Wird als Standort verwendet**: Objekte dieser Klasse können Standort anderer Objekte sein, zum Beispiel Etagen oder Racks, siehe [Standorte](../user/basics/locations.md). **Deaktivieren**: Objekte dieser Klasse können kein Standort sein. |
| **Kollektionen** | Die Kollektionen, zu denen die Klasse gehört. Eine Klasse ohne Kollektion ist für Benutzer verborgen. |
| **Tabellenspalten** | Die Standardspalten der Objektliste dieser Klasse, siehe [Tabellenspalten](#tabellenspalten). |
| **Enthält Kategorien (n)** | Die Kategorien der Klasse, siehe [Kategorien zuordnen oder entfernen](#kategorien-zuordnen-oder-entfernen). |

Bei Klassen, die i-doit up mitbringt, werden **Titel** und **Symbol** nicht angezeigt und lassen sich nicht ändern.

### Feld ändern

Änderungen im Reiter **Details** werden feldweise gespeichert, ohne eigenen Speichern-Button:

1. Bewegen Sie den Mauszeiger über den Wert und klicken Sie auf das Bearbeiten-Symbol, das erscheint.
2. Ändern Sie den Wert.
3. Klicken Sie auf **Bestätigen**, um ihn zu speichern, oder auf **Abbrechen**, um ihn zu verwerfen.

Eine Benachrichtigung bestätigt die Änderung, zum Beispiel _Klasse Server aktualisiert_.

## Tabellenspalten

Der Abschnitt **Tabellenspalten** legt fest, welche Attribute die Objektliste dieser Klasse standardmäßig zeigt, siehe [Preset-Konfiguration](../user/finder/preset-configuration.md).
Unter der Überschrift zeigt eine Vorschautabelle die aktuellen Spalten mit einem Beispielobjekt.

- **Bearbeiten** öffnet den Dialog **Tabellenspalten bearbeiten**.
- **Zurücksetzen** öffnet den Dialog **Tabellenspalten auf den Standard zurücksetzen?**: _Alle Änderungen werden auf die Standardtabellenkonfiguration dieser Klasse zurückgesetzt. Diese Aktion kann nicht rückgängig gemacht werden_ **Ja, zurücksetzen** bestätigt.

![Der Dialog „Edit table columns“ für die Klasse Server. Unter dem Hinweis „Select attributes to be shown in table columns of this class.“ stehen die Klassenauswahl und das Suchfeld „Search for attributes“. Die linke Liste „Available attributes (308)“ gruppiert die Attribute nach Kategorien, die rechte Liste „Columns in table (8)“ zeigt die gewählten Spalten, gruppiert nach General, Model und IP networking. Zwischen den Listen stehen zwei Pfeil-Buttons. Darunter folgen die „Table columns preview“ mit den Spalten Name, Lifecycle stage, Purpose, Vendor, Model und IP address sowie die Buttons Save und Cancel.](../img/admin/cmdb-class-table-columns.png)

Im Dialog **Tabellenspalten bearbeiten**:

1. Wählen Sie in **Verfügbare Attribute** Attribute aus und verschieben Sie sie mit dem Pfeil-Button nach **Spalten in der Tabelle**, oder ziehen Sie sie hinüber.
2. Wählen Sie in **Spalten in der Tabelle** Spalten aus und verschieben Sie sie zurück, um sie zu entfernen.
3. Prüfen Sie das Ergebnis in **Vorschau der Tabellenspalten**.
4. Klicken Sie auf **Speichern**.

Eine Benachrichtigung bestätigt _Tabellenspalten der Klasse … wurden aktualisiert_.

## Kategorien zuordnen oder entfernen

Die Liste **Enthält Kategorien (n)** zeigt die Kategorien, die Objekte dieser Klasse haben.

**Kategorien hinzufügen:**

1. Klicken Sie auf **Kategorie hinzufügen +**.
2. Suchen Sie im Dialog **Kategorie hinzufügen** nach Kategorien und haken Sie sie an.
    Angehakte Kategorien stehen unter **Hinzugefügte Kategorien**, die übrigen unter **Nicht hinzugefügte Kategorien**.
3. Klicken Sie auf **Bestätigen**.

![Der Dialog „Add category“ mit einem Suchfeld und der Liste „Added categories (19)“. Alle Kategorien der Klasse Server sind angehakt, zum Beispiel Access, Accounting, CPU, General und Memory. Unten stehen die Buttons Confirm und Cancel.](../img/admin/cmdb-class-add-category.png)

**Kategorie entfernen:**
Bewegen Sie den Mauszeiger über die Kategorie in der Liste und klicken Sie auf das runde **×**.
Die Kategorie wird sofort aus dieser Klasse entfernt, die Kategorie selbst wird nicht gelöscht.
Die Kategorie **Allgemein** lässt sich so nicht entfernen.

Eine Kategorie können Sie auch im [Kategorie-Builder](category-builder.md#kategorie-einstellungen) im Feld **Klassen** Klassen zuordnen.

<!-- REVIEW (`cpm358`, 2026-12-10): Ob die Werte einer Kategorie in den Objekten erhalten bleiben, wenn die Kategorie aus ihrer Klasse entfernt wird, und beim erneuten Zuordnen wieder erscheinen, wurde nicht geprüft (dafür müsste gespeichert werden). -->

## Statistik

Der Reiter **Statistiken** zeigt die Tabelle **Nutzungsdetails** mit einer Zeile je Mandant: **Mandant** und **Anzahl der Objekte**.
Das Symbol in der ersten Spalte (Tooltip _Mandanten in neuem Tab öffnen_) öffnet den Finder dieses Mandanten in einem neuen Tab, gefiltert auf die Klasse.
Wird die Klasse in Mandanten verwendet, auf die Sie keinen Zugriff haben, weist ein Hinweis darauf hin.

![Der Reiter Statistics der Klasse Server mit der Überschrift „Usage details“ und einer Tabelle mit einer Aktionsspalte und den Spalten Tenant und Number of objects. Eine Zeile zeigt den Mandanten Default mit 1 Objekt.](../img/admin/cmdb-class-statistics.png)

## Siehe auch

- [Klassen und Kollektionen verwalten](class-collection-management.md)
- [Klassen](../user/basics/classes.md)
- [Kollektionen](../user/basics/collections.md)
- [Kategorien und Attribute](../user/basics/categories-and-attributes.md)
- [Benutzerdefinierte Kategorien erstellen](custom-categories.md)
- [Preset-Konfiguration](../user/finder/preset-configuration.md)
