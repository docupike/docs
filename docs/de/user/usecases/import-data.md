---
title: Daten importieren
description: Wie Sie vorhandene Daten aus einer CSV-Datei in i-doit up importieren
lang: de
---

# Wie bekomme ich vorhandene Daten importiert?

Um vorhandene Daten in i-doit up zu übernehmen, zum Beispiel aus einer Tabellenkalkulation, einem Inventarisierungswerkzeug oder einer anderen CMDB, verwenden Sie den **CSV-Import**.
Der Import legt neue Objekte einer Klasse an oder aktualisiert vorhandene Objekte und füllt die Attribute, die Sie den Spalten der Datei zuordnen.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 geprüft gegen den Code von `4.0.0-rc.5` (`app/js/src/pages/Import`, Übersetzungen `import.*` in `src/Bundles/ImportBundle/Resources/translations/messages.en.json`) und auf der Doku-Instanz. Nur Schritt 1 konnte fotografiert werden: Schon das Hochladen einer Datei legt sie auf dem Server ab, deshalb wurden die Schritte nach dem Upload nicht nachgestellt. Die Bilder der Schritte 2 bis 6 zeigen die Vorgängerversion (Produktname „docupike“); die Feldbezeichnungen im Text stammen aus dem 4.0-Code. -->

## Voraussetzungen

| Voraussetzung | Details |
|---|---|
| Dateiformat | Eine CSV-Datei (`.csv`) mit Semikolon oder Komma als Trennzeichen. |
| Dateigröße | Höchstens 128 MB; der Dialog zeigt die Grenze Ihrer Installation an (_Nur CSV-Datei - max. …_). |
| Anzahl der Zeilen | Hängt von Ihrer Lizenz ab. Hat die Datei mehr Zeilen als erlaubt, schlägt der Upload mit _Hochladen fehlgeschlagen: Die ausgewählte Datei enthält zu viele Zeilen_ fehl. |
| Eine Klasse pro Datei | Alle Zeilen einer Datei werden in dieselbe Klasse importiert. Teilen Sie gemischte Daten in eine Datei pro Klasse auf. |
| Rechte | **Einstellungen > Rechte > Importieren**: **Importieren** (Import öffnen) und **Verarbeiten** (Import ausführen). Außerdem brauchen Sie die Berechtigung, Objekte der Zielklasse anzulegen oder zu bearbeiten, siehe [Rechtezuweisung](rights-assignment.md). |

<!-- REVIEW (`cpm358`, 2026-12-10): Die Zeilengrenze kommt aus dem Lizenzmerkmal `i-doit:csv` (`app/js/src/pages/Import/pages/File/redux/file.sagas.js`, `checkCanAccess('i-doit:csv', count)`); der bisherige Text nannte feste 250 Zeilen. Bitte die Grenzen je Lizenzedition bestätigen. Die genaue Bedeutung der beiden Rechte Import und Process wurde im Code nicht geprüft. -->

!!! tip "Datei vorbereiten"
    - Ein Objekt pro Zeile, ein Attribut pro Spalte.
    - Verwenden Sie eine Kopfzeile mit eindeutigen Spaltennamen; das erleichtert die Zuordnung.
    - Der Objektname ist Pflicht: Eine Spalte muss dem Attribut **Name** (Kategorie **Allgemein**) zugeordnet werden.
    - Für Werte aus einer Liste (zum Beispiel **Lebenszyklusphase** oder ein Standort) verwenden Sie genau die Namen, die i-doit up anzeigt.

## Import starten

Öffnen Sie **Inventar > Finder**, wählen Sie die Klasse, in die Sie importieren möchten (zum Beispiel **Person**), und klicken Sie auf das Symbol **Import aus CSV-Datei** neben **Neues Objekt** und **Bearbeiten**.
Dasselbe Symbol gibt es unter **Inventar > Standorte**.

![Der Finder mit der gewählten Klasse Person. Das Symbol „Import from CSV file“ neben den Buttons New object und Edit ist rot umrahmt.](../../img/screenshots/import-data-via-csv/button-import-csv.png)

Der Dialog **Import aus CSV-Datei** führt Sie durch sechs Schritte.
**Weiter** und **Zurück** wechseln zwischen den Schritten, **Abbrechen** schließt den Dialog; die Fußzeile zeigt den aktuellen Schritt, zum Beispiel _Schritt 1 / 6_.

## Schritt 1: Datei hochladen

_Welche Datei soll hochgeladen werden?_
Ziehen Sie die Datei in die Fläche oder klicken Sie auf **Datei auswählen**.
Nach dem Hochladen erscheint die Meldung _Ihre Datei wurde erfolgreich hochgeladen._; mit **Löschen** entfernen Sie die Datei wieder und können eine andere wählen.

![Schritt 1 des Dialogs „Import from CSV file“: die Überschrift „Which file should be uploaded?“, eine große Ablagefläche mit „Drag & drop file to upload or“, der Button Choose file und der Hinweis „CSV file only - max. 128 MB“. Unten „Step 1 / 6“, Next und Cancel.](../../img/screenshots/import-data-via-csv/file-upload.png)

## Schritt 2: Format beschreiben

_Welches Format hat diese CSV-Datei?_

| Feld | Optionen |
|---|---|
| **Hat diese CSV-Datei eine Kopfzeile?** | **Ja**, wenn die erste Zeile Spaltennamen enthält, sonst **Nein**. |
| **Welches Spaltentrennzeichen hat diese CSV-Datei?** | **Semikolon [ ; ]** oder **Komma [ , ]**. |
| **CSV-Datei-Vorschau** | Zeigt die ersten 20 Zeilen mit den aktuellen Einstellungen. |

