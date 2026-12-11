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
-   Das Widget **Dokumente** auf Objekten, das die Dokumente des Objekts auflistet.
-   Die Insel **Dokumente**, in der Sie einem Objekt Dokumente zuordnen.
-   Die Schaltfläche **In DMS verwalten**, die das vollständige DMS in einem neuen Browser-Tab öffnet.

Die eingebettete DMS-Ansicht folgt der Sprache Ihres DMS-Kontos, siehe [Wer was sieht](#wer-was-sieht).

## Voraussetzungen

-   i-doit up 4.0 arbeitet mit Version 2.0 des DMS-Add-ons.
-   Sie brauchen das Recht **Access DMS**.
    Ohne dieses Recht blendet i-doit up den Menüpunkt **DMS**, das Widget **Dokumente** und die Insel **Dokumente** aus.
    Öffnen Sie eine DMS-Seite ohne dieses Recht über einen direkten Link, zeigt i-doit up eine Fehlerseite mit dem Code 403.
-   Für die Insel **Dokumente** brauchen Sie zusätzlich das Recht **Zugriff auf alle Inseln**, siehe [Welten und Inseln](worlds-and-islands.md).
-   Ihr Benutzerkonto in i-doit up braucht eine E-Mail-Adresse, siehe [Wer was sieht](#wer-was-sieht).

## DMS über das Menü öffnen

Öffnen Sie **DMS** unter **Add-ons**.
Die Seite zeigt DMS eingebettet in i-doit up, mit Ihren Dateien und Ordnern.

![Das geöffnete Menü "Add-ons" in der oberen Leiste von i-doit up mit dem Eintrag "DMS".](../img/user/dms/up-addons-menu.png)

![Die Seite "DMS" in i-doit up mit der eingebetteten Liste der Dateien und Ordner.](../img/user/dms/up-dms-page.png)

Wenn Sie im aktuellen Ordner schreiben dürfen, bietet die Werkzeugleiste **Hochladen** für eine oder mehrere Dateien, **Link** für einen Link auf eine Webseite oder ein Online-Dokument und **Ordner** für einen neuen Ordner.
Ob Sie im obersten Ordner **Dateien & Ordner** Inhalte anlegen dürfen, hängt von Ihrem Zugriff in DMS ab.
Fehlen die Schaltflächen dort, öffnen Sie einen Ordner, den ein DMS-Administrator oder der Eigentümer des Ordners mit Ihnen geteilt hat.
Über der Liste filtern das Feld **Filter…** und die Schaltfläche **Filter** die Dokumente.
Innerhalb von i-doit up läuft DMS ohne eigene Navigation und Kopfzeile.
Für Vorlagen, Freigaben und die weiteren Funktionen von DMS nutzen Sie [In DMS verwalten](#das-vollstandige-dms-offnen).

Wenn Sie die Seite neu laden, öffnet DMS wieder den Ordner, in dem Sie zuletzt waren.

## Das Widget Dokumente auf Objekten

Das Widget **Dokumente** steht auf Objekten aller Klassen zur Verfügung.
Es listet die Dokumente auf, die dem Objekt zugeordnet sind, bis zu 25 Dokumente.
Archivierte Dokumente listet es nicht auf.

![Das Widget "Documents" (Dokumente) im Widget-Bereich eines Objekts mit zwei PDF-Dateien, ihrer Größe und der Schaltfläche "Manage in DMS" (In DMS verwalten).](../img/user/dms/up-widget-documents.png)

-   Klicken Sie auf den Titel eines Dokuments, um die Datei in einem neuen Browser-Tab zu öffnen.
-   Neben jedem Dokument zeigt das Widget die Dateigröße.
-   Dokumente, die Sie nicht öffnen dürfen, erscheinen grau, und statt der Größe zeigt das Widget, dass Sie keinen Zugriff haben.
-   Sind keine Dokumente zugeordnet, zeigt das Widget einen Hinweis, dass dem Objekt keine Dokumente zugeordnet sind.

Unten im Widget öffnet die Schaltfläche **In DMS verwalten** das vollständige DMS.

Wie Sie das Widget ein- oder ausblenden, steht unter [Objektdetailseite](basics/object-details.md).

## Einem Objekt Dokumente zuordnen

Die Insel **Dokumente** steht für Objekte aller Klassen zur Verfügung.

1.  Öffnen Sie das Objekt.
2.  Klappen Sie in der linken Seitenleiste des Objekts die Gruppe **Inseln** auf.
    Ist die Gruppe zugeklappt, klappen Sie sie auf.
3.  Klicken Sie auf **Dokumente**.

    ![Die linke Seitenleiste des Objekts "Server" mit der aufgeklappten Gruppe "Islands" (Inseln) und ihrem Eintrag "Documents" (Dokumente).](../img/user/dms/up-object-islands-group.png)

Die Seite **Dokumente** zeigt die Dokumente des Objekts in einer Tabelle mit den Spalten **Name**, **KI**, **Geändert**, **Typ**, **Größe**, **Autoren**, **Zugriff** und **Aktionen**.
Archivierte Dokumente erscheinen hier nicht.
In der Spalte **Aktionen** zeigt das Augen-Symbol die Details eines Dokuments, das Pfeil-Symbol öffnet es im vollständigen DMS.
Die Werkzeugleiste über der Tabelle bietet **Dokumente zuordnen** und einen Filter.
Wenn Sie im aktuellen Ordner schreiben dürfen, bietet sie zusätzlich **Hochladen**, **Link** und **Ordner**.

![Die Insel "Documents" (Dokumente) des Objekts "Server" mit zwei zugeordneten Dokumenten und rechts dem Widget "Documents" (Dokumente).](../img/user/dms/up-island-documents.png)

-   Um vorhandene Dokumente zuzuordnen, klicken Sie auf **Dokumente zuordnen**.
    Der Dialog **Dokumente zu diesem Objekt** öffnet sich.
    Er führt die Dokumente aller Ordner in einer Liste und zeigt zu jedem Dokument seinen Ordner.
    Wählen Sie die Dokumente aus und klicken Sie auf **Speichern** oder zum Abbrechen auf **Schließen**.
    i-doit up bestätigt das Speichern mit einer Meldung.

    ![Der Dialog "Dokumente zu diesem Objekt" mit der Liste der Dokumente und den Schaltflächen "Schließen" und "Speichern".](../img/user/dms/up-assign-documents-dialog.png)

    Für das Zuordnen genügt der Lesezugriff auf ein Dokument.
-   Um ein neues Dokument hinzuzufügen, klicken Sie auf **Hochladen**, sofern die Schaltfläche angezeigt wird.
    Dateien, Links und Ordner, die Sie hier mit **Hochladen**, **Link** oder **Ordner** anlegen, werden dem Objekt automatisch zugeordnet.

Die Texte in der eingebetteten DMS-Ansicht folgen der Sprache Ihres DMS-Kontos, nicht der von i-doit up.
Solange Ihr DMS-Konto auf Englisch steht, bietet die Werkzeugleiste **Assign documents** und, wenn Sie schreiben dürfen, **Upload**, **Link** und **Folder**, und der Dialog **Documents for this object** hat die Schaltflächen **Close** und **Save**.

Lassen sich einige Dokumente nicht zuordnen, zeigt eine Meldung, wie viele gespeichert und wie viele übersprungen wurden.
Auf die übersprungenen Dokumente fehlt Ihnen möglicherweise der Zugriff.

Die Gruppe **Inseln** erscheint nur für Benutzer mit dem Recht **Zugriff auf alle Inseln**, siehe [Welten und Inseln](worlds-and-islands.md).

## Das vollständige DMS öffnen

Die Schaltfläche **In DMS verwalten** öffnet das vollständige DMS in einem neuen Browser-Tab.
Sie finden sie auf der Seite **DMS** und im Widget **Dokumente**.
Der Tooltip lautet **Öffnen Sie DMS, um auf weitere Funktionen zur Organisation und Verwaltung Ihrer Dokumente zuzugreifen.**

Während DMS öffnet, zeigt die Schaltfläche **DMS wird geöffnet…**.
Sie werden mit Ihrem Konto von i-doit up automatisch bei DMS angemeldet, ohne eigene Anmeldung.
Das vollständige DMS bietet alle Funktionen, zum Beispiel Teilen, Freigaben, Versionsverlauf und das Bearbeiten von Dokumenten.

## Wer was sieht

-   Der Zugriff auf Dokumente wird in DMS verwaltet, nicht in i-doit up.
    Ihre Rechte und Berechtigungen in i-doit up werden nicht an DMS übertragen.
-   Jeder Benutzer von i-doit up erhält in DMS die Rolle **user**, auch Administratoren von i-doit up.
    Die Administration von DMS ist über i-doit up nicht erreichbar.
-   DMS legt Ihr DMS-Konto an, wenn Sie DMS zum ersten Mal aus i-doit up öffnen, mit Ihrem Namen und Ihrer E-Mail-Adresse.
-   Die Sprache von DMS ist zunächst die Standardsprache, die ein DMS-Administrator festlegt.
    Sie können sie in DMS unter **Einstellungen** ändern.
-   Ihr Benutzerkonto in i-doit up braucht eine E-Mail-Adresse.
    Ohne E-Mail-Adresse können Sie sich nicht bei DMS anmelden.

Öffnet sich DMS nicht oder zeigt einen Fehler, wenden Sie sich an Ihren Administrator, siehe [DMS-Add-on](../admin/dms.md#fehlerbehebung).

## Gemeinsame Dokumente mit Suite+

Nutzt Ihre Organisation auch Suite+ und arbeiten beide Produkte mit demselben DMS, sehen beide Seiten dieselben Dokumente:

-   Ein Dokument, das Sie in i-doit up einem Objekt zuordnen, erscheint auch am passenden Asset in Suite+, und umgekehrt.
    Objekt und Asset werden über die Referenz zugeordnet, die die [Suite+ Bridge](../admin/suite-plus.md) speichert.
-   Wer ein Dokument sehen oder ändern darf, entscheidet DMS, nicht die Rechte in i-doit up oder Suite+.

## Weiterführende Informationen

-   [DMS-Grundlagen](dms/basics.md)
-   [Dateien und Ordner](dms/files.md)
-   [Dokumente teilen](dms/sharing.md)
-   [Freigaben](dms/approvals.md)
-   [Dokumente bearbeiten](dms/editing.md)
-   [KI-Funktionen](dms/ai.md)
-   [DMS-Add-on](../admin/dms.md)
-   [Welten und Inseln](worlds-and-islands.md)
-   [Objektdetailseite](basics/object-details.md)
-   [Suite+ Bridge](../admin/suite-plus.md)
