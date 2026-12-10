# Kategorie-Builder

<!-- REVIEW (`cpm358`, 2026-12-10): neu geschrieben aus dem Code von `4.0.0-rc.5` (`js/src/pages/Settings/Category`, `routes/settings/index.yaml`, `GET /api/v2/property-type`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die Screenshots zeigen ungespeicherte Zustände: Auf der Instanz wurde nichts gespeichert, daher sind die Speicher-Benachrichtigungen, das Fehlerbanner und der Dialog „Save changes and delete attributes“ nur aus dem Code beschrieben. -->

Der **Kategorie-Builder** ist der Editor für Kategorien in i-doit up.
Mit ihm legen Sie eine [benutzerdefinierte Kategorie](custom-categories.md) an und ändern die Attribute einer vorhandenen Kategorie, auch der Kategorien, die i-doit up mitbringt.
Diese Seite beschreibt die Oberfläche, die Attributtypen und die Attributeinstellungen.
Die Validierungen eines Attributs haben eine eigene Seite, [Attributvalidierung](attribute-validation.md).

## Voraussetzungen

- **Recht:** Sie benötigen das Recht **Kategorien verwalten** (_Manage Categories_) in den Rechten **CMDB**, siehe [Rechte und Berechtigungen](rights-and-permissions.md).
    Der Kategorie-Builder und die Liste **Einstellungen > CMDB-Konfiguration > Kategorien** sind nur mit diesem Recht erreichbar.
- **Lizenz:** Das Anlegen von Kategorien und Attributen ist durch die Metriken **Benutzerdefinierte Kategorien** und **Benutzerdefinierte Attribute** begrenzt, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).
    Ist ein Limit erreicht, sind **Neue Kategorie** und die Buttons der Attributtypen deaktiviert.
    Der Abschnitt **Validierungen** erscheint nur, wenn die Lizenz die Metrik **Validierung** enthält.

## Kategorie-Builder öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **CMDB-Konfiguration > Kategorien**.

- Um eine Kategorie anzulegen, klicken Sie über der Liste auf **Neue Kategorie +**.
    Der Kategorie-Builder öffnet sich mit der Überschrift **Kategorie erstellen**.
- Um eine Kategorie zu ändern, wählen Sie sie in der Liste aus und klicken neben ihrem Namen auf **Kategorie bearbeiten**.
    Der Kategorie-Builder öffnet sich mit der Überschrift **Kategorie bearbeiten**.

Der Pfeil neben der Überschrift führt zur vorherigen Seite zurück.
Verlassen Sie den Kategorie-Builder mit ungespeicherten Änderungen, fragt i-doit up: _Alle nicht gespeicherten Änderungen gehen verloren. Möchten Sie diese Seite wirklich verlassen?_

## Aufbau

![Der Kategorie-Builder für eine neue Kategorie mit dem Namen „Maintenance contract“. Links stehen die Felder Name, Type (Single value) und Classes, darunter die Überschrift „Add attribute to category“ mit Buttons für die Attributtypen, gruppiert nach Text attributes, Number attributes und Pulldown attributes. Der mittlere Bereich zeigt den Namen der Kategorie und das Banner „Start building your category“. Rechts steht im Bereich „Attribute Settings“ der Hinweis „Select an attribute to see and adjust its setting.“](../img/admin/category-builder-new.png)

Der Kategorie-Builder hat drei Bereiche:

| Bereich | Inhalt |
|---|---|
| Links | Die Einstellungen der Kategorie und die Buttons, mit denen Sie Attribute hinzufügen. |
| Mitte | Die Attribute der Kategorie in der Reihenfolge, in der Benutzer sie sehen. Klicken Sie ein Attribut an, um es auszuwählen. |
| Rechts, **Attribut-Einstellungen** | Die Einstellungen und Validierungen des ausgewählten Attributs. |

**Speichern** neben der Überschrift speichert die Kategorie mit allen Attributen.
Vor dem Klick auf **Speichern** wird nichts gespeichert.

## Kategorie-Einstellungen

