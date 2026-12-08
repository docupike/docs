# DMS-Add-on

Das DMS-Add-on verbindet i-doit up mit DMS, dem Dokumentenmanagementsystem der i-doit GmbH.
Diese Seite beschreibt, wie Sie das Add-on erhalten, was es voraussetzt, wie Anmeldung und Rollen funktionieren und was Sie tun, wenn etwas nicht funktioniert.
Wie Benutzer mit Dokumenten arbeiten, beschreibt [Dokumente (DMS)](../user/dms.md).

## So arbeitet das Add-on

Das Add-on läuft als eigener Dienst neben i-doit up und DMS.

-   Es ergänzt den Menüpunkt **DMS** unter **Add-ons**, das Widget **Documents** auf Objekten aller Klassen und die Insel **Documents**.
-   Es bettet DMS an diesen Stellen ein.
-   Es meldet Benutzer von i-doit up automatisch bei DMS an, siehe [Anmeldung und Rollen](#anmeldung-und-rollen).

Das Add-on hat in i-doit up keine Einstellungsseite.

## Das Add-on erhalten

### i-doit up in der Cloud

DMS steht nur für i-doit up in der Cloud zur Verfügung.

!!! info
    In der SaaS-Version von i-doit up übernimmt die i-doit GmbH die Installation von Add-ons.

Nach der Installation erscheint **DMS** unter **Add-ons**.

### Voraussetzungen für Benutzer

-   Jeder Benutzer, der mit DMS arbeitet, braucht in seinem Benutzerkonto von i-doit up eine E-Mail-Adresse.
    Ohne E-Mail-Adresse schlägt die Anmeldung bei DMS fehl.
-   Um die Insel **Documents** zu öffnen, brauchen Benutzer das Recht **Zugriff auf alle Inseln**, siehe [Rechte für Welten und Inseln](rights-and-permissions.md#rechte-fur-welten-und-inseln).
    Ohne dieses Recht erscheint die Gruppe **Islands** auf Objekten nicht.
    Das Widget **Documents** und der Menüpunkt **DMS** hängen nicht von diesem Recht ab.
-   Sie vergeben das Recht unter **Einstellungen > Benutzerverwaltung > Rechte > Welten und Inseln > Inseln** mit **Neues Recht erstellen**.
-   Das DMS-Add-on hat in i-doit up keine eigenen Rechte.

![Der Dialog "Neues Recht erstellen" für die Rechte der Inseln mit der Option "Zugriff auf alle Inseln".](../img/admin/dms/up-rights-islands-new-right-dialog.png)

## Anmeldung und Rollen

Öffnet ein Benutzer DMS in i-doit up, meldet das Add-on ihn mit seinem Konto von i-doit up bei DMS an.
Beim ersten Mal legt DMS ein DMS-Konto mit dem Namen und der E-Mail-Adresse des Benutzers an.

-   Die Rechte und Berechtigungen von i-doit up werden nicht an DMS übertragen.
    Der Zugriff auf Dokumente wird in DMS verwaltet.
-   Jeder Benutzer von i-doit up erhält in DMS die Rolle **user**, auch Administratoren von i-doit up.
    Die Administrationsseiten von DMS sind über i-doit up nicht erreichbar.
-   Die Sprache eines neuen DMS-Kontos ist die Standardsprache, die ein DMS-Administrator in DMS festlegt.
    Jeder Benutzer kann sie in DMS unter **Settings** (Einstellungen) ändern.
-   Die Schaltfläche **Manage in DMS** öffnet das vollständige DMS in einem neuen Browser-Tab.
    Das Add-on erzeugt den Anmeldelink erst, wenn der Benutzer auf die Schaltfläche klickt.
    Der Link ist etwa 2 Minuten gültig.

## Fehlerbehebung

| Problem | Ursache und Lösung |
| --- | --- |
| Ein Benutzer kann sich nicht bei DMS anmelden. | Das Benutzerkonto in i-doit up hat keine E-Mail-Adresse. Tragen Sie beim Benutzer eine E-Mail-Adresse ein, siehe [Benutzerverwaltung](user-management.md). |
| Die Anmeldung bei DMS schlägt fehl mit **Email ... is already used by a local account; SSO cannot take it over.** (Die E-Mail-Adresse wird bereits von einem lokalen Konto verwendet, SSO kann es nicht übernehmen). Die eingebettete DMS-Ansicht kann auch **This embedded session has expired.** zeigen. | In DMS gibt es bereits ein lokales Konto mit der E-Mail-Adresse des Benutzers. Das Add-on übernimmt keine lokalen DMS-Konten. Bitten Sie einen DMS-Administrator, den Konflikt zu lösen, oder verwenden Sie in i-doit up eine andere E-Mail-Adresse. |
| Die eingebettete DMS-Ansicht zeigt **This embedded session has expired. Please reopen this panel from the host application.** (Die eingebettete Sitzung ist abgelaufen. Öffnen Sie die Ansicht erneut aus der Anwendung). | Die Sitzung der eingebetteten Ansicht ist abgelaufen. Der Text erscheint immer auf Englisch. Klicken Sie auf **Try again** (Erneut versuchen) oder öffnen Sie die Seite in i-doit up erneut. |
| Nach einem Klick auf **Manage in DMS** öffnet sich das vollständige DMS nicht. | Der Anmeldelink ist etwa 2 Minuten gültig und wird bei jedem Klick neu erzeugt. Klicken Sie erneut auf die Schaltfläche. Blockiert der Browser Pop-ups, erlauben Sie sie für i-doit up. |
| Das Widget **Documents** zeigt **Documents could not be loaded.** (Dokumente konnten nicht geladen werden). | Das Add-on konnte die Dokumente nicht aus DMS lesen. Laden Sie die Seite neu. Besteht das Problem weiter, wenden Sie sich an den Support. |
| Ein Dokument im Widget zeigt **No access**. | Der Benutzer hat in DMS keinen Zugriff auf das Dokument. Der Besitzer des Dokuments kann in DMS Zugriff gewähren. |
| Ein Administrator kann die Administration von DMS nicht öffnen. | Benutzer von i-doit up erhalten in DMS immer die Rolle **user**. Eine Administration über i-doit up ist nicht möglich. |
| Die Insel **Documents** fehlt auf Objekten. | Dem Benutzer fehlt das Recht **Zugriff auf alle Inseln**. |

## Weiterführende Informationen

-   [Dokumente (DMS)](../user/dms.md)
-   [Add-ons](addons.md)
-   [Rechte und Berechtigungen](rights-and-permissions.md)
-   [Benutzerverwaltung](user-management.md)
