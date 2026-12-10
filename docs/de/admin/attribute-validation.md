---
title: Attributvalidierung
description: Validierungen sind additiv. Logische Konflikte zwischen Validierungen können verhindern, dass Benutzer Werte in dieses Attribut eintragen.
lang: de
---

# Attributvalidierung

<!-- REVIEW (`cpm358`, 2026-12-10): neu geschrieben aus dem Code von `4.0.0-rc.5` (`GET /api/v2/property-type` auf der Doku-Instanz, `CqrsIntegrationBundle/ValidationType`, `js/src/pages/Settings/Category/components/AttributeSettingsSidebar`, Übersetzungsschlüssel `categoryBuilder.attributeSettings.validation-rules` und `validator`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Es wurde keine Validierung gespeichert; die Fehlermeldungen stammen aus der Übersetzungsdatei und wurden nicht an einem Objekt gesehen. -->

Eine CMDB ist nur nützlich, wenn die Qualität ihrer Daten bekannt ist.
Validierungen sorgen dafür, dass Werte in einem Attribut Ihren Regeln folgen, zum Beispiel einem Namensschema für Hostnamen, einer Pflicht-Vertragsnummer oder einem Datum, das nicht in der Vergangenheit liegen darf.
Idealerweise stammen diese Regeln aus Ihrem Configuration Management Plan (CMP).

Diese Seite beschreibt, welche Validierungen es gibt, für welche Attributtypen und wie sie sich verhalten.

## Voraussetzungen

- **Lizenz:** Die Metrik **Validierung** muss Teil Ihrer Lizenz sein, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).
    Ohne sie zeigt der Kategorie-Builder den Abschnitt **Validierungen** nicht an.
- **Recht:** **Kategorien verwalten** (_Manage Categories_) in den Rechten **CMDB**, weil Validierungen im [Kategorie-Builder](category-builder.md) eingestellt werden.

## Validierungen einstellen

1. Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **CMDB-Konfiguration > Kategorien**.
2. Wählen Sie die Kategorie aus und klicken Sie auf **Kategorie bearbeiten**, oder legen Sie mit **Neue Kategorie +** eine neue Kategorie an.
3. Klicken Sie im mittleren Bereich auf das Attribut.
4. Stellen Sie rechts unter den **Attribut-Einstellungen** im Abschnitt **Validierungen** die Regeln ein.
5. Klicken Sie auf **Speichern**.

Validierungen lassen sich für benutzerdefinierte Attribute und für die Attribute einstellen, die i-doit up mitbringt.
Sie wirken bei jedem neuen oder geänderten Wert; Benutzer sehen die Fehlermeldung am Feld und können den Eintrag erst speichern, wenn der Wert alle Regeln erfüllt.

