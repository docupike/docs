---
title: Daten exportieren
description: Alle Daten aus Ihrer Instanz exportieren
lang: de
---

# Daten exportieren

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`ExportBundle`: `Message/Handler/StartExportMessageHandler.php`, `Archive/ZipHelper.php`, `Domain/Export/Domain.php`; `pages/Settings/Export`) und auf der Doku-Instanz geprüft (4.0.0-rc.4, 10.12.2026, Dialog geöffnet und abgebrochen, kein Export gestartet). Korrigiert: Der Dateiname verwendet Unterstriche (`i-doit_up_export_…`). Nicht geprüft: wie ein fertiger Export auf der Seite aussieht, weil das Starten eines Exports in die Instanz schreibt. Der Button „Confirm“ ist im Code fest auf Englisch (`ConfirmStartExport.js:9`) und erscheint deshalb auch in der deutschen Oberfläche so. -->

Mit **Daten exportieren** laden Sie alle Daten Ihrer Instanz als eine maschinenlesbare Datei herunter.
i-doit up speichert jede Änderung als Ereignis; der Export enthält alle Ereignisse vom Anfang bis jetzt.

## Benötigtes Recht

Sie benötigen das Recht **Daten exportieren** in der Methode **Exportieren** (Thema **i-doit up**), siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Seite Exportieren öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und gehen Sie zu **Administration > Exportieren**.

![Die Seite „Export data“ in den Einstellungen von i-doit up mit dem Text „Export all your data from events. The machine-readable export file will contain all data from the latest snapshot (probably from the beginning) until now. Please keep this file secure.“ und dem Button „Export“.](../img/admin/export-data.png)

## Daten exportieren

1. Klicken Sie auf **Exportieren**.
    Der Dialog **Export starten** fragt _Möchten Sie den Export aller Ihrer Daten wirklich starten? Dies kann einige Zeit dauern._
2. Klicken Sie auf **Confirm**.
    Wählen Sie vorher **Nicht mehr anzeigen**, wenn die Frage beim nächsten Mal nicht mehr erscheinen soll.
3. Warten Sie, bis i-doit up meldet _Ihre Daten wurden erfolgreich exportiert. Ihre Exportdatei steht 24 Stunden lang zum Download bereit._
    Solange die Datei vorbereitet wird, zeigt die Seite _Download wird vorbereitet_.
4. Klicken Sie auf **Datei herunterladen**.

![Der Dialog „Start export“ mit der Frage „Are you sure you want to start the export of all your data? This may take some time.“, dem Kontrollkästchen „Don't show again“ und den Buttons „Confirm“ und „Cancel“.](../img/admin/export-data-confirm.png)

Nach dem Export zeigt die Seite die **Größe** der Datei und wann sie abläuft (**Läuft ab um**).
Schlägt der Export fehl, zeigt i-doit up _Ihre Daten konnten nicht exportiert werden._

## Die Exportdatei

Die Datei ist ein ZIP-Archiv mit dem Namen `i-doit_up_export_<Datum>_<Uhrzeit>_UTC.zip`, zum Beispiel `i-doit_up_export_2026-12-10_14-30-00_UTC.zip`.
Sie enthält:

| Datei | Inhalt |
|---|---|
| `meta.json` | Die Formatversion, das Datum des Exports und die Anzahl der Ereignisse. |
| `events/events-<von>-<bis>.json` | Die Ereignisse im JSON-Format, 2.000 Ereignisse je Datei. |

Die Datei enthält alle Daten der Instanz.
Bewahren Sie sie sicher auf.

<!-- REVIEW (`cpm358`, 2026-12-10): Aufbau aus `ZipHelper::createArchive` (meta.json mit `version`, `date`, `events`) und `StartExportMessageHandler` (`LIMIT = 2000`, `events/events-{offset}-{end}.json`). Ob die Ereignisse Passwort- oder App-Token-Hashes enthalten, ist nicht geprüft; Martin/Entwicklung: Gibt es eine Beschreibung des Ereignisformats für Kunden, und lässt sich ein Export irgendwo importieren? -->

## Exportdatei löschen

i-doit up löscht die Exportdatei automatisch nach 24 Stunden.
Um sie früher zu löschen, klicken Sie auf **Datei löschen** und bestätigen Sie _Möchten Sie die Exportdatei wirklich löschen?_.

## Weiterführende Informationen

- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Lizenzen](licenses.md)
