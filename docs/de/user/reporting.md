---
title: Report Manager
description: Berichte über Objekte
lang: de
---

# Report Manager

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 korrigiert aus dem Code von 4.0.0-rc.5 (`js/src/modules/Reports`, `js/src/filters/*.js`, `js/src/filters/Criteria/constants.js`, `modules.reports.*` in `l10n/static/messages.en.json`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026; die Seite „Create Report“ und ihre Dialoge wurden geöffnet und abgebrochen, es wurde kein Bericht gespeichert). -->

Ein Bericht stellt Dokumentationsdaten gezielt gefiltert zusammen.
Er ähnelt der [Suche und den Filtern des Finders](finder/search-filters-and-reports.md), bietet aber mehr Operatoren, verknüpft Bedingungen mit _Und_ und _Oder_, lässt Sie die Spalten frei wählen und wird gespeichert, sodass Sie ihn jederzeit erneut ausführen können.
Berichte werden beim Öffnen erzeugt und zeigen deshalb immer die aktuellen Daten.

Sie erstellen einen Bericht in zwei Schritten: Zuerst filtern Sie, welche Objekte enthalten sind, dann legen Sie fest, welche Attribute in den Spalten angezeigt werden.
Wie Sie Berichte erstellen, ausführen, teilen und löschen, beschreibt [Report Manager](reporting/report-manager.md).

!!! tip "Ein Anwendungsbeispiel finden Sie [hier](usecases/reports.md)."

![Die Seite „Create Report“ mit den Buttons „Save“ und „Cancel“, den Feldern „Title“ (Pflichtfeld) und „Description“, dem Abschnitt „What objects should be included in your report?“ mit dem Hinweis „No filters selected“, dem Feld „Quick filter“, einer Bedingungszeile mit „And“, „Add attribute“ und „Select operator“, dem Button „Add filter“ und dem Abschnitt „What attributes should be shown in your report?“ mit der Spalte „General -> Name“ und dem Button „Add attribute“.](../img/user/reporting/create-report.png)

## Objekte: Filter

Der Abschnitt **Welche Objekte sollen in Ihren Bericht aufgenommen werden?** legt fest, welche Objekte der Bericht enthält.
Ohne Filter besagt der Hinweis _Keine Filter ausgewählt_, dass alle verfügbaren Objekte im Bericht angezeigt werden.

Ein Filter besteht immer aus einem Attribut, einem Operator und einem Wert.

- **Filter hinzufügen** öffnet den Dialog **Filter hinzufügen**: Wählen Sie unter **Kategorie** eine Kategorie, dann ein Attribut, dann den **Operator** und den Wert, und klicken Sie auf **Speichern**.
    Das Suchfeld **Nach Attributen suchen** findet Attribute nach Namen.
- **Schnellfilter** (_Geben Sie ein, um nach verfügbaren Filtern zu suchen_) fügt einen Filter hinzu, wenn Sie den Namen des Attributs eintippen.
- In der Bedingungszeile verknüpft das erste Feld den Filter mit den vorherigen: **Und** oder **Oder**.
- Filter lassen sich zu Bedingungsblöcken und Bedingungsgruppen zusammenfassen (**Block hinzufügen**, **Gruppe hinzufügen**, beschriftet mit _1. Bedingungsblock_, _1. Bedingungsgruppe_ und so weiter), um Ausdrücke wie _(A und B) oder C_ zu bilden.

