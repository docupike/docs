# KI-Funktionen

DMS kann Vorlagen mit KI erzeugen und kennzeichnet Dokumente, die KI-generierte Inhalte enthalten.
Diese Seite beschreibt Vorlagen, wie Sie eine Vorlage mit KI erzeugen, wie Sie ein Dokument aus einer Vorlage erstellen, und die KI-Kennzeichnungen.

## Vorlagen

**Start** > **Vorlagen** listet zwei Arten von Vorlagen:

-   **Meine Vorlagen**: eigene Vorlagen, die in DMS angelegt wurden.
-   **Systemvorlagen**: Vorlagen, die mit DMS ausgeliefert werden.
    Sie sind schreibgeschützt und haben keinen Status.
    **Vorlage verwenden** im Aktionsmenü der Zeile legt eine bearbeitbare Kopie unter **Meine Vorlagen** an.

Eine Vorlage hat den Status **Entwurf** oder **Abgeschlossen** und ist **Privat** oder **Öffentlich**.
Eine öffentliche Vorlage kann jeder ändern.
Eine private Vorlage kann nur ihr Besitzer ändern.

![Die Seite "Templates" (Vorlagen) mit den Karten "Create a template" (Vorlage erstellen) und "Generate template with AI" (Vorlage mit KI erzeugen), den Reitern "System templates" (Systemvorlagen) und "My templates" (Meine Vorlagen) und Systemvorlagen mit der Markierung "Read only" (schreibgeschützt) und der Schaltfläche "Create a document" (Dokument erstellen).](../../img/user/dms/dms-templates.png)

Um Vorlagen hinzuzufügen, haben Sie diese Möglichkeiten:

-   **Vorlage erstellen**: Sie beginnen mit einer leeren Vorlage und bauen sie selbst auf.
-   **Vorlage mit KI erzeugen**: Eine KI schreibt einen ersten Entwurf, siehe [Eine Vorlage mit KI erzeugen](#eine-vorlage-mit-ki-erzeugen).
-   Hochladen unter **Meine Vorlagen**: Die Schaltfläche öffnet den Dialog **Vorlagen importieren**, in dem Sie eine oder mehrere Word-Dateien (.docx) hochladen.
    Jede Datei wird zu einer Vorlage mit dem Status **Abgeschlossen** unter **Meine Vorlagen**.

Unter **Meine Vorlagen** legen Sie außerdem Ordner für Ihre Vorlagen an.

![Der Dialog "Import templates" (Vorlagen importieren) mit der Schaltfläche "Choose .docx files" (DOCX-Dateien auswählen) und den Schaltflächen "Cancel" (Abbrechen) und "Import 0" (0 importieren).](../../img/user/dms/dms-import-templates-dialog.png)

## Eine Vorlage mit KI erzeugen

**Vorlage mit KI erzeugen** führt Sie durch drei Schritte.

1.  **Parameter definieren**
    -   Geben Sie den **Vorlagenname** ein und wählen Sie die **Dokumentsprache**.
    -   Wählen Sie den **Zugriff**: **Privat** oder **Öffentlich**.
    -   Wählen Sie den **Funktionsbereich**: **ISMS**, **BCM**, **DSGVO** oder **Allgemein**.
    -   Wählen Sie den **Vorlagenstil**: **Richtlinie**, **Verfahren**, **Konzept**, **Leitlinie** oder **Bericht**.
    -   Beschreiben Sie optional Ihre Situation unter **Kontextparameter**: **Branche oder Sektor**, **Unternehmensgröße**, **Zuständige Abteilung** und **Spezifische Anforderungen**.
    -   Ergänzen Sie optional eigene Anweisungen unter **KI-Prompt-Anweisungen**.
2.  **Vorschau & Verfeinern**
    -   Klicken Sie auf **Vorschau erzeugen**.
        **Neu erzeugen** erstellt einen neuen Entwurf.
    -   Beschreiben Sie unter **Mit KI verbessern** eine Änderung und klicken Sie auf **Verbessern**.
        Schnellaktionen wie **Kürzer fassen**, **Förmlicherer Ton**, **Mehr Details ergänzen**, **Sprache vereinfachen** und **Aufzählungen verwenden** führen häufige Änderungen aus.
    -   Hervorgehobene Felder in doppelten geschweiften Klammern sind Platzhalter, die Sie später ausfüllen.
3.  **Vorlage bearbeiten**
    -   Bearbeiten Sie den Text der Vorlage.
    -   Klicken Sie auf **Als Entwurf speichern**, um später weiterzuarbeiten, oder auf **Vorlage abschließen**, um sie fertigzustellen.

Ihre Eingaben werden nur von dem KI-Anbieter verarbeitet, der für Ihre Organisation konfiguriert ist.

Ist kein KI-Anbieter konfiguriert, zeigt DMS **Die KI-Erzeugung wird verfügbar, sobald ein Administrator einen KI-Anbieter konfiguriert hat.**, und Sie können keine Vorlagen erzeugen.
Den KI-Anbieter konfiguriert ein DMS-Administrator.

![Der Dialog "Generate template with AI" (Vorlage mit KI erzeugen) im Schritt "Define Parameters" (Parameter definieren) mit dem Hinweis "AI generation becomes available once an administrator configures an AI provider." (Die KI-Erzeugung wird verfügbar, sobald ein Administrator einen KI-Anbieter konfiguriert hat) und der deaktivierten Schaltfläche "Generate preview" (Vorschau erzeugen).](../../img/user/dms/dms-generate-template-ai.png)

## Ein Dokument aus einer Vorlage erstellen

1.  Öffnen Sie **Start** > **Vorlagen**.
2.  Klicken Sie in der Zeile der Vorlage auf **Dokument erstellen**.
    Der Dialog **Dokument aus Vorlage erstellen** öffnet sich.
3.  Geben Sie den **Dokumentname** ein und wählen Sie den **Speicherort**.
4.  Klicken Sie auf **Als Dokument speichern**.

![Der Dialog "Create document from Template" (Dokument aus Vorlage erstellen) mit den Feldern "Document name" (Dokumentname) und "Location" (Ablageort) und der Schaltfläche "Save as Document" (Als Dokument speichern).](../../img/user/dms/dms-create-document-from-template.png)

Das neue Dokument erscheint im gewählten Ordner.
Sie können es im Editor bearbeiten, siehe [Dokumente bearbeiten](editing.md).

## KI-Kennzeichnungen

Dokumente und Vorlagen mit KI-generierten Inhalten zeigen eine Kennzeichnung:

| Kennzeichnung | Bedeutung |
| ------------- | --------- |
| **KI-generiert** | Der Inhalt wurde von KI erzeugt und von keiner Person geändert. |
| **KI-unterstützt** | Der Inhalt wurde von KI erzeugt und danach von einer Person geändert. |

Ein Dokument, das aus einer Vorlage erstellt wurde, übernimmt die Kennzeichnung der Vorlage.
Wenn Sie ein als **KI-generiert** markiertes Dokument oder eine solche Vorlage im Editor speichern, wechselt die Kennzeichnung auf **KI-unterstützt**.
Wenn Sie die Datei eines Dokuments durch eine hochgeladene Datei ersetzen, entfällt die Kennzeichnung.

## Weiterführende Informationen

-   [Dokumente (DMS)](../dms.md)
-   [DMS-Grundlagen](basics.md)
-   [Dateien und Ordner](files.md)
-   [Dokumente bearbeiten](editing.md)
