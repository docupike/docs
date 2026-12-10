# Objekt-Tools

Der Abschnitt **Werkzeuge** am Ende der Seitenleiste der [Objektdetailseite](object-details.md) fasst Seiten zusammen, die keine Kategorien sind: **Verlauf**, **Berechtigungen** und **Beziehungen**.
Diese Seite erklärt den Verlauf und die Berechtigungen eines Objekts; die Beziehungen haben eine eigene Seite.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/Logbook`, `modules/ObjectDetails/containers/Permissions`, `modules/PermissionsSettings`, Übersetzungen `history.*`, `modules.settings.permissions.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, Objekt SRV-RZ01-U01, 10.12.2026). Relations für 4.0 ergänzt (Route in `v4.0.0-rc.5`, siehe relations.md). -->

## Tools öffnen

1. Öffnen Sie das Objekt.
2. Scrollen Sie an das Ende der Seitenleiste **Übersicht** und klicken Sie auf **Werkzeuge**.
3. Klicken Sie auf **Verlauf**, **Berechtigungen** oder **Beziehungen**.

Die Adresse wechselt zu `/object/{object-id}/history`, `/object/{object-id}/permissions` oder `/object/{object-id}/relations`.

## Verlauf (History)

Der Verlauf listet jede Änderung an diesem Objekt: wer was wann geändert hat.

![Tools > History des Servers SRV-RZ01-U01. Über der Tabelle die Filter „Type of change“, „Changed by“ und „Affected categories“. Die Tabelle hat die Spalten Actions, Date of change, Type of change, Affected category und Changed by und listet zehn Änderungen der Art „Set data“ von Admin, zum Beispiel in den Kategorien Contacts, Installed OS, Location und Devices. Unter der Tabelle „18 entries“ und die Seitennavigation.](../../img/user/basics/object-tools-history.png)

### Spalten

| Spalte | Inhalt |
|---|---|
| **Aktionen** | Pfeilsymbol, das die Details der Änderung öffnet. |
| **Änderungsdatum** | Datum und Uhrzeit der Änderung. Die Liste ist danach sortiert, die neueste zuerst. |
| **Änderungstyp** | Zum Beispiel **Daten gesetzt**, **Eintrag aufgehoben**, **Objekt archiviert** oder **Objekt wiederhergestellt**. |
| **Betroffene Kategorie** | Die Kategorie, in der die Änderung stattfand. |
| **Geändert von** | Der Benutzer, der die Änderung vorgenommen hat. |

### Filter

| Filter | Beschreibung |
|---|---|
| **Änderungstyp** | Zeigt nur Änderungen der gewählten Arten. |
| **Geändert von** | Zeigt nur Änderungen der gewählten Benutzer. |
| **Betroffene Kategorien** | Zeigt nur Änderungen in den gewählten Kategorien. |

### Details einer Änderung

Klicken Sie auf das Pfeilsymbol in der Spalte **Aktionen**.
Die Seite **Änderungsdetails in _Name_** zeigt **Betroffene Kategorie**, **Änderungstyp**, **Änderungsdatum** und **Geändert von** und unter **Überblick über Änderungen** jedes geänderte **Attribut** mit seinem Wert vor (**Geändert von**) und nach der Änderung (**Geändert zu**).

### Verlauf an anderen Stellen

- Das Widget **Verlauf** rechts auf der Objektseite zeigt die letzten Änderungen; **Vollständigen Verlauf anzeigen** öffnet diese Seite.
- **Verlauf** in der oberen Leiste öffnet den Verlauf des ganzen Mandanten, siehe [Obere Leiste](top-bar.md).

## Berechtigungen (Permissions)

Die Seite **Berechtigungen für Objekt** listet jede Berechtigung, die für dieses Objekt gilt: für das Objekt selbst, für seine Klasse, seinen Standort oder für alle Objekte.
Damit beantworten Sie die Frage _Wer darf dieses Objekt lesen oder ändern?_, ohne die Berechtigungseinstellungen zu durchsuchen.

![Tools > Permissions des Servers SRV-RZ01-U01 mit der Überschrift „Permissions on object“ und einem Symbol, das die Berechtigungseinstellungen öffnet. Die Tabelle hat die Spalten „User / Role / Group“, Scope, Scope Details, Permission und Category und listet drei Berechtigungen: admin mit All Objects und All permissions, admin mit Object lifecycle und Create, Delete sowie user mit All Objects und Read. Unter der Tabelle „3 permissions“.](../../img/user/basics/object-tools-permissions.png)

### Voraussetzungen

Sie brauchen das Recht **Berechtigungen verwalten** in den Rechten **Administration**.
Ohne dieses Recht zeigt die Seite _Keine Berechtigung_.

### Spalten

| Spalte | Inhalt |
|---|---|
| **Benutzer / Rolle / Gruppe** | Wem die Berechtigung erteilt ist. |
| **Bereich** | Was die Berechtigung umfasst, zum Beispiel **Alle Objekte**, **Objekte in Klasse**, **Objekte am Standort (und Unterstandorte)**, **Bestimmtes Objekt**, **Eigene erstellte Objekte** oder **Objektlebenszyklus**. |
| **Bereichsdetails** | Die Klasse, der Standort oder das Objekt des Geltungsbereichs. |
| **Berechtigung** | Die Operationen, zum Beispiel **Lesen**, **Bearbeiten**, **Erstellen**, **Löschen**, **Archivieren / Löschen / Wiederherstellen** oder **Alle Berechtigungen**. |
| **Kategorie** | Die Kategorie, auf die die Berechtigung beschränkt ist; _n. z._, wenn sie für alle Kategorien gilt. |

Die Tabelle ist schreibgeschützt.
Um Berechtigungen anzulegen oder zu ändern, klicken Sie auf das Symbol neben der Überschrift; es öffnet **Einstellungen > Benutzerverwaltung > Berechtigungen** in einem neuen Tab, siehe [Berechtigungen](../../admin/permissions.md).

<!-- REVIEW (`cpm358`, 2026-12-10): Auf der Doku-Instanz zeigt die Spalte „Scope Details“ für die Geltungsbereiche „All Objects“ und „Object lifecycle“, die keine Details haben, „No permission“ mit einem Verbotssymbol (Screenshot object-tools-permissions.png). Das liest sich wie eine verweigerte Berechtigung. Frage an die Entwicklung, siehe Befunde. -->

## Beziehungen (Relations)

**Beziehungen** zeigt die Beziehungen dieses Objekts zu anderen Objekten und legt neue an.
Siehe [Beziehungen](relations.md).

## Welches Tool wofür

- **Werkzeuge > Verlauf**: Sie wollen wissen, wer was an diesem Objekt geändert hat, zum Beispiel nach einer unerwarteten Änderung.
- **Werkzeuge > Berechtigungen**: Sie wollen prüfen oder klären, wer dieses Objekt lesen oder ändern darf.
- **Werkzeuge > Beziehungen**: Sie wollen sehen oder dokumentieren, wie dieses Objekt von anderen Objekten abhängt.
- Für Attributwerte, IP-Adressen, Verträge usw. nutzen Sie die normalen [Kategorien](categories-and-attributes.md).

## Weiterführende Informationen

- [Objektdetailseite](object-details.md)
- [Beziehungen](relations.md)
- [Obere Leiste](top-bar.md)
- [Berechtigungen](../../admin/permissions.md)
- [Rechte und Berechtigungen](../../admin/rights-and-permissions.md)
