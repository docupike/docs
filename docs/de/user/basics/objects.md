# Objekte

Ein **Objekt** ist die Grundeinheit der Dokumentation in i-doit up.
Jeder Server, jede Person, jeder Raum, jedes Netz, jede Lizenz und jeder Vertrag ist ein Objekt.
Diese Seite erklärt, woraus ein Objekt besteht, welche Status es haben kann und wo Sie mit Objekten arbeiten.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`shared/modules/Ranking/consts`, Übersetzungen `modules.ranking.*`, `modules.object-creation.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 256 Objekte, 10.12.2026). Die frühere Fassung hat Dokumentationsstatus (Active, Archived, Deleted) und Lebenszyklus (In operation, …) vermischt; berichtigt. -->

![Der Finder mit allen 256 Objekten der Doku-Instanz. Links die Klassenliste mit der Zahl der Objekte je Klasse, rechts die Tabelle mit den Spalten Name, Documentation state, Description, Last change, Class und Purpose, zum Beispiel das Supernetz 10.0.0.0/8 SWM Corporate, mehrere Personengruppen, die Person Anna Müller und WLAN-Access-Points, alle Active.](../../img/user/basics/objects-finder.png)

## Woraus ein Objekt besteht

| Teil | Beschreibung |
|---|---|
| **Klasse** | Der Typ des Objekts, zum Beispiel _Server_. Die Klasse bestimmt, welche Kategorien das Objekt hat. Jedes Objekt hat genau eine Klasse, siehe [Klassen](classes.md). |
| **Name** | Der Name, der überall angezeigt wird, zum Beispiel im Finder, in Widgets und in Verweisen anderer Objekte. Namen müssen nicht eindeutig sein. |
| **Objekt-ID** | Eine eindeutige ID, die i-doit up vergibt; sie steht in der Adresse der Objektseite, zum Beispiel `/object/d6e5c4ecF5thyXFc`. |
| **Kategorien** | Die Informationen über das Objekt, nach Themen gruppiert, zum Beispiel _Allgemein_, _Standort_ oder _IP-Netzwerk_. Siehe [Kategorien und Attribute](categories-and-attributes.md). |
| **Dokumentationsstatus** | Ob der Datensatz in Gebrauch ist: **Aktiv**, **Archiviert** oder **Gelöscht**. |
| **Lebenszyklus** | Attribut _Lebenszyklusphase_ in _Allgemein_, das den realen Gegenstand beschreibt, zum Beispiel _In Betrieb_ oder _Gelagert_. |

Über seine Klasse gehört ein Objekt außerdem zu einer oder mehreren [Kollektionen](collections.md).

<!-- REVIEW (`cpm358`, 2026-12-10): „Namen müssen nicht eindeutig sein“ ist aus dem Dialog zum Anlegen geschlossen, der mehreren Objekten mit der Einstellung „None“ denselben Namen gibt (`ObjectsCreationStrategies.js`, Vorschau auf der Doku-Instanz). Ob sich je Klasse eine Eindeutigkeitsprüfung einschalten lässt, wurde nicht untersucht. -->

## Dokumentationsstatus

| Status | Bedeutung | So kommen Sie dorthin |
|---|---|---|
| **Aktiv** | Das Objekt ist regulär in Gebrauch. | **Wiederherstellen** eines archivierten oder gelöschten Objekts |
| **Archiviert** | Das Objekt wird zur Nachvollziehbarkeit aufbewahrt, aber nicht mehr gepflegt. Es lässt sich nicht bearbeiten. | **Archivieren** |
| **Gelöscht** | Das Objekt ist als gelöscht markiert. | **Löschen** |

Den Status eines Objekts ändern Sie im Menü **Bearbeiten** der [Objektdetailseite](object-details.md#aktionen-im-menu-edit), den mehrerer Objekte mit den [Massenaktionen](../finder/bulk-actions.md) im Finder.
i-doit up fragt nach, bevor es den Status ändert.
Sie brauchen die Berechtigung für den Objektlebenszyklus, siehe [Berechtigungen](../../admin/permissions.md).

<!-- REVIEW (`cpm358`, 2026-12-10): Die Oberfläche von 4.0 bietet keine Aktion, gelöschte Objekte endgültig zu entfernen („Delete forever“, Status 5 `purge`, ist in `shared/modules/Ranking/consts/index.js` auskommentiert), obwohl es das Recht „Purge“ (`rights.right.cmdb.purge`) gibt. Ob und wie gelöschte Objekte bereinigt werden, ist eine Frage an Martin und die Entwicklung. -->

## Lebenszyklus

Der Lebenszyklus (_Lebenszyklusphase_) ist ein Pflichtattribut in der Kategorie _Allgemein_.
Er beschreibt den realen Gegenstand und ist unabhängig vom Dokumentationsstatus.
Typische Werte sind _Geplant_, _Bestellt_, _Geliefert_, _Montiert_, _Getestet_, _In Betrieb_, _In Reparatur_, _Defekt_, _Nicht betriebsbereit_, _Gelagert_, _Verloren_, _Gestohlen_ und _Verschrottet_.

## Mit Objekten arbeiten

| Aufgabe | Wo |
|---|---|
| Objekte finden und filtern | [Finder](../finder/finder.md), [Finder filtern](../finder/set-filter.md), [Suche speichern](../finder/saved-views.md) |
| Objekte nach Standort durchsuchen | [Standorte](locations.md) |
| Objekte anlegen | [Objekt erstellen](create-object.md) |
| Ein Objekt lesen und bearbeiten | [Objektdetailseite](object-details.md) |
| Viele Objekte auf einmal ändern | [Massenaktionen](../finder/bulk-actions.md) |
| Sehen, wer ein Objekt geändert hat | [Objekt-Tools > Verlauf](object-tools.md#verlauf-history) |
| Abhängigkeiten zwischen Objekten dokumentieren | [Beziehungen](relations.md) |
| Unterwegs arbeiten | [Mobile Oberfläche](../mobile.md) |

## Weiterführende Informationen

- [Klassen](classes.md)
- [Kollektionen](collections.md)
- [Kategorien und Attribute](categories-and-attributes.md)
- [Objektdetailseite](object-details.md)
- [Objekt erstellen](create-object.md)
