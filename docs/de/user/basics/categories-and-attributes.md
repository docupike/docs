# Kategorien und Attribute

Eine **Kategorie** fasst zusammengehörige Informationen über ein Objekt zusammen, zum Beispiel _Allgemein_, _Standort_, _CPU_, _IP-Netzwerk_ oder _Verträge_.
Die Felder in einer Kategorie sind ihre **Attribute**, zum Beispiel _Name_, _Lebenszyklusphase_ und _Beschreibung_ in _Allgemein_.
Diese Seite erklärt die beiden Arten von Kategorien und wie Sie wählen, welche Kategorien und Attribute Sie sehen.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/ObjectDetails`: `uiConfiguration.js`, `ObjectDetailsSagas.js`, `HideCategoryDialog.js` mit `setUserSetting`; Übersetzungen `modules.object-details.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026; 59 Kategorien, davon 56 Klassen zugewiesen). -->

## Kategorien und Klassen

Jede [Klasse](classes.md) hat ihre eigenen Kategorien.
Ein _Server_ hat zum Beispiel _Formfaktor_, _CPU_, _Speicher_, _IP-Netzwerk_ und _Hostname_; eine _Person_ hat _Adresse und Kontakt_ und _Mitarbeiter_; ein _Netzwerk_ hat _Netzwerkdefinition_, _IP-Adressen_ und _DHCP-Bereiche_.
Manche Kategorien, etwa _Allgemein_, gehören zu jeder Klasse.
Die [Klassenreferenz](class-reference/index.md) listet die Kategorien jeder Standardklasse.

Auf der [Objektdetailseite](object-details.md) listet die Seitenleiste die Kategorien des Objekts unter **Alle Kategorien**, neben jedem Namen die Zahl der Einträge.
Verwandte Kategorien können unter einer Überschrift gruppiert sein, zum Beispiel **Speicher** mit _Controller_, _Geräte_ und _Volumes_.

## Einwertige und mehrwertige Kategorien { #einwertige-vs-mehrwertige-kategorien }

| Art | Enthält | Dargestellt als | Beispiele |
|---|---|---|---|
| **Einwertig** (single-value) | Einen Satz Werte pro Objekt | Formular mit einem Feld je Attribut | _Allgemein_, _Formfaktor_, _Modell_, _Standort_ |
| **Mehrwertig** (multi-value) | Beliebig viele Einträge pro Objekt | Tabelle mit einer Zeile je Eintrag | _CPU_, _Speicher_, _IP-Netzwerk_, _Kontakte_ |

Wie Sie beide Arten bearbeiten, erklärt die Objektdetailseite: [Einwertige Kategorien](object-details.md#einzelwert-kategorien) und [Mehrwertige Kategorien](object-details.md#mehrwert-kategorien).

![Die mehrwertige Kategorie CPU eines Servers mit den Buttons New entry, Delete, Columns und Filters und einer Tabelle mit zwei Intel-Prozessoren in den Spalten Vendor, Model, Clock speed, Cores und Threads.](../../img/user/basics/object-details-multi-value.png)

## Attribute

Ein Attribut hat einen Typ, der bestimmt, wie Sie seinen Wert eingeben, zum Beispiel Text, Zahl, Datum, eine Auswahl aus einer Liste oder ein Verweis auf ein anderes Objekt.

- Pflichtattribute sind mit **Erforderlich** gekennzeichnet; ohne sie speichert i-doit up den Eintrag nicht.
- Manche Attribute füllt i-doit up selbst, sie lassen sich nicht bearbeiten, zum Beispiel _Objekt-ID_, _Erstellt_ oder _Letzte Änderung_.
- Administratoren können Prüfregeln hinterlegen, zum Beispiel ein Muster für Textfelder, siehe [Attributvalidierung](../../admin/attribute-validation.md).

## Wählen, was Sie sehen

Sie können Kategorien und Attribute an Ihre Arbeit anpassen, ohne für andere Benutzer etwas zu ändern.
Alle folgenden Einstellungen werden für Ihr Benutzerkonto gespeichert und gelten für alle Objekte derselben Klasse.

| Was | Wo | Wie |
|---|---|---|
| Kategorien in der Seitenleiste | Zahnrad **Kategorien bearbeiten** neben **Übersicht** | Haken entfernen, **Bestätigen**. Siehe [Kategorien ein- und ausblenden](object-details.md#kategorien-ein-und-ausblenden). |
| Attribute in einer einwertigen Kategorie | Zahnrad **Attribute konfigurieren** neben dem Namen der Kategorie | Haken entfernen, damit Attribute hinter **Anzeigen** verschwinden, **Bestätigen**. Siehe [Angezeigte Attribute wählen](object-details.md#angezeigte-attribute-wahlen). |
| Spalten einer mehrwertigen Kategorie | **Spalten** über der Tabelle | Siehe [Preset-Konfiguration](../finder/preset-configuration.md). |
| Lieblingsattribute | Stern neben dem Attribut | Siehe [Favoriten](favorites.md#lieblingsattribute). |
| Spalten im Finder | Spalten-Voreinstellung des Finders | Siehe [Preset-Konfiguration](../finder/preset-configuration.md). |

![Der Dialog „Edit attributes“ für die Kategorie General mit den sichtbaren Attributen Name, System ID, Lifecycle stage, Purpose, Tags und Description und den ausgeblendeten Attributen Object ID, Documentation state, Class, Created by, Created, Changed by, Last change und Tenant.](../../img/user/basics/object-details-edit-attributes.png)

Ausgeblendete Kategorien und Attribute behalten ihre Daten; sie werden Ihnen nur nicht angezeigt.

## Benutzerdefinierte Kategorien

Administratoren können eigene Kategorien für Informationen anlegen, die die Standardkategorien nicht abdecken, und sie Klassen zuweisen.
Eine benutzerdefinierte Kategorie funktioniert wie eine eingebaute; ihre Attribute können Typen wie Text, Zahl, Datum, Ja/Nein, Auswahl oder Objektverweis haben.
Dafür ist das Recht **Kategorien verwalten** nötig.
Siehe [Kategorie-Builder](../../admin/category-builder.md) und [Benutzerdefinierte Kategorien erstellen](../../admin/custom-categories.md).

## Weiterführende Informationen

- [Objektdetailseite](object-details.md)
- [Klassen](classes.md)
- [Preset-Konfiguration](../finder/preset-configuration.md)
- [Kategorie-Builder](../../admin/category-builder.md)
- [Benutzerdefinierte Kategorien erstellen](../../admin/custom-categories.md)
