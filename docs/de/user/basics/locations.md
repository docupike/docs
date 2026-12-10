# Standorte

Die Ansicht **Standorte** zeigt Ihre Objekte danach, wo sie sich befinden: in einem Baum aus Ländern, Gebäuden, Etagen, Räumen und Schränken.
Sie verwendet dieselbe Objekttabelle wie der Finder, doch statt der Klassenliste zeigt die Seitenleiste den Standortbaum.
Diese Seite erklärt den Aufbau, wie Sie Objekte einem Standort hinzufügen und wie Sie Objekte mit dem Button **Verschieben** oder per Drag & Drop verschieben.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`app/js/src/modules/LocationDragMove`, `modules/MoveObjects`, Route `docu.location` in `src/App/config/routes/spa.yaml`, Übersetzungen `modules.objects-view.sidebar.locations.*`, `move-from-location.*`, `move-to-location.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Alle Dialoge wurden geöffnet und mit Cancel geschlossen; nichts wurde verschoben (danach geprüft: keine schreibende Anfrage, Standortbaum unverändert). -->

## Ansicht öffnen

Öffnen Sie in der oberen Navigation **Inventar > Standorte**.
Die Adresse lautet `/location`.

## Aufbau

![Die Ansicht Locations mit dem gewählten Standort HQ - EG. Links die Seitenleiste Overview mit dem Standortbaum: Root location (4), darunter BC-RZS-01, Deutschland und Hamburg-Mitte, aufgeklappt bis Hauptverwaltung Hamburg und HQ - EG (35) mit seinen Räumen. Unter dem Baum „Classes in HQ - EG (All objects)“ mit All objects (35) und Room (35). Rechts die Überschrift HQ - EG mit den Buttons Add object, Edit, Move und dem Symbol Import from CSV file, der Voreinstellung „Class default“ und der Tabelle der 35 Räume mit den Spalten Name, Documentation state, Description, Last change und Class.](../../img/user/basics/locations.png)

### Seitenleiste: Standortbaum

Der Baum beginnt mit **Wurzelstandort**; darunter stehen alle Standorte, die in keinem anderen Standort liegen.
Neben jedem Standort steht die Zahl der Objekte, die direkt darin liegen.

- Klicken Sie auf einen Standort, um seine Objekte in der Tabelle anzuzeigen.
- Klicken Sie auf den Pfeil neben einem Standort, um ihn auf- oder zuzuklappen.
- Die Lupe öffnet das Feld _In allen Standorten suchen_, mit dem Sie einen Standort über seinen Namen finden.

Standorte, für die Ihnen die Berechtigung fehlt, sind mit _Eingeschränkte Berechtigungen_ gekennzeichnet.

Unter dem Baum listet **Klassen in _Standort_** die Klassen der Objekte im gewählten Standort, beginnend mit **Alle Objekte**.
Klicken Sie auf eine Klasse, um nur Objekte dieser Klasse anzuzeigen.

### Objekttabelle

Die Tabelle funktioniert wie die Tabelle im Finder, siehe [Finder](../finder/finder.md).
Über der Tabelle:

| Element | Beschreibung |
|---|---|
| Überschrift | Der Name des gewählten Standorts. |
| **Objekt hinzufügen** | Fügt dem gewählten Standort vorhandene Objekte hinzu, siehe [Objekte zu einem Standort hinzufügen](#objekte-zu-einem-standort-hinzufugen). |
| **Bearbeiten** | Massenaktionen für die ausgewählten Zeilen, siehe [Massenaktionen](../finder/bulk-actions.md). |
| **Verschieben** | Verschiebt die ausgewählten Objekte an einen anderen Standort, siehe [Objekte über den Button verschieben](#objekte-mit-dem-button-move-verschieben). Deaktiviert, solange kein Objekt ausgewählt ist (_Wählen Sie ein Objekt aus, um es zu verschieben_). |
| Symbol **Import aus CSV-Datei** | Öffnet den CSV-Import, wie im Finder. |
| **Default-Preset** | Spalten-Voreinstellung, siehe [Preset-Konfiguration](../finder/preset-configuration.md). |

Wählen Sie eine Zeile aus, erscheint rechts der Widget-Bereich des ausgewählten Objekts, wie auf der [Objektdetailseite](object-details.md#widgets).

## Objekte zu einem Standort hinzufügen

**Objekt hinzufügen** legt Objekte, die es schon gibt, in den gewählten Standort.

![Der Dialog „Add objects“ mit dem Hinweis „Select objects you want to add to the current location.“, einem Suchfeld mit Filters, der Klassenliste „All classes“ mit All objects (221) und der Objekttabelle mit dem Button New object. Unten die Buttons Move (deaktiviert) und Cancel.](../../img/user/basics/locations-add-objects-dialog.png)

1. Wählen Sie im Baum den Zielstandort.
2. Klicken Sie auf **Objekt hinzufügen**.
3. Suchen Sie die Objekte über die Suche, die Filter oder die Klassenliste und haken Sie sie an.
4. Klicken Sie auf **Verschieben**.

Eine Benachrichtigung bestätigt das Ergebnis, zum Beispiel _3 Objekte hinzugefügt_.
Lassen sich einzelne Objekte nicht verschieben, erscheint die Benachrichtigung _Einige Objekte konnten nicht verschoben werden_.

Um ein neues Objekt anzulegen, nutzen Sie **Neues Objekt** in diesem Dialog, siehe [Objekt erstellen](create-object.md).
Legen Sie hier ein Objekt an, können Sie nur Klassen wählen, die in der Standortansicht angezeigt werden (Hinweis _Es können nur Klassen ausgewählt werden, die in der Standortansicht sichtbar sind._).

## Objekte über den Button verschieben { #objekte-mit-dem-button-move-verschieben }

1. Haken Sie in der Tabelle die Objekte an, die Sie verschieben möchten.
2. Klicken Sie auf **Verschieben**.
    Der Dialog **Objekte verschieben** öffnet sich mit dem Text _Wählen Sie einen Standort aus, um 2 ausgewählte Objekte zu verschieben._ (mit der tatsächlichen Zahl).
3. Wählen Sie im Baum des Dialogs den neuen Standort oder suchen Sie ihn mit _In allen Standorten suchen_.
4. Klicken Sie auf **Verschieben**.

![Der Dialog „Move objects“ mit dem Text „Select a location to move 1 selected object to.“, dem Feld „Search in all locations“, den Standorten BC-RZS-01, Deutschland, Hamburg-Mitte und RM-RZS-01-U01 mit je einem Optionsfeld und den Buttons Move und Cancel.](../../img/user/basics/locations-move-dialog.png)

i-doit up ändert die Kategorie **Standort** jedes verschobenen Objekts und zeigt das Ergebnis, zum Beispiel _2 Objekte verschoben_ mit dem Button **Anzeigen**.

## Objekte per Drag & Drop verschieben

<!-- REVIEW (`cpm358`, 2026-12-09, erneut geprüft am 2026-12-10): neu in i-doit up 4.0, aus dem Code von `4.0.0-rc.5` (`app/js/src/modules/LocationDragMove`). Die Bestätigung führt dieselbe Verschiebung aus wie der Button Move (`locationDragMove.saga.js` ruft `handleMoveObjects` auf); eine eigene Rechteprüfung für Drag & Drop wurde nicht gefunden. Screenshots von der Doku-Instanz (4.0.0-rc.4, 10.12.2026), Dialoge mit Cancel geschlossen. -->

Sie können Objekte auch mit der Maus verschieben:

- **Im Baum:** Ziehen Sie einen Standort auf einen anderen Standort im Baum.
    Der Standort wird mit allem verschoben, was in ihm liegt.
- **Aus der Tabelle:** Zeigen Sie auf eine Zeile; am Zeilenanfang erscheint ein Ziehgriff (_In einen Standort im Baum ziehen, um zu verschieben_).
    Ziehen Sie die Zeile an diesem Griff auf einen Standort im Baum.
    Ist die Zeile ausgewählt, werden alle ausgewählten Zeilen gemeinsam verschoben.

![Eine Zeile der Objekttabelle in der Ansicht Locations. Am Anfang der Zeile „Büro EK 01“ ist der Ziehgriff mit sechs Punkten zu sehen, danach das Kontrollkästchen, das Pfeilsymbol, das Standortsymbol und der Name.](../../img/user/basics/locations-drag-handle.png)

Halten Sie ein Objekt einen Moment über einen zugeklappten Standort, klappt er auf, sodass Sie das Objekt tiefer im Baum ablegen können.

Beim Ablegen ändert sich noch nichts.
i-doit up fragt zuerst im Dialog **Objekt verschieben** bzw. **_n_ Objekte verschieben** nach:

| Zeile | Inhalt |
|---|---|
| Erste Zeile | Das verschobene Objekt oder die Zahl der verschobenen Objekte. |
| **Von** | Der bisherige Standort. |
| **Nach** | Der Standort, auf dem Sie die Objekte abgelegt haben. |
| _+ n darunterliegende Objekte_ | Erscheint, wenn in den verschobenen Objekten weitere Objekte liegen; sie werden mitverschoben. |

Klicken Sie auf **Verschieben**, um die Objekte zu verschieben, oder auf **Abbrechen**, um alles zu lassen, wie es ist.

![Der Dialog „Move object“ für den Raum Büro EK 01: unter From die Etage HQ - EG, unter To der Raum Büro EK 02, darunter „+ 3 objects below“ und die Buttons Move und Cancel.](../../img/user/basics/locations-move-object-dialog.png)

![Der Dialog „Move 2 objects“ für die beiden ausgewählten Räume Büro FIN 01 und Büro FM 01: die Zeile „2 objects“, unter From HQ - EG, unter To Besprechungsraum Süd, darunter „+ 6 objects below“ und die Buttons Move und Cancel. In der Tabelle hinter dem Dialog sind die beiden Räume ausgewählt.](../../img/user/basics/locations-move-objects-dialog.png)

Sie können Objekte nicht ablegen

- auf ihrem bisherigen Standort,
- auf sich selbst,
- auf einem Standort unterhalb ihrer selbst,
- auf **Wurzelstandort**.

## Rechte und Berechtigungen

- Um einen Standort und seine Objekte zu sehen, brauchen Sie die Berechtigung **Lesen** dafür; eine Berechtigung mit dem Geltungsbereich **Objekte am Standort (und Unterstandorte)** umfasst einen ganzen Teilbaum.
- Um Objekte zu verschieben, brauchen Sie die Berechtigung **Bearbeiten** für die Kategorie **Standort** der Objekte, die Sie verschieben.

<!-- REVIEW (`cpm358`, 2026-12-10): Die Aussage zu den Rechten beim Verschieben ist aus dem Code geschlossen: Move, Add object und Drag & Drop rufen alle `handleMoveObjects` auf (`modules/MoveObjects/Shared/handleMoveObjects.saga.js`), das die Kategorie Location ändert; nicht verschobene Objekte meldet i-doit up mit „Some objects couldn’t be moved“. Mit einem eingeschränkten Benutzer auf der Instanz nicht getestet. -->

Siehe [Berechtigungen](../../admin/permissions.md) und [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).

## Weiterführende Informationen

- [Finder](../finder/finder.md)
- [Objektdetailseite](object-details.md)
- [Objekt erstellen](create-object.md)
- [Kategorien und Attribute](categories-and-attributes.md)
