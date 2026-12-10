# Suche, Filter und Berichte

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von 4.0.0-rc.5 (`js/src/modules/ObjectsView/containers/SearchSuggestions`, `searchBar.*` und `modules.objects-view.filter.*` in `l10n/static/messages.en.json`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026). -->

Der Finder bietet drei Wege, die angezeigten Objekte einzugrenzen, vom schnellsten bis zum am besten wiederverwendbaren: die Suche, Filter sowie gespeicherte Suchen oder Berichte.
Diese Seite erklärt das Suchfeld und wann Sie welches Werkzeug verwenden.

## Suche

Das Suchfeld _Was suchen Sie?_ oben im Finder nimmt Freitext an.

### Vorschläge während der Eingabe

Klicken Sie in das Suchfeld.
Bevor Sie tippen, zeigt das Dropdown **Letzte Suchanfragen** (Begriff und Anzahl der Ergebnisse, **Leeren** leert die Liste) und **Zuletzt angesehen**, die zuletzt angesehenen Objekte.
Wenn Sie gespeicherte Suchen haben, erscheint außerdem der Abschnitt **Meine gespeicherten Suchen**, siehe [Suche speichern](saved-views.md).

Ab drei Zeichen zeigt das Dropdown Vorschläge:

![Das Suchfeld des Finders mit dem Begriff „SRV“. Das Dropdown zeigt den Button „Filters“, die Reiter „All objects 4“, „Operating system 1“, „Person 1“, „Room 1“ und „Server 1“ sowie vier Treffer. Jeder Treffer zeigt links Objektname und Klasse und rechts den passenden Wert mit seinem Attribut, zum Beispiel „SRV-RZ01-U01“ in „Name“ und in „Contacts (linked objects) > Name“. Der erste Treffer hat den Button „11 matches“. Im Suchfeld die Symbole zum Leeren, „Save“ und der rote Such-Button.](../../img/user/finder/search-suggestions.png)

- Je Klasse ein Reiter mit der Anzahl der passenden Objekte; **Alle Objekte** fasst sie zusammen.
- Für jedes Objekt der passende Wert und das Attribut, in dem er gefunden wurde.
    Die Suche findet Objekte auch über verknüpfte Objekte, zum Beispiel eine Person, deren Kontaktzuweisung auf den Server _SRV-RZ01-U01_ zeigt (Attribut _Kontakte (verknüpfte Objekte) > Name_).
- **N Treffer** listet alle Treffer eines Objekts; ein Klick auf einen Treffer öffnet das Objekt beim Kategorieeintrag, der ihn enthält.
- **Mehr anzeigen** und **Alle anzeigen** erweitern die Liste.
- Ein Klick auf einen Vorschlag öffnet das Objekt.

Bei weniger als drei Zeichen zeigt das Dropdown _Geben Sie mindestens 3 Zeichen ein, um Vorschläge anzuzeigen_.

### Die Tabelle mit dem Suchbegriff filtern

Drücken Sie **Enter** oder klicken Sie auf den roten Such-Button.
Die Tabelle und die Klassenliste zeigen nur noch die passenden Objekte, und die Klassenliste zeigt die Anzahl der Treffer je Klasse.
Der Suchbegriff wird Teil der Adresse (`/finder?f[]=basic.search.text:~:<term>`), sodass Sie das Ergebnis als Lesezeichen speichern oder teilen können.

Um den Begriff zu entfernen, klicken Sie auf das **×** im Suchfeld.
Der Button **Speichern** im Suchfeld speichert die Suche, siehe [Suche speichern](saved-views.md).

## Filter

Der Button **Filter** rechts neben dem Suchfeld öffnet den Dialog **Filter setzen**, siehe [Finder filtern](set-filter.md).
Ein Filter ist eine Regel auf einem Attribut, zum Beispiel _Vendor is in list "Cisco"_.
Filter lassen sich mit dem Suchbegriff und untereinander kombinieren.
Wie der Suchbegriff sind aktive Filter Teil der Adresse und gelten nur für die aktuelle Ansicht, bis Sie sie speichern.

## Gespeicherte Suchen und Berichte

Um eine Suche später wiederzuverwenden, speichern Sie sie:

- Eine **gespeicherte Suche** hält den Suchbegriff, die Filter und ein Spalten-Preset unter einem Namen fest.
    Sie ist persönlich: Nur Sie sehen sie, im Dropdown des Suchfelds.
    Siehe [Suche speichern](saved-views.md).
- Ein **Bericht** ist eine gespeicherte Zusammenstellung aus Bedingungen und Spalten im [Berichtsmanager](../reporting/report-manager.md).
    Berichte werden bei jedem Öffnen neu ausgewertet, zeigen also immer die aktuellen Daten.
    Sie lassen sich als CSV-Datei exportieren.

<!-- REVIEW (`cpm358`, 2026-12-10): Ob Berichte für alle Benutzer mit dem Recht „Manage reports“ sichtbar sind oder nur für ihren Ersteller, ist nicht geprüft; die Instanz enthält keinen Bericht, und es darf keiner angelegt werden. Die Liste hat die Spalten „Created by“ und „Last modified by“, was auf gemeinsam genutzte Berichte hindeutet. -->

## Das richtige Werkzeug wählen

| Wenn Sie … möchten | Verwenden Sie |
|---|---|
| ein Objekt schnell finden | die Vorschläge des Suchfelds |
| die Tabelle für die aktuelle Aufgabe eingrenzen | das Suchfeld mit **Enter** |
| nach Attributwerten eingrenzen, zum Beispiel Hersteller oder Lebenszyklusphase | den Dialog [Filter](set-filter.md) |
| dieselbe Suche später selbst wiederholen | eine [gespeicherte Suche](saved-views.md) |
| Bedingungen mit _Und_ und _Oder_ verknüpfen, Spalten frei wählen oder das Ergebnis exportieren | einen [Bericht](../reporting/report-manager.md) |

## Siehe auch

- [Finder filtern](set-filter.md)
- [Suche speichern](saved-views.md)
- [Berichtsmanager](../reporting/report-manager.md)
- [Preset-Konfiguration](preset-configuration.md)
