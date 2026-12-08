# Dokumente (DMS)

Das DMS-Add-on bringt das Dokumentenmanagementsystem DMS in i-doit up.
Sie speichern, teilen und geben Dokumente in DMS frei und ordnen sie den Objekten Ihrer CMDB zu.
Diese Seite beschreibt, wo DMS in i-doit up erscheint, wie Sie einem Objekt Dokumente zuordnen und was Sie als Benutzer von i-doit up sehen.

## Was DMS ist

DMS ist das Dokumentenmanagementsystem der i-doit GmbH.
Es verwaltet Dokumente in Ordnern, mit Versionen, Zugriffsrechten und Freigabe-Workflows.
Das DMS-Add-on bettet DMS in i-doit up ein, sodass Sie mit Dokumenten arbeiten, ohne i-doit up zu verlassen.

Das DMS-Add-on ergänzt i-doit up um vier Dinge:

-   Den Menüpunkt **DMS** unter **Add-ons**, der Ihre Dokumente zeigt.
-   Das Widget **Documents** auf Objekten, das die Dokumente des Objekts auflistet.
-   Die Insel **Documents**, in der Sie einem Objekt Dokumente zuordnen.
-   Die Schaltfläche **Manage in DMS**, die das vollständige DMS in einem neuen Browser-Tab öffnet.

