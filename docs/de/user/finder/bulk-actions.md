# Massenaktionen

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 korrigiert aus dem Code von 4.0.0-rc.5 (`js/src/modules/Finder/containers/Actions/Actions.js`, `js/src/shared/modules/Ranking`, `modules.finder.*` und `modules.ranking.*` in `l10n/static/messages.en.json`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026; Menüs und Dialoge geöffnet und abgebrochen, nichts ausgeführt). -->

Der Button **Bearbeiten** über der Finder-Tabelle und der Pfeil daneben sind der Einstieg für Aktionen auf die ausgewählten Objekte: bearbeiten, duplizieren, die Klasse ändern und den Status ändern (archivieren, löschen, wiederherstellen).
Beide sind deaktiviert, bis mindestens eine Zeile ausgewählt ist.

## Objekte auswählen

1. Suchen oder filtern Sie, sodass nur die benötigten Zeilen angezeigt werden (optional).
2. Aktivieren Sie die Kontrollkästchen der Zeilen, oder aktivieren Sie das Kontrollkästchen in der Spaltenüberschrift, um alle Zeilen der aktuellen Seite auszuwählen.
3. Die Fußzeile zeigt die Auswahl, zum Beispiel _3 von 256 ausgewählt_.

Die Auswahl bleibt erhalten, wenn Sie die Seite wechseln.
**Auswahl aufheben** hebt sie auf.
Solange Objekte ausgewählt sind, zeigt der Bereich **Widgets** rechts die Widgets der ausgewählten Objekte.

## Das Menü Edit

Klicken Sie auf **Bearbeiten**, um die ausgewählten Objekte direkt auf der Seite zur Mehrfachbearbeitung zu öffnen.
Klicken Sie auf den Pfeil neben **Bearbeiten**, um das Menü zu öffnen:

![Der Finder mit drei ausgewählten Personengruppen und dem geöffneten Menü des Pfeils neben „Edit“. Die Gruppe „Edit“ enthält „Edit (3)“, „Duplicate“ und „Change class (3)“, die Gruppe „Change state“ enthält „Restore (0)“, „Archive (3)“ und „Delete (3)“.](../../img/user/finder/bulk-edit-dropdown.png)

### Gruppe Edit

| Aktion | Wirkung |
|---|---|
| **Bearbeiten (n)** | Öffnet die ausgewählten Objekte auf der Seite zur Mehrfachbearbeitung. Alle Objekte müssen zur selben Klasse gehören. Siehe [Massenaktion-Dialoge](bulk-modals.md#seite-zur-mehrfachbearbeitung-edit-n). |
| **Duplizieren** | Öffnet den Dialog **Duplikat von {object}** für ein Objekt. Sind mehrere Objekte ausgewählt, zeigt i-doit up _Es kann nicht mehr als ein Objekt gleichzeitig dupliziert werden_. Siehe [Massenaktion-Dialoge](bulk-modals.md#duplicate). |
| **Klasse ändern (n)** | Öffnet den Dialog **Klasse ändern** für die ausgewählten Objekte. Siehe [Massenaktion-Dialoge](bulk-modals.md#klasse-ändern-change-class-n). |

### Gruppe Change state

| Aktion | Wirkung |
|---|---|
| **Wiederherstellen (n)** | Setzt archivierte oder gelöschte Objekte zurück in den Status _Aktiv_. |
| **Archivieren (n)** | Setzt die Objekte in den Status _Archiviert_. Der Inhalt archivierter Objekte lässt sich erst ändern, wenn sie wiederhergestellt sind. |
| **Löschen (n)** | Setzt die Objekte in den Status _Gelöscht_. Gelöschte Objekte lassen sich mit **Wiederherstellen** wiederherstellen. |

Die Zahl in Klammern zählt die ausgewählten Objekte, die noch nicht im Zielstatus sind.
Eine Aktion mit der Zahl 0 ist deaktiviert, zum Beispiel **Wiederherstellen (0)**, wenn alle ausgewählten Objekte aktiv sind.

Archivierte und gelöschte Objekte bleiben in der Datenbank.
Nach einer Statusänderung meldet die Benachrichtigung _Sehen Sie Ihre archiviert Einträge, indem Sie den Filter für das Attribut „Status“ setzen_ (oder _gelöscht_), und **Anzeigen** setzt diesen Filter für Sie.

<!-- REVIEW (`cpm358`, 2026-12-10): Der Code kennt einen Status „Delete forever“ (`modules.ranking.actions.purge`, Recht „Purge“ unter CMDB), aber das Finder-Menü bietet ihn in 4.0.0-rc.5 nicht an (`js/src/shared/modules/Ranking/consts/index.js`: purge auskommentiert). Ob und wo Objekte in 4.0 endgültig entfernt werden, ist hier nicht beschrieben; zu klären. -->

## Statusänderung bestätigen

**Archivieren**, **Löschen** und **Wiederherstellen** fragen nach einer Bestätigung:

![Der Dialog „Archive object?“ mit dem Text „You're about to change the state to archive. Are you sure you want to archive 3 objects?“, dem Kontrollkästchen „Don't show again“ und den Buttons „Yes, archive“ und „Cancel“.](../../img/user/finder/archive-confirm.png)

- Der Titel nennt die Aktion, zum Beispiel _Objekt Archivieren?_ oder _Objekt Löschen?_.
- Der Text nennt die Anzahl der Objekte, oder den Objektnamen, wenn Sie ein Objekt ausgewählt haben.
- **Ja, archivieren**, **Ja, löschen** oder **Ja, wiederherstellen** führt die Änderung aus; **Abbrechen** schließt den Dialog.
- **Nicht mehr anzeigen** überspringt die Bestätigung für Statusänderungen ab sofort.
    Das ist eine persönliche Einstellung (`ui.ask_ranking_confirmation`); mit ihr wird die Änderung ausgeführt, sobald Sie auf den Menüeintrag klicken.

Nach der Änderung zeigt i-doit up eine Benachrichtigung, zum Beispiel _3 Objekte wurden archiviert_, und aktualisiert die Tabelle.

## Rechte und Grenzen

- Für **Bearbeiten**, **Duplizieren** und **Klasse ändern** benötigen Sie das Recht, die Objekte zu bearbeiten, und für die Statusänderungen das Recht **Archivieren / Löschen / Wiederherstellen**, siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).
    Objekte ohne Berechtigung werden ausgelassen; i-doit up zeigt _Eingeschränkte Berechtigung_ oder einen Hinweis, dass die Berechtigung fehlt.
- Archivierte Objekte lassen sich nicht bearbeiten und werden von der Seite zur Mehrfachbearbeitung und aus **Klasse ändern** entfernt; stellen Sie sie zuerst wieder her.
- **Bearbeiten (n)** funktioniert nur für Objekte einer Klasse: _Objekte unterschiedlicher Klassen können nicht bearbeitet werden_.

## Weiterführende Informationen

- [Massenaktion-Dialoge](bulk-modals.md)
- [Objektdetailseite](../basics/object-details.md)
- [Finder filtern](set-filter.md)