Stehen in der Vorschau alle Werte in einer Spalte, ist das Trennzeichen falsch.

![Schritt 2 mit den Optionen für Kopfzeile und Trennzeichen und der Vorschau der Datei (Vorgängerversion).](../../img/screenshots/import-data-via-csv/csv-format.png)

## Schritt 3: Klasse wählen

_In welche Objektklasse sollen neue Objekte importiert werden?_
Wählen Sie eine Klasse aus der Liste; das Feld _Suche in … Klassen_ filtert die Liste.
Pro Datei kann nur eine Klasse gewählt werden.

![Schritt 3 mit der Liste der Klassen (Vorgängerversion).](../../img/screenshots/import-data-via-csv/class-selection.png)

## Schritt 4: Spalten zuordnen

_Wie stimmen die Spalten in der CSV-Datei mit den Attributen in i-doit up überein?_
Die Tabelle listet jede Spalte der Datei mit **Kopfzeilenspalte**, **Erste Datenzeile** und **i-doit up Attribut**.

![Schritt 4 mit der Zuordnungstabelle (Vorgängerversion).](../../img/screenshots/import-data-via-csv/attribute-mapping.png)

1. Klicken Sie in der Zeile einer Spalte auf **Hinzufügen**.
2. Wählen Sie im Dialog **Attribut auswählen** links eine Kategorie oder suchen Sie mit _Suche in … Attributen_.

    ![Der Dialog zur Auswahl eines Attributs mit der Kategorieliste und den Attributen (Vorgängerversion).](../../img/screenshots/import-data-via-csv/attribute-mapping-title.png)

3. Wählen Sie das Attribut und klicken Sie auf **Speichern**.
4. Wiederholen Sie das für jede Spalte, die Sie importieren möchten. Spalten ohne Attribut werden ignoriert. **Entfernen** löscht eine Zuordnung.

![Die Zuordnungstabelle mit allen zugeordneten Spalten (Vorgängerversion).](../../img/screenshots/import-data-via-csv/attribute-mapping-done.png)

Der Schritt lässt sich nicht abschließen, wenn keine Spalte dem Objektnamen zugeordnet ist (_Bitte wählen Sie mindestens eine Spalte als Objektnamen aus, um fortzufahren._) oder wenn zwei Spalten demselben Attribut zugeordnet sind (_Das Zuordnen mehrerer Spalten zu demselben Attribut ist nicht zulässig._).

## Schritt 5: Neue oder vorhandene Objekte

_Möchten Sie Daten von bereits vorhandenen Objekten aktualisieren?_

- **Nein**: Jede Zeile legt ein neues Objekt an.
- **Ja**: Vorhandene Objekte werden aktualisiert. Dann legen Sie fest:

| Feld | Beschreibung |
|---|---|
| **Welche Attribute eignen sich zur Identifizierung vorhandener Objekte?** | Wählen Sie mit **Bezeichner hinzufügen** eine oder mehrere zugeordnete Spalten (zum Beispiel Name oder Seriennummer), an denen ein vorhandenes Objekt erkannt wird. |
| **Falls die CSV-Datei leere Zellen enthält:** | **Behalten Sie die vorhandenen Werte in i-doit up bei** oder **Löschen Sie die vorhandenen Werte in i-doit up**. |
| **Wie möchten Sie Multi Value Kategorien handhaben?** | **CSV-Daten als neue Einträge in der MV-Kategorie hinzufügen** oder **Vorhandene Einträge in MV-Kategorien löschen und dann neue hinzufügen**. Multi-Value-Kategorien (zum Beispiel **Kontakte** oder **Speicher**) können mehrere Einträge pro Objekt enthalten. |

![Schritt 5 mit der Frage, ob vorhandene Objekte aktualisiert werden sollen (Vorgängerversion).](../../img/screenshots/import-data-via-csv/update-data.png)

## Schritt 6: Vorschau prüfen und starten

Die Vorschau (_Vorschau: …_) zeigt, wie die Objekte importiert werden; mit **Vorherige Seite** und **Nächste Seite** blättern Sie darin.
Klicken Sie auf **Import starten** und bestätigen Sie die Frage _Möchten Sie die Daten der CSV-Datei wirklich in i-doit up importieren?_.

![Schritt 6 mit der Vorschau der zu importierenden Objekte (Vorgängerversion).](../../img/screenshots/import-data-via-csv/preview.png)

Während des Imports zeigt ein Fortschrittsbalken _Objekte aus CSV-Datei werden importiert (…/…)_.
Am Ende meldet der Dialog, wie viele Objekte importiert wurden.
Sind einzelne Zeilen fehlgeschlagen, erscheint die Meldung _Einige Importe fehlgeschlagen._ mit einer **Protokolldatei**, die die Gründe auflistet.

## Tipps und Grenzen

- Testen Sie den Import zuerst mit wenigen Zeilen und importieren Sie dann die vollständige Datei.
- Um den Standortbaum zu füllen, importieren Sie die Standorte von oben nach unten (Gebäude, dann Etagen, dann Räume), eine Datei pro Klasse, siehe [Standorte](locations.md).
- Wählen Sie beim Aktualisieren einen eindeutigen Identifikator, zum Beispiel Seriennummer oder Inventarnummer; der Name allein ist nicht immer eindeutig.
- Ein Import lässt sich nicht automatisch rückgängig machen. Prüfen Sie die Vorschau sorgfältig, bevor Sie starten.

## Weiterführende Informationen

- [Standorte](locations.md)
- [Arbeitsplatzdokumentation](workplace-documentation.md)
- [Rechtezuweisung](rights-assignment.md)
