# Dateien und Ordner

In DMS laden Sie Dateien hoch, speichern Links auf Webseiten und ordnen beides in Ordnern.
Diese Seite beschreibt, wie Sie Dokumente hinzufügen, ändern, archivieren und löschen und wie Sie mit dem Versionsverlauf arbeiten.
Die Oberfläche von DMS ist unter [DMS-Grundlagen](basics.md) beschrieben.

## Dateien hochladen

1.  Öffnen Sie den Ordner, in dem Sie die Dateien ablegen möchten.
2.  Klicken Sie auf **Hochladen**.
    Der Dialog **Dateien hochladen** öffnet sich.
3.  Ziehen Sie die Dateien in den Dialog, oder klicken Sie auf **oder durchsuchen**, um sie auszuwählen.
    Sie können mehrere Dateien auf einmal hochladen.

    ![Der Dialog "Dateien hochladen" mit dem Ablagebereich für Dateien.](../../img/user/dms/dms-upload-dialog.png)

4.  Klicken Sie auf **Hochladen**.

Der Dialog zeigt die maximale Größe pro Datei.
Dateien, die sie überschreiten, werden mit **Überschreitet das Limit von {limit}** markiert und übersprungen.

Sie können Dateien auch direkt von Ihrem Computer auf die Liste ziehen.
Die Meldung **Dateien zum Hochladen ablegen** erscheint, und die Dateien werden in den aktuellen Ordner hochgeladen.

**Hochladen**, **Link** und **Ordner** erscheinen nur, wenn Sie im aktuellen Ordner schreiben dürfen.
Ob Sie im obersten Ordner **Dateien & Ordner** Inhalte anlegen dürfen, hängt von Ihrem Zugriff in DMS ab.
Fehlen die Schaltflächen dort, öffnen Sie einen Ordner, den ein DMS-Administrator oder der Besitzer des Ordners mit Ihnen geteilt hat.

## Links hinzufügen

Ein Link speichert einen Verweis auf eine Webseite oder ein Online-Dokument in der Dateiliste.

1.  Klicken Sie auf **Link**.
    Der Dialog **Link hinzufügen** öffnet sich.
2.  Geben Sie die **URL** ein, zum Beispiel `https://beispiel.de`.
3.  Geben Sie einen **Titel** ein, den Namen in der Dateiliste.
4.  Klicken Sie auf **Link hinzufügen**.

Das Aktionsmenü eines Links bietet **Link öffnen**, **URL kopieren**, **Link bearbeiten** und **Link-Info**.
Ein Link hat keine Datei, daher stehen Herunterladen, Ersetzen und Versionsverlauf für ihn nicht zur Verfügung.

## Ordner anlegen

1.  Klicken Sie auf **Ordner**.
    Der Dialog **Neuer Ordner** öffnet sich.
2.  Geben Sie unter **Ordnername** den Namen des Ordners ein.
3.  Suchen Sie optional unter **Diesen Ordner mit Personen teilen** nach Personen und fügen Sie sie hinzu.
4.  Klicken Sie auf **Erstellen**.

Personen, die Sie einem Ordner hinzufügen, erhalten auch Zugriff auf alles darin, jetzt und in Zukunft.

## Öffnen, Vorschau und Herunterladen

Das Aktionsmenü eines Dokuments bietet:

-   **Datei öffnen**: öffnet ein Untermenü mit diesen Einträgen:
    -   **Vorschau**: zeigt eine Vorschau der Datei in DMS.
    -   **Im Editor öffnen**: öffnet ein Word-Dokument (.docx) im Editor, siehe [Dokumente bearbeiten](editing.md).
        Nur Word-Dokumente bieten diesen Eintrag.
-   **Herunterladen**: lädt die Datei herunter.

## Umbenennen, kopieren und verschieben

-   **Umbenennen** ändert den Namen eines Dokuments.
-   **Kopieren / Verschieben** bietet **Kopieren**, **Verschieben** und **Duplizieren**.
    **Kopieren** und **Verschieben** legen das Dokument in einem anderen Ordner ab.
    **Duplizieren** erstellt eine Kopie des Dokuments.

Zum Umbenennen, Kopieren oder Duplizieren brauchen Sie die Rolle **Bearbeiten**.
Zum Verschieben brauchen Sie die Rolle **Besitzer**.
Siehe [Dokumente teilen](sharing.md#zugriffsrollen).

## Datei ersetzen

**Datei ersetzen** ersetzt die Datei eines bestehenden Dokuments.

1.  Wählen Sie im Aktionsmenü **Datei ersetzen**.
2.  Wählen Sie den Ersatz:
    -   Unter **Ersatz auswählen** wählen Sie eine frühere Version des Dokuments.
    -   Unter **Ersatzdatei hochladen** ziehen Sie eine neue Datei in den Dialog oder klicken auf **durchsuchen**.
3.  Klicken Sie auf **Datei ersetzen**.

Das Dokument übernimmt den Namen der Ersatzdatei.

Metadaten, Versionsverlauf und Zugriffsberechtigungen bleiben erhalten.
Die vorherige Datei bleibt im Versionsverlauf verfügbar.
War das Dokument im Status **Freigegeben**, wechselt der Status zurück auf **Entwurf**.

Zum Ersetzen einer Datei brauchen Sie die Rolle **Bearbeiten**.

## Versionsverlauf

**Versionsverlauf** im Aktionsmenü listet jede Version eines Dokuments mit **Versionsnummer** und **Geändert von**.
Die aktuelle Version ist mit **Aktuelle Version** gekennzeichnet.

Für jede Version können Sie:

-   **Vorschau öffnen**: die Datei dieser Version anzeigen.
-   **Datei dieser Version herunterladen**: die Datei dieser Version herunterladen.
-   **Version wiederherstellen**: diese Version zur aktuellen machen.
    DMS fügt den wiederhergestellten Stand als neueste Version hinzu, es geht also keine Version verloren.

Eine neue Version entsteht, wenn Sie die Datei ersetzen, das Dokument im Editor speichern, eine Version wiederherstellen oder wenn eine Freigabe abgeschlossen wird.

## Archivieren und wiederherstellen

**Archivieren** im Aktionsmenü verschiebt ein Dokument ins Archiv.
Archivierte Dokumente erscheinen unter **Start** > **Archiv**.

Im Archiv holt **Wiederherstellen** ein Dokument zurück, und **Löschen** löscht es.

Zum Archivieren brauchen Sie die Rolle **Besitzer**.

## Löschen

**Löschen** im Aktionsmenü löscht ein Dokument nach einer Bestätigung.
Wenn Sie einen Ordner löschen, nennt DMS die Anzahl der enthaltenen Elemente.
Der Ordner, alle Unterordner und alle Dateien darin werden endgültig gelöscht.

Zum Löschen brauchen Sie die Rolle **Besitzer**.
Während eine Freigabe läuft, kann ein Dokument nicht umbenannt, ersetzt, archiviert oder gelöscht werden, siehe [Freigaben](approvals.md#gesperrte-dokumente).

## Weiterführende Informationen

-   [Dokumente (DMS)](../dms.md)
-   [DMS-Grundlagen](basics.md)
-   [Dokumente teilen](sharing.md)
-   [Freigaben](approvals.md)
-   [Dokumente bearbeiten](editing.md)
