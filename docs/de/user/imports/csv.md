---
title: CSV-Import
description: Daten aus einer CSV-Datei importieren
lang: de
---

# CSV-Import

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von 4.0.0-rc.5 (`js/src/pages/Import`, `src/Bundles/ImportBundle`, Übersetzungen `src/Bundles/ImportBundle/Resources/translations/messages.en.json`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026; der Dialog wurde bis zur Dateiauswahl geöffnet, nichts wurde importiert). Die bisherigen festen Grenzen (128 MB, 250 Zeilen) sind in 4.0 nicht fest: Die Größe ergibt sich aus der Serverkonfiguration, die Anzahl der Zeilen aus der Lizenz. -->

Der CSV-Import legt Objekte einer Klasse aus einer CSV-Datei („comma-separated values“, durch Kommas getrennte Werte) an oder aktualisiert sie.
Ein Dialog mit sechs Schritten führt Sie vom Hochladen bis zum Start des Imports.

## Voraussetzungen

- **Recht:** Sie benötigen das Recht **Verarbeiten** in den Rechten **Importieren** von i-doit up, siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).
    Ohne dieses Recht zeigt i-doit up _Eingeschränkte Rechte: Sie haben nicht die erforderlichen Rechte, um diesen Vorgang auszuführen_.
- **Lizenz:** Der CSV-Import ist eine Funktion der Lizenz.
    Enthält die Lizenz ihn nicht, ist der Button **Import aus CSV-Datei** deaktiviert und sein Tooltip erklärt die Grenze, siehe [Lizenzen](../../admin/licenses.md).
    Begrenzt die Lizenz die Anzahl der Zeilen, ergänzt der Dialog den Hinweis zur Dateigröße um die Grenze (_max. {n} rows_); eine größere Datei wird mit _Hochladen fehlgeschlagen: Die ausgewählte Datei enthält zu viele Zeilen_ abgelehnt.
- **Dateigröße:** Die maximale Größe ist die Upload-Grenze des Servers (der kleinere Wert der PHP-Einstellungen `upload_max_filesize` und `post_max_size`).
    Der Dialog zeigt sie an, zum Beispiel _Nur CSV-Datei - max. 128 MB_.
- **Dateityp:** Nur CSV-Dateien werden angenommen (_Hochladen fehlgeschlagen: Es können nur CSV-Dateien hochgeladen werden_).
- **Eine Klasse je Datei:** Alle Zeilen einer Datei werden in dieselbe Objektklasse importiert.

## Import starten

Klicken Sie in der Werkzeugleiste des [Finders](../finder/finder.md) auf das Symbol **Import aus CSV-Datei**.

[![Die Werkzeugleiste des Finders mit den Buttons „New object“ und „Edit“ und dem hervorgehobenen Symbol „Import from CSV file“.](../../img/screenshots/user/imports/csv.png)](../../img/screenshots/user/imports/csv.png){:target="_blank"}

Der Dialog **Import aus CSV-Datei** öffnet sich.
Die Fußzeile zeigt den Schritt (_Schritt 1 / 6_) und die Buttons **Zurück**, **Weiter** und **Abbrechen**.

## Schritt 1: Datei hochladen

**Welche Datei soll hochgeladen werden?**
Ziehen Sie die Datei in den Bereich oder klicken Sie auf **Datei auswählen**.

![Der Dialog „Import from CSV file“ in Schritt 1 mit der Frage „Which file should be uploaded?“, dem Upload-Bereich „Drag & drop file to upload or“ mit dem Button „Choose file“ und dem Hinweis „CSV file only - max. 128 MB“, und in der Fußzeile „Step 1 / 6“, „Next“ und „Cancel“.](../../img/screenshots/user/imports/csv-upload.png)

Nach dem Hochladen zeigt der Dialog _Ihre Datei wurde erfolgreich hochgeladen._
**Löschen** entfernt die hochgeladene Datei wieder (Dialog **CSV-Datei löschen**), sodass Sie eine andere auswählen können.

## Schritt 2: Format

**Welches Format hat diese CSV-Datei?**

| Frage | Optionen |
|---|---|
| **Hat diese CSV-Datei eine Kopfzeile?** | **Ja**, **Nein** |
| **Welches Spaltentrennzeichen hat diese CSV-Datei?** | **Semikolon [ ; ]**, **Komma [ , ]** |

