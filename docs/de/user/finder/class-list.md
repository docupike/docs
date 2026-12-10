# Klassenliste

<!-- REVIEW (`cpm358`, 2026-12-10): geprüft gegen i-doit up 4.0.0-rc.5 (`modules.objects-view.sidebar.*` in `l10n/static/messages.en.json`) und die Doku-Instanz (4.0.0-rc.4, 10.12.2026); Inhalt unverändert, Bildschirmfotos ergänzt, UI-Bezeichnungen auf die englische Oberfläche umgestellt. -->

Die **Klassenliste** ist die linke Seitenleiste des Finders.
Sie zeigt alle Klassen der gewählten Kollektion mit der Anzahl der Objekte in jeder Klasse und ist der wichtigste Weg, die Finder-Tabelle nach Klassen zu filtern.

## Layout

Die Kopfzeile der Seitenleiste heißt **Alle Klassen** oder zeigt den Namen der Kollektion, die Sie im Dropdown-Menü *Alle Klassen* gewählt haben.
Unter der Kopfzeile liegen drei Bedienelemente:

- **Sort**: öffnet ein Menü mit vier Sortierreihenfolgen.
    Unter *Nach Anzahl der Objekte sortieren* finden Sie *Höchste bis niedrigste* (Standard) und *Niedrigste bis höchste*, unter *Alphabetisch sortieren* finden Sie *A-Z* und *Z-A*.
    Das Symbol neben **Sort** zeigt die aktive Reihenfolge.

    ![Das Menü des Buttons „Sort“ in der Klassenliste mit den Gruppen „Sort by number of objects“ („Highest to lowest“, ausgewählt, und „Lowest to highest“) und „Sort by alphabetical order“ („A-Z“ und „Z-A“).](../../img/user/finder/class-list-sort.png)

- Ein Schalter zum **Ein- und Ausblenden leerer Klassen** (Augensymbol).
    Zeigt das Symbol ein offenes Auge, sind Klassen ohne Objekte sichtbar.
    Zeigt das Symbol ein durchgestrichenes Auge, sind leere Klassen ausgeblendet.
    Der Tooltip nennt, was ein Klick bewirkt: *Leere Klassen ausblenden* (leere Klassen ausblenden) oder *Leere Klassen anzeigen* (leere Klassen anzeigen).
- Ein **Suchsymbol**.
    Ein Klick öffnet ein Suchfeld, das die Klassenliste nach Namen filtert.
    Das **×** im Feld hebt den Filter auf.
    Solange der Filter aktiv ist, zählt **Alle Objekte** nur die Objekte der Klassen, die noch angezeigt werden.

Unter den Bedienelementen folgt die eigentliche Liste:

- **Alle Objekte**: ein Sammeleintrag, der alle Objekte aller Klassen auswählt.
    Er ist standardmäßig markiert.
- Ihre Favoriten-Klassen unter der Überschrift **Favoriten**, danach die übrigen Klassen.
    Jede Klassenzeile zeigt das Klassensymbol, den Klassennamen und die Anzahl der Objekte der Klasse.

## Den Finder nach Klassen filtern

Klicken Sie auf einen Klasseneintrag.
Die Finder-Tabelle zeigt nur noch Objekte dieser Klasse.
Die Überschrift im rechten Bereich wechselt von *Alle Objekte* zum Klassennamen, und neben dem Klassennamen erscheint ein Stern **★** für die [Favoriten](../basics/favorites.md).

Klicken Sie auf **Alle Objekte**, um den Filter aufzuheben und wieder alle Objekte zu sehen.

Nach einer Suche oder einem Filter im Finder zeigt die Klassenliste nur noch die Klassen, die passende Objekte enthalten, mit der Anzahl der Treffer je Klasse.

## Dropdown-Menü für Kollektionen

Das Dropdown-Menü **Alle Klassen (n)** in der Suchleiste listet keine Klassen, sondern [Kollektionen](../basics/collections.md).
Es bietet *Alle Klassen*, *Favoriten*, Ihre Kollektionen, ein Untermenü *Mehr* mit ausgeblendeten Kollektionen und *Konfigurieren*, um festzulegen, welche Kollektionen angezeigt oder ausgeblendet werden.
Wenn Sie eine Kollektion wählen, zeigt die Klassenliste nur noch die Klassen dieser Kollektion, und das Dropdown-Menü zeigt den Namen der Kollektion.
Jeder Eintrag nennt die Anzahl der Objekte in der Kollektion.

![Das geöffnete Kollektions-Dropdown des Finders mit den Einträgen „All classes 256“ (ausgewählt), „Favorites 0“, den Kollektionen Contact, Display Device, End user system, Hardware, Information, Infrastructure, Input output device, Location, Network und Network device mit ihrer Objektanzahl und „Configure“ am Ende.](../../img/user/finder/collection-dropdown.png)

## Leere Klassen ausblenden und einblenden

Standardmäßig zeigt die Seitenleiste alle Klassen, auch Klassen ohne Objekte.
Klicken Sie auf das Augensymbol, um leere Klassen auszublenden und die Liste kompakt zu halten, oder klicken Sie erneut, um wieder alle Klassen anzuzeigen.
Den aktuellen Zustand zeigt das Symbol selbst (offenes Auge = leere Klassen sichtbar, durchgestrichenes Auge = leere Klassen ausgeblendet).

## Siehe auch

- [Favoriten](../basics/favorites.md)
- [Suche speichern](saved-views.md)
- [Preset-Konfiguration](preset-configuration.md)
