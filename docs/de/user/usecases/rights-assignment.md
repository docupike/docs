---
title: Rechtezuweisung
description: Wie Sie Benutzergruppen Rechte und Berechtigungen zuweisen
lang: de
---

# Rechtezuweisung

In diesem Anwendungsfall zeigen wir Ihnen, wie Sie den Zugriff für verschiedene Benutzergruppen einrichten.
Der Zugriff auf Informationen muss in der Regel genau gesteuert werden.
Mit i-doit up steuern Sie den Zugriff für Benutzer, Benutzergruppen und Rollen.

Wir richten drei Benutzergruppen ein:

**Fall 1:** Die **Buchhaltung** soll alle Objekte sehen, aber nur die Kategorien **Allgemein**, **Buchhaltung** und **Standort**.
Einträge anlegen und bearbeiten darf sie nur in **Buchhaltung**.

**Fall 2:** **Externe Dienstleister** sollen nur die Objekte eines Standorts sehen, einschließlich seiner Unterstandorte.
Objekte an anderen Standorten bleiben verborgen.

**Fall 3:** Die **Applikationsadministratoren** sollen nur Objekte der Klasse **Server** sehen und bearbeiten.
Alle anderen Objekte sollen weder lesbar noch bearbeitbar sein.

## Rechte und Berechtigungen

i-doit up unterscheidet zwei Arten der Zugriffssteuerung.
Beide verwalten Sie unter **Einstellungen** (Benutzermenü, Avatar oben rechts) im Abschnitt **Benutzerverwaltung**:

| Menüpunkt | Steuert | Beispiel |
|---|---|---|
| **Rechte** | Welche **Funktionen** ein Benutzer, eine Gruppe oder eine Rolle nutzen darf. | Report Manager öffnen, Klassen verwalten, CSV-Dateien importieren. |
| **Berechtigungen** | Welche **Dokumentationsdaten** ein Benutzer, eine Gruppe oder eine Rolle lesen, anlegen, bearbeiten oder löschen darf. | Alle Objekte lesen, die Kategorie **Buchhaltung** bearbeiten. |

Rechte und Berechtigungen sind **additiv**.
Alles, was einem Benutzer direkt, einer seiner Gruppen oder einer seiner Rollen gewährt wird, addiert sich.
Es gibt keine Regel, die Zugriff wieder entzieht.
Mehr Hintergrund: [Rechte und Berechtigungen](../../admin/rights-and-permissions.md) und [Berechtigungen](../../admin/permissions.md).

!!! tip "Berechtigungen von Rollen prüfen"

    Auch Rollen tragen Berechtigungen.
    Weil sich Berechtigungen addieren, erhält ein Benutzer alle Berechtigungen der Rollen, die ihm direkt oder über eine Benutzergruppe zugewiesen sind.
    Bevor Sie einer eingeschränkten Gruppe eine Rolle zuweisen, prüfen Sie deren Berechtigungen unter **Einstellungen > Benutzerverwaltung > Berechtigungen** mit dem Filter **Benutzer / Rolle / Gruppe**.

Nach der Installation hat die Rolle **user** die Berechtigung **Lesen** auf **Alle Objekte**.
Ein Benutzer, der diese Rolle direkt oder über eine Benutzergruppe hat, kann jedes Objekt lesen, unabhängig davon, was andere Berechtigungen einschränken.
Die Voreinstellungen einer neuen Instanz stehen unter [Berechtigungen](../../admin/permissions.md).

### Benötigte Rechte

Für diesen Anwendungsfall brauchen Sie diese Rechte (**Einstellungen > Benutzerverwaltung > Rechte > Administration** und **Benutzer**):

| Aufgabe | Recht |
|---|---|
| Benutzergruppen anlegen | **Benutzergruppen hinzufügen** |
| Benutzer anlegen | **Benutzer hinzufügen** |
| Berechtigungen anlegen | **Berechtigungen verwalten** |
| Rechte anlegen | **Rechte verwalten** |

Das Administratorkonto einer neuen Installation hat alle Rechte.

## Fall 1: Die Buchhaltung sieht ausgewählte Kategorien

### Benutzergruppe anlegen

