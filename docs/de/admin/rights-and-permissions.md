# Rechte und Berechtigungen

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (Rechte-Definitionen in `AdvancedSecurityBundle/config/default/rights.yaml` und den `rights.yaml` der übrigen Bundles, Routen-Anforderungen `_rights`/`_license`, `Permissions/Acl/AclEntry.php`) und auf der Doku-Instanz geprüft (4.0.0-rc.4, 10.12.2026): Die Rechte je Methode stammen aus dem Dialog „Create new right“ jeder Methode. Korrigiert: Rechte gelten nicht je Mandant (die Rechte-Entität hat keinen Mandanten); die Beispielrechte „Benutzer verwalten“ und „Konfiguration bearbeiten“ gibt es nicht. Deutsche Bezeichnungen aus `messages.de.json`, Screenshots mit englischer Oberfläche. -->

i-doit up steuert mit zwei sich ergänzenden Konzepten, was Benutzer tun dürfen:

- **Rechte** legen fest, welche Funktionen und Einstellungsseiten ein Benutzer verwenden darf, zum Beispiel Benutzer anlegen, Klassen verwalten oder Daten exportieren.
    Rechte gelten für die ganze Instanz, in jedem Mandanten.
- **Berechtigungen** legen fest, was ein Benutzer mit den Objekten selbst tun darf: Kategorieeinträge lesen, erstellen, bearbeiten oder löschen und Objekte erstellen, archivieren, löschen oder wiederherstellen.
    Berechtigungen lassen sich auf eine Klasse, ein Objekt, einen Standort oder einen Mandanten beschränken.
    Siehe [Berechtigungen](permissions.md).

Beides vergeben Sie direkt an einen Benutzer, an eine Rolle oder an eine Benutzergruppe.

## Wo Sie sie verwalten

Beides finden Sie unter **Einstellungen > Benutzerverwaltung** (öffnen Sie die **Einstellungen** im Benutzermenü oben rechts):

| Seite | Zweck |
|---|---|
| **Benutzer** | Benutzer anlegen, bearbeiten, deaktivieren; Rollen, Gruppen, Mandanten zuweisen. Siehe [Benutzerverwaltung](user-management.md). |
| **Benutzergruppen** | Bündel von Benutzern; eine Gruppe gibt ihre Rollen an jedes Mitglied weiter. |
| **Rollen** | Benannte Bündel von Rechten und Berechtigungen. |
| **Rechte** | Rechte vergeben, sortiert nach Thema und Methode. |
| **Berechtigungen** | Berechtigungen auf Objekte vergeben, siehe [Berechtigungen](permissions.md). |

Die Seiten **Rechte** und **Berechtigungen** erfordern die Rechte **Rechte verwalten** und **Berechtigungen verwalten** sowie die Lizenzmetrik **Rechteverwaltung**, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).

## Wie sie zusammenwirken

Ein Benutzer darf etwas tun, wenn beides zutrifft:

1. Der Benutzer hat das **Recht** für die Funktion, zum Beispiel **Kategorien verwalten**, um den Kategorie-Generator zu öffnen.
2. Eine **Berechtigung** erlaubt die Aktion auf den betroffenen Objekten, zum Beispiel **Lesen** auf **Alle Objekte** oder auf das bestimmte Objekt.

Rechte und Berechtigungen sind additiv: Sie summieren sich aus direkten Zuweisungen, Rollen und den Rollen von Benutzergruppen.
Nichts verweigert ein Recht oder eine Berechtigung.

**Beispiel:** Die Benutzerin *Jane* ist Mitglied der Gruppe *Netzwerktechniker*, die die Rolle *admin* hat.
Jane erhält über *Netzwerktechniker* jedes Recht von *admin*; eine direkte Zuweisung ist nicht nötig.

## Die Seite Rechte

Gehen Sie zu **Einstellungen > Benutzerverwaltung > Rechte**.
Die linke Spalte listet die Rechte nach Thema und Methode: das Thema **i-doit up**, das Thema **Welten und Inseln** und unter **Add-on rights** einen Eintrag je installiertem Add-on.
Mit **In Rechten suchen** unten in der Spalte finden Sie eine Methode.
Klicken Sie auf eine Methode, um zu sehen, wer welche ihrer Rechte hat.

![Die Seite Rights mit der ausgewählten Methode Administration. Die linke Spalte listet die Themen „i-doit up“ (Automation, Administration, CMDB, Users, Views and themes, Reports, Tenants, Export, Import, Relations, Addons), „Worlds and Islands“ (Worlds, Islands) und „Add-on rights“ (DMS Add-on). Rechts zeigt die Tabelle für Administration die Filter „User / Role / Group“ und „Right“ und eine Zeile: admin mit „All rights“. Über der Tabelle steht der Button „New right“.](../img/admin/rights.png)

