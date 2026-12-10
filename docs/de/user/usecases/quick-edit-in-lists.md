---
title: Schnellbearbeitung in Listen
description: Attributwerte vieler Objekte direkt in der Finder-Liste ändern
lang: de
---

# Schnellbearbeitung in Listen

Sie können Attributwerte direkt in den Objektlisten des Finders und der Ansicht Locations ändern.
Sie müssen dafür nicht jedes Objekt öffnen.
Dieser Anwendungsfall zeigt, wie Sie einen Wert in einer einzelnen Zelle ändern und wie Sie denselben Wert für viele Objekte auf einmal setzen.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von 4.0.0-rc.5 (`js/src/modules/InlineEditing/controls/Menu.js`, `InlineControl.js`, `InlineControlPasteMenuItem.js`, `js/src/library/helpers/selection.js`, Übersetzungen `inline-edit.menu.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, Klasse Printer der Musterdaten). Zellen wurden markiert, Menü und Editor geöffnet und mit Escape geschlossen; kein Wert wurde gespeichert (keine schreibende Anfrage aufgezeichnet). -->

## Voraussetzungen

- Die Objekte existieren – von Hand angelegt, über den [CSV-Import](import-data.md) oder über die API.
- Das Attribut, das Sie ändern möchten, wird als Spalte in der Liste angezeigt.
    Die Spalten stammen aus der Voreinstellung der Liste (**Default-Preset** über der Tabelle).
    Wie Sie Spalten hinzufügen, steht unter [Voreinstellungen konfigurieren](../finder/preset-configuration.md).
- Sie haben die Berechtigung **Bearbeiten** für die Kategorie des Attributs, siehe [Berechtigungen](../../admin/permissions.md).
    Archivierte Objekte lassen sich nicht bearbeiten.

## Eine einzelne Zelle bearbeiten

1. Öffnen Sie **Inventar > Finder** und wählen Sie in der Seitenleiste eine Klasse, zum Beispiel **Drucker**.
2. Zeigen Sie auf die Zelle, die Sie ändern möchten.
    In der Zelle erscheinen ein Stiftsymbol (**Attribut bearbeiten**) und drei Punkte (**Weitere Optionen**).
3. Doppelklicken Sie auf die Zelle oder klicken Sie auf das Stiftsymbol.
    Die Zelle wird zum Eingabefeld.
4. Geben Sie den neuen Wert ein oder wählen Sie ihn aus.
5. Klicken Sie zum Speichern auf das Häkchen, zum Abbrechen auf das Kreuz (oder **Escape**).

[![Eine Zeile der Druckerliste mit dem Mauszeiger auf der leeren Zelle Description des Druckers Drucker EK-01. Die Zelle zeigt ein Stiftsymbol und drei Punkte.](../../img/screenshots/user/usecases/quick-edit/qe-cell-hover.png)](../../img/screenshots/user/usecases/quick-edit/qe-cell-hover.png)

[![Die Zelle Description des Druckers Drucker EK-01 im Bearbeitungsmodus: ein Textfeld mit dem Platzhalter Type description und dem Zähler 0 / 10000, daneben ein Häkchen und ein Kreuz](../../img/screenshots/user/usecases/quick-edit/qe-inline-editor.png)](../../img/screenshots/user/usecases/quick-edit/qe-inline-editor.png)

Die Eingabe hängt vom Attribut ab: ein Textfeld, ein Zahlenfeld, eine Datumsauswahl oder eine Auswahlliste.
Bei Attributen, die aus mehreren Feldern bestehen, zum Beispiel einer Adresse, öffnet der Stift stattdessen den Dialog **Eintrag bearbeiten** für den ganzen Kategorieeintrag.

## Denselben Wert für viele Objekte setzen

Beispiel: Die drei Drucker des Einkaufs (Drucker EK-01 bis EK-03) erhalten in **Beschreibung** denselben Hinweis, zum Beispiel `Toner über Zentraleinkauf`.
Dasselbe Vorgehen funktioniert bei Auswahllisten wie **Lebenszyklusphase**.

1. Klicken Sie auf die Zelle **Beschreibung** des ersten Druckers.
2. Halten Sie **Strg** (macOS: **Cmd**) gedrückt und klicken Sie auf dieselbe Zelle der anderen Drucker.
    Alle markierten Zellen werden hervorgehoben.
    **Escape** hebt die Markierung auf.
3. Klicken Sie in einer der markierten Zellen auf die drei Punkte.
    Das Menü zeigt **_n_ Attribute bearbeiten**, zum Beispiel **3 Attribute bearbeiten**.
4. Klicken Sie auf **_n_ Attribute bearbeiten**, geben Sie den neuen Wert ein oder wählen Sie ihn aus und bestätigen Sie mit dem Häkchen.
    i-doit up schreibt den Wert in alle markierten Zellen.

[![Drei markierte Zellen in der Spalte Description der Drucker Drucker EK-01 bis EK-03 und das geöffnete Menü der dritten Zelle mit der Gruppe Editing und den Einträgen Copy, Edit 3 attributes und Edit entry](../../img/screenshots/user/usecases/quick-edit/qe-cells-selected-menu.png)](../../img/screenshots/user/usecases/quick-edit/qe-cells-selected-menu.png)

## Das Zellenmenü

Die drei Punkte in einer Zelle öffnen ein Menü mit der Gruppe **Bearbeiten**.
Welche Einträge erscheinen, hängt vom Attribut und von der Kategorie ab:

| Eintrag | Wirkung |
|---|---|
| **Kopieren** | Kopiert den Wert der Zelle. |
| **Einfügen** / **In Auswahl einfügen** | Erscheint nach **Kopieren**. Fügt den kopierten Wert in die Zelle oder in alle markierten Zellen ein. |
| **Attribut bearbeiten** / **_n_ Attribute bearbeiten** | Öffnet das Eingabefeld für die markierte Zelle oder die markierten Zellen. |
| **Eintrag bearbeiten** | Öffnet den Dialog für den ganzen Kategorieeintrag dieses Objekts. |
| **Eintrag hinzufügen** | Nur bei Multi-Value-Kategorien, zum Beispiel **Speicher** oder **Kontakte**: fügt einen neuen Eintrag hinzu. |
| **Eintrag duplizieren** | Nur bei Multi-Value-Kategorien: öffnet eine Kopie des Eintrags als neuen Eintrag. |

## Tipps und Grenzen

- Bei Multi-Value-Kategorien mit mehreren Einträgen pro Objekt prüfen Sie das Ergebnis auf der Objektseite oder verwenden **Eintrag bearbeiten**.
- Grenzen Sie die Liste zuerst mit der Suche und den Filtern des Finders auf genau die Objekte ein, die Sie ändern möchten.
- Für Änderungen an vielen Kategorien mehrerer Objekte auf einmal verwenden Sie die Mehrfachbearbeitung (**Bearbeiten** über der Tabelle), siehe [Massenaktionen](../finder/bulk-actions.md).
- Jede Änderung wird in der Historie des Objekts aufgezeichnet.

<!-- REVIEW (`cpm358`, 2026-12-10): „Jede Änderung wird in der Historie aufgezeichnet“ stammt aus dem Widget History auf der Objektseite (Instanz) und wurde nicht mit einer Inline-Änderung getestet, weil auf der Doku-Instanz nichts gespeichert werden darf. -->

## Weiterführende Informationen

- [Finder](../finder/finder.md)
- [Massenaktionen](../finder/bulk-actions.md)
- [Voreinstellungen konfigurieren](../finder/preset-configuration.md)
