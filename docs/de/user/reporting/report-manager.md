# Report Manager

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von 4.0.0-rc.5 (`js/src/modules/Reports`, `src/Bundles/ReportBundle/config/routes/spa.yaml`, `src/Bundles/AdvancedSecurityBundle/config/default/rights.yaml`, `modules.reports.*` und `data-export.share.csv.*` in den Übersetzungsdateien) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die Instanz enthält keinen Bericht und es darf keiner angelegt werden, deshalb sind „Bericht ausführen“, „Teilen und exportieren“, „Bearbeiten“ und „Löschen“ nur aus dem Code geschrieben. -->

Der **Berichtsmanager** ist der Ort, an dem Sie Objektberichte speichern, durchsuchen und ausführen.
Ein Bericht speichert, welche Objekte enthalten sind (Filter) und was über sie angezeigt wird (Spalten), sodass Sie dieselbe Frage jederzeit erneut stellen können.
Wie Filter, Operatoren und Spalten funktionieren, beschreibt die [Übersicht über Berichte](../reporting.md).

Öffnen Sie ihn in der oberen Navigation über **Berichte > Berichtsmanager**, oder rufen Sie `/report` auf.
Wenn Sie die Seite zum ersten Mal öffnen, erklärt eine kurze Tour das Konzept in zwei Schritten (_Bericht erstellen_, _Bericht ausführen_).

## Rechte

Sie benötigen das Recht **Berichte verwalten** in den Rechten **Berichte** von i-doit up, siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).
Der Report Manager, die Seiten zum Erstellen und Bearbeiten von Berichten und die Berichts-API prüfen alle dieses Recht.

Die Anzahl der Berichte kann durch die Lizenz begrenzt sein (Metrik für Berichte).
Ist das Limit erreicht, ist **Hinzufügen** deaktiviert und sein Tooltip zeigt das Limit, siehe [Lizenzen](../../admin/licenses.md).

## Die Liste der Berichte

![Der Report Manager mit der Karte „Reports“, den Buttons „Add“ und „Delete“ (deaktiviert) und einer leeren Tabelle mit den Spalten Actions, Title, Description, Created by, Creation date, Last modified by und Last modified date.](../../img/user/reporting/report-manager.png)

Die Karte **Berichte** enthält eine Tabelle mit diesen Spalten:

| Spalte | Inhalt |
|---|---|
| (Kontrollkästchen) | Wählt Berichte für **Löschen** aus. Das Kontrollkästchen in der Kopfzeile wählt alle aus. |
| **Aktionen** | **Öffnen**, **Bearbeiten** und **Teilen** für den Bericht |
| **Titel** | Name des Berichts. Klicken Sie auf die Spaltenüberschrift, um zu sortieren. |
| **Beschreibung** | Beschreibung des Berichts |
| **Erstellt von**, **Erstellungsdatum** | Wer den Bericht wann erstellt hat |
| **Zuletzt geändert von**, **Letztes Änderungsdatum** | Wer den Bericht zuletzt wann geändert hat |

Über der Tabelle stehen **Hinzufügen** und **Löschen**; die Fußzeile zeigt die Anzahl der Berichte, zum Beispiel _0 Berichte_, oder die Auswahl, und die Seitennavigation.

## Bericht erstellen

1. Klicken Sie auf **Hinzufügen**.
    Die Seite **Bericht erstellen** öffnet sich.
2. Geben Sie einen **Titel** ein (Pflichtfeld, Platzhalter _Berichtsnamen eingeben_) und optional eine **Beschreibung**.
3. Fügen Sie unter **Welche Objekte sollen in Ihren Bericht aufgenommen werden?** Filter mit **Filter hinzufügen** oder **Schnellfilter** hinzu.
    Ohne Filter enthält der Bericht alle Objekte.
4. Fügen Sie unter **Welche Attribute sollen in Ihrem Bericht angezeigt werden?** die Spalten mit **Attribut hinzufügen** hinzu.
    Mindestens ein Attribut ist erforderlich.
5. Prüfen Sie das Ergebnis unter **Vorschau**.
6. Klicken Sie auf **Speichern**.

i-doit up bestätigt mit _Bericht erfolgreich erstellt_ und bietet **Anzeigen** an, um den Bericht zu öffnen.
**Abbrechen** oder der Pfeil zurück verlässt die Seite, ohne zu speichern.
Fehlen Pflichtfelder, zeigt i-doit up _Speichern fehlgeschlagen. Bericht konnte nicht gespeichert werden. Bitte überprüfen Sie die markierten Felder._

Details zu Filtern, Operatoren und Spalten: [Übersicht über Berichte](../reporting.md).

## Bericht ausführen

Klicken Sie auf den Titel eines Berichts oder in der Spalte **Aktionen** auf **Öffnen**.
Die Seite des Berichts zeigt:

- eine Werkzeugleiste mit dem Pfeil zurück, dem Titel, einem Papierkorb-Symbol, **Bearbeiten** und **Teilen**,
- links die **Details** des Berichts (Titel, Beschreibung, Ersteller, Datumsangaben),
- rechts die Tabelle **Ergebnisse** mit einer Zeile je Objekt und einer Spalte je ausgewähltem Attribut.

Der Bericht wird beim Öffnen ausgewertet und zeigt deshalb immer die aktuellen Daten.

## Teilen und exportieren

**Teilen** (im Bericht oder in der Spalte **Aktionen**) bietet:

| Eintrag | Wirkung |
|---|---|
| **Link kopieren** | Kopiert die Adresse des Berichts in die Zwischenablage (_Link in die Zwischenablage kopiert_). Benutzer mit dem Recht **Berichte verwalten** können ihn öffnen. |
| **Als CSV exportieren** | Erstellt eine CSV-Datei des Ergebnisses. i-doit up zeigt _CSV wird für den Download vorbereitet_ und danach _Datei steht zum Download bereit_ mit dem Button **Herunterladen**. |

## Bericht bearbeiten

Klicken Sie im Bericht oder in der Spalte **Aktionen** auf **Bearbeiten**.
Die Seite **Bericht bearbeiten** hat dieselben Abschnitte wie **Bericht erstellen**.
Klicken Sie auf **Speichern**; i-doit up bestätigt mit _Bericht erfolgreich aktualisiert_.

## Berichte löschen

1. Aktivieren Sie die Berichte in der Liste, oder öffnen Sie einen Bericht.
2. Klicken Sie über der Tabelle auf **Löschen**, oder im Bericht auf das Papierkorb-Symbol.
3. Bestätigen Sie den Dialog **Bericht löschen** (_Möchten Sie {title} wirklich löschen?_, oder bei mehreren _Möchten Sie n Berichte wirklich löschen?_).

Das Löschen eines Berichts löscht keine Objekte.

## Weiterführende Informationen

- [Übersicht über Berichte](../reporting.md)
- [Suche, Filter und Berichte](../finder/search-filters-and-reports.md)
- [Suche speichern](../finder/saved-views.md)
- [Anwendungsbeispiel: Berichte](../usecases/reports.md)