Die **CSV-Datei-Vorschau** zeigt die ersten 20 Zeilen mit den gewählten Einstellungen.

## Schritt 3: Klasse

**In welche Objektklasse sollen neue Objekte importiert werden?**
Wählen Sie eine Klasse aus der Liste; das Suchfeld (_Suche in n Klassen_) filtert sie.
Für eine Datei lässt sich nur eine Klasse auswählen.

## Schritt 4: Zuordnung

**Wie stimmen die Spalten in der CSV-Datei mit den Attributen in i-doit up überein?**
Die Tabelle hat eine Zeile je Spalte der Datei mit der **Kopfzeilenspalte**, der **Erste Datenzeile** und dem **i-doit up Attribut**.

1. Klicken Sie in der Zeile einer Spalte auf **Hinzufügen**.
2. Wählen Sie im Dialog **Attribut auswählen** links die Kategorie (oder **Alle Attribute**) und rechts das Attribut; das Suchfeld (_Suche in n Attributen_) findet Attribute nach Namen.
3. Klicken Sie auf **Speichern**.
4. Wiederholen Sie das für jede Spalte, die Sie importieren möchten.

Spalten ohne Attribut werden nicht importiert.
**Entfernen** löscht eine Zuordnung.

Der Schritt prüft, dass:

- mindestens eine Spalte zugeordnet ist (_Bitte wählen Sie mindestens ein i-doit up Attribut aus, um fortzufahren._),
- eine Spalte dem Objektnamen zugeordnet ist (_Bitte wählen Sie mindestens eine Spalte als Objektnamen aus, um fortzufahren._),
- kein Attribut doppelt zugeordnet ist (_Das Zuordnen mehrerer Spalten zu demselben Attribut ist nicht zulässig._).

## Schritt 5: Vorhandene Objekte

**Möchten Sie Daten von bereits vorhandenen Objekten aktualisieren?**

- **Nein**: Jede Zeile legt ein neues Objekt an.
- **Ja**: Zeilen, die zu einem vorhandenen Objekt passen, aktualisieren dieses.
    Klicken Sie unter **Welche Attribute eignen sich zur Identifizierung vorhandener Objekte?** auf **Bezeichner hinzufügen** und wählen Sie im Dialog **Objektbezeichner hinzufügen** eine oder mehrere Ihrer Zuordnungen aus.
    Mindestens ein Identifikator ist erforderlich (_Bitte wählen Sie mindestens einen Bezeichner aus, um fortzufahren._).

Weitere Optionen dieses Schritts:

| Frage | Optionen |
|---|---|
| **Falls die CSV-Datei leere Zellen enthält:** | **Behalten Sie die vorhandenen Werte in i-doit up bei**, **Löschen Sie die vorhandenen Werte in i-doit up** |
| **Wie möchten Sie Multi Value Kategorien handhaben?** | **CSV-Daten als neue Einträge in der MV-Kategorie hinzufügen**, **Vorhandene Einträge in MV-Kategorien löschen und dann neue hinzufügen** |

Multi-Value-Kategorien (MV) enthalten Attribute, die je Objekt mehrfach dokumentiert werden können, zum Beispiel IP-Adressen.

## Schritt 6: Vorschau und Import

**Vorschau: {file name}** zeigt die Objekte so, wie sie importiert werden; mit **Vorherige Seite** und **Nächste Seite** blättern Sie durch sie.
Stimmt etwas nicht, gehen Sie mit **Zurück** zurück und ändern die Einstellungen.

1. Klicken Sie auf **Import starten**.
2. Bestätigen Sie den Dialog **Import starten** (_Möchten Sie die Daten der CSV-Datei wirklich in i-doit up importieren?_).

Der Dialog zeigt den Fortschritt (_Objekte aus CSV-Datei werden importiert (n/m)_) und danach das Ergebnis, zum Beispiel _n Objekte erfolgreich importiert_.
Schlagen einige Zeilen fehl, zeigt er _Einige Importe fehlgeschlagen._ mit der Anzahl der fehlgeschlagenen und importierten Objekte und einer Protokolldatei (**Protokolldatei**) mit den Einzelheiten.

## Weiterführende Informationen

- [Finder](../finder/finder.md)
- [Anwendungsbeispiel: Ihre erste CSV-Datei importieren](../usecases/import-data.md)
- [Rechte und Berechtigungen](../../admin/rights-and-permissions.md)
