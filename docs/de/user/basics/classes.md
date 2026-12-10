# Klassen

Eine **Klasse** ist der Typ eines Objekts, zum Beispiel _Server_, _Person_, _Raum_ oder _Switch_.
Jedes Objekt gehört zu genau einer Klasse.
Die Klasse bestimmt, welche Kategorien das Objekt hat und mit welchem Symbol es angezeigt wird.
Diese Seite erklärt, wo Ihnen Klassen begegnen und wie Sie als Benutzer mit ihnen arbeiten; Klassen anlegen und ändern ist Aufgabe eines Administrators.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/ObjectsView/containers/FinderSidebar`, `SelectedClassificationsHeading.js`, `modules/Finder/containers/Actions`, Übersetzungen `modules.objects-view.sidebar.*`, `modules.edit-class.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026; 89 Klassen, davon 86 in einer Kollektion). -->

Die [Klassenreferenz](class-reference/index.md) beschreibt jede Standardklasse mit ihren Kollektionen und Kategorien.

## Klassen im Finder

![Der Finder mit der gewählten Klasse Room. Links die Klassenliste „All classes“ mit Sort, dem Augensymbol und der Suche und den Klassen mit der Zahl ihrer Objekte, zum Beispiel Wireless access point (54), Printer (36), Room (35) und Switch (26). Rechts die Überschrift Room mit dem Stern, die Buttons New object und Edit und die Tabelle der Räume mit der Spalte Class.](../../img/user/basics/classes-finder.png)

Die Klassenliste links im [Finder](../finder/finder.md) zeigt jede Klasse mit der Zahl ihrer Objekte.
**Alle Objekte** ganz oben zeigt die Objekte aller Klassen.

| Element | Beschreibung |
|---|---|
| **Sort** | Sortiert die Klassenliste nach Name (**A-Z**, **Z-A**) oder nach Zahl der Objekte (**Höchste bis niedrigste**, **Niedrigste bis höchste**). |
| Augensymbol | **Leere Klassen ausblenden** blendet Klassen ohne Objekte aus; **Leere Klassen anzeigen** zeigt sie wieder. |
| Lupe | Durchsucht die Klassenliste nach Namen. |

Klicken Sie auf eine Klasse, um nur ihre Objekte anzuzeigen.
Die Adresse wechselt zu `/finder?class=<class-id>`, die Überschrift über der Tabelle zeigt den Klassennamen, und **Neues Objekt** wählt diese Klasse vor.

Die Kollektionsauswahl neben **Finder** beschränkt die Klassenliste auf die Klassen einer Kollektion, siehe [Kollektionen](collections.md).
In der Ansicht Locations zeigt die Liste **Classes in _Standort_** unter dem Baum die Klassen der Objekte im gewählten Standort, siehe [Standorte](locations.md).

## Die Klasse eines Objekts

- Auf der [Objektdetailseite](object-details.md) steht die Klasse mit dem Klassensymbol unter dem Objektnamen.
- In Tabellen zeigt die Spalte **Klasse** die Klasse mit ihrem Symbol.
- Die Klasse bestimmt, welche Kategorien die Seitenleiste der Objektseite listet.
    Kategorien, die Sie nicht brauchen, können Sie für Ihr Benutzerkonto ausblenden, siehe [Kategorien ein- und ausblenden](object-details.md#kategorien-ein-und-ausblenden).

## Klasse von Objekten ändern

Sie können einem oder mehreren Objekten eine andere Klasse geben:

- für ein Objekt: auf der Objektseite im Menü **Bearbeiten** > **Klasse ändern**;
- für mehrere Objekte: im Finder die Objekte auswählen und **Bearbeiten** > **Klasse ändern** wählen, siehe [Massenaktionen](../finder/bulk-actions.md).

Fehlen der neuen Klasse Kategorien der alten Klasse, zeigt i-doit up _Einige Kategorien fehlen in der ausgewählten Klasse_.
Der Inhalt dieser Kategorien wird nicht gelöscht; er bleibt verborgen, bis ein Administrator die Kategorien der neuen Klasse zuweist.
**Fehlende Kategorien anzeigen** listet sie auf.

Archivierte Objekte lassen sich nicht ändern; stellen Sie sie zuerst wieder her.
Sie brauchen die Berechtigung **Bearbeiten** für die Objekte.

## Lieblingsklassen

Klicken Sie auf den Stern neben dem Klassennamen über der Tabelle, um die Klasse in Ihre Favoriten aufzunehmen.
Ihre Lieblingsklassen bilden die Kollektion **Favoriten**, siehe [Favoriten](favorites.md#lieblingsklassen).

## Klassen verwalten

Administratoren verwalten Klassen unter **Einstellungen > CMDB-Konfiguration > Klassen**: Klassen anlegen, Kategorien zuweisen, das Symbol ändern und Klassen ohne Objekte löschen.
Dafür ist das Recht **Klassen verwalten** nötig.
Siehe [Klassen und Kollektionen verwalten](../../admin/class-collection-management.md) und [Benutzerdefinierte Klassen erstellen](../../admin/custom-classes.md).

## Weiterführende Informationen

- [Klassenreferenz](class-reference/index.md)
- [Kollektionen](collections.md)
- [Kategorien und Attribute](categories-and-attributes.md)
- [Favoriten](favorites.md)
- [Klassen und Kollektionen verwalten](../../admin/class-collection-management.md)
