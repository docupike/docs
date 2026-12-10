# Finder filtern

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 korrigiert aus dem Code von 4.0.0-rc.5 (`js/src/modules/Filtering`, `js/src/filters/*.js`, `modules.filter.*` in `l10n/static/messages.en.json`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026). -->

Der Button **Filter** oben rechts im Finder öffnet den Dialog **Filter setzen**.
Damit grenzen Sie die Tabelle nach dem Wert eines beliebigen Attributs ein, zum Beispiel auf alle Objekte eines Herstellers oder alle Objekte in einer Lebenszyklusphase.
Filter lassen sich zusammen mit einem Suchbegriff und einem Spalten-Preset speichern, siehe [Suche speichern](saved-views.md).

## Dialog öffnen

Klicken Sie rechts neben dem Suchfeld auf **Filter**.
Der Dialog **Filter setzen** öffnet sich.

![Der Dialog „Set filter“ mit drei Spalten. Links die Liste der Kategorien, zum Beispiel „Installed software“, „IP addresses“, „License batches“, „Location“, „Memory“ und die ausgewählte Kategorie „Model“. In der Mitte die Attribute von Model: Vendor (ausgewählt), Model, Product ID, Serial number, Service tag, Firmware, Portable und Keyboard layout. Rechts die Beschriftung „Vendor is in list“ mit dem Feld „Select values...“. Oben rechts ein Suchfeld und das Schließen-Symbol, unten rechts die Buttons „Show results“ (deaktiviert) und „Cancel“.](../../img/user/finder/set-filter.png)

## Layout

| Bereich | Inhalt |
|---|---|
| **Kopfzeile** | Titel **Filter setzen**, Suchfeld **Search**, Schließen-Symbol |
| **Linke Spalte** | Alle Kategorien der Instanz, alphabetisch. Ein Klick auf eine Kategorie zeigt ihre Attribute. |
| **Mittlere Spalte** | Die Attribute der ausgewählten Kategorie. Ein Klick auf ein Attribut legt seinen Wert fest. |
| **Rechte Spalte** | Die Beschriftung _{Attribute} {operator}_, zum Beispiel _Vendor is in list_, und die Eingabe für den Wert |
| **Fußzeile** | **Ergebnisse anzeigen** und **Abbrechen** |

Das Suchfeld in der Kopfzeile filtert die Kategorien und Attribute nach Namen.
So finden Sie ein Attribut, ohne zu scrollen.

## Operatoren und Werte

Im Dialog können Sie den Operator nicht wählen.
Jeder Attributtyp hat einen festen Operator:

| Attributtyp | Beschriftung im Dialog | Eingabe |
|---|---|---|
| Text, Textbereich | _is like_ | Freitext, Platzhalter _Wert eingeben_. Der Wert passt auch als Teil des Textes. |
| Dialog-Listen, Ja/Nein-Felder, Objektverknüpfungen | _is in list_ | Mehrfachauswahl, Platzhalter _Werte auswählen..._ |
| Zahlen, Datumsangaben, Uhrzeiten | _is in range_ | Zwei Felder **From** und **To**. Beide sind Pflicht. |
| Checkboxen | _is_ | Angehakt oder nicht angehakt |

Für andere Operatoren, zum Beispiel _is not_, _not like_ oder _earlier than_, verwenden Sie einen [Bericht](../reporting/report-manager.md).

## Filter festlegen

1. Klicken Sie auf **Filter**.
2. Klicken Sie in der linken Spalte auf die Kategorie, zum Beispiel **Modell**.
3. Klicken Sie in der mittleren Spalte auf das Attribut, zum Beispiel **Hersteller**.
4. Geben Sie den Wert in der rechten Spalte ein oder wählen Sie ihn aus.
5. Wiederholen Sie die Schritte 2 bis 4 für weitere Attribute.
6. Klicken Sie auf **Ergebnisse anzeigen**.

**Ergebnisse anzeigen** bleibt deaktiviert, bis mindestens ein Filter einen Wert hat und jeder Bereich beide Werte hat.
Der Dialog schließt sich, und die Tabelle und die Klassenliste zeigen nur noch die passenden Objekte.
Die Filter werden Teil der Adresse der Seite, sodass Sie das Ergebnis als Lesezeichen speichern können.

## Filter kombinieren

Jedes Attribut, das Sie ausfüllen, fügt einen Filter hinzu.
Die Tabelle zeigt die Objekte, die **allen** Filtern und dem Suchbegriff entsprechen (logisches UND).
Um einen Filter zu ändern oder zu entfernen, öffnen Sie den Dialog erneut, ändern oder leeren Sie den Wert und klicken Sie auf **Ergebnisse anzeigen**.
**Abbrechen** schließt den Dialog, ohne die Tabelle zu ändern.

## Filter zusammen mit der Suche speichern

Wenn ein Suchbegriff oder ein Filter aktiv ist, zeigt das Suchfeld den Button **Speichern**.
Damit speichern Sie die Filter zusammen mit dem Suchbegriff und einem Spalten-Preset als [gespeicherte Suche](saved-views.md).

## Siehe auch

- [Suche, Filter und Berichte](search-filters-and-reports.md)
- [Suche speichern](saved-views.md)
- [Berichtsmanager](../reporting/report-manager.md)
- [Preset-Konfiguration](preset-configuration.md)
