# Suche speichern

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 vervollständigt aus dem Code von 4.0.0-rc.5 (`js/src/modules/Views`, `js/src/modules/ObjectsView/containers/SearchSuggestions/components/SavedFilters`, `src/Bundles/PresetBundle/config/routes/v2.yaml`, `modules.views.*` und `searchBar.savedFilters.*` in `l10n/static/messages.en.json`). Der Dialog „Save search“ wurde auf der Doku-Instanz geprüft (4.0.0-rc.4, 10.12.2026). Die Instanz enthält keine gespeicherte Suche, und es darf keine angelegt werden; die Abschnitte „Gespeicherte Suche anwenden“ und „Gespeicherte Suchen verwalten“ sind deshalb nur aus dem Code geschrieben. -->

Eine **gespeicherte Suche** hält einen Suchbegriff, die aktiven Filter und ein Spalten-[Preset](preset-configuration.md) unter einem Namen fest.
Später wenden Sie die ganze Kombination über das Suchfeld des Finders erneut an.
Gespeicherte Suchen sind persönlich: Andere Benutzer sehen sie nicht.

## Rechte

Es ist kein Recht erforderlich.
Jeder Benutzer kann seine eigenen gespeicherten Suchen anlegen, anwenden, ändern und löschen; die API-Routen für gespeicherte Suchen (`/api/v2/filter`) prüfen kein Recht.

## Aktuelle Suche speichern

1. Öffnen Sie den [Finder](finder.md).
2. Geben Sie einen Begriff in das Suchfeld _Was suchen Sie?_ ein und drücken Sie **Enter**, oder legen Sie mit **Filter** Filter fest, oder beides.
    Sobald ein Begriff oder ein Filter aktiv ist, zeigt das Suchfeld den Button **Speichern**.
3. Klicken Sie auf **Speichern**.
    Der Dialog **Suche speichern** öffnet sich.

    ![Der Dialog „Save search“ mit den Feldern „Name“ (Pflichtfeld, Platzhalter „Type a name“) und „Preset for“ (Pflichtfeld, leeres Dropdown), darunter die schreibgeschützten Werte „Term: Switch“ und „Filters: -“ und die Buttons „Save & apply“ und „Cancel“.](../../img/user/finder/save-search.png)

4. Füllen Sie die Felder aus und klicken Sie auf **Speichern & Anwenden**.

| Feld | Pflicht | Hinweise |
|---|---|---|
| **Name** | ja | Freitext, Platzhalter _Name eingeben_ |
| **Voreinstellung für** | ja | Das Spalten-Preset, das zusammen mit der Suche angewendet wird. Die Liste enthält die gespeicherten Presets. |
| **Suchbegriff** | – | Schreibgeschützt: der aktuelle Suchbegriff |
| **Filters** | – | Schreibgeschützt: die aktiven Filter, oder `-`, wenn keine aktiv sind |

i-doit up bestätigt mit _Filter {name} wurde gespeichert._ und wendet die Suche an.
**Abbrechen** oder das **×** schließt den Dialog, ohne zu speichern.

Wenn Sie die Spalten der Tabelle geändert, aber nicht als Preset gespeichert haben, werden die geänderten Spalten unter **Voreinstellung für** nicht angeboten.
Der Dialog zeigt dann den Hinweis _Können Sie Ihre aktuelle Voreinstellung nicht finden? Wenn Sie die Spalten in der Tabelle geändert haben, müssen Sie sie speichern, bevor Sie sie als Voreinstellung auswählen können._
Speichern Sie die Spalten zuerst mit **Speichern unter** in [Configure preset](preset-configuration.md#preset-konfigurieren).

<!-- REVIEW (`cpm358`, 2026-12-10): Auf der Doku-Instanz war das Feld „Preset for“ beim Öffnen des Dialogs leer, obwohl das Preset „Class default“ aktiv war. Ob das aktive Preset vorausgewählt sein sollte, ist offen (Befund für die Entwicklung). -->

## Gespeicherte Suche anwenden

1. Klicken Sie in das Suchfeld des Finders.
2. Das Dropdown zeigt den Abschnitt **Meine gespeicherten Suchen** mit bis zu drei gespeicherten Suchen.
    Jeder Eintrag zeigt den Namen und die Anzahl der passenden Objekte.
3. Klicken Sie auf eine gespeicherte Suche.

Der Finder wendet den Begriff und die Filter der gespeicherten Suche an.

<!-- REVIEW (`cpm358`, 2026-12-10): Im Code von 4.0.0-rc.5 übergibt das Anwenden einer gespeicherten Suche aus dem Suchfeld oder aus dem Dialog „My saved searches“ nur die Filter und den Begriff (`SavedFilters.tsx`: `applySearch(filter.criteria, filter.term)`, `SavedFilterView.tsx`); das gespeicherte Preset („Preset for“) wird nicht angewendet. Auf der Instanz nicht geprüft. Ob das so gewollt ist, ist offen (Befund für die Entwicklung). -->
Der Abschnitt **Meine gespeicherten Suchen** erscheint nur, wenn Sie mindestens eine gespeicherte Suche haben.

## Gespeicherte Suchen verwalten

1. Klicken Sie in das Suchfeld des Finders.
2. Klicken Sie im Abschnitt **Meine gespeicherten Suchen** auf das Zahnrad-Symbol.
    Der Dialog **Meine gespeicherten Suchen** öffnet sich, links mit einer Liste aller Ihrer gespeicherten Suchen.
3. Klicken Sie in der Liste auf eine gespeicherte Suche.
    Rechts sehen Sie **Name**, **Voreinstellung**, den Begriff und die Filter.

| Aufgabe | So geht's |
|---|---|
| Umbenennen | Ändern Sie **Name** und bestätigen Sie das Feld. i-doit up bestätigt mit _Ansicht {name} wurde gespeichert._ |
| Preset ändern | Wählen Sie unter **Voreinstellung** ein anderes Preset und bestätigen Sie das Feld. |
| Anwenden | Klicken Sie auf **Speichern & Anwenden**. |
| Löschen | Klicken Sie neben dem Eintrag in der Liste auf das Papierkorb-Symbol und bestätigen Sie mit dem Häkchen-Symbol (das Kreuz-Symbol bricht ab). i-doit up bestätigt mit _Filter {name} wurde gelöscht._ |

**Schließen** schließt den Dialog.
Begriff und Filter einer gespeicherten Suche lassen sich in diesem Dialog nicht ändern.
Wenden Sie die Suche dazu an, ändern Sie sie und speichern Sie sie unter einem neuen Namen.

## Siehe auch

- [Preset-Konfiguration](preset-configuration.md)
- [Suche, Filter und Berichte](search-filters-and-reports.md)
- [Finder filtern](set-filter.md)
