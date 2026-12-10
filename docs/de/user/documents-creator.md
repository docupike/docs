---
title: Documents Creator
description: PDF-Dokumente aus Ihren CMDB-Daten erstellen, als Vorlage wiederverwenden und per E-Mail nach Zeitplan versenden
lang: de
render_macros: false
---

# Documents Creator

<!-- REVIEW (`cpm358`, 2026-12-10): aus dem Code von addon-documents v2.0.1-rc.1 geschrieben (Manifest `public/addon.json`, `frontend/src/pages/*`, `frontend/src/locales/{en,de}.json`, `src/`) und aus dem i-doit-up-Kern 4.0.0-rc.5 (`AutomationBundle`). Bilder folgen, wenn das Add-on auf der Doku-Instanz installiert ist. -->

Der Documents Creator macht aus den Daten Ihrer CMDB PDF-Dokumente, zum Beispiel einen Inventarbericht für ein Audit, eine Übersicht Ihrer Services für die Geschäftsführung oder ein Datenblatt je Server.
Ein Dokument ist eine Vorlage: Es legt Kapitel und Abschnitte fest und bestimmt, welche Objekte und Attribute sie zeigen.
Jedes Mal, wenn Sie das PDF generieren, füllt der Documents Creator die Vorlage mit den aktuellen Daten.
Mailings versenden das PDF per E-Mail, einmalig oder nach Zeitplan.

Diese Seite beschreibt die Seiten des Add-ons, den Aufbau eines Dokuments, die Vorlagensyntax der Markdown-Abschnitte, die Mailings und die Rechte.
Die KI-Funktionen beschreibt [Documents Creator mit KI](documents-creator-ai.md).

## Documents Creator öffnen

