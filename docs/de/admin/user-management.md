# Benutzerverwaltung

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von `4.0.0-rc.5` (`pages/Settings/UserSettings`, `modules/UserGroupsSettings`, `modules/UserRolesSettings`, `modules/RoleDetailsPage`, Routen in `App/config/routes/settings/*.yaml` und `CqrsIntegrationBundle/config/routes/v2/command.yaml`) und auf der Doku-Instanz geprüft (4.0.0-rc.4, 10.12.2026). Die bisherige Seite nannte Rechte, die es nicht gibt (Benutzer verwalten, Gruppen verwalten), Felder, die es nicht gibt (Vorname, Nachname, Einladungs-E-Mail), und einen Button Bearbeiten. Die Doku-Instanz hat nur den Benutzer admin, daher zeigt kein Screenshot einen zweiten Benutzer. Die deutschen Bezeichnungen stammen aus `messages.de.json`, die Screenshots zeigen die englische Oberfläche. -->

Benutzer, Benutzergruppen und Rollen legen fest, wer sich bei i-doit up anmelden darf und was er tun darf.
Diese Seite erklärt, wie Administratoren Benutzer, Benutzergruppen und Rollen anlegen und pflegen.
Was ein Benutzer tun darf, steuern [Rechte und Berechtigungen](rights-and-permissions.md), die Sie Benutzern, Gruppen oder Rollen zuweisen.

## Wo Sie die Benutzerverwaltung finden

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen**.
Die Gruppe **Benutzerverwaltung** in der Seitenleiste der Einstellungen enthält fünf Seiten:

| Seite | Zweck |
|---|---|
| **Benutzer** | Benutzerkonten anlegen, bearbeiten, deaktivieren und löschen; Mandanten, Rollen und Benutzergruppen zuweisen; Passwörter, 2FA und [App-Tokens](app-tokens.md) verwalten. |
| **Benutzergruppen** | Benutzer bündeln. Eine Gruppe gibt ihre Rollen an alle Mitglieder weiter. |
| **Rollen** | Benannte Bündel von Rechten und Berechtigungen. |
| **Rechte** | Rechte an Benutzer, Rollen oder Gruppen vergeben, siehe [Rechte und Berechtigungen](rights-and-permissions.md). |
| **Berechtigungen** | Berechtigungen auf Objekte vergeben, siehe [Berechtigungen](permissions.md). |

## Benötigte Rechte

Die Rechte für Benutzer und Benutzergruppen stehen in der Methode **Benutzer**, das Recht für Rollen in der Methode **Administration** (beide im Thema **i-doit up**):

| Aufgabe | Recht |
|---|---|
| Seite **Benutzer** öffnen | **Benutzer hinzufügen**, **Benutzer bearbeiten** oder **Benutzer entfernen** |
| Benutzer anlegen | **Benutzer hinzufügen** |
| Benutzer ändern, Passwort oder 2FA eines Benutzers zurücksetzen | **Benutzer bearbeiten** |
| Benutzer löschen | **Benutzer entfernen** |
| Seite **Benutzergruppen** öffnen | **Benutzergruppen hinzufügen**, **Benutzergruppen bearbeiten** oder **Benutzergruppen entfernen** |
| Benutzergruppe anlegen, ändern oder löschen | **Benutzergruppen hinzufügen**, **Benutzergruppen bearbeiten**, **Benutzergruppen entfernen** |
| Seite **Rollen** öffnen, Rollen anlegen, ändern oder löschen | **Rollen verwalten** |

Die Seiten **Benutzergruppen** und **Rollen**, der Button **Neuer Benutzer** und das Zuweisen von Rollen, Gruppen und Mandanten an einen Benutzer setzen außerdem die Lizenzmetrik **Rechteverwaltung** voraus.
Jede Lizenz enthält sie, solange sie sie nicht ausdrücklich ausschließt, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).
Die Anzahl der Benutzer begrenzt die Metrik **Benutzer** Ihrer Lizenz.

## Benutzer

### Die Benutzerliste

Gehen Sie zu **Einstellungen > Benutzerverwaltung > Benutzer**.

![Die Seite Users in den Einstellungen von i-doit up. Über der Liste stehen die Filter „Name“, „User group“ und „Role“ und nach einem Klick auf „More“ zusätzlich „Tenants“, „Username“, „E-Mail“ und „Status“. Die Liste hat die Spalten „Actions“, „Name“, „Username“, „Email address“, „Role“, „User group“, „Status“ und „Tenants“ und zeigt den Benutzer Admin mit der Rolle admin, dem Status Enabled und dem Mandanten Default.](../img/admin/users-list.png)

