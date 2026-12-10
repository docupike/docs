# Finder

<!-- REVIEW (`cpm358`, 2026-12-10): geprüft gegen i-doit up 4.0.0-rc.5 (Code: `js/src/modules/ObjectsView`, `js/src/modules/Finder`, `l10n/static/messages.en.json`) und auf der Doku-Instanz (4.0.0-rc.4 mit Musterdaten, 10.12.2026). Screenshots von der Doku-Instanz. -->

Der **Finder** ist der zentrale Objektbrowser von i-doit up.
Er listet die Objekte Ihres Mandanten in einer Tabelle auf und grenzt sie nach Klasse, Suchbegriff und Filter ein.
Von hier aus legen Sie Objekte an, bearbeiten, archivieren und importieren sie.

Öffnen Sie ihn in der oberen Navigation über **Inventar > Finder** oder rufen Sie `/finder` auf.
Das Menü **Inventar** enthält außerdem **Standorte** und **Netzwerke**, die denselben Aufbau verwenden, eingeschränkt auf einen Standortbaum oder auf Netzwerke.

![Der Finder von i-doit up mit Musterdaten. Oben das Kollektions-Dropdown „All classes (256)“, das Suchfeld „What are you looking for?“ und der Button „Filters“. Links die Klassenliste „All classes“ mit „Sort“, einem Augen-Symbol, einem Such-Symbol und den Einträgen „All objects 256“, „Wireless access point 54“, „Printer 36“ und weiteren. Rechts die Tabelle „All objects“ mit den Buttons „New object“, „Edit“, dem Import-Symbol, dem Preset-Dropdown „Class default“ und dem Spalten-Symbol, den Spalten Name, Documentation state, Description, Last change, Class und Purpose sowie der Fußzeile „256 objects“ mit Seitennavigation.](../../img/user/finder/finder-overview.png)

## Layout

| Bereich | Elemente |
|---|---|
| **Obere Leiste** | Kollektions-Dropdown (zum Beispiel **Alle Klassen (256)**), Suchfeld _Was suchen Sie?_, Button **Filter** |
| **Linke Seitenleiste** | Die [Klassenliste](class-list.md): **Sort**, das Augen-Symbol (_Leere Klassen ausblenden_ / _Leere Klassen anzeigen_), ein Such-Symbol, **Alle Objekte** und je Klasse ein Eintrag mit der Anzahl der Objekte. Der Pfeil am Rand der Seitenleiste klappt sie ein (_Seitenleiste schließen_). |
| **Werkzeugleiste über der Tabelle** | Überschrift (**Alle Objekte** oder der Klassenname), **Neues Objekt**, **Bearbeiten** mit dem Pfeil für [Massenaktionen](bulk-actions.md), das Symbol **Import aus CSV-Datei**, das Preset-Dropdown (zum Beispiel **Default-Preset**) und das Spalten-Symbol, das [Configure preset](preset-configuration.md) öffnet |
| **Tabelle** | Eine Zeile je Objekt: Checkbox, Pfeil-Symbol **Öffnen** und die Spalten des aktiven Presets. Der Spaltenkopf sortiert die Tabelle. Die Fußzeile zeigt die Anzahl der Objekte (_256 Objekte_ oder _3 von 256 ausgewählt_), die Seitennavigation und die Seitengröße (Standard 50). |
| **Widgets** | Sobald Sie mindestens eine Zeile auswählen, öffnet sich rechts der Bereich **Widgets (n)** mit den Widgets des ausgewählten Objekts, zum Beispiel **Documents**, **Verlauf** und **Information**. Das Zahnrad-Symbol unten öffnet **Widgets konfigurieren**; der Pfeil am Rand blendet den Bereich aus. |

## Was Sie tun können

