# Massenaktion-Dialoge

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von 4.0.0-rc.5 (`js/src/pages/EditPage`, `js/src/modules/ObjectCreation`, `js/src/modules/ClassEditing`, `modules.category-edit.*`, `modules.object-creation.*`, `modules.edit-class.*` in `l10n/static/messages.en.json`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026; Dialoge geöffnet und abgebrochen, nichts gespeichert). Die bisherige Beschreibung (Modalfenster zur Mehrfachbearbeitung mit „Leave unchanged / Set value / Clear value“, Duplizieren mehrerer Objekte mit Namenszusatz) passte nicht zum Produkt. -->

Die Aktionen im Menü **Bearbeiten** über der Finder-Tabelle (siehe [Massenaktionen](bulk-actions.md)) öffnen eine Seite oder einen Dialog, in dem Sie die Änderung vornehmen oder bestätigen.
Diese Seite beschreibt sie.

## Seite zur Mehrfachbearbeitung, Edit (n)

**Bearbeiten** oder **Bearbeiten (n)** öffnet die ausgewählten Objekte auf einer eigenen Seite.

![Die Seite zur Mehrfachbearbeitung „Edit General of Abteilung Einkauf, Abteilung ...“ mit den Buttons „Save“ und „Save and close“. Links die Liste „Objects“ mit „Select all“ und drei aktivierten Personengruppen. In der Mitte die Liste „Categories“ mit „Contacts (linked objects)“, „General“ (ausgewählt) und „Person group members“. Rechts die Kategorie „General“ als Tabelle mit einer Zeile je Objekt und den Spalten Name, System ID, Lifecycle stage, Purpose und Tags.](../../img/user/finder/multi-edit-page.png)

| Bereich | Inhalt |
|---|---|
| **Kopfzeile** | Pfeil zurück, Titel _Edit {category} of {objects}_, **Speichern**, **Speichern und schließen** |
| **Objekte** | Die ausgewählten Objekte mit Kontrollkästchen und **Alle auswählen**. Deaktivieren Sie Objekte, um sie aus der Tabelle herauszunehmen. |
| **Kategorien** | Die Kategorien der Klasse. Klicken Sie auf eine Kategorie, um sie zu bearbeiten. |
| **Tabelle** | Eine Zeile je Objekt, eine Spalte je Attribut der Kategorie. Bearbeiten Sie die Werte direkt in den Zellen. |

1. Wählen Sie die Objekte im Finder aus und klicken Sie auf **Bearbeiten** oder **Bearbeiten (n)**.
2. Klicken Sie in der Liste **Kategorien** auf die Kategorie.
3. Ändern Sie die Werte in den Zeilen der Objekte.
4. Klicken Sie auf **Speichern**, oder auf **Speichern und schließen**, um zum Finder zurückzukehren.

i-doit up bestätigt mit _Änderungen gespeichert_.
Sind Werte ungültig, zeigt die Seite _Es gibt Validierungsfehler_ und markiert die Kategorien und Felder; korrigieren Sie sie und speichern Sie erneut.
Verlassen Sie die Seite mit ungespeicherten Änderungen, fragt i-doit up: _Alle nicht gespeicherten Änderungen gehen verloren. Möchten Sie diese Seite wirklich verlassen?_

Grenzen:

- Alle Objekte müssen zur selben Klasse gehören, sonst zeigt i-doit up _Objekte unterschiedlicher Klassen können nicht bearbeitet werden_.
- Archivierte Objekte und Objekte, die Sie nicht bearbeiten dürfen, werden aus der Liste entfernt (_Ein oder mehrere Objekte können nicht bearbeitet werden_).
- Neue Einträge in Kategorien mit mehreren Werten lassen sich nur hinzufügen, wenn ein einzelnes Objekt ausgewählt ist (_Wählen Sie ein einzelnes Objekt aus, um einen neuen Eintrag zu erstellen_).

## Duplicate

**Duplizieren** funktioniert immer nur für ein Objekt.
Sind mehrere Objekte ausgewählt, zeigt i-doit up _Es kann nicht mehr als ein Objekt gleichzeitig dupliziert werden. Bitte wählen Sie nur ein Objekt zum Duplizieren aus._

![Der Dialog „Duplicate Abteilung Finanzen“ mit dem Feld „Name“ (Pflichtfeld, vorbelegt mit „Abteilung Finanzen“), dem aktivierten Kontrollkästchen „Duplicate all Object Categories“, dem Schalter „Show Categories“ und den Buttons „Save“ und „Cancel“.](../../img/user/finder/duplicate-object.png)

| Feld | Bedeutung |
|---|---|
| **Name** | Name der Kopie, vorbelegt mit dem Namen des Originals. Pflichtfeld. |
| **Alle Objektkategorien duplizieren** | Kopiert die Daten aller Kategorien des Originals. **Kategorien anzeigen** listet die Kategorien auf. |

Manche Kategorien lassen sich aus technischen Gründen nicht kopieren; der Dialog zeigt dann _Einige Kategorien können aufgrund technischer Abhängigkeiten nicht dupliziert werden._
**Speichern** legt die Kopie an; i-doit up bestätigt mit _Ein Objekt wurde dupliziert._ und _Ein neues Objekt "{name}" wurde erfolgreich erstellt._
**Abbrechen** schließt den Dialog.

## Klasse ändern, Change class (n)

**Klasse ändern (n)** verschiebt die ausgewählten Objekte in eine andere Klasse.

![Der Dialog „Change class“ mit dem Pflichtfeld „Class“ (Platzhalter „Select an object class“) und den Buttons „Save“ und „Cancel“.](../../img/user/finder/change-class.png)

1. Wählen Sie unter **Klasse** die Zielklasse aus.
2. Hat die Zielklasse nicht alle Kategorien der aktuellen Klasse, zeigt der Dialog den Hinweis _Einige Kategorien fehlen in der ausgewählten Klasse_.
    **Fehlende Kategorien anzeigen** listet sie auf.
    Ihr Inhalt geht nicht verloren: Er bleibt ausgeblendet, bis die Kategorien der Zielklasse zugeordnet werden.
3. Klicken Sie auf **Speichern**.

i-doit up zeigt den Fortschritt (_Klasse wird geändert (n/m)_) und danach _Die Klasse für n Objekte wurde in {class} geändert_.
Objekte, die Sie nicht ändern dürfen, werden ausgelassen (_Eingeschränkte Berechtigung_); archivierte Objekte lassen sich nicht ändern.

## Archivieren, löschen, wiederherstellen

Die Statusänderungen fragen im Dialog _Objekt {Action}?_ nach einer Bestätigung, siehe [Massenaktionen](bulk-actions.md#statusänderung-bestätigen).

## Weiterführende Informationen

- [Massenaktionen](bulk-actions.md)
- [Benachrichtigungen](../basics/notifications.md)
- [Objektdetailseite](../basics/object-details.md)