Die Liste hat die Spalten **Name**, **Benutzername**, **E-Mail-Adresse**, **Rolle**, **Benutzergruppe**, **Status** und **Mandanten**.
In der Spalte **Aktionen** öffnet das Pfeilsymbol den Benutzer, das Papierkorbsymbol löscht ihn.

Mit den Filtern über der Liste finden Sie Benutzer nach **Name**, **Benutzergruppe** oder **Rolle**.
**Mehr** blendet die Filter **Mandanten**, **Benutzername**, **E-Mail** und **Status** ein, **Weniger** blendet sie wieder aus.

### Benutzer anlegen

1. Gehen Sie zu **Einstellungen > Benutzerverwaltung > Benutzer**.
2. Klicken Sie auf **Neuer Benutzer**.
    Der Dialog **Neuen Benutzer erstellen** öffnet sich.
3. Füllen Sie die Felder aus, siehe Tabelle unten.
4. Klicken Sie auf **Speichern**.

![Der Dialog „Create new user“ mit den Pflichtfeldern „Name“, „Username“, „Email address“, „Password“, „Repeat password“ und „Status“ (vorbelegt mit „Enabled“), den optionalen Feldern „Roles“ und „User groups“ und den Buttons „Save“ und „Cancel“.](../img/admin/users-new-user.png)

