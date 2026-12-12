# Dokumente bearbeiten

DMS hat einen Editor für Word-Dokumente, mit dem Sie ein Dokument im Browser ändern, ohne es herunterzuladen.
Diese Seite beschreibt, wie Sie ein Dokument im Editor öffnen, bearbeiten und speichern und was dabei mit seiner Version und seinem Status geschieht.

## Ein Dokument im Editor öffnen

1.  Wählen Sie im Aktionsmenü eines Word-Dokuments (.docx) **Datei öffnen > Im Editor öffnen**.
2.  Der Editor öffnet sich mit der Kopfzeile **Bearbeiten**.

**Im Editor öffnen** erscheint nur bei .docx-Dateien und nur, wenn Sie die Rolle **Bearbeiten** oder **Besitzer** haben, siehe [Dokumente teilen](sharing.md#zugriffsrollen).
Bei anderen Dateitypen zeigt der Editor **Die Browser-Bearbeitung ist nur für Word-Dokumente (.docx) verfügbar.**

Öffnet der Editor ein Dokument, für das Sie nur die Rolle **Ansehen** haben, zeigt er es im **Ansichtsmodus**.

## Änderungen speichern

Wenn Sie das Dokument ändern, zeigt die Kopfzeile **nicht gespeichert**.

-   **Speichern** speichert das Dokument, der Editor bleibt geöffnet.
    DMS bestätigt mit **Gespeichert.**
-   **Speichern & schließen** speichert das Dokument und schließt den Editor.
-   **Zurück** schließt den Editor.
    Wenn es nicht gespeicherte Änderungen gibt, fragt DMS **Es gibt nicht gespeicherte Änderungen. Verwerfen?**

Jedes Speichern erzeugt eine neue Version des Dokuments, siehe [Versionsverlauf](files.md#versionsverlauf).
War das Dokument im Status **Freigabe**, zeigt es nach dem Speichern keinen Status mehr an.

## Gesperrte Dokumente im Editor

Während eine Freigabe läuft, ist das Dokument gesperrt.
Der Editor zeigt das Dokument im **Ansichtsmodus** mit dem Hinweis **Dieses Dokument ist während eines laufenden Freigabeprozesses gesperrt. Der Editor ist schreibgeschützt, bis die Freigabe genehmigt, abgelehnt oder abgebrochen wurde.**
Sie können das Dokument wieder bearbeiten, wenn die Freigabe erteilt, abgelehnt oder abgebrochen wurde.
Siehe [Freigaben](approvals.md#gesperrte-dokumente).

## Mit KI erstellte Dokumente

Wurde ein Dokument mit KI erstellt, zeigt der Editor einen Hinweis:

-   **Dieses Dokument wurde von einer KI erstellt.** bei einem Dokument, das vollständig von KI erstellt wurde.
-   **Dieses Dokument enthält KI-generierte Inhalte.** bei einem Dokument, das von KI erstellt und danach von einer Person geändert wurde.

Wenn Sie ein als **KI-generiert** markiertes Dokument im Editor speichern, wechselt die Kennzeichnung auf **KI-unterstützt**.
Siehe [KI-Funktionen](ai.md).

## Weiterführende Informationen

-   [Dokumente (DMS)](../dms.md)
-   [Dateien und Ordner](files.md)
-   [Freigaben](approvals.md)
-   [KI-Funktionen](ai.md)
