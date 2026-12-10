# Mandanten

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/TenantsSettings`, `pages/Settings/TenantDetailsPage`, `modules/TenantsSelect`, `CqrsIntegrationBundle/Domain/User/Domain.php`, `Permissions/Acl/AclEntry.php`, Routen `AdvancedSecurityBundle/config/routes/v2.yaml`) und auf der Doku-Instanz geprüft (4.0.0-rc.4, ein Mandant „Default“, 10.12.2026). Korrigiert: Das Recht heißt „Verwalten“ in der Methode Mandanten; ein Mandant mit Objekten lässt sich nicht löschen (die bisherige Seite sagte, Löschen entferne alle Objekte); gelöscht wird in der Liste, nicht auf der Detailseite; die Mandantenauswahl wird immer angezeigt; Rechte gelten nicht je Mandant. Deutsche Bezeichnungen aus `messages.de.json`, Screenshots mit englischer Oberfläche. -->

i-doit up kann eine Instanz in mehrere **Mandanten** aufteilen.
Jedes Objekt gehört zu genau einem Mandanten, und ein Benutzer sieht nur die Objekte der ihm zugewiesenen Mandanten.
Diese Seite erklärt, wie Sie Mandanten anlegen, umbenennen und löschen, wie Sie Benutzer zuweisen und wie Mandanten Berechtigungen beeinflussen.

## Benötigtes Recht

Zum Verwalten von Mandanten benötigen Sie das Recht **Verwalten** in der Methode **Mandanten** (Thema **i-doit up**), siehe [Rechte und Berechtigungen](rights-and-permissions.md).
Die Anzahl der Mandanten begrenzt die Metrik **Mandanten** Ihrer Lizenz; ist die Grenze erreicht, ist **Neuer Mandant** deaktiviert, siehe [Lizenzen](licenses.md#wenn-ein-limit-erreicht-ist).
Zum Umbenennen eines Mandanten ist außerdem die Lizenzmetrik **Rechteverwaltung** nötig.

## Die Seite Mandanten

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und gehen Sie zu **Administration > Mandanten**.

![Die Seite Tenants mit dem Button „New tenant“, dem Filter „Title“ und einer Tabelle mit den Spalten „Actions“, „Title“, „Number of objects“ und „Number of users“. Die einzige Zeile ist der Mandant Default mit 256 Objekten und 1 Benutzer.](../img/admin/tenants.png)

Die Tabelle hat die Spalten **Titel**, **Anzahl der Objekte** und **Anzahl der Benutzer**.
In der Spalte **Aktionen** öffnet das Pfeilsymbol den Mandanten, das Papierkorbsymbol löscht ihn.
Mit dem Filter **Titel** finden Sie einen Mandanten.

### Mandant anlegen

1. Klicken Sie auf **Neuer Mandant**.
    Der Dialog **Neuen Mandanten erstellen** öffnet sich.
2. Geben Sie einen **Titel** ein (Pflichtfeld).
3. Wählen Sie optional die **Benutzer**, die Zugriff auf den Mandanten erhalten.
4. Klicken Sie auf **Speichern**.

![Der Dialog „Create new tenant“ mit dem Pflichtfeld „Title“, dem Auswahlfeld „Users“ und den Buttons „Save“ und „Cancel“.](../img/admin/tenants-new.png)

i-doit up bestätigt mit _Mandant {Titel} erstellt_.
Der neue Mandant ist leer.

<!-- REVIEW (`cpm358`, 2026-12-10): Nicht geprüft, ob ein neuer Mandant eigene Kopien von Klassen, Kategorien oder Berichten erhält oder die Konfiguration der Instanz teilt. Der Code trennt Objekte, Berechtigungen und die IP-Adressprüfung je Mandant; Martin/Entwicklung: Was ist noch mandantenbezogen? -->

### Mandant umbenennen und Benutzer verwalten

Klicken Sie in der Zeile des Mandanten auf das Pfeilsymbol.
Die Seite **{Titel} Details** zeigt das Feld **Name** und die Tabelle **Zugewiesene Benutzer** mit den Spalten **Name**, **Benutzername**, **E-Mail-Adresse**, **Rolle**, **Benutzergruppe** und **Status**.

![Die Seite „Default details“ mit dem Feld Name (Default) und der Tabelle „Assigned users“ mit den Buttons „Assign“ und „Unassign“ und dem Benutzer Admin.](../img/admin/tenants-details.png)

- Um den Mandanten umzubenennen, bearbeiten Sie das Feld **Name**: Fahren Sie mit der Maus darüber, klicken Sie auf das Stiftsymbol, geben Sie den neuen Namen ein und bestätigen Sie.
- Um Benutzern Zugriff zu geben, klicken Sie auf **Zuweisen**, wählen Sie im Dialog **Benutzer zuweisen** die Benutzer aus (Suche über **Benutzername** oder **Alle auswählen**) und klicken Sie auf **Speichern**.
- Um den Zugriff zu entziehen, markieren Sie die Benutzer in der Tabelle, klicken Sie auf **Zuweisung aufheben** und bestätigen Sie.
    Benutzer ohne Zuweisung haben keinen Zugriff mehr auf den Mandanten.

### Mandant löschen

1. Klicken Sie auf der Seite **Mandanten** in der Zeile des Mandanten auf das Papierkorbsymbol.
2. Bestätigen Sie die Frage _Möchten Sie den Mandanten {Titel} wirklich löschen?_.
    Das Löschen lässt sich nicht rückgängig machen.

Ein Mandant, der noch Objekte enthält, lässt sich nicht löschen.
i-doit up zeigt dann _Mandant kann nicht gelöscht werden_: Löschen Sie zuerst alle Objekte des Mandanten und versuchen Sie es erneut.

<!-- REVIEW (`cpm358`, 2026-12-10): Die Prüfung steckt im Dialog (`modules/TenantsSettings/containers/Deletion.js:19`, `tenant?.objects !== 0`); ob auch das Backend ablehnt, ist nicht geprüft. Was mit Benutzern geschieht, deren Standardmandant gelöscht wird, ist im Code nicht erkennbar. -->

## Mandanten einem Benutzer zuweisen

Mandanten können Sie auch auf der Seite des Benutzers zuweisen:

1. Gehen Sie zu **Einstellungen > Benutzerverwaltung > Benutzer** und öffnen Sie den Benutzer.
2. Gehen Sie zu **Mandanten**.
3. Klicken Sie auf **Zuweisen**, wählen Sie im Dialog **Mandanten zuweisen** die Mandanten aus und speichern Sie.

Siehe [Benutzerverwaltung](user-management.md#mandanten-eines-benutzers).

Legen Sie einen Benutzer in einer Instanz mit nur einem Mandanten an, weist i-doit up ihn automatisch diesem Mandanten zu.
Bei mehreren Mandanten hat der Dialog **Neuen Benutzer erstellen** das Feld **Mandanten**.

!!! info "Benutzer ohne Mandant"
    Ein Benutzer ohne Mandant kann sich anmelden, sieht aber _Ihr Benutzerkonto ist keinem Mandanten zugewiesen, daher können Sie auf keine Objekte zugreifen._
    Weisen Sie dem Benutzer mindestens einen Mandanten zu.

## Standardmandant

Der **Standardmandant** eines Benutzers ist der Mandant, der nach der Anmeldung aktiv ist.
Sie legen ihn im Feld **Standardmandant** auf der Seite **Mandanten** des Benutzers fest; auswählbar sind nur zugewiesene Mandanten.
Die Spalte **Als Standard festlegen** in der Tabelle **Zugewiesene Mandanten** zeigt den aktuellen Standardmandanten.

## Zwischen Mandanten wechseln

Die obere Leiste zeigt neben dem Logo den aktiven Mandanten mit der Beschriftung **Mandant**.
Ein Klick darauf öffnet die Liste der Mandanten des Benutzers mit der Anzahl der Objekte je Mandant; wählen Sie dort einen anderen Mandanten.
i-doit up zeigt dann nur die Daten des gewählten Mandanten.
Benutzer mit dem Mandanten-Recht finden in dieser Liste außerdem den Link **Mandanteneinstellungen**.
Siehe [Zwischen Mandanten wechseln](../user/basics/tenant-switcher.md).

## Mandanten und Berechtigungen

- **Objekte** gehören zu einem Mandanten. Benutzer sehen nur Objekte ihrer zugewiesenen Mandanten.
- **Berechtigungen** gelten in allen Mandanten des Benutzers, sofern sie nicht mit dem Feld **Mandant** auf einen Mandanten beschränkt sind, siehe [Berechtigungen](permissions.md#mandanten).
- **Rechte** gelten nicht je Mandant; ein Recht gilt in jedem Mandanten.
- Netzwerkdaten, zum Beispiel die Prüfung auf doppelte IP-Adressen, werden je Mandant ausgewertet.

## Weiterführende Informationen

- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Berechtigungen](permissions.md)
- [Benutzerverwaltung](user-management.md)
- [Zwischen Mandanten wechseln](../user/basics/tenant-switcher.md)