- **Klasse wählen**: Klicken Sie in der Seitenleiste auf eine Klasse.
    Die Tabelle zeigt nur noch Objekte dieser Klasse, und die Überschrift wechselt zum Klassennamen.
    Um die Seitenleiste vorher auf die Klassen einer [Kollektion](../basics/collections.md) einzuschränken, wählen Sie die Kollektion im Kollektions-Dropdown, siehe [Klassenliste](class-list.md#dropdown-menü-für-kollektionen).
- **Suchen**: Geben Sie einen Begriff in das Suchfeld ein und drücken Sie **Enter**, siehe [Suche, Filter und Berichte](search-filters-and-reports.md#suche).
- **Filtern**: Klicken Sie auf **Filter** und legen Sie Attributfilter fest, siehe [Finder filtern](set-filter.md).
- **Suche speichern**: Klicken Sie nach einer Suche oder einem Filter im Suchfeld auf **Speichern**, siehe [Suche speichern](saved-views.md).
- **Objekt öffnen**: Klicken Sie in der Zeile auf das Pfeil-Symbol **Öffnen**.
    Die Objektseite öffnet sich, siehe [Objektdetailseite](../basics/object-details.md).
- **Wert direkt in der Tabelle bearbeiten**: Klicken Sie auf eine Zelle.
    Die Zelle zeigt ein Stift-Symbol (Bearbeiten) und das Menü **Weitere Optionen** (drei Punkte).

    ![Eine Zeile im Finder mit ausgewählter Zelle Description. Die Zelle zeigt ein Stift-Symbol und drei Punkte für „More options“.](../../img/user/finder/inline-edit.png)

- **Objekte auswählen**: Haken Sie die Checkboxen der Zeilen an oder die Checkbox im Spaltenkopf (**Alle auswählen**).
    Die Fußzeile zählt die Auswahl; **Auswahl aufheben** hebt sie auf.
- **Mehrere Objekte bearbeiten**: Wählen Sie Zeilen aus und verwenden Sie **Bearbeiten** oder dessen Pfeil, siehe [Massenaktionen](bulk-actions.md).
- **Spalten ändern**: Wechseln Sie das Preset oder klicken Sie auf das Spalten-Symbol, siehe [Preset-Konfiguration](preset-configuration.md).
- **Objekt anlegen**: Klicken Sie auf **Neues Objekt**, siehe [Objekt erstellen](../basics/create-object.md).
- **Objekte importieren**: Klicken Sie auf das Symbol **Import aus CSV-Datei**, siehe [CSV-Import](../imports/csv.md).

## Rechte

Was Sie im Finder sehen, hängt von Ihren Berechtigungen für Klassen und Objekte ab, siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).
Objekte, die Sie nicht lesen dürfen, werden nicht aufgelistet.
Bearbeiten, Archivieren und Löschen erfordern die passenden Berechtigungen.
Aktionen, die Sie nicht ausführen dürfen, enden mit dem Hinweis _Eingeschränkte Berechtigung_ oder einer Meldung über fehlende Berechtigung.
Das Anlegen von Objekten und der CSV-Import können zusätzlich durch die Lizenz begrenzt sein; ein gesperrter Button ist deaktiviert und zeigt die Grenze in einem Tooltip, siehe [Lizenzen](../../admin/licenses.md).

## Verwandte Ansichten

- [Standorte](../basics/locations.md): derselbe Aufbau mit dem Standortbaum in der Seitenleiste.
- [Netzwerke](../basics/ipam.md): derselbe Aufbau, eingeschränkt auf Netzwerke, mit der IP-Auslastung je Netzwerk.
- [Berichtsmanager](../reporting/report-manager.md): gespeicherte Berichte mit Bedingungen und Spalten.

## Siehe auch

- [Klassenliste](class-list.md)
- [Suche, Filter und Berichte](search-filters-and-reports.md)
- [Finder filtern](set-filter.md)
- [Suche speichern](saved-views.md)
- [Preset-Konfiguration](preset-configuration.md)
- [Massenaktionen](bulk-actions.md)
- [Massenaktion-Dialoge](bulk-modals.md)