Wählen Sie im Hauptmenü **Berichte > Documents Creator**.
Der Eintrag erscheint, wenn das Add-on Documents Creator installiert ist, siehe [Add-on-Verwaltung](../admin/addons.md), und Sie mindestens eines seiner [Rechte](#rechte) haben.

Das Add-on hat drei Seiten:

| Seite | Inhalt |
|---|---|
| **Liste** | Die globalen Dokumente und die Dokumente des aktuellen Mandanten. |
| **Details** | Die Einstellungen und die Mailings eines Dokuments. |
| **Bearbeiten** | Der Editor mit Kapiteln, Abschnitten, Layout, Kopf- und Fußzeile und Mailings. |

Das PDF selbst öffnet sich in einem Vorschau-Dialog, siehe [PDF generieren](#pdf-generieren).

## Globale Dokumente und Mandanten-Dokumente

Die Liste hat links zwei Einträge:

- **Globale Dokumente** stehen in allen Mandanten zur Verfügung.
- **Dokumente von _Mandant_** stehen nur in dem Mandanten zur Verfügung, in dem Sie arbeiten.

Ein globales Dokument ist eine Vorlage, die jeder Mandant nutzen kann.
Die Daten im PDF stammen immer aus dem Mandanten, in dem Sie es generieren.
Ein Mandanten-Dokument ist in anderen Mandanten nicht sichtbar.

## Die Liste der Dokumente

Die Liste zeigt die Dokumente des gewählten Eintrags in einer Tabelle:

| Spalte | Inhalt |
|---|---|
| **Aktionen** | **Öffnen** öffnet die [Detailseite](#die-detailseite), **Bearbeiten** öffnet den [Editor](#dokument-bearbeiten). Das Menü **Mehr** bietet **PDF generieren**, **Duplizieren** und **Löschen**. |
| **Dokumenttitel** | Der Titel des Dokuments. |
| **Erstellt von** | Der Benutzer, der das Dokument erstellt hat. Ohne das Recht, Benutzer zu sehen, zeigt die Zelle, dass Ihnen die Berechtigung fehlt. |
| **Erstellt am** | Datum und Uhrzeit der Erstellung. |
| **Aktive Mailings** | Die Mailings des Dokuments. Nur mit dem Recht _Manage mailings_ sichtbar. |
| **KI** | Ob die KI das Dokument geschrieben hat, siehe [So werden KI-generierte Inhalte gekennzeichnet](documents-creator-ai.md#so-werden-ki-generierte-inhalte-gekennzeichnet). Nur sichtbar, wenn KI verfügbar ist. |

Über der Tabelle stehen die Buttons **Hinzufügen** und **Löschen**.
**Löschen** entfernt nach einer Rückfrage alle markierten Dokumente.

### Dokument hinzufügen

1. Wählen Sie **Globale Dokumente** oder die Dokumente Ihres Mandanten.
2. Klicken Sie auf **Hinzufügen**.
    Ist KI verfügbar, fragt zuerst der Dialog **Dokument erstellen** nach **Leere Vorlage** oder **Mit KI erstellen**; zur KI siehe [Dokument mit KI erstellen](documents-creator-ai.md#dokument-mit-ki-erstellen).
3. Geben Sie im Dialog **Neues Dokument hinzufügen** (bei globalen Dokumenten: **Neues globales Dokument hinzufügen**) einen **Dokumenttitel** ein.
4. Geben Sie optional eine **Beschreibung** mit bis zu 300 Zeichen ein.
5. Bestätigen Sie.

Das neue Dokument öffnet sich im Editor.
Es beginnt mit zwei Kapiteln:

- **Titelseite** mit einer Überschrift, die den Dokumenttitel trägt, einer leeren zweiten Überschrift und einem Markdown-Abschnitt, der Ersteller und Erstellungsdatum ausgibt.
- **Inhaltsverzeichnis**.

### Dokument duplizieren

1. Öffnen Sie in der Liste in der Zeile des Dokuments **Mehr** und wählen Sie **Duplizieren**.
2. Prüfen Sie im Dialog **Dokument duplizieren** den **Dokumenttitel** (vorbelegt: der Titel mit dem Zusatz _(Kopie)_) und die **Beschreibung**.
3. Wählen Sie unter **In Mandant duplizieren** den Eintrag **Globale Dokumente (für alle Mandanten verfügbar)** oder einen Mandanten.
4. Bestätigen Sie.

So machen Sie aus einem Mandanten-Dokument ein globales Dokument oder kopieren ein Dokument in einen anderen Mandanten.

### Dokument löschen

Wählen Sie in der Zeile des Dokuments **Mehr > Löschen**, oder markieren Sie mehrere Dokumente und klicken Sie über der Tabelle auf **Löschen**.
Bestätigen Sie mit **Ja, löschen**.
Die mit dem Dokument gespeicherten Bilder werden mitgelöscht.

## Die Detailseite

**Öffnen** in der Liste führt zur Detailseite eines Dokuments.
Ihr Kopf zeigt den Titel, darunter _Globales Dokument_ oder _Mandanten-Dokument_, und die Buttons **Bearbeiten**, **Löschen** und **PDF generieren**.

Links hat **Übersicht** zwei Einträge:

- **Dokument** zeigt die **Dokumenteinstellungen**: **Dokumenttitel**, **Beschreibung** und, falls die KI Inhalte geschrieben hat, das Feld **KI** mit der Kennzeichnung.
- **Mailings** zeigt die Mailings des Dokuments, siehe [Mailings](#mailings).

Der Zurück-Pfeil führt zur Liste.

## PDF generieren

**PDF generieren** finden Sie in der Liste (**Mehr**), auf der Detailseite und im Editor.

1. Klicken Sie auf **PDF generieren**.
    Der Dialog **PDF-Dokument generieren** zeigt den Fortschritt.
    Je nach Dokumentgröße kann das eine Weile dauern; **Abbrechen** beendet die Generierung.
2. Die Vorschau **PDF "_Titel_" Vorschau** zeigt das fertige PDF.
3. Klicken Sie auf **Herunterladen**, um die Datei zu speichern, oder auf **Schließen**.

Im Editor verwendet **PDF generieren** den aktuellen Stand des Editors, auch Änderungen, die Sie noch nicht gespeichert haben.

Kann ein Abschnitt nicht verarbeitet werden, erscheint die Meldung _Das Dokument kann nicht generiert werden_.
Im Editor tragen die betroffenen Kapitel ein Warnsymbol, und die Abschnitte zeigen _Bitte überprüfen Sie den Abschnitt auf Fehler_.

## Dokument bearbeiten

**Bearbeiten** öffnet den Editor.
Der Kopf zeigt **Dokument _Titel_ bearbeiten**, die Buttons **Speichern** und **PDF generieren** und den Zurück-Pfeil.

Die linke Spalte hat zwei Teile:

- **Dokumenteinstellungen** mit **Titel und Beschreibung**, **Format und Layout**, **Kopf- und Fußzeile** und **Mailings**.
- **Kapitel** mit den Kapiteln des Dokuments und dem Button **Hinzufügen**.

Wählen Sie ein Kapitel, um seine Abschnitte in der Mitte zu bearbeiten.
Die rechte Spalte zeigt dann die Einstellungen des gewählten Kapitels oder Abschnitts.

Änderungen an Kapiteln und Abschnitten werden erst mit **Speichern** wirksam.
Verlassen Sie den Editor mit ungespeicherten Änderungen, fragt i-doit up nach (_Sie verlieren alle nicht gespeicherten Änderungen._).
Änderungen unter **Titel und Beschreibung** werden sofort gespeichert (_Dokument gespeichert_).

### Format und Layout

**Format und Layout** legt das Seitenformat für das ganze Dokument fest:

| Feld | Werte |
|---|---|
| **Ausrichtung** | Hochformat (**Portrait**) oder Querformat (**Landscape**). |
| **Format** | A4 (Standard), die ISO-Formate A0 bis A6, B0 bis B6, C0 bis C6, 4A0 und 2A0 oder ein eigenes Format (**Custom format**) mit **Breite** und **Höhe**. |
| **Ränder** | **Oben**, **Links**, **Rechts**, **Unten** in Millimetern; Standard jeweils 20. |

Ein Kapitel verwendet dieses Format, es sei denn, Sie wählen in seinen Einstellungen **Layout bearbeiten** und wechseln von **Standardformat und -layout verwenden** zu **Definiertes Format und Layout für Kapitel verwenden**.

### Kopf- und Fußzeile

Schalten Sie unter **Kopf- und Fußzeile** die Option **Kopfzeile zum Dokument hinzufügen** oder **Fußzeile zum Dokument hinzufügen** ein.
Für jeden Bereich legen Sie fest:

- **Höhe**.
- **Text** mit Markdown; **Text-Editor** öffnet einen Editor mit Werkzeugleiste und Vorschau, **Unterstütztes Markdown anzeigen** zeigt die unterstützte Syntax.
- **Bild**, hochgeladen per Drag-and-drop oder **Datei auswählen**, mit Ausrichtung und Größe.
- **Seitennummerierung**: Seitenzahlen in Kopf- oder Fußzeile und ihre **Position**.

Jedes Kapitel kann Kopf- oder Fußzeile mit **Kopfzeile vom Kapitel ausschließen** und **Fußzeile vom Kapitel ausschließen** weglassen.

### Kapitel

Die Liste unter **Kapitel** zeigt alle Kapitel in der Reihenfolge des PDFs.

- **Hinzufügen > Manuell hinzufügen** öffnet **Neues Kapitel hinzufügen**; geben Sie einen **Kapiteltitel** ein.
    **Hinzufügen > Mit KI generieren** beschreibt [Kapitel mit KI generieren](documents-creator-ai.md#kapitel-mit-ki-generieren).
- Ziehen Sie ein Kapitel, um es zu verschieben, oder nutzen Sie **Reihenfolge ändern** mit **Ganz nach oben**, **Nach oben**, **Nach unten** und **Ganz nach unten**.
- Das Papierkorb-Symbol löscht ein Kapitel nach einer Rückfrage.
    Das **Inhaltsverzeichnis** lässt sich nicht löschen (_Standardkapitel kann nicht gelöscht werden_); schalten Sie es stattdessen aus.
- Das Stift-Symbol neben dem Kapiteltitel benennt das Kapitel um.
- Ein durchgestrichenes Auge kennzeichnet ein Kapitel, das nicht ins PDF übernommen wird.

Das **Inhaltsverzeichnis** hat eigene Einstellungen: **Inhaltsverzeichnis zum Dokument hinzufügen** schaltet es ein oder aus, **Titel** legt seine Überschrift fest, **Aus Inhaltsverzeichnis ausschließen** lässt seinen eigenen Eintrag weg, und **Kopfzeile vom Inhaltsverzeichnis ausschließen** und **Fußzeile vom Inhaltsverzeichnis ausschließen** lassen Kopf- und Fußzeile weg.

### Abschnitte

Ein Kapitel besteht aus Abschnitten.
Klicken Sie am Ende eines Kapitels auf **Hinzufügen** und wählen Sie die Art des Abschnitts:

| Abschnitt | Inhalt |
|---|---|
| **Markdown** | Text in Markdown mit der [Vorlagensyntax](#markdown-abschnitte-und-vorlagen), zum Beispiel Tabellen, die aus der CMDB gefüllt werden. |
| **Überschrift** | Eine Überschrift der Größe H1, H2 oder H3 mit Ausrichtung. |
| **Objektdetails** | Ein Datenblatt je Objekt: eine Zeile je Attribut. |
| **Benutzerdefinierte Tabelle** | Eine Tabelle mit einer Zeile je Objekt und einer Spalte je Attribut. |

Jeder Abschnitt hat ein Symbol, um seine Position zu ändern, und ein Papierkorb-Symbol (_Abschnitt löschen?_).

### Objektdetails und benutzerdefinierte Tabellen

Beide Abschnitte zeigen Objekte Ihrer CMDB.
Sie legen zwei Dinge fest:

1. **Datenquelle**: Klicken Sie auf **Datenquelle bearbeiten**.
    Der Dialog erklärt: _Die Objekte in Ihrer Datenbank dienen als Datenquelle._
    Mit **Bedingung hinzufügen** filtern Sie, zum Beispiel nach Klasse oder nach einem Attributwert; mehrere Bedingungen werden mit UND oder ODER verknüpft.
    **Objekte finden** und die **Objektvorschau** zeigen, welche Objekte passen.
2. **Attribute**: Klicken Sie auf **Attribute hinzufügen** und wählen Sie die Attribute, die erscheinen sollen.
    Neue Abschnitte beginnen mit dem Titel und der Klasse des Objekts.

Für eine benutzerdefinierte Tabelle empfiehlt der Documents Creator höchstens sechs Attribute, damit die Tabelle im PDF lesbar bleibt.

Dokumente aus früheren Versionen können zusätzlich den Abschnitt **Text** enthalten.
Er funktioniert wie ein Markdown-Abschnitt mit Platzhaltern (**Daten hinzufügen**: **Datenquelle verknüpfen**, **Autor**, **Datum und Uhrzeit**, **Datum**) und lässt sich weiter bearbeiten, aber nicht mehr neu hinzufügen.

## Markdown-Abschnitte und Vorlagen

Ein Markdown-Abschnitt enthält Markdown und die Vorlagensprache Twig.
Beim Generieren des PDFs wertet der Documents Creator die Vorlage aus und liest die Daten aus der CMDB.

- **Markdown-Editor** öffnet einen Editor mit Werkzeugleiste (fett, kursiv, Überschriften, Listen, Tabelle, Codeblock und mehr).
    **Objektabfrage** fügt einen Abfrageblock ein; **✎ Abfrage bearbeiten** öffnet den Dialog **Objektabfrage bearbeiten**, in dem Sie **Spalten** (Attribute) und **Filter** auswählen, statt die Abfrage zu schreiben.
- **Syntax-Hilfe** öffnet die Referenz **Hilfe zur Markdown-Vorlagensyntax** mit Beispielen.

Die Vorlagensprache bietet:

| Element | Bedeutung |
|---|---|
| `{{ title }}`, `{{ creator }}`, `{{ creation_date }}`, `{{ creation_datetime }}` | Dokumenttitel, Name des Benutzers, der das Dokument erstellt hat, Erstellungsdatum, Erstellungsdatum und -uhrzeit. |
| `object.find` | Abfrage-Builder für Objekte: `.filter()` schränkt die Objekte ein, `.with(Kategorie, [Felder])` wählt die Attribute einer Kategorie, `.execute()` führt die Abfrage aus. |
| `f.eq`, `f.neq`, `f.like`, `f.lt`, `f.gt`, `f.in`, `f.range`, `f.and`, `f.or`, `f.not`, … | Filterkriterien für `.filter()`. |
| `findClasses()`, `findClassesByName()` | Die Klassen der CMDB lesen. |
| `{% if %}`, `{% for %}`, `{% set %}`, Filter wie `upper`, `date`, `default` | Twig-Grundlagen: Bedingungen, Schleifen, Variablen, Formatierung. |

Beispiel aus der Syntax-Hilfe, eine Tabelle der Server mit ihren CPU-Kernen:

```twig
{% set servers = object.find
    .filter(f.eq('cmdb.general.classification', 'server-class-id'))
    .with('cmdb.general', ['title', 'description', 'purpose'])
    .with('cmdb.cpu', ['cores', 'vendor', 'model'])
    .execute() %}

| Name | Description | CPU Cores |
|------|-------------|-----------|
{% for server in servers %}
{% set entry = server.data['cmdb.general'][0].data %}
{% set cpuEntry = server.data['cmdb.cpu'][0].data %}
| {{ entry.title }} | {{ entry.description }} | {{ cpuEntry.cores }} |
{% endfor %}
```

Jedes Objekt liefert seine Daten je Kategorie unter `data`; ein Kategorieeintrag ist eine Liste, einwertige Kategorien lesen Sie deshalb mit `[0]`.

## Mailings

Ein Mailing versendet das PDF eines Dokuments per E-Mail an feste Empfänger, einmalig oder wiederholt.
Die Mailings eines Dokuments verwalten Sie auf seiner Detailseite unter **Mailings** oder im Editor unter **Dokumenteinstellungen > Mailings**.

Die Seite **Mailings** _im aktuellen Mandanten_ listet die Mailings des Dokuments in dem Mandanten, in dem Sie arbeiten.
Ein globales Dokument kann deshalb in jedem Mandanten eigene Mailings haben.

| Spalte | Inhalt |
|---|---|
| **Aktionen** | Das Info-Symbol öffnet die Details des Mailings; das Pause- oder Play-Symbol pausiert oder startet es. |
| **Name** | Der Mailing-Titel. |
| **Status** | **Aktiv**, **Pausiert** oder **Abgeschlossen** (keine weitere Ausführung: Das Enddatum ist vorbei oder eine einmalige Ausführung hat stattgefunden). |
| **Letzte Ausführung**, **Nächste Ausführung** | Datum und Uhrzeit. |
| **Wiederholungsoption** | Der Zeitplan in Worten. |
| **Empfänger** | Die E-Mail-Adressen. |

### Mailing hinzufügen

1. Öffnen Sie **Mailings** und klicken Sie auf **Hinzufügen**.
    Der Dialog **Neues Mailing hinzufügen** öffnet sich.
2. Geben Sie die E-Mail-Einstellungen ein:
    - **Mailing-Titel** (Pflicht).
    - **Empfänger** (Pflicht): Geben Sie eine E-Mail-Adresse ein und wählen Sie sie aus; wiederholen Sie das für weitere Empfänger.
    - **Betreff** (Pflicht). Unter diesem Namen hängt das PDF an der E-Mail.
    - **Nachricht** (Pflicht, bis zu 10.000 Zeichen). Sie ist mit einem kurzen Standardtext vorbelegt.
3. Klicken Sie auf **Weiter**.
4. Legen Sie den Zeitplan fest:
    - **Ausführungsdatum**: Datum und Uhrzeit der ersten Ausführung (Pflicht).
    - **Ausführung wiederholen**: Für ein einmaliges Mailing ausschalten.
    - **Enddatum der Ausführung**: optional; ohne Enddatum wiederholt sich das Mailing, bis Sie es pausieren oder löschen.
    - **Mailing wiederholen alle:** eine Zahl und **Tag**, **Woche**, **Monat** oder **Jahr**.
        Bei **Woche** wählen Sie unter **Jede Woche wiederholen am:** mindestens einen Wochentag.
        Bei **Monat** wählen Sie unter **Jeden Monat wiederholen am:** einen Tag des Monats oder einen Wochentag, zum Beispiel den ersten Montag oder den letzten Freitag des Monats.
5. Klicken Sie auf **Speichern**.

Neue Mailings sind sofort aktiv.

### Mailings anzeigen, ändern, pausieren und löschen

Das Info-Symbol in der Zeile öffnet die Details eines Mailings mit drei Einträgen:

- **E-Mail-Einstellungen**: Titel, Empfänger, Betreff und Nachricht; **Bearbeiten** öffnet **E-Mail-Einstellungen bearbeiten**.
- **Zeitplan**: Status, **Ausführungsdatum**, **Enddatum der Ausführung**, **Nächste Ausführung** und die Wiederholung; **Zeitplan bearbeiten** ändert ihn, der Pause- oder Play-Button pausiert oder startet das Mailing.
- **Protokolle**: eine Zeile je Ausführung mit **Ausführung** (Zeitpunkt), **Status** (**Abgeschlossen**, **Ausstehend**, **Fehlgeschlagen**), **Empfänger** und **Systemanmerkung**, zum Beispiel die Adressen, an die die E-Mail nicht gesendet werden konnte.

Um ein Mailing zu pausieren oder zu starten, klicken Sie auf das Pause- oder Play-Symbol und bestätigen.
Um Mailings zu löschen, markieren Sie sie und klicken auf **Löschen**.

### So läuft ein Mailing ab

Zum Ausführungszeitpunkt generiert i-doit up das PDF des Dokuments im Mandanten des Mailings und versendet je Empfänger eine E-Mail mit dem PDF als Anhang.
Das PDF entsteht mit den Rechten des Benutzers, der das Mailing angelegt hat; es enthält also die Daten, die dieser Benutzer sehen darf.
Adressen, die keine gültigen E-Mail-Adressen sind, werden übersprungen und im Protokoll vermerkt.
Die Ausführung gilt als fehlgeschlagen, wenn die E-Mail an keinen Empfänger gesendet werden konnte.

Die Mailings werden als Automatisierungen von i-doit up gespeichert und von i-doit up ausgeführt, siehe das Recht **Automatisierung** in [Rechte und Berechtigungen](../admin/rights-and-permissions.md).

## Rechte

Vergeben Sie die Rechte unter **Einstellungen > Benutzerverwaltung > Rechte**, Thema **Add-on-Rechte > Documents Creator**, siehe [Rechte und Berechtigungen](../admin/rights-and-permissions.md).
Die Rechte heißen auch in der deutschen Oberfläche englisch.

| Recht | Erlaubt |
|---|---|
| **Download documents** | Liste und Detailseiten öffnen, das PDF generieren, als Vorschau ansehen und herunterladen. |
| **Manage documents** | Zusätzlich Dokumente hinzufügen, bearbeiten, duplizieren und löschen. |
| **Manage mailings** | Die Mailings der Dokumente und die Spalte **Aktive Mailings** sehen; Mailings hinzufügen, ändern, pausieren, starten und löschen. |
| **Use AI features** | Die KI-Funktionen nutzen, siehe [Documents Creator mit KI](documents-creator-ai.md). Das Recht ergänzt die anderen; um Dokumente mit KI zu erstellen oder zu ändern, braucht ein Benutzer zusätzlich **Manage documents**. |

Ein Benutzer ohne eines dieser Rechte sieht statt der Liste den Hinweis _Eingeschränkte Berechtigung_.
Klicken Sie auf eine Aktion, die Ihre Rechte nicht abdecken, erscheint die Meldung _Eingeschränkte Berechtigung_.

## Grenzen

- Die Beschreibung eines Dokuments fasst bis zu 300 Zeichen, die Nachricht eines Mailings bis zu 10.000 Zeichen.
- Ein Mailing braucht mindestens eine gültige E-Mail-Adresse.
- Ein Mailing läuft mit den Rechten des Benutzers, der es angelegt hat; verliert dieser Benutzer Rechte, ändert sich das PDF des Mailings entsprechend.
- Das PDF eines globalen Dokuments enthält die Daten des Mandanten, in dem es generiert wird; bei Mailings die des Mandanten des Mailings.
- Große Dokumente brauchen länger zum Generieren.

## Weiterführende Informationen

- [Documents Creator mit KI](documents-creator-ai.md): Dokumente erstellen, Kapitel generieren und Texte verbessern mit KI.
- [Rechte und Berechtigungen](../admin/rights-and-permissions.md): die Rechte des Documents Creator vergeben.
- [Add-on-Verwaltung](../admin/addons.md): Add-ons installieren und aktivieren.
- [Report Manager](reporting/report-manager.md): tabellarische Berichte ohne PDF-Layout.