![Die Attribute Settings eines Short-text-Attributs mit dem Titel „Contract number“. Unter den Feldern Attribute title, Prefix und Suffix und den Checkboxen Hide attribute und Disable attribute steht der Abschnitt Validations mit dem Text „Validations are additive. Logical conflicts in validations can prevent users from adding values to this attribute.“ Er enthält die General validations „Mark as required“ und „Mark as unique“, die Operator validations Minimum Length und Maximum Length sowie unter Other validations das Feld Regular expression zwischen zwei Schrägstrichen und die Checkbox Case insensitive.](../img/admin/attribute-validation-text.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Ob vorhandene Werte, die gegen eine neu hinzugefügte Regel verstoßen, markiert werden und ob auch Importe und die API geprüft werden, wurde nicht getestet (dafür sind gespeicherte Daten nötig). Die serverseitige Prüfung läuft in `PropertyTypes::validate()`, was dafür spricht, dass auch Schreibzugriffe über die API geprüft werden. -->

## Validierungen sind additiv

Alle Regeln eines Attributs gelten gleichzeitig.
Ein Wert muss jede Regel erfüllen.
Widersprüchliche Regeln, zum Beispiel **Minimale Länge** 10 und **Maximale Länge** 5, machen jede Eingabe unmöglich.
i-doit up prüft die Regeln nicht auf solche Konflikte.

## Gruppen von Validierungen

Der Abschnitt **Validierungen** ordnet die Regeln in drei Gruppen.

### General validations

| Regel | Wirkung | Meldung für Benutzer |
|---|---|---|
| **Als erforderlich markieren. Feld darf nicht leer sein.** | Das Attribut muss einen Wert haben. | _Dieses Feld darf nicht leer sein._ |
| **Als eindeutig markieren. Jeder angegebene Wert muss für dieses Attribut eindeutig sein.** | Kein anderer Eintrag im aktiven Mandanten darf denselben Wert in diesem Attribut haben. Leere Werte werden nicht verglichen. | _Der Wert muss eindeutig sein. Der angegebene Wert existiert bereits._ |

### Operator validations

| Regel | Für Typen | Wirkung | Meldung für Benutzer |
|---|---|---|---|
| **Minimale Länge**, **Maximale Länge** | Kurzer Text | Anzahl der Zeichen. Ein Wert mit genau der minimalen oder maximalen Länge wird akzeptiert. | _Die Mindestlänge beträgt …_ / _Die Maximallänge beträgt …_ |
| **Größer als**, **Kleiner als** | Nummer, Währung | Der Wert muss größer oder kleiner als die angegebene Zahl sein; die Zahl selbst wird nicht akzeptiert. | _Der Wert muss größer als … sein._ / _Der Wert muss kleiner als … sein._ |
| **Gleich**, **Ungleich** | Währung | Der Wert muss genau dem angegebenen Betrag entsprechen oder darf ihm nicht entsprechen. | _Der Wert muss gleich … sein._ / _Der Wert darf nicht gleich … sein._ |
| **Später als**, **Früher als** | Datum, Uhrzeit, Datum und Uhrzeit | Der Wert muss nach oder vor dem angegebenen Datum bzw. der angegebenen Uhrzeit liegen. | zum Beispiel _Das Datum muss nach dem … liegen._ / _Das Datum muss vor dem … liegen._ |

<!-- REVIEW (`cpm358`, 2026-12-10): Beim Typ Date akzeptiert der Code ein Datum, das „Later than“ entspricht, lehnt aber eines ab, das „Earlier than“ entspricht (`GreaterLessThanDateType.php`: Fehler bei `greaterThan > value`, aber bei `lessThan <= value`). Die Entwicklung sollte entscheiden, ob „Later than“ ausschließend gemeint ist; in den Befunden gemeldet. -->

### Other validations

| Regel | Für Typen | Wirkung | Meldung für Benutzer |
|---|---|---|---|
| **Regulärer Ausdruck** | Kurzer Text, Langer Text, Maskierter Text, Nummer, Datum, Uhrzeit, Währung, Einzelauswahl | Der Wert muss dem Muster entsprechen. **Groß-/Kleinschreibung ignorieren** ignoriert Groß- und Kleinschreibung. Leere Werte werden nicht geprüft; kombinieren Sie die Regel mit **Als erforderlich markieren**, wenn das Feld gefüllt sein muss. | _Der Wert muss dem regulären Ausdruck … entsprechen._ |
| **Wochentag** | Datum | Das Datum muss auf einen der ausgewählten Wochentage fallen (Montag bis Sonntag). | _Der ausgewählte Tag muss entweder einer der folgenden sein: … oder …_ / _Der ausgewählte Tag muss ein … sein._ |

Bei einer **Einzelauswahl** wird der reguläre Ausdruck gegen die Beschriftung der gewählten Option geprüft.

## Validierungen je Attributtyp

Nicht jede Regel gibt es für jeden Attributtyp.
Der Kategorie-Builder bietet nur die Regeln des ausgewählten Typs an:

| Attributtyp | Required | Unique | Operator-Validierungen | Regulärer Ausdruck | Wochentag |
|---|---|---|---|---|---|
| Kurzer Text | ja | ja | Minimale Länge, Maximale Länge | ja | |
| Langer Text | ja | ja | | ja | |
| Maskierter Text | ja | ja | | ja | |
| URL | ja | | | | |
| E-Mail | ja | | | | |
| Nummer | ja | ja | Größer als, Kleiner als | ja | |
| Datum | ja | ja | Später als, Früher als | ja | ja |
| Uhrzeit | ja | ja | Später als, Früher als | ja | |
| Datum und Uhrzeit | ja | ja | Später als, Früher als | | |
| Währung | ja | ja | Größer als, Kleiner als, Gleich, Ungleich | ja | |
| Telefonnummer | ja | | | | |
| Dialog+, Mehrfach-Dialog+ | ja | | | | |
| Einzelauswahl | ja | ja | | ja | |
| Mehrfachauswahl | ja | | | | |
| Einzel-Objektbrowser | ja | ja | | | |
| Mehrfach-Objektbrowser | ja | | | | |
| Wahr/Falsch | ja | | | | |
| Farbe | ja | ja | | | |

![Die Attribute Settings eines Date-Attributs. Der Abschnitt Validations bietet „Mark as required“ und „Mark as unique“, die Operator validations „Later than“ und „Earlier than“ mit je einer Datumsauswahl sowie unter Other validations das Feld Regular expression mit der Checkbox Case insensitive und die Auswahl „Day of the week“.](../img/admin/attribute-validation-date.png)

## Reguläre Ausdrücke

i-doit up prüft reguläre Ausdrücke mit den [PCRE](https://www.php.net/manual/de/reference.pcre.pattern.syntax.php)-Funktionen von PHP.
Geben Sie das Muster ohne Begrenzungszeichen ein: Das Feld zeigt die Schrägstriche bereits an, und i-doit up ergänzt sie bei der Prüfung.
Schreiben Sie einen Schrägstrich innerhalb des Musters als `\/`.
Testen Sie das Muster vorab, zum Beispiel auf [regex101](https://regex101.com/) mit der Variante _PCRE2 (PHP)_.

Beispiele:

| Zweck | Muster |
|---|---|
| Hostname in der Form `srv-` gefolgt von drei Ziffern | `^srv-[0-9]{3}$` |
| Vertragsnummer aus zwei Großbuchstaben, einem Bindestrich und sechs Ziffern | `^[A-Z]{2}-[0-9]{6}$` |
| Wert darf keine Leerzeichen enthalten | `^\S+$` |

<!-- REVIEW (`cpm358`, 2026-12-10): `RegexType::buildRegex()` (Zeile 99) ruft `str_ends_with('/', $regex)` mit vertauschten Argumenten auf, sodass immer ein schließender Schrägstrich angehängt wird. Ein Muster, das mit eigenen Schrägstrichen eingegeben wird, zum Beispiel `/^srv/`, wird zu `/^srv//`, das PHP als ungültig ablehnt; eine solche Regel meldet dann nie einen Fehler. Daher der Hinweis, Muster ohne Begrenzungszeichen einzugeben. In den Befunden gemeldet. -->

## Siehe auch

- [Kategorie-Builder](category-builder.md)
- [Benutzerdefinierte Kategorien erstellen](custom-categories.md)
- [Kategorien und Attribute](../user/basics/categories-and-attributes.md)
- [Lizenzen](licenses.md)
