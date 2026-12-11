# DMS-Grundlagen

DMS speichert Ihre Dokumente, Ordner und Links und steuert, wer sie sehen und ändern darf.
Diese Seite erklärt die zwei Wege, mit DMS aus i-doit up heraus zu arbeiten, die Navigation des vollständigen DMS und den Dokumentstatus.
Wie Sie DMS aus i-doit up öffnen, ist unter [Dokumente (DMS)](../dms.md) beschrieben.

## Eingebettete Ansicht und vollständiges DMS

Sie arbeiten an zwei Stellen mit DMS:

-   **Eingebettet in i-doit up**: Die Seite **DMS** unter **Add-ons** und die Insel **Dokumente** eines Objekts zeigen DMS innerhalb von i-doit up.
    Hier durchsuchen Sie Ordner, öffnen eine Vorschau eines Dokuments, laden Dateien hoch, fügen Links hinzu und legen Ordner an.
    Die eingebettete Ansicht hat keine Auswahl, keine Favoriten und keine Statusspalte.
    In der Spalte **Aktionen** zeigt das Augen-Symbol die Details eines Dokuments, das Pfeil-Symbol öffnet es im vollständigen DMS.
-   **Vollständiges DMS**: Die Schaltfläche **In DMS verwalten** öffnet DMS in einem neuen Browser-Tab.
    Das vollständige DMS bietet alle in diesem Abschnitt beschriebenen Funktionen, zum Beispiel Teilen, Freigaben, Versionsverlauf und den Editor.

Die Überschrift des vollständigen DMS lautet **Dokumentenmanagementsystem**.

## Navigation des vollständigen DMS

Die linke Seitenleiste des vollständigen DMS hat diese Bereiche:

-   **Start**
    -   **Dateien & Ordner**: alle Ordner und Dokumente, auf die Sie Zugriff haben.
    -   **Vorlagen**: Ihre Vorlagen und die Systemvorlagen, siehe [KI-Funktionen](ai.md).
    -   **Archiv**: archivierte Dokumente, siehe [Dateien und Ordner](files.md#archivieren-und-wiederherstellen).
-   **Schnellzugriff**
    -   **Zuletzt verwendet**: Dokumente, die Sie zuletzt verwendet haben.
    -   **Mit mir geteilt**: Dokumente, die andere Benutzer mit Ihnen geteilt haben.
    -   **Favoriten**: Dokumente, die Sie als Favoriten markiert haben.
-   **Aktion erforderlich**
    -   **Freigaben**: Freigabeanfragen, siehe [Freigaben](approvals.md).
        Die Zahl zeigt, wie viele Freigaben auf Ihre Entscheidung warten.
    -   **Updates für mich**: letzte Aktivität an Ihren Dokumenten.
-   **Werkzeuge**
    -   **Logs**: die protokollierten Ereignisse an Dokumenten, die neuesten zuerst.

Unten zeigt **Speicher**, wie viel Speicherplatz belegt ist.
**Seitenleiste einklappen** blendet die Seitenleiste aus, **Seitenleiste öffnen** blendet sie wieder ein.

Ihr Avatar oben rechts öffnet ein Menü mit **Einstellungen**.
Unter **Einstellungen** ändern Sie Ihr **Profil**, die **Sprache** von DMS (**English** oder **Deutsch**) und Ihre Einstellungen unter **Passwort & Sicherheit**.

![Die DMS-Seite "Settings" (Einstellungen) mit den Reitern "Profile" (Profil), "Language" (Sprache) und "Password & Security" (Passwort und Sicherheit) und dem geöffneten Reiter "Profile" mit "Full Name" (vollständiger Name), "Email Address" (E-Mail-Adresse) und "Role" (Rolle).](../../img/user/dms/dms-settings-profile.png)

DMS-Administratoren sehen zusätzlich den Bereich **Administration**.
Benutzer, die DMS aus i-doit up öffnen, haben die DMS-Rolle **user** und sehen diesen Bereich nicht.

## Dateien & Ordner

**Dateien & Ordner** listet die Ordner und Dokumente des aktuellen Ordners.

![Das vollständige DMS mit der Überschrift "Document Management System", den Bereichen "Home", "Quick Access", "Action Required" und "Tools" in der Seitenleiste und der leeren Liste "Files & Folders" (Dateien & Ordner) mit dem Feld "Filter…".](../../img/user/dms/dms-files-root.png)

Eine Pfadleiste oben zeigt den Pfad, klicken Sie auf einen Teil davon, um zu diesem Ordner zurückzukehren.

Die Werkzeugleiste bietet:

-   **Hochladen**, **Link** und **Ordner**, um Inhalte hinzuzufügen, siehe [Dateien und Ordner](files.md).
    Diese Schaltflächen erscheinen nur, wenn Sie im aktuellen Ordner schreiben dürfen.
    Ob Sie im obersten Ordner **Dateien & Ordner** Inhalte anlegen dürfen, hängt von Ihrem Zugriff in DMS ab.
    Fehlen die Schaltflächen dort, öffnen Sie einen Ordner, den ein DMS-Administrator oder der Eigentümer des Ordners mit Ihnen geteilt hat.
-   **Zugriff verwalten** für den aktuellen Ordner, wenn er Ihnen gehört, siehe [Dokumente teilen](sharing.md).
-   Das Feld **Filter…**, um die Liste nach Namen zu filtern.
-   Das Panel **Filter**, um nach **Status**, **Typ** und **Geändert** zu filtern.

Jede Zeile hat ein Aktionsmenü (**⋯**) mit den Aktionen, die Sie an diesem Dokument ausführen dürfen.
Welche Aktionen Sie sehen, hängt von Ihrem Zugriff auf das Dokument ab, siehe [Dokumente teilen](sharing.md#zugriffsrollen).

### Favoriten

Um ein Dokument als Favorit zu markieren, wählen Sie in seinem Aktionsmenü **Zu Favoriten hinzufügen**.
**Aus Favoriten entfernen** entfernt die Markierung.
Ihre Favoriten erscheinen unter **Schnellzugriff** > **Favoriten**.

### Mehrere Dokumente auswählen

Aktivieren Sie die Kontrollkästchen mehrerer Zeilen, um alle auf einmal zu bearbeiten.
Die Leiste über der Liste bietet dann **Kopieren**, **Verschieben**, **Teilen**, **Archivieren** und **Löschen**.

### Datei-Info

**Datei-Info** im Aktionsmenü zeigt die Details eines Dokuments, zum Beispiel Typ, Größe, Status und Speicherort.
Bei einem Link heißt der Eintrag **Link-Info**.

## Dokumentstatus

Ein Dokument kann einen dieser Status zeigen:

| Status | Bedeutung |
| ------ | --------- |
| (keiner) | Ein neues Dokument, das noch nicht zur Freigabe gesendet wurde. |
| **In Bearbeitung** | Eine Freigabe läuft. Das Dokument ist gesperrt, siehe [Freigaben](approvals.md#gesperrte-dokumente). |
| **Freigegeben** | Alle Freigeber haben das Dokument freigegeben. |
| **Abgelehnt** | Ein Freigeber hat das Dokument abgelehnt. |
| **Entwurf** | Eine Freigabe wurde abgebrochen, oder die Datei eines freigegebenen Dokuments wurde nachträglich geändert. |

Wenn Sie die Datei eines freigegebenen Dokuments ersetzen oder es im Editor speichern, wechselt der Status zurück auf **Entwurf**.

## Weiterführende Informationen

-   [Dokumente (DMS)](../dms.md)
-   [Dateien und Ordner](files.md)
-   [Dokumente teilen](sharing.md)
-   [Freigaben](approvals.md)
-   [Dokumente bearbeiten](editing.md)
-   [KI-Funktionen](ai.md)
