# Preset-Konfiguration

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von 4.0.0-rc.5 (`js/src/modules/ObjectsView/containers/Presets`, `js/src/modules/CmdbConfiguration/components/Classifications/Presets`, `src/Bundles/PresetBundle/config/routes/v2.yaml`, `presets.*` und `modules.presets.*` in `l10n/static/messages.en.json`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die früher beschriebene Einstellungsseite „Views and Theming > View presets“ gibt es in 4.0 nicht mehr. -->

Ein **Preset** (Spaltenvoreinstellung) legt fest, welche Attribute die Finder-Tabelle als Spalten zeigt und in welcher Reihenfolge.
Jede Klasse hat ein Preset **Default-Preset**; zusätzlich können Sie eigene **Benutzerdefinierte Presets** speichern.
Das aktive Preset steht im Dropdown über der Tabelle, zum Beispiel **Default-Preset**.

## Rechte

Um Presets zu wechseln oder Ihre eigenen Custom presets anzulegen, zu ändern, umzubenennen und zu löschen, ist kein Recht erforderlich.
Die API-Routen für Benutzer-Presets (`/api/v2/preset/user`, `/api/v2/preset/{id}`) prüfen kein Recht.

Die Spalten des Presets **Default-Preset** einer Klasse legt ein Administrator in den Einstellungen der Klasse fest, siehe [Spalten des Class default](#spalten-des-class-default).

## Aktives Preset wechseln

1. Öffnen Sie das Dropdown mit dem Namen des aktiven Presets, zum Beispiel **Default-Preset**.

    ![Das geöffnete Preset-Dropdown des Finders mit „Add preset“, dem Suchfeld „Search for preset“, dem Eintrag „Class default“ mit Häkchen und der Gruppe „Custom presets“ mit dem Text „No custom presets yet“.](../../img/user/finder/preset-dropdown.png)

2. Wählen Sie ein Preset.
    **Preset suchen** filtert die Liste nach Namen.

Die Tabelle wird mit den Spalten des Presets neu aufgebaut.

Das Dropdown enthält:

| Eintrag | Bedeutung |
|---|---|
| **Preset hinzufügen** | Speichert die aktuellen Spalten als neues Custom preset unter einem Namen (Dialog **Preset hinzufügen**, Feld **Preset Name**). |
| **Default-Preset** | Die Standardspalten der Klasse. |
| **Benutzerdefinierte Presets** | Ihre eigenen Presets, oder _Noch keine benutzerdefinierten Presets_. |

Ein Preset mit noch nicht gespeicherten Änderungen trägt die Markierung **Ungespeichert** oder **Geändert**.

## Preset konfigurieren

Klicken Sie auf das Spalten-Symbol rechts neben dem Preset-Dropdown.
Der Seitenbereich **Preset konfigurieren** öffnet sich am rechten Rand der Seite.

![Der Seitenbereich „Configure preset“ für das Preset „Class default“. Oben die Symbole Stift und Papierkorb, das Dropdown „All attributes“ und das Feld „Search for attributes“. Links die Liste „Available attributes (309)“ mit den Kategorien General, Access und Accounting und ihren Attributen, zum Beispiel „Changed by“, „Created“ und „Object ID“. In der Mitte zwei Pfeil-Buttons. Rechts die Liste „Columns in table (7)“ mit Name, Documentation state, Description, Last change, Class, Purpose und Lifecycle stage. Unten die Buttons „Save as“, „Update“ (deaktiviert) und „Close“.](../../img/user/finder/configure-preset.png)

### Kopfbereich

| Element | Bedeutung |
|---|---|
| Name und Typ des Presets | Der Name des Presets und darunter **Class default** oder **Benutzerdefiniertes Preset** |
| Stift-Symbol (**Preset umbenennen**) | Benennt ein Custom preset um. Beim Class default ist es deaktiviert: _Das Default-Preset kann nicht umbenannt werden._ |
| Papierkorb-Symbol (**Löschen**) | Löscht ein Custom preset nach der Rückfrage _Preset löschen?_ (_Das Preset wird permanent gelöscht. Diese Aktion kann nicht rückgängig gemacht werden._, Button **Ja, löschen**). Beim Class default ist es deaktiviert: _Das Entfernen des Default-Presets einer Klasse ist nicht erlaubt._ |
| **Alle Attribute** | Schränkt die Listen auf die Attribute einer Klasse ein. |
| **Nach Attributen suchen** | Filtert beide Listen nach Namen. |

### Verfügbare Attribute

Die linke Liste **Verfügbare Attribute (n)** zeigt alle Attribute, die Sie hinzufügen können, nach Kategorien gruppiert und mit der Anzahl der Attribute je Kategorie.

- Wählen Sie eine Kategorie oder ein Attribut aus und klicken Sie auf **1 Kategorie hinzufügen** oder **1 Attribut hinzufügen**.
- Oder wählen Sie mehrere Attribute aus und klicken Sie auf den Rechtspfeil-Button zwischen den Listen (**n Attribute hinzufügen**).
- Oder ziehen Sie Attribute in die rechte Liste (_Hier einfügen, um eine Spalte hinzuzufügen_).
- **Alle aufklappen** und **Alle einklappen** klappen alle Kategorien auf oder zu.

### Spalten in der Tabelle

Die rechte Liste **Spalten in der Tabelle (n)** zeigt die Spalten der Tabelle in ihrer Reihenfolge.

- **1 Attribut entfernen**, der Linkspfeil-Button oder das Zurückziehen (_Hier ablegen, um Spalte zu entfernen_) entfernt Spalten.
- Der Button **Reihenfolge ändern** bietet **An erste Stelle schieben**, **Nach oben schieben**, **Nach unten schieben** und **An letzte Stelle schieben** für die ausgewählten Spalten.
    Wählen Sie mehrere Spalten aus, um sie als Gruppe zu verschieben.
- **Alle aufklappen** und **Alle einklappen** klappen die Kategorien auf oder zu.

### Speichern

| Button | Wirkung |
|---|---|
| **Speichern unter** | Speichert die Spalten als neues Custom preset unter einem Namen. |
| **Aktualisieren** | Speichert die Änderungen im aktiven Custom preset. Beim Class default ist er deaktiviert (_Standard preset kann nicht geändert werden._). |
| **Schließen** | Schließt den Seitenbereich. Nicht gespeicherte Änderungen werden mit _Nicht gespeicherte Änderungen_ markiert. |

Wenn Sie die Spalten des Class default ändern, zeigt der Seitenbereich den Hinweis _Sie können Änderungen am Default als eigenes Preset speichern._: Speichern Sie sie mit **Speichern unter**.

## Typischer Ablauf: eigene Spalten für eine Klasse

1. Klicken Sie im Finder in der Klassenliste auf die Klasse, zum Beispiel **Switch**.
2. Klicken Sie auf das Spalten-Symbol.
3. Fügen Sie die benötigten Attribute hinzu, zum Beispiel **Modell > Hersteller** und **Modell > Seriennummer**, und entfernen Sie die Spalten, die Sie nicht brauchen.
4. Sortieren Sie die Spalten mit **Reihenfolge ändern** oder per Drag & Drop.
5. Klicken Sie auf **Speichern unter** und geben Sie einen Namen ein.

Das neue Preset erscheint im Preset-Dropdown unter **Benutzerdefinierte Presets** und lässt sich in [Suche speichern](saved-views.md) unter **Voreinstellung für** wählen.

## Spalten des Class default

Die Spalten von **Default-Preset** für eine Klasse legen Sie in den Einstellungen der Klasse fest:
**Einstellungen > CMDB-Konfiguration > Klassen**, öffnen Sie die Klasse und klicken Sie neben ihren Tabellenspalten auf **Bearbeiten**.
Der Dialog **Tabellenspalten bearbeiten** funktioniert wie der oben beschriebene Seitenbereich und zeigt eine **Vorschau der Tabellenspalten**.
**Zurücksetzen** setzt die Spalten nach der Rückfrage _Tabellenspalten auf den Standard zurücksetzen?_ auf den Standard der Klasse zurück.
Die Änderung gilt für alle Benutzer.
Siehe [Klassen und Kollektionen verwalten](../../admin/class-collection-management.md).

<!-- REVIEW (`cpm358`, 2026-12-10): Die Klasseneinstellungen wurden auf der Doku-Instanz nicht geöffnet (Bereich einer anderen Gruppe); Bezeichnungen aus `presets.manageAttributes.editPresetModal.*` und `presets.manageAttributes.resetClassPreset.*`. Welches Recht zum Bearbeiten der Class-default-Spalten nötig ist: Die Route `PUT /api/v2/class/{id}/columns` hat keinen `_rights`-Eintrag; die Einstellungsseite selbst ist vermutlich auf „Manage Classes“ beschränkt. Noch zu prüfen. -->

## Siehe auch

- [Suche speichern](saved-views.md): einen Suchbegriff, Filter und ein Preset unter einem Namen speichern.
- [Suche, Filter und Berichte](search-filters-and-reports.md)
- [Finder](finder.md)
