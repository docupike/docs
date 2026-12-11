# Dokumente teilen

In DMS hat jedes Dokument und jeder Ordner eine eigene Liste der Personen mit Zugriff.
Diese Seite beschreibt die Zugriffsrollen, wie Sie Dokumente und Ordner teilen und wie Zugriff von Ordnern geerbt wird.

## Zugriffsrollen

DMS kennt drei Rollen:

| Rolle | Was die Person tun kann |
| ----- | ----------------------- |
| **Ansehen** | Das Dokument öffnen, in der Vorschau ansehen und herunterladen. |
| **Bearbeiten** | Alles von **Ansehen**, dazu umbenennen, kopieren, duplizieren, die Datei ersetzen und das Dokument im Editor bearbeiten. |
| **Besitzer** | Alles von **Bearbeiten**, dazu teilen, Zugriff verwalten, verschieben, archivieren, löschen und das Dokument zur Freigabe senden. |

Die Person, die ein Dokument angelegt hat, ist sein Besitzer.

Zugriff auf einen Ordner gilt für alles darin.
Wenn Sie Zugriff auf einen Ordner haben, haben Sie denselben Zugriff auf seine Unterordner und Dokumente.

## Ein Dokument oder einen Ordner teilen

1.  Wählen Sie im Aktionsmenü des Dokuments oder Ordners **Teilen**.
2.  Suchen Sie unter **Name oder E-Mail-Adresse eingeben** eine Person und wählen Sie sie aus.
3.  Klicken Sie auf **Teilen**.

Oben zeigt der Dialog den Link auf das Dokument mit der Schaltfläche **Link kopieren**.
Unter **Personen mit Zugriff** sehen Sie alle, die Zugriff haben, mit ihrer Rolle.
Wählen Sie **Ansehen**, **Bearbeiten** oder **Besitzer**, um die Rolle einer Person zu ändern.
**Zugriff entfernen** entfernt die Person aus der Liste.

**Neue Mitarbeiter per E-Mail benachrichtigen** ist standardmäßig aktiviert.
DMS informiert die hinzugefügten Personen dann per E-Mail.

Wenn Sie einen Ordner teilen, zeigt DMS einen Hinweis: Jede Person, die Sie hinzufügen, erhält auch Zugriff auf alles in diesem Ordner, jetzt und in Zukunft.

Sie können mehrere Dokumente auf einmal teilen.
Wählen Sie sie in der Liste aus und klicken Sie in der Leiste über der Liste auf **Teilen**.

## Mit allen in der Organisation teilen

Unter **Alle in dieser Organisation** wählen Sie den Zugriff für alle Benutzer Ihrer Organisation:

-   **Kein Zugriff**: Nur die Personen in der Liste haben Zugriff.
-   **Kann ansehen**: Jeder Benutzer der Organisation kann das Dokument finden und öffnen.
-   **Kann bearbeiten**: Jeder Benutzer der Organisation kann das Dokument zusätzlich ändern.

Im Dialog **Teilen** heißen diese Optionen **Kein Zugriff**, **Ansehen** und **Bearbeiten**.

Benutzer anderer Organisationen sehen das Dokument nie.
Bei einem Ordner gilt die Einstellung für alles in diesem Ordner, jetzt und in Zukunft.

![Der Dialog "Manage Access" (Zugriff verwalten) für "Files & Folders" (Dateien & Ordner) mit der Einstellung für alle in dieser Organisation auf "No access" (Kein Zugriff), dem Feld "Search and add user" (Benutzer suchen und hinzufügen) und den Schaltflächen "Save" (Speichern) und "Cancel" (Abbrechen).](../../img/user/dms/dms-manage-access-root.png)

## Geerbter Zugriff

Unter **Geerbt von Ordnern** listet der Dialog Personen, die über einen übergeordneten Ordner Zugriff haben.
Diesen Zugriff können Sie am Dokument nicht ändern.
Um ihn zu ändern, öffnen Sie den Zugriff des übergeordneten Ordners.

## Zugriff verwalten

**Zugriff verwalten** im Aktionsmenü zeigt das Dokument oder den Ordner mit dem Datum der letzten Änderung, der verantwortlichen Person und dem Status.
Darunter listet der Dialog die Personen mit Zugriff in einer kompakten Liste.
Hier können Sie:

-   Für jede Person **Kann ansehen**, **Kann bearbeiten** oder **Besitzer** festlegen.
-   Eine Person mit der Schaltfläche zum Löschen neben der Person entfernen.
-   Personen mit **Benutzer suchen und hinzufügen** hinzufügen.
-   Die Einstellung für **Alle in dieser Organisation** ändern.

Speichern Sie anschließend die Änderungen.
Die verantwortliche Person steht nicht in der Liste und lässt sich in diesem Dialog nicht ändern.

![Der Dialog "Manage Access" (Zugriff verwalten) für das Dokument "Doc test policy.docx" mit "Last modified" (Zuletzt geändert), "Responsible Person" (Verantwortliche Person) und "Status", der Einstellung für alle in dieser Organisation auf "No access" (Kein Zugriff) und einer Person mit der Rolle "Can view" (Kann ansehen).](../../img/user/dms/dms-manage-access-document.png)

Um den Zugriff auf den aktuellen Ordner zu verwalten, klicken Sie in der Werkzeugleiste auf **Zugriff verwalten**.
Dafür brauchen Sie die Rolle **Besitzer** für den Ordner.

## Einen Link kopieren

**Link kopieren** im Aktionsmenü kopiert einen Link auf das Dokument.
Der Link gewährt keinen Zugriff.
Nur Personen, die bereits Zugriff haben, können das Dokument damit öffnen.
Öffnet eine Person ohne Zugriff den Link, zeigt DMS **Dateien & Ordner** ohne das Dokument.

## Weiterführende Informationen

-   [Dokumente (DMS)](../dms.md)
-   [DMS-Grundlagen](basics.md)
-   [Dateien und Ordner](files.md)
-   [Freigaben](approvals.md)
