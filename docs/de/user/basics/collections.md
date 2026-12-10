# Kollektionen

Eine **Kollektion** fasst [Klassen](classes.md) nach Themen zusammen, zum Beispiel _Hardware_, _Netzwerkgerät_ oder _Kontakt_.
Kollektionen geben dem Finder seine Struktur: Wählen Sie eine Kollektion, zeigt die Klassenliste nur die Klassen dieser Kollektion.
Diese Seite erklärt, wie Sie Kollektionen im Finder und in der mobilen Oberfläche nutzen und wie Sie wählen, welche Kollektionen Sie sehen.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/Finder/components/PersonalCollectionPopup.js` mit `setUserSetting`, Übersetzungen `docu.topNavigation.tabs.Finder.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Der Dialog „Collection view settings“ wurde mit Cancel geschlossen. -->

## Standard-Kollektionen

i-doit up bringt 13 Kollektionen mit:
_Kontakt_, _Anzeigegeräte_, _Endanwendersystem_, _Hardware_, _Information_, _Infrastruktur_, _Ein-/Ausgabegerät_, _Lokation_, _Netzwerk_, _Netzwerkgerät_, _Schutzsystem_, _Software_ und _Versorgung_.

Eine Klasse kann zu mehreren Kollektionen gehören, zum Beispiel ein _Router_ zu _Hardware_ und _Netzwerkgerät_.
Die [Klassenreferenz](class-reference/index.md) listet die Kollektionen jeder Standardklasse.

## Kollektion im Finder wählen

Klicken Sie auf die Kollektionsauswahl neben **Finder**; sie zeigt **Alle Klassen** mit der Zahl der Objekte.

![Die geöffnete Kollektionsauswahl im Finder: All classes (256) mit Häkchen, Favorites (0), die Kollektionen Contact (17), Display Device (2), End user system (40), Hardware (149), Information (3), Infrastructure (76), Input output device (36), Location (36), Network (4) und Network device (84) und unten Configure mit einem Zahnradsymbol.](../../img/user/basics/collections-dropdown.png)

| Eintrag | Beschreibung |
|---|---|
| **Alle Klassen** | Alle Klassen, ohne Einschränkung. |
| **Favoriten** | Nur Ihre Lieblingsklassen, siehe [Favoriten](favorites.md#lieblingsklassen). |
| Kollektion | Nur die Klassen dieser Kollektion. Die Zahl ist die Zahl der Objekte in diesen Klassen. |
| **Konfigurieren** | Öffnet **Einstellungen der Kollektionsansicht**, siehe unten. |

Wählen Sie eine Kollektion, zeigen Klassenliste und Tabelle nur deren Klassen und Objekte.
Die Überschrift der Klassenliste zeigt den Namen der Kollektion.

## Wählen, welche Kollektionen Sie sehen

Nutzen Sie manche Kollektionen nie, blenden Sie sie in der Auswahl aus:

1. Öffnen Sie die Kollektionsauswahl und klicken Sie auf **Konfigurieren**.
2. Entfernen Sie in **Einstellungen der Kollektionsansicht** den Haken bei den Kollektionen, die Sie nicht brauchen.
    Mit dem Suchfeld finden Sie eine Kollektion.
3. Klicken Sie auf **Speichern**.

![Der Dialog „Collection view settings“ mit einem Suchfeld, der Liste „Collections (13)“, in der alle 13 Kollektionen angehakt sind, und den Buttons Save und Cancel.](../../img/user/basics/collections-view-settings.png)

i-doit up speichert die Auswahl für Ihr Benutzerkonto.
Die Kollektionen und ihre Klassen bleiben für alle anderen unverändert.

## Kollektionen in der mobilen Oberfläche

In der [mobilen Oberfläche](../mobile.md) öffnet das Menü oben links **Object groups** (Objektgruppen): die Kollektionen mit der Zahl ihrer Objekte.
Tippen Sie auf eine Kollektion, um ihre Objekte zu sehen.

## Kollektionen verwalten

Administratoren verwalten Kollektionen unter **Einstellungen > CMDB-Konfiguration > Kollektionen**: Kollektionen anlegen, Klassen zuweisen und Kollektionen löschen.
Das Löschen einer Kollektion entfernt nur die Gruppierung; die Klassen und ihre Objekte bleiben erhalten.
Dafür ist das Recht **Kollektionen verwalten** nötig.
Siehe [Klassen und Kollektionen verwalten](../../admin/class-collection-management.md).

## Weiterführende Informationen

- [Klassen](classes.md)
- [Favoriten](favorites.md)
- [Finder](../finder/finder.md)
- [Klassen und Kollektionen verwalten](../../admin/class-collection-management.md)