![Der Dialog „Add filter“ mit dem Suchfeld „Search for attributes“. Links die Liste „Category“ mit der ausgewählten Kategorie „Model“, in der Mitte ihre Attribute mit „Vendor“ ausgewählt, rechts „Model -> Vendor“ mit dem geöffneten Dropdown „Operator“ und den Optionen is, like, is not, in list und not in list. Unten die Buttons „Save“ (deaktiviert) und „Cancel“.](../img/user/reporting/add-filter.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Blöcke und Gruppen wurden auf der Instanz nicht angelegt (Beschriftungen aus `modules.reports.folder.report.create.conditions.edit.*`); wie man sie in der Oberfläche genau anlegt, ist mit einem Testbericht zu prüfen. -->

### Operatoren

Die Operatoren hängen vom Typ des Attributs ab:

| Attributtyp | Operatoren |
|---|---|
| Text, Textfeld | `is`, `like`, `is not`, `not like` |
| Dialog-Listen, Ja/Nein-Felder, Objektverknüpfungen | `is`, `like`, `is not`, `in list`, `not in list` |
| Zahlen | `is`, `is not`, `less than`, `greater than`, `less than or equal`, `greater than or equal`, `in range` |
| Datum und Uhrzeit | `is`, `is not`, `earlier than`, `later than`, `not later than`, `not earlier than`, `in range` |
| Kontrollkästchen | `is`, `is not` |

| Operator | Beschreibung |
|---|---|
| `is` | Trifft genau auf den angegebenen Wert zu; Groß- und Kleinschreibung wird nicht beachtet |
| `is not` | Trifft zu, wenn der Wert nicht genau dem angegebenen Wert entspricht; Groß- und Kleinschreibung wird nicht beachtet |
| `in list` | Trifft auf einen der ausgewählten Werte zu |
| `not in list` | Trifft auf keinen der ausgewählten Werte zu |
| `like` | Trifft zu, wenn der Wert den Text enthält, zum Beispiel trifft `cd` auf `abcdefg` zu |
| `not like` | Trifft zu, wenn der Wert den Text nicht enthält |
| `less than`, `greater than`, `less than or equal`, `greater than or equal` | Vergleicht Zahlen |
| `earlier than`, `later than` | Trifft zu, wenn der Zeitpunkt vor oder nach dem angegebenen Wert liegt |
| `not earlier than`, `not later than` | Trifft zu, wenn der Zeitpunkt am oder nach dem angegebenen Wert liegt, beziehungsweise am oder vor dem angegebenen Wert |
| `in range` | Trifft zu, wenn der Wert zwischen einem Start- und einem Endwert liegt. Der Endwert muss höher sein als der Startwert (_Der Wert muss höher sein als der Wert des Bereichsstarts._) |

## Spalten

Der Abschnitt **Welche Attribute sollen in Ihrem Bericht angezeigt werden?** legt die Spalten der Ergebnistabelle fest.
Ein neuer Bericht beginnt mit der Spalte **Allgemein -> Name**; ein Bericht benötigt mindestens ein Attribut (_Fügen Sie mindestens ein Attribut hinzu, um einen Bericht zu erstellen._).

Klicken Sie auf **Attribut hinzufügen**, um den Dialog **Attribute hinzufügen** zu öffnen:

![Der Dialog „Add attributes“ mit dem Suchfeld „Search for attributes“. Links „Selected attributes 1“ und die Liste „Category“ mit „All attributes 322“, Access, Accounting, Address and contact und weiteren. Rechts „All attributes“ mit „Select all attributes (322)“, „Select all attributes of Access (8)“ und Kontrollkästchen für die Attribute Title, URL, Username und weitere. Unten die Buttons „Save“ und „Cancel“.](../img/user/reporting/add-attributes.png)

- Aktivieren Sie die Attribute, oder eine ganze Kategorie mit **Alle Attribute von {category} auswählen (n)**.
- **Ausgewählte Attribute** listet auf, was Sie bisher ausgewählt haben.
- **Speichern** fügt die Spalten hinzu; **Abbrechen** verwirft die Auswahl.

Bei Attributen, die auf andere Objekte verweisen, können Sie Attribute der verknüpften Objekte hinzufügen und so eine Kette verknüpfter Informationen bilden.
Verknüpfte Attribute werden festgelegt, nachdem der Bericht gespeichert wurde (_Verknüpfte Attribute nach dem Speichern festlegen._).

!!! info "Beispiel"
    Sie möchten alle Firmenwagen und die Adressen ihrer Besitzer in einem Bericht auflisten.
    Sie wählen die Attribute `Vendor` und `Model` der Kategorie `Model`.
    Um die Adressen der Besitzer zu erhalten, wählen Sie das Attribut `Name` der Kategorie `Contact` und fügen dann die Attribute `Street address`, `City` und `Postcode` der Kategorie `Address and contact` des verknüpften Kontakts hinzu.

<!-- REVIEW (`cpm358`, 2026-12-10): Die Kette verknüpfter Attribute (früher der Button `+` am Ende der Zeile) wurde auf der Instanz nicht geprüft, weil sie nur in einem gespeicherten Bericht verfügbar ist. -->

Der Abschnitt **Vorschau** zeigt das Ergebnis, während Sie den Bericht erstellen (_Überprüfen Sie, ob Ihr Bericht Ihren Anforderungen entspricht._).

## Ergebnis

Wenn Sie einen Bericht öffnen, zeigt i-doit up eine Tabelle mit den ausgewählten Attributen als Spalten.
Jede Zeile ist ein Objekt, das den Filtern entspricht.
Siehe [Bericht ausführen](reporting/report-manager.md#bericht-ausführen).

## Weiterführende Informationen

- [Report Manager](reporting/report-manager.md)
- [Suche, Filter und Berichte](finder/search-filters-and-reports.md)
- [Anwendungsbeispiel: Berichte](usecases/reports.md)
