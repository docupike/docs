---
title: Reports
description: Einen Report im Report Manager Schritt für Schritt aufbauen, am Beispiel von Druckern und ihren Standorten
lang: de
---

# Reports

Ein Report beantwortet eine wiederkehrende Frage an Ihre Dokumentation, zum Beispiel *Welche Drucker haben wir, wo stehen sie und welche Modelle sind es?*
Er speichert einen Filter (welche Objekte) und eine Liste von Spalten (welche Attribute), sodass Sie dieselbe Frage jederzeit erneut stellen können.
Dieser Anwendungsfall baut einen solchen Report Schritt für Schritt mit den Musterdaten eines Stadtwerks auf.
Die Referenz für alle Felder finden Sie unter [Report Manager](../reporting.md) und [Report Manager – Überblick](../reporting/report-manager.md).

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von 4.0.0-rc.5 (`js/src/modules/Reports`, Routen `ReportBundle/config/routes/spa.yaml` und `v2.yaml`, Übersetzungen `modules.reports.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4). Der Report wurde im Editor aufgebaut, aber nicht gespeichert: Die Doku-Instanz darf nicht verändert werden (keine schreibende Anfrage aufgezeichnet). -->

## Voraussetzungen

- Das Recht **Berichte verwalten** (**Einstellungen > Benutzerverwaltung > Rechte > Berichte**).
    Ohne dieses Recht stehen der Report Manager sowie das Anlegen und Bearbeiten von Reports nicht zur Verfügung.
- Zum Anlegen eines Reports brauchen Sie außerdem eine Lizenz, die Reports enthält.
- Der Report zeigt die Objekte, die zum Filter passen.
    Achten Sie darauf, dass die Objekte und Attribute, die Sie auswerten möchten, dokumentiert sind – hier die Kategorien **Standort** und **Modell** der Drucker.

<!-- REVIEW (`cpm358`, 2026-12-10): Die Lizenzvoraussetzung stammt aus `_license: 'i-doit:reports'` an der Route report.create (ReportBundle/config/routes/v2.yaml). Welche Lizenzeditionen das enthalten, ist hier nicht dokumentiert; bitte Formulierung bestätigen. -->

## Report Manager öffnen

1. Klicken Sie in der oberen Navigation auf **Berichte > Berichtsmanager**.
    Die Seite listet alle gespeicherten Reports mit **Titel**, **Beschreibung**, **Erstellt von**, **Erstellungsdatum**, **Zuletzt geändert von** und **Letztes Änderungsdatum**.
2. Klicken Sie auf **Hinzufügen**.
    Die Seite **Bericht erstellen** öffnet sich.

## Schritt 1: Titel und Beschreibung

Geben Sie einen **Titel** ein, zum Beispiel `Printers by location`.
Der Titel ist Pflicht.
**Beschreibung** ist optional und wird später in den Details des Reports angezeigt.

## Schritt 2: Welche Objekte? (Filter)

Der Abschnitt **Welche Objekte sollen in Ihren Bericht aufgenommen werden?** legt fest, welche Objekte erscheinen.
Solange kein Filter gesetzt ist, weist **Keine Filter ausgewählt** darauf hin, dass alle Objekte angezeigt werden.

1. Klicken Sie in der leeren Filterzeile auf **Attribut hinzufügen** und tippen Sie den Namen des Attributs, zum Beispiel `Class`.
    Die Liste zeigt jedes Attribut mit seiner Kategorie in Klammern, zum Beispiel **Klasse (Allgemein)**.
2. Wählen Sie **Klasse (Allgemein)**.
    Der Operator **in list** ist vorausgewählt.
3. Wählen Sie unter **Werte auswählen...** den Wert **Drucker**.

[![Der Abschnitt What objects should be included in your report? mit der Filterzeile And, Class (General), in list, Printer und einer leeren zweiten Filterzeile](../../img/screenshots/user/usecases/reports/report-create-with-filter.png)](../../img/screenshots/user/usecases/reports/report-create-with-filter.png)

Um das Ergebnis weiter einzugrenzen, füllen Sie die nächste Zeile aus.
Jede Zeile beginnt mit **Und** oder **Oder** und hat ein Attribut, einen Operator und einen Wert.
**Schnellfilter** über den Zeilen durchsucht die verfügbaren Filterattribute nach Namen.
Das Papierkorbsymbol am Zeilenende entfernt den Filter.
Die Operatoren hängen vom Typ des Attributs ab (Text, Datum, Auswahlliste), siehe [Report Manager](../reporting.md#operatoren).

## Schritt 3: Welche Spalten? (Attribute)

Der Abschnitt **Welche Attribute sollen in Ihrem Bericht angezeigt werden?** legt die Spalten fest.
**Allgemein → Name** ist immer am Anfang enthalten.

1. Klicken Sie auf **Attribut hinzufügen**.
    Der Dialog **Attribute hinzufügen** öffnet sich.
2. Wählen Sie links eine Kategorie oder tippen Sie in **Nach Attributen suchen**.
3. Haken Sie die Attribute an, in diesem Beispiel **Standort** in der Kategorie **Standort** sowie **Hersteller** und **Modell** in der Kategorie **Modell**.
    **Ausgewählte Attribute** links zeigt, was Sie bisher angehakt haben.
4. Klicken Sie im Dialog auf **Speichern**.
    Damit werden nur die Spalten in den Editor übernommen; der Report selbst ist noch nicht gespeichert.

[![Der Dialog Add attributes mit dem Suchfeld, dem Eintrag Selected attributes (4) und der Kategorieliste links sowie rechts den gewählten Attributen General: Name, Location: Location und Model: Vendor und Model](../../img/screenshots/user/usecases/reports/report-add-attributes.png)](../../img/screenshots/user/usecases/reports/report-add-attributes.png)

Wenn Sie auf eine Spalte zeigen, erscheinen zwei Buttons:

- Der Minus-Button (**Entfernen**) entfernt die Spalte.
- Der Plus-Button (**Hinzufügen**) erscheint bei Attributen, die auf ein anderes Objekt verweisen, etwa **Standort → Standort**.
    Er fügt Attribute des verknüpften Objekts hinzu, zum Beispiel den Standort des Raums, in dem der Drucker steht.
    So bauen Sie eine Kette über mehrere Objekte auf.

[![Die Spalte Location → Location mit den Buttons Remove und Add](../../img/screenshots/user/usecases/reports/report-add-related-attributes.png)](../../img/screenshots/user/usecases/reports/report-add-related-attributes.png)

## Schritt 4: Vorschau prüfen

Der Abschnitt **Vorschau** zeigt die ersten Zeilen des Ergebnisses mit Ihren Spalten (**Überprüfen Sie, ob Ihr Bericht Ihren Anforderungen entspricht.**).
Prüfen Sie damit vor dem Speichern, ob Filter und Spalten stimmen.
Die Vorschau zeigt nur wenige Zeilen; das vollständige Ergebnis steht nach dem Speichern zur Verfügung.

[![Die Vorschau mit den Spalten General → Name, Location → Location, Model → Vendor und Model → Model und drei Druckern aus den Musterdaten](../../img/screenshots/user/usecases/reports/report-preview.png)](../../img/screenshots/user/usecases/reports/report-preview.png)

## Schritt 5: Speichern und ausführen

1. Klicken Sie oben auf der Seite auf **Speichern**.
    **Abbrechen** verwirft den Report.
2. Öffnen Sie den Report im Report Manager aus der Liste.
    Die Report-Seite zeigt die Details (Beschreibung, Ersteller, Daten) und die Ergebnistabelle mit allen passenden Objekten.
3. Mit **Bearbeiten** ändern Sie den Report, mit **Teilen** exportieren Sie das Ergebnis, zum Beispiel mit **Als CSV exportieren**.

[![Ein gespeicherter Report mit den Details und der Ergebnistabelle](../../img/screenshots/user/usecases/reports/report-view.png)](../../img/screenshots/user/usecases/reports/report-view.png)

<!-- REVIEW (`cpm358`, 2026-12-10): report-view.png zeigt die Version vor 4.0 (Oktober 2025, Beispiel „Contracts ending 2025“); zum Neuaufnehmen braucht es einen gespeicherten Report, was auf der nur lesend genutzten Doku-Instanz nicht möglich ist. Einträge des Share-Menüs aus den Übersetzungen des DataExportBundle (data-export.share.csv.*), auf der Instanz nicht geöffnet. -->

## Weitere Beispiele mit den Musterdaten

| Frage | Filter | Spalten |
|---|---|---|
| Welcher Client gehört wem? | **Klasse (Allgemein)** in list **Client** | **Kontakte → Name**, **Modell → Modell** |
| Was steht in einem Gebäude? | **Standort (Standort)** mit dem Gebäude oder der Etage | **Allgemein → Klasse**, **Standort → Standort** |
| Bei welchen Geräten läuft die Garantie aus? | **Klasse (Allgemein)** in list mit den Geräteklassen, dazu ein Datumsfilter auf das Garantieende | Attribute aus **Garantie**, **Modell → Hersteller** |

<!-- REVIEW (`cpm358`, 2026-12-10): Die drei zusätzlichen Beispiele wurden nicht auf der Instanz aufgebaut; die Attributnamen stammen aus dem Attributdialog des Report-Editors (Kategorien Contacts, Location, Model, Warranty). Operatoren für Standort- und Datumsfilter nicht geprüft. -->

## Weiterführende Informationen

- [Report Manager](../reporting.md)
- [Report Manager – Überblick](../reporting/report-manager.md)
- [Rechte und Berechtigungen](../../admin/rights-and-permissions.md)