| Feld | Beschreibung |
|---|---|
| **Name** | Anzeigename des Benutzers, Pflichtfeld. |
| **Benutzername** | Name für die Anmeldung, Pflichtfeld. |
| **E-Mail-Adresse** | Pflichtfeld. Die E-Mail-Adresse dient der E-Mail-Methode der [Zwei-Faktor-Authentifizierung](two-factor-authentication.md) und dem Zurücksetzen eines vergessenen Passworts. |
| **Passwort** und **Passwort wiederholen** | Das Anfangspasswort, siehe [Passwortregeln](#passwortregeln). Das Augensymbol zeigt das Passwort an. |
| **Status** | **Aktiviert** oder **Deaktiviert**. Ein deaktivierter Benutzer kann sich nicht anmelden. |
| **Rollen** | Eine oder mehrere [Rollen](#rollen). |
| **Benutzergruppen** | Eine oder mehrere [Benutzergruppen](#benutzergruppen). |
| **Mandanten** | Nur sichtbar, wenn die Instanz mehr als einen Mandanten hat: die Mandanten, auf die der Benutzer zugreifen darf. |

Hat die Instanz nur einen Mandanten, weist i-doit up den neuen Benutzer automatisch diesem Mandanten zu.
Gibt es mehrere Mandanten und Sie wählen keinen aus, hat der Benutzer keinen Mandanten und kann auf keine Objekte zugreifen; weisen Sie ihm dann auf der Seite **Mandanten** des Benutzers einen zu.

i-doit up bestätigt mit _Benutzer {Name} erstellt_.
Der Benutzer meldet sich mit dem Benutzernamen und dem von Ihnen gesetzten Passwort an.

!!! info "Keine Einladungs-E-Mail"
    i-doit up versendet keine Einladungs-E-Mail.
    Teilen Sie dem neuen Benutzer Benutzernamen und Anfangspasswort selbst mit.

<!-- REVIEW (`cpm358`, 2026-12-10): Im Code gibt es keinen Hinweis, dass neue Benutzer das Anfangspasswort bei der ersten Anmeldung ändern müssen (`CqrsIntegrationBundle/Domain/User/Command/Create.php`). Martin: Ist das so gewollt, soll die Seite ein Vorgehen empfehlen? -->

### Benutzer öffnen und bearbeiten

Klicken Sie in der Zeile des Benutzers auf das Pfeilsymbol.
Die Seite des Benutzers hat in der Seitenleiste die Abschnitte **Konto**, **Mandanten**, **Rollen**, **Gruppen**, **Sicherheit** und **Apps**.
Der Pfeil neben **Benutzer** in der Brotkrumennavigation führt zurück zur Liste.

![Die Seite des Benutzers admin mit dem Abschnitt Account. Die Seitenleiste enthält Account, Tenants, Roles, Groups, Security und Apps. Der Abschnitt zeigt die Felder Name, Username, Email address, Roles (admin), User groups, Status (Enabled) und Time zone (UTC). Oben rechts steht der Button Delete.](../img/admin/users-account.png)

Jedes Feld bearbeiten Sie direkt auf der Seite: Fahren Sie mit der Maus über das Feld, klicken Sie auf das Stiftsymbol, ändern Sie den Wert und bestätigen Sie.
i-doit up speichert die Änderung sofort und bestätigt mit _Änderungen gespeichert._

| Abschnitt | Inhalt |
|---|---|
| **Konto** | **Name**, **Benutzername**, **E-Mail-Adresse**, **Rollen**, **Benutzergruppen**, **Status** und **Zeitzone**. |
| **Mandanten** | **Standardmandant** und die Tabelle **Zugewiesene Mandanten**, siehe [Mandanten eines Benutzers](#mandanten-eines-benutzers). |
| **Rollen** | Die Tabelle **Zugewiesene Rollen** mit **Rolle** und **Anzahl der Benutzer**. Mit **Zuweisen** und **Abmelden** ändern Sie die Rollen. |
| **Gruppen** | Die Tabelle **Zugewiesene Gruppen** mit **Gruppenname** und **Anzahl der Benutzer**. Mit **Zuweisen** und **Zuweisung aufheben** ändern Sie die Gruppen. |
| **Sicherheit** | Das **Passwort** des Benutzers und der Abschnitt **Zwei-Faktor-Authentifizierung**, siehe [Passwort setzen oder ändern](#passwort-setzen-oder-andern) und [Zwei-Faktor-Authentifizierung zurücksetzen](#zwei-faktor-authentifizierung-zurucksetzen). |
| **Apps** | Die App-Tokens des Benutzers mit der Spalte **2FA-Status**, siehe [App-Tokens](app-tokens.md). |

Auf den Seiten **Mandanten** und **Rollen** eines Benutzers heißt der Button zum Entfernen einer Zuweisung in der deutschen Oberfläche **Abmelden** (englisch _Unassign_), an allen anderen Stellen **Zuweisung aufheben**; er meldet niemanden ab, sondern hebt nur die Zuweisung auf.
Wenn Sie eine Rolle entfernen, fragt i-doit up nach, weil der Benutzer die Rechte und Berechtigungen dieser Rolle verliert.

<!-- REVIEW (`cpm358`, 2026-12-10): „Unassign“ ist in `messages.de.json` mit „Abmelden“ übersetzt (`modules.settings.user.unassign.button-label`, `modules.settings.user.tenants-table.unassign.button-label`, auch „Ja, abmelden“), überall sonst „Zuweisung aufheben“ (`general.unassign`); als Befund für die Entwicklung gemeldet (Vorschlag „Zuweisung aufheben“). Zuweisen = `…assign-modal.button` „Zuweisen“. -->

### Mandanten eines Benutzers

![Der Abschnitt Tenants des Benutzers admin. Oben steht das Feld „Default tenant“ mit dem Wert Default. Darunter folgt die Tabelle „Assigned tenants“ mit den Buttons „Assign“ und „Unassign“ und den Spalten „Tenant name“, „Number of objects“, „Number of users“ und „Set as default“; der Mandant Default hat 256 Objekte, 1 Benutzer und „Yes“ in „Set as default“.](../img/admin/users-tenants.png)

- **Standardmandant** ist der Mandant, der nach der Anmeldung aktiv ist.
- **Zuweisen** öffnet den Dialog **Mandanten zuweisen**; wählen Sie einen oder mehrere Mandanten und speichern Sie.
- Die Spalte **Als Standard festlegen** zeigt, welcher zugewiesene Mandant der Standardmandant ist (_Ja_).
    Um ihn zu ändern, bearbeiten Sie das Feld **Standardmandant** und wählen einen anderen zugewiesenen Mandanten.
- Um Mandanten zu entfernen, markieren Sie sie, klicken auf **Abmelden** und bestätigen mit **Ja, abmelden**.

Ein Benutzer ohne Mandanten sieht nach der Anmeldung _Ihr Benutzerkonto ist keinem Mandanten zugewiesen, daher können Sie auf keine Objekte zugreifen._
Siehe [Mandanten](tenants.md).

### Benutzer deaktivieren

Setzen Sie auf der Seite **Konto** den **Status** auf **Deaktiviert**.
Ein deaktivierter Benutzer kann sich nicht mehr anmelden; das Konto, seine Zuweisungen und seine App-Tokens bleiben erhalten.
Setzen Sie den Status wieder auf **Aktiviert**, um die Anmeldung wieder zu erlauben.

<!-- REVIEW (`cpm358`, 2026-12-10): Abweisung der Anmeldung aus `App/Security/UserChecker.php` (`AccountDisabledException`). Ob App-Tokens eines deaktivierten Benutzers weiter API-Aufrufe authentifizieren, ist nicht geprüft. -->

### Benutzer löschen

1. Klicken Sie in der Zeile des Benutzers auf das Papierkorbsymbol, oder öffnen Sie den Benutzer und klicken Sie oben rechts auf **Löschen**.
2. Bestätigen Sie die Frage _Möchten Sie den Benutzer {Name} wirklich löschen?_.

Löschen Sie Ihr eigenes Konto, warnt i-doit up _Dadurch wird Ihr Konto gelöscht._ und meldet Sie ab.

<!-- REVIEW (`cpm358`, 2026-12-10): Was mit Objekten, Historieneinträgen und App-Tokens eines gelöschten Benutzers geschieht, beschreibt die Oberfläche nicht; im Code nicht geprüft. -->

### Passwort setzen oder ändern

Öffnen Sie den Benutzer und gehen Sie zu **Sicherheit**.
Klicken Sie im Feld **Passwort** auf das Stiftsymbol.
Der Dialog **Passwort ändern** öffnet sich; geben Sie das **Neue Passwort** zweimal ein und bestätigen Sie.
i-doit up bestätigt mit _Passwort für Benutzer {Benutzername} wurde geändert_.

#### Passwortregeln

Ein Passwort muss mindestens 8 und höchstens 64 Zeichen lang sein, mindestens eine Zahl und eine Mischung aus Groß- und Kleinbuchstaben enthalten.
Sonderzeichen machen das Passwort stärker.

Ihr eigenes Passwort ändern Benutzer in ihrem [Profil](../user/basics/profile.md).

### Zwei-Faktor-Authentifizierung zurücksetzen

Hat ein Benutzer den zweiten Faktor und den Wiederherstellungscode verloren, können Sie seine [Zwei-Faktor-Authentifizierung](two-factor-authentication.md) (2FA) zurücksetzen.
Öffnen Sie den Benutzer, gehen Sie zu **Sicherheit** und klicken Sie im Abschnitt **Zwei-Faktor-Authentifizierung** auf **Zwei-Faktor-Authentifizierung zurücksetzen**.
Bestätigen Sie die Frage _Zwei-Faktor-Authentifizierung für diesen Benutzer zurücksetzen?_.

Das Zurücksetzen entfernt Authenticator, E-Mail-Bestätigung und Wiederherstellungscode des Benutzers.
Der Benutzer muss die 2FA bei der nächsten Anmeldung neu einrichten.
Der Abschnitt ist nur für Benutzer mit dem Recht **Benutzer bearbeiten** sichtbar.

## Benutzergruppen

Eine Benutzergruppe bündelt Benutzer.
Die Rollen einer Gruppe gelten für alle Mitglieder, so weisen Sie Rollen einmal für viele Benutzer zu.

### Benutzergruppe anlegen

1. Gehen Sie zu **Einstellungen > Benutzerverwaltung > Benutzergruppen**.
2. Klicken Sie auf **Neue Benutzergruppe**.
3. Füllen Sie den Dialog **Neue Benutzergruppe erstellen** aus:
    - **Name** (Pflichtfeld)
    - **Rolle**: die Rollen der Gruppe
    - **Benutzer**: die Mitglieder
    - **Beschreibung**
4. Klicken Sie auf **Speichern**.

![Der Dialog „Create new user group“ mit dem Pflichtfeld „Name“, den Auswahlfeldern „Role“ und „Users“, dem Feld „Description“ und den Buttons „Save“ und „Cancel“.](../img/admin/user-groups-new.png)

i-doit up bestätigt mit _Benutzergruppe {Name} erstellt_.

### Benutzergruppe bearbeiten

Die Liste auf der Seite **Benutzergruppen** hat die Spalten **Benutzergruppe**, **Rolle**, **Anzahl der Benutzer** und **Beschreibung** sowie die Filter **Benutzergruppe** und **Rolle**.
Klicken Sie in der Zeile einer Gruppe auf das Pfeilsymbol, um die Seite **{Gruppe} Details** zu öffnen; dort bearbeiten Sie die Gruppe und weisen mit **Zuweisen** und **Zuweisung aufheben** Benutzer zu oder entfernen sie.
Einen Benutzer können Sie auch auf der Seite **Gruppen** des Benutzers in Gruppen aufnehmen.

Um eine Gruppe zu löschen, klicken Sie in ihrer Zeile auf das Papierkorbsymbol und bestätigen mit **Ja, löschen**.
Die Mitglieder verlieren die Rollen der Gruppe, ihre Konten bleiben erhalten.

## Rollen

Eine Rolle ist ein benanntes Bündel von Rechten und Berechtigungen.
Rechte fügen Sie nicht an der Rolle selbst hinzu: Sie wählen die Rolle als **Benutzer / Rolle / Gruppe** aus, wenn Sie auf der Seite **Rechte** ein Recht oder auf der Seite **Berechtigungen** eine Berechtigung vergeben.

![Die Seite Roles mit dem Filter „Role“ und der Liste der beiden Rollen admin (1 Benutzer) und user (0 Benutzer) in den Spalten „Role“, „Description“ und „Number of users“.](../img/admin/roles-list.png)

Eine neue Instanz hat zwei Rollen:

| Rolle | Rechte und Berechtigungen |
|---|---|
| **admin** | **Alle Rechte** in jeder Rechte-Methode, die Berechtigung **Alle Berechtigungen** auf **Alle Objekte** und **Erstellen, Archivieren / Löschen / Wiederherstellen** im **Objektlebenszyklus**. |
| **user** | Die Berechtigung **Lesen** auf **Alle Objekte**, keine Rechte. |

<!-- REVIEW (`cpm358`, 2026-12-10): Inhalt der Rollen auf der Doku-Instanz abgelesen (Seite Rechte, Methoden Administration und Benutzer: admin = „All rights“; Seite Berechtigungen: Zeilen von admin und user). Nicht geprüft, ob die beiden Rollen gegen Löschen geschützt sind; im Code ist kein Schutz erkennbar. -->

### Rolle anlegen

1. Gehen Sie zu **Einstellungen > Benutzerverwaltung > Rollen**.
2. Klicken Sie auf **Neue Rolle**.
3. Geben Sie einen **Name** (Pflichtfeld) und eine **Beschreibung** ein und wählen Sie die **Benutzer**, die die Rolle erhalten.
4. Klicken Sie auf **Speichern**.
5. Vergeben Sie der Rolle Rechte auf der Seite **Rechte** und Berechtigungen auf der Seite **Berechtigungen**.

![Der Dialog „Create new role“ mit dem Pflichtfeld „Name“, den Feldern „Description“ und „Users“ und den Buttons „Save“ und „Cancel“.](../img/admin/roles-new.png)

### Rolle bearbeiten

Klicken Sie in der Zeile der Rolle auf das Pfeilsymbol.
Die Seite **Rolle {Name} bearbeiten** zeigt **Name**, **Beschreibung** und die Tabelle **Zugewiesene Benutzer**.
Mit **Zuweisen** geben Sie die Rolle weiteren Benutzern, mit **Zuweisung aufheben** nehmen Sie sie ihnen wieder.

![Die Seite „Edit role admin“ mit den Feldern Name (admin) und Description und der Tabelle „Assigned users“ mit den Buttons „Assign“ und „Unassign“ und dem Benutzer Admin.](../img/admin/roles-details.png)

### Rolle löschen

Klicken Sie in der Zeile der Rolle auf das Papierkorbsymbol und bestätigen Sie den Dialog **Rolle löschen**.
Benutzer und Gruppen mit dieser Rolle verlieren ihre Rechte und Berechtigungen sofort.

## Wie Benutzer ihre Rechte erhalten

Ein Benutzer erhält Rechte und Berechtigungen aus drei Quellen:

- **direkt** dem Benutzer zugewiesen,
- über seine **Rollen**,
- über die Rollen seiner **Benutzergruppen**.

Alle Quellen werden zusammengezählt; es gibt keine Regel, die etwas verweigert.
**Beispiel:** Die Benutzerin *Jane* ist in der Gruppe *Netzwerktechniker*, die die Rolle *admin* hat.
Jane erhält über die Gruppe alle Rechte der Rolle *admin*.

## Weiterführende Informationen

- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Berechtigungen](permissions.md)
- [Mandanten](tenants.md)
- [Zwei-Faktor-Authentifizierung](two-factor-authentication.md)
- [App-Tokens](app-tokens.md)
