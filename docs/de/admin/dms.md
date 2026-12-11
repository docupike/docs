# DMS-Add-on

Das DMS-Add-on verbindet i-doit up mit DMS, dem Dokumentenmanagementsystem der i-doit GmbH.
Diese Seite beschreibt, was das Add-on voraussetzt, welche Rechte es nutzt, wie Anmeldung und Rollen funktionieren und was Sie tun, wenn etwas nicht funktioniert.
Wie Benutzer mit Dokumenten arbeiten, beschreibt [Dokumente (DMS)](../user/dms.md).

## So arbeitet das Add-on

Das Add-on läuft als eigener Dienst neben i-doit up und DMS.

-   Es ergänzt den Menüpunkt **DMS** unter **Add-ons**, das Widget **Dokumente** auf Objekten aller Klassen und die Insel **Dokumente**.
-   Es bettet DMS an diesen Stellen ein.
-   Es meldet Benutzer von i-doit up automatisch bei DMS an, siehe [Anmeldung und Rollen](#anmeldung-und-rollen).

Das Add-on hat in i-doit up keine Einstellungsseite.

## Voraussetzungen

i-doit up 4.0 arbeitet mit Version 2.0 des DMS-Add-ons.
Ist das Add-on aktiv, erscheint **DMS** unter **Add-ons**.

### Voraussetzungen für Benutzer

-   DMS legt das DMS-Konto eines Benutzers mit der E-Mail-Adresse aus dem Benutzerkonto von i-doit up an.
    In i-doit up ist die E-Mail-Adresse bei jedem Benutzer ein Pflichtfeld.
    Leeren Sie das Feld, meldet i-doit up, dass das Feld erforderlich ist, und behält die bisherige Adresse.
-   Jeder Benutzer, der mit DMS arbeitet, braucht das Recht **Access DMS**, siehe [Recht Access DMS](#recht-access-dms).
-   Um die Insel **Dokumente** zu öffnen, brauchen Benutzer zusätzlich das Recht **Zugriff auf alle Inseln**, siehe [Rechte für Welten und Inseln](rights-and-permissions.md#rechte-fur-welten-und-inseln).
    Ohne dieses Recht erscheint die Gruppe **Inseln** auf Objekten nicht.
    Das Widget **Dokumente** und der Menüpunkt **DMS** hängen nicht von diesem Recht ab.
-   Sie vergeben das Recht unter **Einstellungen > Benutzerverwaltung > Rechte > Welten und Inseln > Inseln** mit **Neues Recht erstellen**.

![Der Dialog "Neues Recht erstellen" für die Rechte der Inseln mit der Option "Zugriff auf alle Inseln".](../img/admin/dms/up-rights-islands-new-right-dialog.png)

## Recht Access DMS

Das Add-on bringt ein eigenes Recht mit: **Access DMS**.
Sie finden es unter **Einstellungen > Benutzerverwaltung > Rechte** im Bereich **Add-on-Rechte**, im Eintrag **DMS Add-on**.
Die Tabelle zeigt, wer das Recht hat, mit Spalten für Benutzer, Rolle oder Gruppe, das Recht und die Aktionen.

So vergeben Sie das Recht:

1.  Klicken Sie im Eintrag **DMS Add-on** auf die Schaltfläche für ein neues Recht.
2.  Wählen Sie im Dialog einen Benutzer, eine Rolle oder eine Gruppe aus.
3.  Wählen Sie unter den Rechten **Access DMS** aus.
4.  Speichern Sie das Recht.

![Der Dialog "Create new right" (Neues Recht erstellen) des "DMS Add-on" mit dem Feld "User / Role / Group" (Benutzer, Rolle oder Gruppe) und den Optionen "All available Rights (Including future updates)" (Alle verfügbaren Rechte, einschließlich künftiger Updates) und "Access DMS".](../img/admin/dms/up-rights-dms-new-right-dialog.png)

-   Benutzer ohne dieses Recht sehen weder den Menüpunkt **DMS** noch das Widget **Dokumente** oder die Insel **Dokumente**.
-   Die Administratorrolle erhält das Recht **Access DMS** nicht automatisch.
    Vergeben Sie es nach der Installation des Add-ons zuerst an die Administratorrolle.
-   Vergeben Sie das Recht an alle weiteren Benutzer, Gruppen oder Rollen, die mit Dokumenten arbeiten, siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Anmeldung und Rollen

Öffnet ein Benutzer DMS in i-doit up, meldet das Add-on ihn mit seinem Konto von i-doit up bei DMS an.
Beim ersten Mal legt DMS ein DMS-Konto mit dem Namen und der E-Mail-Adresse des Benutzers an.

-   Die Rechte und Berechtigungen von i-doit up werden nicht an DMS übertragen.
    Der Zugriff auf Dokumente wird in DMS verwaltet.
-   Jeder Benutzer von i-doit up erhält in DMS die Rolle **user**, auch Administratoren von i-doit up.
    Die Administrationsseiten von DMS sind über i-doit up nicht erreichbar.
-   Die Sprache eines neuen DMS-Kontos ist die Standardsprache, die ein DMS-Administrator in DMS festlegt.
    Jeder Benutzer kann sie in DMS unter **Einstellungen** ändern.
-   Die Schaltfläche **In DMS verwalten** öffnet das vollständige DMS in einem neuen Browser-Tab.
    Das Add-on erzeugt den Anmeldelink erst, wenn der Benutzer auf die Schaltfläche klickt.
    Der Link ist etwa 2 Minuten gültig.

## Fehlerbehebung

| Problem | Ursache und Lösung |
| --- | --- |
| Die Anmeldung bei DMS schlägt fehl, weil die E-Mail-Adresse bereits von einem lokalen DMS-Konto verwendet wird. Die eingebettete DMS-Ansicht kann auch melden, dass die eingebettete Sitzung abgelaufen ist. | In DMS gibt es bereits ein lokales Konto mit der E-Mail-Adresse des Benutzers. Das Add-on übernimmt keine lokalen DMS-Konten. Bitten Sie einen DMS-Administrator, den Konflikt zu lösen, oder verwenden Sie in i-doit up eine andere E-Mail-Adresse. |
| Die eingebettete DMS-Ansicht meldet, dass die eingebettete Sitzung abgelaufen ist, und bittet, die Ansicht erneut aus der Anwendung zu öffnen. | Die Sitzung der eingebetteten Ansicht ist abgelaufen. Versuchen Sie es mit der Schaltfläche unter der Meldung erneut, oder öffnen Sie die Seite in i-doit up erneut. |
| Nach einem Klick auf **In DMS verwalten** öffnet sich das vollständige DMS nicht. | Der Anmeldelink ist etwa 2 Minuten gültig und wird bei jedem Klick neu erzeugt. Klicken Sie erneut auf die Schaltfläche. Blockiert der Browser Pop-ups, erlauben Sie sie für i-doit up. |
| Ein Klick auf **In DMS verwalten** öffnet die Anmeldeseite von DMS statt des vollständigen DMS. | i-doit up und DMS sind über HTTP erreichbar. DMS setzt seine Sitzungs-Cookies nur für sichere Verbindungen, deshalb verwirft der Browser sie über HTTP. Betreiben Sie i-doit up und DMS über HTTPS. |
| Das Widget **Dokumente** meldet, dass die Dokumente nicht geladen werden konnten. | Das Add-on konnte die Dokumente nicht aus DMS lesen. Laden Sie die Seite neu. Besteht das Problem weiter, wenden Sie sich an den Support unter [help@i-doit.com](mailto:help@i-doit.com). |
| Ein Dokument im Widget zeigt an, dass kein Zugriff besteht. | Der Benutzer hat in DMS keinen Zugriff auf das Dokument. Der Besitzer des Dokuments kann in DMS Zugriff gewähren. |
| Ein Administrator kann die Administration von DMS nicht öffnen. | Benutzer von i-doit up erhalten in DMS immer die Rolle **user**. Eine Administration über i-doit up ist nicht möglich. |
| Menüpunkt **DMS**, Widget **Dokumente** und Insel **Dokumente** fehlen. Ein direkter Link auf eine DMS-Seite zeigt eine Fehlerseite mit dem Code 403. | Dem Benutzer fehlt das Recht **Access DMS**, siehe [Recht Access DMS](#recht-access-dms). |
| Die Insel **Dokumente** fehlt auf Objekten, das Widget **Dokumente** erscheint aber. | Dem Benutzer fehlt das Recht **Zugriff auf alle Inseln**. |

## Weiterführende Informationen

-   [Dokumente (DMS)](../user/dms.md)
-   [Add-ons](addons.md)
-   [Rechte und Berechtigungen](rights-and-permissions.md)
-   [Benutzerverwaltung](user-management.md)