1. Öffnen Sie **Einstellungen > Benutzerverwaltung > Benutzergruppen**.
2. Klicken Sie auf **Neue Benutzergruppe**.
3. Geben Sie als **Name** `Accounting` ein.
    **Rolle**, **Benutzer** und **Beschreibung** sind optional.
    Lassen Sie **Rolle** leer, damit die Gruppe nur die Berechtigungen dieses Anwendungsfalls erhält, siehe Tipp oben.
4. Klicken Sie auf **Speichern**.

[![Dialog Create new user group mit dem Namen Accounting, den leeren Feldern Role, Users und Description und den Buttons Save und Cancel](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-user-group-accounting.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-user-group-accounting.png)

### Benutzer anlegen

1. Öffnen Sie **Einstellungen > Benutzerverwaltung > Benutzer**.
2. Klicken Sie auf **Neuer Benutzer**.
3. Füllen Sie die Pflichtfelder **Name**, **Benutzername**, **E-Mail-Adresse**, **Passwort**, **Passwort wiederholen** und **Status** (**Aktiviert**) aus.
4. Wählen Sie unter **Benutzergruppen** die Gruppe **Accounting**.
    Lassen Sie **Rollen** leer.
5. Klicken Sie auf **Speichern**.

[![Dialog Create new user mit ausgefülltem Name, Username und Email address, leeren Passwortfeldern, Status Enabled sowie den Feldern Roles und User groups](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-user.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-user.png)

Der Benutzer sieht nur Objekte der Mandanten, denen er zugewiesen ist.
Prüfen Sie die Mandantenzuweisung wie unter [Mandanten](../../admin/tenants.md#mandanten-einem-benutzer-zuweisen) beschrieben.

<!-- REVIEW (`cpm358`, 2026-12-10): Nicht geprüft, ob ein über New user angelegter Benutzer automatisch dem Standardmandanten zugewiesen wird. Der Dialog hat kein Mandantenfeld (Instanz, Settings > Users > New user); ein Benutzer ohne Mandant sieht „No tenant assigned“ (Übersetzung modules.settings.permissions.no-tenants-page.title). Die Prüfung würde das Anlegen eines Benutzers erfordern. -->

### Berechtigungen anlegen

Berechtigungen legen Sie unter **Einstellungen > Benutzerverwaltung > Berechtigungen** mit **Neue Berechtigung** an.
Der Dialog **Neue Berechtigung erstellen** bietet oben zwei Arten von Berechtigungen:

| Option | Umfasst |
|---|---|
| **Kategorie- und Attributeinträge** | Lesen, Anlegen, Bearbeiten und Löschen von Kategorieeinträgen, optional beschränkt auf eine Kategorie und einzelne Attribute. |
| **Objektlebenszyklus: Erstellen, Archivieren, Wiederherstellen und Löschen** | Objekte anlegen sowie archivieren, löschen und wiederherstellen, optional beschränkt auf eine Klasse. |

Darunter wählen Sie **Benutzer / Rolle / Gruppe**, den **Bereich** und bei manchen Scopes das Feld **Mandant**.
Unter **1. Berechtigung** wählen Sie **Kategorie**, **Attribut** und die Werte für **Berechtigung**.
**Hinzufügen** (**Zusätzliche Berechtigung hinzufügen**) fügt einen zweiten Berechtigungsblock für dasselbe Subjekt und denselben Scope hinzu.

| Scope | Wählt aus | Tenant |
|---|---|---|
| **Alle Objekte** | Jedes Objekt. | Wählbar, Vorgabe **Alle Mandanten**. |
| **Objekte in Klasse** | Die Objekte einer Klasse (Feld **Klasse**, Pflicht). | Wählbar, Vorgabe **Alle Mandanten**. |
| **Bestimmtes Objekt** | Ein Objekt (Feld **Objekt**, Pflicht). | Fest auf den aktuellen Mandanten. |
| **Objekte am Standort (und Unterstandorte)** | Die Objekte an einem Standort (Feld **Standort**, Pflicht); mit **Unterstandorte einbeziehen** auch die Objekte darunter. | Fest auf den aktuellen Mandanten. |
| **Eigene erstellte Objekte** | Die Objekte, die der Benutzer selbst angelegt hat. | Wählbar, Vorgabe **Alle Mandanten**. |

Die Werte für **Berechtigung** sind bei Kategorieeinträgen **Lesen**, **Erstellen**, **Bearbeiten** und **Löschen**.
Bei **Objektlebenszyklus** lauten sie **Erstellen** und **Archivieren / Löschen / Wiederherstellen**.
Für ein einzelnes Attribut werden nur **Lesen** und **Bearbeiten** angeboten.

Legen Sie für die Buchhaltung drei Berechtigungen der Art **Kategorie- und Attributeinträge** an, jeweils mit **Benutzer / Rolle / Gruppe** = **Accounting** und **Bereich** = **Alle Objekte**:

| Category | Attribute | Permission | Warum |
|---|---|---|---|
| **Allgemein** | **Alle Attribute** | **Lesen** | Name und Grunddaten jedes Objekts müssen sichtbar sein. |
| **Buchhaltung** | **Alle Attribute** | **Erstellen**, **Lesen**, **Bearbeiten** | Buchhaltungsdaten dürfen erfasst und geändert, aber nicht gelöscht werden. |
| **Standort** | **Alle Attribute** | **Lesen** | Die Buchhaltung muss sehen, wo ein Gerät steht. |

Für jede Zeile:

1. Klicken Sie auf **Neue Berechtigung**.
2. Lassen Sie **Kategorie- und Attributeinträge** ausgewählt.
3. Wählen Sie unter **Benutzer / Rolle / Gruppe** die Gruppe **Accounting** und unter **Bereich** den Wert **Alle Objekte**.
    **Mandant** steht auf **Alle Mandanten**; wählen Sie einen Mandanten, wenn die Berechtigung nur dort gelten soll.
4. Wählen Sie **Kategorie**, **Attribut** und die Werte für **Berechtigung** aus der Tabelle.
5. Klicken Sie auf **Speichern**.

Sie können auch alle drei in einem Dialog anlegen: Klicken Sie nach dem ersten Block auf **Hinzufügen** und füllen Sie den nächsten Block aus.

[![Dialog Create new permission: Scope All Objects, Tenant All tenants, Category General, alle Attribute, Permission Read; das Feld User / Role / Group ist unscharf](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-accounting.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-accounting.png)

[![Dialog Create new permission: Scope All Objects, Tenant All tenants, Category Accounting, alle Attribute, Permissions Create, Read und Edit (angezeigt als „2 more“ und Edit); das Feld User / Role / Group ist unscharf](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-accounting-2.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-accounting-2.png)

[![Dialog Create new permission: Scope All Objects, Tenant All tenants, Category Location, alle Attribute, Permission Read; das Feld User / Role / Group ist unscharf](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-location.png)](../../img/screenshots/user/usecases/rights-assignment/c1-create-new-permission-location.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Alle Screenshots von Berechtigungen und Dialogen entstanden auf der nur lesend genutzten Doku-Instanz (4.0.0-rc.4) ohne Speichern (mit Cancel geschlossen, keine schreibende Anfrage). Die Gruppen Accounting, External und Application admin gibt es dort nicht, und die Felder Scope, Category und Permission bleiben gesperrt, bis ein Subjekt gewählt ist; deshalb wurde die vorhandene Rolle „user“ als Platzhalter gewählt und das Feld User / Role / Group in den Berechtigungs-Screenshots unscharf gemacht. -->

Die neuen Berechtigungen wirken ab der nächsten Anfrage der betroffenen Benutzer.
Eine neue Anmeldung ist nicht nötig.

### Berechtigungen testen

Am einfachsten testen Sie, indem Sie sich in einem zweiten Browser oder einem privaten Fenster mit dem neuen Benutzer anmelden.

[![Anmeldung mit dem neuen Benutzer](../../img/screenshots/user/usecases/rights-assignment/c1-test-permissions.png)](../../img/screenshots/user/usecases/rights-assignment/c1-test-permissions.png)

| Test | Ergebnis |
|---|---|
| In einer beliebigen Klasse ein Objekt anlegen, archivieren oder löschen. | Der Benutzer hat keine Berechtigung **Objektlebenszyklus**. i-doit up meldet, dass die Berechtigungen nicht ausreichen. [![Meldung über eingeschränkte Berechtigungen](../../img/screenshots/user/usecases/rights-assignment/c1-table-limited-permissions.png)](../../img/screenshots/user/usecases/rights-assignment/c1-table-limited-permissions.png) |
| Ein Objekt öffnen. | Nur **Allgemein**, **Accounting** und **Standort** zeigen Daten. Das Bearbeiten von **Standort** wird abgelehnt. [![Meldung über fehlende Berechtigungen](../../img/screenshots/user/usecases/rights-assignment/c1-table-no-permissions.png)](../../img/screenshots/user/usecases/rights-assignment/c1-table-no-permissions.png) |

Kategorien ohne Berechtigung zeigen statt ihres Inhalts **Keine Berechtigung**.

[![Objektansicht mit Kategorien, die No permission anzeigen](../../img/screenshots/user/usecases/rights-assignment/c1-display-with-no-permission.png)](../../img/screenshots/user/usecases/rights-assignment/c1-display-with-no-permission.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Die vier Test-Screenshots (c1-test-permissions, c1-table-limited-permissions, c1-table-no-permissions, c1-display-with-no-permission) zeigen eine ältere Version (vor 4.0). Zum Neuaufnehmen braucht es einen eingeschränkten Benutzer auf einer beschreibbaren Instanz. Die Texte stimmen mit 4.0 überein: „No permission“ (modules.settings.permissions.denied), „Limited permissions“ / „Permissions denied“ (modules.object-creation.errors.object-no-permissions, modules.notifications.permission-denied). -->

## Ergänzung: Reports erlauben

Der neue Benutzer kann den Report Manager noch nicht öffnen.
Der Report Manager braucht das Recht **Berichte verwalten** (Rechtethema **Berichte**) – ein Recht, keine Berechtigung.

1. Öffnen Sie **Einstellungen > Benutzerverwaltung > Rechte**.
2. Klicken Sie in der Liste der Rechtethemen auf **Berichte**.
3. Klicken Sie auf **Neues Recht**.
4. Wählen Sie unter **Benutzer / Rolle / Gruppe** die Gruppe **Accounting**.
5. Wählen Sie **Berichte verwalten**.
    **Alle verfügbaren Rechte (einschließlich zukünftiger Updates)** würde alle Rechte dieses Themas gewähren, auch solche, die spätere Updates hinzufügen.
6. Klicken Sie auf **Speichern**.

[![Settings > Rights mit dem gewählten Rechtethema Reports und dem Dialog Create new right: das Feld User / Role / Group, die Option All available Rights (Including future updates) und das Kontrollkästchen Manage reports](../../img/screenshots/user/usecases/rights-assignment/c1-rights-reports.png)](../../img/screenshots/user/usecases/rights-assignment/c1-rights-reports.png)

Mit **Berichte verwalten** kann die Gruppe **Berichte > Berichtsmanager** öffnen, Reports ausführen und eigene anlegen.

<!-- REVIEW (`cpm358`, 2026-12-10): Nicht geprüft, ob Report-Ergebnisse nach den Berechtigungen des lesenden Benutzers gefiltert werden. Der Ergebnis-Endpunkt GET /api/v2/report/{id}/result hat keine _rights-Anforderung (ReportBundle/config/routes/v2.yaml); ein Test braucht einen eingeschränkten Benutzer. -->

## Fall 2: Externe Dienstleister sehen einen Standort

1. Legen Sie die Benutzergruppe **External** wie in Fall 1 an.
2. Klicken Sie unter **Einstellungen > Benutzerverwaltung > Berechtigungen** auf **Neue Berechtigung**.
3. Lassen Sie **Kategorie- und Attributeinträge** ausgewählt.
4. Wählen Sie unter **Benutzer / Rolle / Gruppe** die Gruppe **External**.
5. Wählen Sie unter **Bereich** den Wert **Objekte am Standort** (in der Berechtigungstabelle angezeigt als _Objekte am Standort (und Unterstandorte)_).
6. Wählen Sie unter **Standort** den Standort, zum Beispiel das Gebäude **Hauptverwaltung Hamburg**.
7. Schalten Sie **Unterstandorte einbeziehen** ein, um die Etagen, Räume, Schränke und Geräte darunter einzubeziehen.
    Ohne diese Option gilt die Berechtigung nur für Objekte, die direkt im gewählten Standort liegen.
8. Wählen Sie **Alle Kategorien**, **Alle Attribute** und die Berechtigung **Lesen**.
9. Klicken Sie auf **Speichern**.

**Mandant** lässt sich bei diesem Scope nicht ändern; die Berechtigung gilt immer für den aktuellen Mandanten.

[![Dialog Create new permission mit dem Scope Objects in location, dem festen Tenant Default, dem Standort Hauptverwaltung Hamburg, angehaktem Include sublocations, All categories, All attributes und der Permission Read; das Feld User / Role / Group ist unscharf](../../img/screenshots/user/usecases/rights-assignment/c2-create-new-permission-group.png)](../../img/screenshots/user/usecases/rights-assignment/c2-create-new-permission-group.png)

[![Dialog Create new user group mit dem Namen External](../../img/screenshots/user/usecases/rights-assignment/c2-create-new-user-group.png)](../../img/screenshots/user/usecases/rights-assignment/c2-create-new-user-group.png)

## Fall 3: Applikationsadministratoren arbeiten nur mit Servern

1. Legen Sie die Benutzergruppe **Application admin** wie in Fall 1 an.
2. Klicken Sie auf **Neue Berechtigung** und lassen Sie **Kategorie- und Attributeinträge** ausgewählt.
3. Wählen Sie unter **Benutzer / Rolle / Gruppe** die Gruppe **Application admin** und unter **Bereich** den Wert **Objekte in Klasse**.
4. Wählen Sie unter **Klasse** die Klasse **Server**.
5. Wählen Sie **Alle Kategorien**, **Alle Attribute** und die Berechtigungen **Erstellen**, **Lesen**, **Bearbeiten** und **Löschen**. Sind alle vier gewählt, zeigt das Feld **Alle Berechtigungen**.
6. Klicken Sie auf **Speichern**.

[![Dialog Create new permission mit dem Scope Objects in class, dem Tenant All tenants, der Klasse Server, All categories, All attributes und All permissions; das Feld User / Role / Group ist unscharf](../../img/screenshots/user/usecases/rights-assignment/c3-create-new-permission-application-admin.png)](../../img/screenshots/user/usecases/rights-assignment/c3-create-new-permission-application-admin.png)

[![Dialog Create new user group mit dem Namen Application admin](../../img/screenshots/user/usecases/rights-assignment/c3-create-new-user-group.png)](../../img/screenshots/user/usecases/rights-assignment/c3-create-new-user-group.png)

Diese Berechtigung umfasst die Kategorieeinträge vorhandener Server.
Soll die Gruppe auch neue Server anlegen oder Server archivieren und löschen, fügen Sie eine zweite Berechtigung der Art **Objektlebenszyklus: Erstellen, Archivieren, Wiederherstellen und Löschen** mit der Klasse **Server** und den Berechtigungen **Erstellen** und **Archivieren / Löschen / Wiederherstellen** hinzu.

## Stolperfallen

- **Additives Modell:** Eine einzige weiter gefasste Berechtigung, etwa aus einer Rolle, hebt in der Praxis jede Einschränkung auf. Prüfen Sie alle Berechtigungen der Gruppen und Rollen eines Benutzers mit dem Filter **Benutzer / Rolle / Gruppe** auf der Seite **Berechtigungen**.
- **Rechte sind getrennt:** Berechtigungen schalten keine Funktionen frei. Report Manager, CSV-Import (**Importieren > Verarbeiten**) oder Einstellungsseiten brauchen das passende Recht.
- **Mandanten:** Berechtigungen mit dem Scope **Bestimmtes Objekt** oder **Objekte am Standort** gehören immer zum aktuellen Mandanten. Für mehrere Mandanten legen Sie je Mandant eine Berechtigung an.
- **Kein Bearbeiten:** Eine vorhandene Berechtigung lässt sich nicht ändern. Löschen Sie sie mit dem Papierkorbsymbol und legen Sie eine neue an.

## Weiterführende Informationen

- [Rechte und Berechtigungen](../../admin/rights-and-permissions.md)
- [Berechtigungen](../../admin/permissions.md)
- [Benutzerverwaltung](../../admin/user-management.md)
- [Mandanten](../../admin/tenants.md)