Die Texte des Add-ons sind immer Englisch, auch in der deutschen Oberfläche.
Das gilt für die Gruppe **Islands** (Inseln), die Insel **Documents** (Dokumente), das Widget **Documents** und die Schaltfläche **Manage in DMS** (In DMS verwalten).
Die eingebettete DMS-Ansicht folgt der Sprache Ihres DMS-Kontos, siehe [Wer was sieht](#wer-was-sieht).

## DMS über das Menü öffnen

Öffnen Sie **DMS** unter **Add-ons**.
Die Seite zeigt DMS eingebettet in i-doit up, mit Ihren Dateien und Ordnern.

![Das geöffnete Menü "Add-ons" in der oberen Leiste von i-doit up mit dem Eintrag "DMS".](../img/user/dms/up-addons-menu.png)

![Die Seite "DMS" in i-doit up mit der eingebetteten Liste der Dateien und Ordner.](../img/user/dms/up-dms-page.png)

Wenn Sie die Seite neu laden, öffnet DMS wieder den Ordner, in dem Sie zuletzt waren.

## Das Widget Documents auf Objekten

Das Widget **Documents** steht auf Objekten aller Klassen zur Verfügung.
Es listet die Dokumente auf, die dem Objekt zugeordnet sind, bis zu 25 Dokumente.

-   Klicken Sie auf den Titel eines Dokuments, um die Datei in einem neuen Browser-Tab zu öffnen.
-   Neben jedem Dokument zeigt das Widget die Dateigröße.
-   Dokumente, die Sie nicht öffnen dürfen, erscheinen grau mit **No access** statt der Größe.
    Der Tooltip lautet **You have no access to this document** (Sie haben keinen Zugriff auf dieses Dokument).
-   Sind keine Dokumente zugeordnet, zeigt das Widget **No documents assigned to this object.** (Diesem Objekt sind keine Dokumente zugeordnet).

Unten im Widget öffnet die Schaltfläche **Manage in DMS** das vollständige DMS.

## Einem Objekt Dokumente zuordnen

Die Insel **Documents** steht für Objekte aller Klassen zur Verfügung.

1.  Öffnen Sie das Objekt.
2.  Klappen Sie in der linken Seitenleiste des Objekts die Gruppe **Islands** auf.
    Der Eintrag **Documents** erscheint erst, wenn die Gruppe aufgeklappt ist.
3.  Klicken Sie auf **Documents**.

    ![Die linke Seitenleiste des Objekts "Server" mit der aufgeklappten Gruppe "Islands" (Inseln) und ihrem Eintrag "Documents" (Dokumente).](../img/user/dms/up-object-islands-group.png)

Die Seite **Documents** zeigt die Dokumente des Objekts in einer Tabelle mit den Spalten **Name**, **KI**, **Geändert**, **Typ**, **Größe**, **Autoren**, **Zugriff** und **Aktionen**.
In der Spalte **Aktionen** zeigt das Augen-Symbol die Details eines Dokuments, das Pfeil-Symbol öffnet es im vollständigen DMS.
Die Werkzeugleiste über der Tabelle bietet **Hochladen**, **Link**, **Ordner** und **Dokumente zuordnen**.

![Die Insel "Documents" des Objekts "Server" mit zwei zugeordneten Dokumenten und rechts dem Widget "Documents".](../img/user/dms/up-island-documents.png)


-   Um vorhandene Dokumente zuzuordnen, klicken Sie auf **Dokumente zuordnen**.
    Der Dialog **Dokumente zu diesem Objekt** öffnet sich.
    Wählen Sie die Dokumente aus und klicken Sie auf **Speichern** oder zum Abbrechen auf **Schließen**.

    ![Der Dialog "Dokumente zu diesem Objekt" mit der Liste der Dokumente und den Schaltflächen "Schließen" und "Speichern".](../img/user/dms/up-assign-documents-dialog.png)

    Für das Zuordnen genügt der Lesezugriff auf ein Dokument.
-   Um ein neues Dokument hinzuzufügen, klicken Sie auf **Hochladen**.
    Ein Dokument, das Sie hier hochladen, wird dem Objekt automatisch zugeordnet.

Die Texte in der eingebetteten DMS-Ansicht folgen der Sprache Ihres DMS-Kontos, nicht der von i-doit up.
Solange Ihr DMS-Konto auf Englisch steht, bietet die Werkzeugleiste **Upload**, **Link**, **Folder** und **Assign documents**, und der Dialog **Documents for this object** hat die Schaltflächen **Close** und **Save**.

Lassen sich einige Dokumente nicht zuordnen, zeigt eine Meldung, wie viele gespeichert und wie viele übersprungen wurden.
Auf die übersprungenen Dokumente fehlt Ihnen möglicherweise der Zugriff.

Die Gruppe **Islands** erscheint nur für Benutzer mit dem Recht **Zugriff auf alle Inseln**, siehe [Welten und Inseln](worlds-and-islands.md).

## Das vollständige DMS öffnen

Die Schaltfläche **Manage in DMS** öffnet das vollständige DMS in einem neuen Browser-Tab.
Sie finden sie auf der Seite **DMS** und im Widget **Documents**.
Der Tooltip lautet **Open DMS to access additional tools for organizing and managing your documents** (Öffnen Sie DMS, um auf weitere Funktionen zur Organisation und Verwaltung Ihrer Dokumente zuzugreifen).

Während DMS öffnet, zeigt die Schaltfläche **Opening DMS…** (DMS wird geöffnet).
Sie werden mit Ihrem Konto von i-doit up automatisch bei DMS angemeldet, ohne eigene Anmeldung.
Das vollständige DMS bietet alle Funktionen, zum Beispiel Teilen, Freigaben, Versionsverlauf und das Bearbeiten von Dokumenten.

## Wer was sieht

-   Der Zugriff auf Dokumente wird in DMS verwaltet, nicht in i-doit up.
    Ihre Rechte und Berechtigungen in i-doit up werden nicht an DMS übertragen.
-   Jeder Benutzer von i-doit up erhält in DMS die Rolle **user**, auch Administratoren von i-doit up.
    Die Administration von DMS ist über i-doit up nicht erreichbar.
-   DMS legt Ihr DMS-Konto an, wenn Sie DMS zum ersten Mal aus i-doit up öffnen, mit Ihrem Namen und Ihrer E-Mail-Adresse.
-   Die Sprache von DMS ist zunächst die Standardsprache, die ein DMS-Administrator festlegt.
    Sie können sie in DMS unter **Settings** (Einstellungen) ändern.
-   Ihr Benutzerkonto in i-doit up braucht eine E-Mail-Adresse.
    Ohne E-Mail-Adresse können Sie sich nicht bei DMS anmelden.

Öffnet sich DMS nicht oder zeigt einen Fehler, wenden Sie sich an Ihren Administrator, siehe [DMS-Add-on](../admin/dms.md#fehlerbehebung).

## Weiterführende Informationen

-   [DMS-Grundlagen](dms/basics.md)
-   [Dateien und Ordner](dms/files.md)
-   [Dokumente teilen](dms/sharing.md)
-   [Freigaben](dms/approvals.md)
-   [Dokumente bearbeiten](dms/editing.md)
-   [KI-Funktionen](dms/ai.md)
-   [DMS-Add-on](../admin/dms.md)
-   [Welten und Inseln](worlds-and-islands.md)