Die Tabelle einer Methode hat die Spalten **Benutzer / Rolle / Gruppe** und **Recht** sowie die gleichnamigen Filter.
**Alle Rechte** bedeutet, dass der Eintrag jedes Recht der Methode hat, auch Rechte, die spätere Versionen hinzufügen.

### Recht vergeben

1. Klicken Sie auf die Methode, zum Beispiel **Administration**.
2. Klicken Sie auf **Neues Recht**.
    Der Dialog **Neues Recht erstellen** öffnet sich.
3. Wählen Sie unter **Benutzer / Rolle / Gruppe** einen oder mehrere Benutzer, Rollen oder Gruppen.
4. Wählen Sie unter **Rechte** die Rechte aus, oder wählen Sie **Alle verfügbaren Rechte (einschließlich zukünftiger Updates)**.
5. Klicken Sie auf **Speichern**.

![Der Dialog „Create new right“ für die Methode Administration mit dem leeren Feld „User / Role / Group“, der Option „All available Rights (Including future updates)“ und den Kontrollkästchen „Manage Licenses“, „Shop“, „Manage Permissions“, „Manage Rights“, „Manage Roles“, „Manage two-factor authentication“ und „Manage whitelabeling“.](../img/admin/rights-new-right.png)

### Recht entfernen

Klicken Sie in der Zeile auf das Papierkorbsymbol und bestätigen Sie mit **Ja, löschen**.
Die Änderung gilt, sobald der Benutzer die nächste Seite lädt.

## Alle Rechte

Diese Rechte gibt es in i-doit up 4.0, gruppiert nach Thema und Methode wie auf der Seite **Rechte**:

| Methode | Recht | Was es erlaubt |
|---|---|---|
| **Automatisierung** | **Verwalten** | Automatisierungen anlegen, bearbeiten und löschen. |
| | **Anzeigen** | Automatisierungen ansehen. |
| **Administration** | **Lizenzen verwalten** | Die Seite [Lizenzen](licenses.md) öffnen; den Button **Upgrade** sehen. |
| | **Shop** | Den i-doit-Shop aus i-doit up heraus öffnen. |
| | **Berechtigungen verwalten** | Die Seite **Berechtigungen** öffnen und Berechtigungen vergeben oder entfernen. |
| | **Rechte verwalten** | Die Seite **Rechte** öffnen und Rechte vergeben oder entfernen. |
| | **Rollen verwalten** | Die Seite **Rollen** öffnen; Rollen anlegen, bearbeiten und löschen. |
| | **Zwei-Faktor-Authentifizierung verwalten** | Die [Zwei-Faktor-Authentifizierung](two-factor-authentication.md) konfigurieren. |
| | **Whitelabeling verwalten** | Die Seite [Whitelabeling](whitelabeling.md) öffnen. |
| **CMDB** | **Kollektionen verwalten** | Kollektionen verwalten. |
| | **Klassen verwalten** | Klassen verwalten. |
| | **Kategorien verwalten** | Kategorien und ihre Attribute im [Kategorie-Generator](category-builder.md) verwalten. |
| **Benutzer** | **Benutzer hinzufügen** | Benutzer anlegen. |
| | **Benutzer bearbeiten** | Benutzer ändern, Passwörter und 2FA zurücksetzen, App-Tokens umbenennen und löschen. |
| | **Benutzer entfernen** | Benutzer löschen. |
| | **Benutzergruppen hinzufügen** | Benutzergruppen anlegen. |
| | **Benutzergruppen bearbeiten** | Benutzergruppen ändern. |
| | **Benutzergruppen entfernen** | Benutzergruppen löschen. |
| **Ansichten und Designs** | **Verwalten** | Siehe REVIEW-Hinweis unten. |
| **Berichte** | **Berichte verwalten** | Berichte anlegen, bearbeiten und löschen. |
| **Mandanten** | **Verwalten** | Die Seite [Mandanten](tenants.md) öffnen; Mandanten anlegen, umbenennen und löschen und Benutzer zuweisen. |
| **Exportieren** | **Daten exportieren** | [Daten exportieren](export-data.md) verwenden. |
| **Importieren** | **Verarbeiten** | Importe ausführen. |
| **Beziehungen** | **Beziehungen verwalten** | Beziehungen anlegen, bearbeiten und löschen. |
| | **Beziehungen lesen** | Beziehungen ansehen. |
| **Add-ons** | **Verwalten** | Die Seite [Add-on-Verwaltung](addons.md) öffnen. |
| **Welten** | **Zugriff auf alle Welten** | Siehe [Rechte für Welten und Inseln](#rechte-fur-welten-und-inseln). |
| **Inseln** | **Zugriff auf alle Inseln** | Siehe [Rechte für Welten und Inseln](#rechte-fur-welten-und-inseln). |

Add-ons bringen eigene Rechte unter **Add-on rights** mit, zum Beispiel **DMS Add-on** mit dem Recht **Access DMS**, siehe [Add-on-Verwaltung](addons.md#rechte-von-add-ons).

<!-- REVIEW (`cpm358`, 2026-12-10): „Ansichten und Designs > Verwalten“ (`docu/views/manage`) ist definiert (`AdvancedSecurityBundle/config/default/rights.yaml`), aber keine Route, keine Komponente und keine PHP-Klasse von 4.0.0-rc.5 prüft es (Suche nach `docu/views`). An die Entwicklung gemeldet; Martin: als „derzeit ohne Wirkung“ beschreiben oder weglassen? Die Kurzbeschreibungen von Automatisierung, CMDB-Kollektionen/-Klassen, Berichten, Import und Beziehungen sind aus den Routen-Anforderungen abgeleitet, nicht einzeln in der Oberfläche geprüft. -->

## Mandanten

Rechte gelten in jedem Mandanten: Ein Recht, das ein Benutzer hat, gilt in allen Mandanten, die ihm zugewiesen sind.
Berechtigungen lassen sich mit dem Feld **Mandant** auf einen Mandanten beschränken, siehe [Berechtigungen](permissions.md#mandanten).
Ein Benutzer sieht nur Objekte der ihm zugewiesenen Mandanten, siehe [Mandanten](tenants.md) und [Zwischen Mandanten wechseln](../user/basics/tenant-switcher.md).

## Rechte für Welten und Inseln

[Welten und Inseln](../user/worlds-and-islands.md) sind durch zwei Rechte im Bereich **Welten und Inseln** geschützt:

| Methode | Recht | Gewährt |
|---|---|---|
| Welten | Zugriff auf alle Welten | Den Menüpunkt **Worlds** und jede Welt, zum Beispiel die Lizenz-Welt. |
| Inseln | Zugriff auf alle Inseln | Die Gruppe **Islands** in der Seitenleiste von Objekten und jede Insel, zum Beispiel die Lizenz-Insel. |

Rechte für einzelne Welten oder einzelne Inseln gibt es nicht.
Ein Benutzer mit **Zugriff auf alle Inseln** sieht jede Insel, die zur Klasse des geöffneten Objekts gehört, auch Inseln von Add-ons.

!!! info "Nur die Admin-Rolle hat die Rechte von Anfang an"
    Seit i-doit up 3.3.0 erhält die Admin-Rolle alle Rechte für Welten und Inseln automatisch.
    Die Liste der Rechte zeigt für die Rolle **Alle Rechte**.
    Das gilt für neue Installationen und für Updates.
    Vergeben Sie die Rechte an jede andere Rolle, Gruppe oder jeden Benutzer, die mit Welten und Inseln arbeiten.

So vergeben Sie ein Recht:

1. Öffnen Sie **Einstellungen** über das Benutzermenü und gehen Sie zu **Benutzerverwaltung** > **Rechte**.
2. Klicken Sie unter **Welten und Inseln** auf **Welten** oder **Inseln**.
3. Klicken Sie auf **Neues Recht**.
    Der Dialog **Neues Recht erstellen** öffnet sich.
4. Wählen Sie unter **Benutzer / Rolle / Gruppe** den Benutzer, die Rolle oder die Gruppe.
5. Aktivieren Sie unter **Rechte** das Kontrollkästchen **Zugriff auf alle Welten** oder **Zugriff auf alle Inseln**.
    Alternativ wählen Sie **Alle verfügbaren Rechte (einschließlich zukünftiger Updates)**.
    Diese Option umfasst auch Rechte, die spätere Versionen der Methode hinzufügen.
6. Klicken Sie auf **Speichern**.

[![Dialog Neues Recht erstellen der Methode Welten mit der Option Alle verfügbaren Rechte und dem Kontrollkästchen Zugriff auf alle Welten](../img/screenshots/admin/worlds-and-islands/rights_worlds_new_right.png)](../img/screenshots/admin/worlds-and-islands/rights_worlds_new_right.png)

[![Dialog Neues Recht erstellen der Methode Inseln mit der Option Alle verfügbaren Rechte und dem Kontrollkästchen Zugriff auf alle Inseln](../img/screenshots/admin/worlds-and-islands/rights_islands_new_right.png)](../img/screenshots/admin/worlds-and-islands/rights_islands_new_right.png)

Vergeben und Entziehen dieser Rechte wirkt, sobald der Benutzer die Seite neu lädt.
Eine neue Anmeldung ist nicht nötig.
Ohne **Zugriff auf alle Welten** verschwindet der Menüpunkt **Worlds**, und eine Welt-Seite zeigt eine Meldung, die mit "You shall not see!" beginnt.
Ohne **Zugriff auf alle Inseln** verschwindet die Gruppe **Islands** aus der Seitenleiste von Objekten.

## Siehe auch

- [Benutzerverwaltung](user-management.md)
- [Berechtigungen](permissions.md)
- [Mandanten](tenants.md)
- [Zwischen Mandanten wechseln](../user/basics/tenant-switcher.md)
- [Welten und Inseln](../user/worlds-and-islands.md)