| Feld | Beschreibung |
|---|---|
| **Name** | Pflichtfeld, höchstens 255 Zeichen. Bei Kategorien, die i-doit up mitbringt, lässt sich der Name nicht ändern. |
| **Typ** | **Einzelwert**: ein Satz Werte je Objekt. **Mehrwert**: eine Liste von Einträgen je Objekt. Der Typ lässt sich nur ändern, solange die Kategorie keine Attribute hat. |
| **Benutzer kann mehrere Einträge gleichzeitig erstellen** | Nur bei **Mehrwert**. Erlaubt Benutzern, mehrere Einträge in einem Schritt anzulegen. |
| **Klassen** | Die [Klassen](../user/basics/classes.md), deren Objekte die Kategorie zeigen. Sie können die Kategorie auch später Klassen zuordnen, siehe [Benutzerdefinierte Klassen erstellen](custom-classes.md#kategorien-zuordnen-oder-entfernen). |

Die Buttons der Attributtypen erscheinen, sobald die Kategorie einen Namen hat.
Bis dahin fordert das Banner _Erste Schritte_ zur Eingabe des Namens auf.

## Attributtypen

Klicken Sie unter **Attribut zur Kategorie hinzufügen** auf einen Button, um ein Attribut dieses Typs am Ende der Liste hinzuzufügen.
Das neue Attribut ist sofort ausgewählt, sodass Sie rechts seinen Titel eingeben können.

| Gruppe | Button | Eingabe für Benutzer | Typspezifische Einstellungen |
|---|---|---|---|
| Textattribute | **Kurzer Text** | Eine Zeile Text | **Präfix**, **Suffix** |
| | **Langer Text** | Mehrere Zeilen Text | keine |
| | **Maskierter Text** | Text, der maskiert angezeigt wird, zum Beispiel ein Passwort | **Präfix**, **Suffix** |
| | **URL** | Eine Webadresse | keine |
| | **E-Mail** | Eine E-Mail-Adresse | keine |
| Zahlenattribute | **Nummer** | Eine Zahl | **Präfix**, **Suffix** |
| | **Datum** | Ein Datum (`YYYY-MM-DD`) | keine |
| | **Uhrzeit** | Eine Uhrzeit | keine |
| | **Datum und Uhrzeit** | Ein Datum mit Uhrzeit | keine |
| | **Währung** | Ein Betrag | **Währung**, **Als Präfix anzeigen** |
| | **Telefonnummer** | Eine Telefonnummer | keine |
| Pulldown-Attribute | **Dialog+** | Ein Wert aus einer Liste, die Benutzer erweitern können | **Pulldown-Optionen** |
| | **Mehrfach-Dialog+** | Mehrere Werte aus einer Liste, die Benutzer erweitern können | **Pulldown-Optionen** |
| | **Einzelauswahl** | Ein Wert aus einer festen Liste | **Pulldown-Optionen** |
| | **Mehrfachauswahl** | Mehrere Werte aus einer festen Liste | **Pulldown-Optionen** |
| Objektreferenzattribute | **Einzel-Objektbrowser** | Eine Verknüpfung zu einem Objekt | **Klassen für Objektbereich** |
| | **Mehrfach-Objektbrowser** | Verknüpfungen zu mehreren Objekten | **Klassen für Objektbereich** |
| Andere Attribute | **Wahr/Falsch** | Ja oder Nein | **Wahrer Wert**, **Falscher Wert** (Standard _Ja_ und _Nein_) |
| | **Farbe** | Eine Farbe | keine |

<!-- REVIEW (`cpm358`, 2026-12-10): Der Unterschied zwischen „Dialog+“ (Benutzer erweitern die Liste) und „Single select pulldown“ (feste Liste) ist aus den Namen und aus i-doit geschlossen; die Options-Komponenten `DialogPlusOptions` und `SingleSelectOptions` wurden nicht bis in die Objektansicht verfolgt. -->

**Klassen für Objektbereich** beschränkt die auswählbaren Objekte auf die gewählten Klassen.
Ist keine Klasse ausgewählt, können Benutzer jedes Objekt auswählen, für das sie Berechtigungen oder Rechte haben.

Welche Validierungen es gibt, hängt vom Typ ab, siehe [Attributvalidierung](attribute-validation.md#validierungen-je-attributtyp).

## Attributeinstellungen

![Der Kategorie-Builder mit drei neuen Attributen: Date, Number und Short text. Das Short-text-Attribut ist ausgewählt und hat den Titel „Contract number“. Rechts zeigen die Attribute Settings die Felder Attribute title, Prefix und Suffix, die Checkboxen Hide attribute und Disable attribute sowie den Abschnitt Validations mit General validations, Operator validations (Minimum Length, Maximum Length) und Other validations (Regular expression, Case insensitive).](../img/admin/category-builder-attribute.png)

| Einstellung | Beschreibung |
|---|---|
| **Attributtitel** | Pflichtfeld für neue Attribute, höchstens 255 Zeichen. Wird als Beschriftung des Feldes angezeigt. Bei Attributen, die i-doit up mitbringt, ist der Titel fest. |
| Typspezifische Einstellungen | Siehe die Tabelle [Attributtypen](#attributtypen). |
| **Attribut ausblenden** | Blendet das Attribut aus. In der Kategorienliste stehen ausgeblendete Attribute unter **Verborgene Attribute**. |
| **Attribut deaktivieren** | Deaktiviert das Attribut. Nicht verfügbar für Attribute, die i-doit up voraussetzt. |
| **Validierungen** | Regeln, die ein Wert erfüllen muss, siehe [Attributvalidierung](attribute-validation.md). |

<!-- REVIEW (`cpm358`, 2026-12-10): Was „Hide attribute“ und „Disable attribute“ für Benutzer am Objekt ändern (im Kategorieformular ausgeblendet, in Reports und API erhalten oder nicht, vorhandene Werte), wurde auf der Instanz nicht geprüft, weil dafür gespeichert werden müsste. Code: `GeneralSettings.tsx` setzt `hidden` und `status` (`STATUS_INACTIVE`). -->

Im mittleren Bereich zeigt ein ausgeblendetes Attribut ein Augensymbol und ein deaktiviertes Attribut einen durchgestrichenen Kreis.

## Attribute anordnen und entfernen

- **Reihenfolge ändern:** Ziehen Sie ein Attribut am Griff auf seiner linken Seite an die neue Position.
- **Neues Attribut entfernen:** Klicken Sie auf das Papierkorbsymbol des Attributs.
    Es verschwindet sofort, weil es nie gespeichert wurde.
- **Gespeichertes benutzerdefiniertes Attribut entfernen:** Klicken Sie auf das Papierkorbsymbol des Attributs.
    Das Attribut wird zum Löschen markiert, und das Banner _Attribut wird nach dem Speichern dauerhaft aus dieser Kategorie gelöscht._ erscheint.
    **Wiederherstellen** hebt die Markierung auf.
    Beim Klick auf **Speichern** listet der Dialog **Änderungen speichern und Attribute löschen** die Attribute auf und warnt, dass sich das nicht rückgängig machen lässt.

Attribute, die i-doit up mitbringt, sind als **System attribute** gekennzeichnet und lassen sich nicht entfernen.

!!! warning "Datenverlust"
    Wenn Sie ein Attribut löschen, werden seine Werte in allen Objekten gelöscht.
    Das kann zu Datenverlust oder Abhängigkeitsproblemen führen und lässt sich nicht rückgängig machen.

## Mitgelieferte Kategorien ändern

Mit **Kategorie bearbeiten** öffnen Sie jede Kategorie, auch die Kategorien, die i-doit up mitbringt, zum Beispiel **Vertrag**.

![Der Kategorie-Builder mit der Überschrift „Edit category“ für die Kategorie Contract. Das Feld Name zeigt „Contract“ und lässt sich nicht ändern, das Feld Classes enthält die Klasse Contract. Jedes Attribut in der Mitte ist mit einem Schloss als „System attribute“ gekennzeichnet. Das Attribut Contract ID ist ausgewählt, und die Attribute Settings rechts zeigen den festen Titel, die Checkboxen Hide attribute und Disable attribute sowie die Validierungen Minimum Length, Maximum Length und Regular expression.](../img/admin/category-builder-standard-category.png)

Bei einer solchen Kategorie können Sie:

- sie weiteren Klassen zuordnen oder Klassen entfernen,
- ihre Attribute umsortieren, ausblenden oder deaktivieren,
- ihren Attributen Validierungen hinzufügen,
- benutzerdefinierte Attribute hinzufügen.

Sie können die Kategorie nicht umbenennen, ihren Typ nicht ändern und ihre Systemattribute nicht entfernen.

<!-- REVIEW (`cpm358`, 2026-12-10): Ob benutzerdefinierte Attribute an mitgelieferten Kategorien für Kunden vorgesehen sind und Updates überstehen, ist eine Produktentscheidung (Martin). Der Code erlaubt es: Die Attribut-Buttons erscheinen bei jeder vorhandenen Kategorie (`CategorySettings.tsx`, Bedingung `title || attributesCount > 0 || !isNew`). -->

## Speichern

Klicken Sie auf **Speichern**.
Bevor etwas gesendet wird, prüft i-doit up den Namen der Kategorie und die Titel aller Attribute.
Fehlt einer oder ist er zu lang, erscheint die Benachrichtigung **Speichern fehlgeschlagen**, und die Felder werden markiert.

Nach dem Speichern erscheint die Benachrichtigung **Kategorie erstellt** oder **Kategorie aktualisiert**.
Eine neue Kategorie steht danach in der Liste **Einstellungen > CMDB-Konfiguration > Kategorien**, in der Gruppe **Klassen zugewiesen** oder **Noch nicht Klassen zugewiesen**.

## Grenzen und Fallstricke

- Der Typ einer Kategorie (**Einzelwert** oder **Mehrwert**) ist gesperrt, sobald die Kategorie ein Attribut hat.
    Legen Sie den Typ zuerst fest.
- Eine Kategorie ohne Klassen erscheint an keinem Objekt.
- Validierungen erscheinen und wirken nur, wenn die Lizenz **Validierung** enthält.

<!-- REVIEW (`cpm358`, 2026-12-10): Auf der Doku-Instanz zeigen die Attribute Settings eines neuen „Long text“-Attributs den Text „Component not found“ (Screenshot `shots/B/b8_Long_text.png`). Ursache im Code: `GET /api/v2/property-type` liefert `docu.control.options.MultiLineTextOptions`, das in `js/src/controls/Options/index.ts` nicht exportiert wird. In den Befunden für die Entwicklung gemeldet. -->

## Siehe auch

- [Benutzerdefinierte Kategorien erstellen](custom-categories.md)
- [Attributvalidierung](attribute-validation.md)
- [Benutzerdefinierte Klassen erstellen](custom-classes.md)
- [Klassen und Kollektionen verwalten](class-collection-management.md)
- [Kategorien und Attribute](../user/basics/categories-and-attributes.md)
