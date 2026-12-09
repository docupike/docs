# Zammad-Integration

<!-- REVIEW (`cpm358`, 2026-12-09): Entwurf aus dem Add-on-Repository `i-doit-up-zammad`, Tag `v1.0.0-rc.1` (Commit `3ba09f2`, Manifest meldet `1.0.0`), und einem Blick (nur lesend) auf die QA-Instanz (i-doit up 4.0.0-rc.3). QA-Status: am 09.12.2026 getestet, Urteil „nicht freigabereif“ (zwei kritische Sicherheitsbefunde, F5 und F13); die Statustabelle steht noch auf „blocked“. Lizenzierung im Shop offen. -->

Das Add-on **Zammad Interface** verbindet i-doit up mit dem Helpdesk Zammad.
Damit legen Sie Zammad-Tickets direkt an einem Objekt an, sehen an jedem Objekt, welche Tickets es betreffen, und sehen in Zammad, welche Objekte ein Ticket betrifft.
Diese Seite erklärt die Einrichtung für Administratoren und die tägliche Arbeit mit Tickets.

!!! note "Das Add-on ist englischsprachig"
    Die Oberfläche des Add-ons ist englisch, auch wenn i-doit up auf Deutsch eingestellt ist.
    Diese Seite verwendet die Beschriftungen so, wie sie auf dem Bildschirm stehen.

## Voraussetzungen

- **Zammad mit der i-doit-up-Integration:** Das Add-on benötigt ein Zammad, das die i-doit-up-Integration enthält.
    Ein Standard-Zammad, auch Zammad SaaS, enthält sie nicht.
- **Lizenz:** Ihre Lizenz von i-doit up muss das Zammad-Add-on enthalten, siehe [Lizenzen](licenses.md).
- **Add-on aktiviert:** Das Add-on **Zammad Interface** steht auf der Seite [Add-on-Verwaltung](addons.md) mit dem Status _Enabled_.
- **Recht:** Für die Einrichtung benötigen Sie das Recht **Manage Zammad settings**, siehe [Rechte des Add-ons](#rechte-des-add-ons).
- **Zammad-Administrator:** Eine Person, die Zammad administriert, legt das API-Token an.
- **Gleiche E-Mail-Adresse:** Eine Person benötigt in i-doit up und in Zammad dieselbe E-Mail-Adresse.
    Das Add-on ordnet Benutzer über die E-Mail-Adresse zu, sowohl für Tickets, die in ihrem Namen angelegt werden, als auch für die Anmeldung ohne erneutes Passwort (Single Sign-on).

<!-- REVIEW (Produktentscheidung F3 aus dem QA-Bericht): Welche Zammad-Varianten unterstützt werden. Laut README des Add-ons ist die Integration Teil des Zammad-Forks `docupike/zammad`; ein Standard-Zammad 7.3.1 hat keine `idoit_up_*`-Integration. Cloud-Kunden bekommen ein Zammad aus dem Shop. Hier nennen, wie Kunden zu einem passenden Zammad kommen. -->

<!-- REVIEW: Wie das Add-on auf eine selbst betriebene Instanz kommt (Docker-Compose-Bundle `zammad-v<version>.tar.gz` und `bin/console docu:addons:register <url>`, README des Add-ons), steht nicht auf dieser Seite. Entscheiden, ob eine eigene Installationsseite nötig ist. -->

## Was das Add-on in i-doit up anlegt

Bei der Registrierung legt das Add-on in i-doit up Folgendes an:

- die Benutzergruppe **Zammad users**, in die Benutzer kommen, die für Zammad-Benutzer automatisch angelegt werden,
- den Benutzer **Zammad integration** mit der Administratorrolle und einem API-Token dafür.

Etwa zehn Sekunden nach der Registrierung vergibt das Add-on seine Rechte an die Administratorrolle.

!!! note
    Löschen Sie den Benutzer **Zammad integration** nicht.
    Das Add-on benötigt ihn, um für Zammad Objekte und Benutzer nachzuschlagen.

<!-- REVIEW (QA-Befund F15): Nach dem Deinstallieren bleiben Gruppe, Integrationsbenutzer, Rechte und die per Single Sign-on angelegten Benutzer bestehen. Aufräumen dokumentieren oder auf eine Korrektur warten. -->

## Rechte des Add-ons

Das Add-on bringt zwei Rechte mit.
Sie finden sie in der Rechteverwaltung unter **Add-ons**, siehe [Rechte und Berechtigungen](rights-and-permissions.md).

| Recht | Erlaubt |
|---|---|
| **Create Zammad tickets** | Das Widget **Zammad** an Objekten sehen, Tickets anlegen, die Ticketübersicht unter **Add-ons > Zammad** öffnen und Tickets in Zammad öffnen. |
| **Manage Zammad settings** | Die Einstellungen des Add-ons öffnen und ändern. |

Benutzer ohne **Create Zammad tickets** sehen das Widget **Zammad** nicht.

<!-- REVIEW (QA-Befund F5, kritisch): Die Objektsuche des Add-ons beachtet die Objektberechtigungen von i-doit up nicht. Bis zur Korrektur hier nicht zusagen, dass Benutzer nur Objekte sehen, die sie lesen dürfen. -->

## API-Token in Zammad anlegen

Das Add-on spricht mit Zammad über ein API-Token.
Legen Sie das Token für ein eigenes Zammad-Konto mit der Rolle **Admin** an, damit die Verbindung nicht am Konto einer Person hängt.

1. Melden Sie sich als Administrator in Zammad an.
2. Öffnen Sie **Admin > System > API** und schalten Sie auf dem Reiter **Token access** die Option **Token Access (HTTP Token Authentication)** ein.
3. Melden Sie sich mit dem Konto an, das das Add-on verwenden soll, und öffnen Sie **Profile > Token Access**.
4. Klicken Sie auf **Create** und geben Sie einen **Name** ein, zum Beispiel `i-doit up add-on`.
    Lassen Sie **Expires** leer, denn ein abgelaufenes Token beendet die Verbindung.
5. Wählen Sie diese vier Berechtigungen:
    - **Users** (`admin.user`): findet den Zammad-Benutzer zu einem Benutzer von i-doit up und legt fehlende Agenten an.
    - **Agent tickets** (`ticket.agent`): legt Tickets an und listet die Tickets eines Objekts.
    - **Objects** (`admin.object`): nur für die Verknüpfung über ein Ticketfeld nötig, siehe [Reiter Ticket behaviour](#reiter-ticket-behaviour).
    - **Integrations** (`admin.integration`): verbindet die i-doit-up-Integration von Zammad und schaltet sie ein.
6. Klicken Sie auf **Create** und kopieren Sie das Token.
    Zammad zeigt es nur einmal an.

<!-- REVIEW: Die Zammad-Beschriftungen stammen aus dem Benutzerhandbuch des Add-ons (`docs/user/USER_GUIDE.de.md`, `v1.0.0-rc.1`) und seinem Screenshot des Token-Dialogs; die Zammad-Oberfläche wurde für diese Seite nicht erneut geprüft. Ob ein deutsches Zammad andere Beschriftungen zeigt, ist offen. -->

## Zammad in i-doit up verbinden

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **Zammad > Settings**.
Die Seite **Zammad Connection Settings** hat zwei Reiter, **Connection** und **Ticket behaviour**.

Um ein Feld zu ändern, klicken Sie auf das Stiftsymbol daneben, geben den Wert ein und bestätigen mit dem Häkchen.

![Die Seite „Zammad Connection Settings“ in den Einstellungen von i-doit up vor der ersten Einrichtung. Der Reiter „Connection“ ist geöffnet. Der Abschnitt „Connection details“ zeigt die Pflichtfelder „Zammad URL“ und „API Token“ und den Button „Test connection“ mit dem Hinweis „Save the Zammad URL and API token first“. Der Abschnitt „Extra“ zeigt die Felder „Default Group“ mit dem Wert „Users“ und „Zammad ticket creator email“.](../img/admin/zammad-settings-connection.png)

### Reiter Connection

| Feld | Beschreibung |
|---|---|
| **Zammad URL** | Adresse Ihres Zammad ohne Schrägstrich am Ende, zum Beispiel `https://helpdesk.example.com`. Pflichtfeld. |
| **API Token** | Das Token aus Zammad. Pflichtfeld. Nach dem Speichern zeigt das Feld nur noch _(already configured — enter new value to replace)_. |
| **Default Group** | Zammad-Gruppe, der neue Tickets zugeordnet werden. Die Liste füllt sich, sobald URL und Token gespeichert sind. Standard: `Users`. |
| **Zammad ticket creator email** | Optional. Wenn gesetzt, wird jedes Ticket mit dieser Person als Kunde angelegt. Wenn leer, ist der Benutzer von i-doit up, der das Ticket anlegt, der Kunde. |

Sobald **Zammad URL** und **API Token** gespeichert sind, verbindet das Add-on die i-doit-up-Integration von Zammad mit sich selbst und schaltet sie ein.
i-doit up bestätigt das mit _Zammad connected_.
Schlägt das fehl, zeigt i-doit up _Zammad could not be connected_.

!!! note
    Tragen Sie in **Zammad ticket creator email** nur die Adresse eines vorhandenen Zammad-Benutzers ein.
    Mit einer unbekannten Adresse schlägt jedes Anlegen eines Tickets fehl.

<!-- REVIEW (QA-Befunde F4 und F8): Weder die E-Mail-Adresse noch das Schema der URL werden beim Speichern geprüft; der Hinweis oben deckt F4 ab. Hinweis entfernen, sobald das Add-on das Feld prüft. -->

### Verbindung testen

Klicken Sie unter dem API-Token auf **Test connection**.
Der Test prüft die gespeicherte URL und das Token und zeigt eine Zeile je Prüfung:

- **Zammad URL**: Zammad antwortet unter dieser Adresse.
- **API token**: Zammad akzeptiert das Token, die Zeile nennt das zugehörige Konto.
- **Permission "Users"**, **Permission "Agent tickets"** und **Permission "Objects"**: Das Token hat diese Berechtigungen.
- **i-doit up integration in Zammad**: Die Integration ist vorhanden, und das Token darf sie einrichten.
- **Connection from Zammad to this add-on**: Die Integration ist eingeschaltet und mit diesem Add-on verbunden.

Zu jedem Problem nennt der Test, was zu tun ist.
Berechtigungen gehören zum Token: Fehlt eine, legen Sie in Zammad ein neues Token an und tragen es in **API Token** ein.

### Reiter Ticket behaviour

**Object Class Filter** beschränkt die Integration auf die gewählten Objektklassen.
Das Widget **Zammad** erscheint dann nur an Objekten dieser Klassen.
Ohne Auswahl zeigt das Feld _All classes (no filter)_, und alle Klassen sind eingeschlossen.

<!-- REVIEW: Neben der Standardverknüpfung über die i-doit-up-Integration von Zammad (`native`) kennt das Backend die Verknüpfungsmodi `tag`, `field` und `both`, die nur über die Einstellungs-API gesetzt werden (README). In `field`/`both` zeigt dieser Reiter **Register / update i-doit up search field**. QA-Befund F16: In diesen Modi verschwinden zuvor verknüpfte Tickets aus dem Widget. Hier bewusst nicht dokumentiert. -->

### Lizenz prüfen

Das Add-on wird über i-doit up lizenziert.
Enthält Ihre Lizenz das Zammad-Add-on nicht, zeigen das Widget **Zammad**, die Ticketübersicht und die Einstellungsseite nur _Zammad is not part of your license_.
Dann lassen sich keine Tickets anzeigen oder anlegen, und die Einstellungen lassen sich nicht ändern.
Die Einstellungen bleiben erhalten und gelten wieder, sobald die Lizenz das Add-on enthält.

Benutzer, die die Lizenz verwalten dürfen, sehen den Button **Manage license**.
Alle anderen werden gebeten, sich an ihren Administrator von i-doit up zu wenden.

![Das Zammad-Widget an einem Objekt, solange die Lizenz das Add-on nicht enthält. Das Widget zeigt den violetten Hinweis „Zammad is not part of your license“ mit dem Text „Your current license does not include the Zammad add-on, so Zammad tickets and settings are not available.“ und den Button „Manage license“.](../img/admin/zammad-widget-unlicensed.png)

<!-- REVIEW (QA-Befund F14): Ohne Lizenz funktioniert die Zammad-Seite (Seitenleiste, Objektsuche, „Anmelden mit Zammad“) weiter. Produktentscheidung offen. -->

## Mit Tickets arbeiten

### Ticket an einem Objekt anlegen

1. Öffnen Sie das Objekt.
    Das Widget **Zammad** steht im Bereich **Widgets** rechts.
2. Klicken Sie auf **Create ticket**.
    Hat das Objekt noch keine Tickets, zeigt das Widget _No tickets yet_ mit diesem Button.
3. Geben Sie einen **Title** und optional eine **Description** ein.
4. Prüfen Sie **Affected object(s)**.
    Das aktuelle Objekt ist bereits ausgewählt.
    Tippen Sie einen Teil eines Objektnamens, um weitere Objekte hinzuzufügen, entfernen Sie ein Objekt mit **×** an seinem Tag, oder klicken Sie neben dem Feld auf **Open object browser**.
5. Klicken Sie auf **Create ticket**.

![Der Dialog „Create ticket“ über einem Server-Objekt. Er enthält das Pflichtfeld „Title“, das Feld „Description“ mit dem Zähler „0 / 2000“ und das Feld „Affected object(s)“ mit dem aktuellen Objekt als Tag und daneben dem Button für den Objektbrowser. Unten stehen die Buttons „Create ticket“ und „Cancel“.](../img/admin/zammad-create-ticket.png)

i-doit up bestätigt das Ticket mit seiner Nummer.
Das Ticket wird in Ihrem Namen angelegt.
Haben Sie noch kein Zammad-Konto, legt das Add-on einen Zammad-Agenten mit Ihrer E-Mail-Adresse in der Standardgruppe an.

<!-- REVIEW (QA-Befund F19, Produktentscheidung): Jeder Benutzer mit „Create Zammad tickets“ wird beim ersten Ticket Zammad-Agent mit Vollzugriff auf die Standardgruppe. Prüfen, ob hier ein Hinweis auf Agentenplätze nötig ist. -->

### Tickets eines Objekts

Das Widget **Zammad** listet die Tickets des Objekts mit Nummer, Titel und Status.
Neue Tickets erscheinen unter Umständen erst nach einigen Sekunden.
Das Suchfeld filtert die Liste nach dem Titel, und die Zeile unter der Liste zeigt die Anzahl der Tickets.
Der Button neben einem Ticket öffnet es in Zammad, und Sie sind dort automatisch angemeldet.

![Der Bereich Widgets eines Server-Objekts mit dem Zammad-Widget. Das Widget zeigt ein Suchfeld, den Button „Create ticket“, ein Ticket „#46002“ mit dem Status „new“ und einem Button zum Öffnen in einem neuen Tab sowie die Zeile „1 ticket“. Unten links steht die Benachrichtigung „Ticket created: Zammad ticket #46002 has been created successfully.“](../img/admin/zammad-widget.png)

<!-- REVIEW (QA-Befund F18): Das Widget zeigt höchstens 50 Tickets und zählt dann auch „50 tickets“. Grenze nennen oder auf die Korrektur warten. -->

### Alle Tickets im Überblick

Öffnen Sie in der oberen Leiste **Add-ons > Zammad**.
Die Seite **Zammad tickets** listet alle Tickets, die mit Objekten von i-doit up verknüpft sind, mit den Spalten **ID**, **Title**, **Affected objects**, **Status** und **Updated**.

- **Search tickets** findet Tickets über den Titel, die Ticketnummer oder den Namen eines betroffenen Objekts.
- Der Statusfilter beschränkt die Liste auf einen oder mehrere Status.
- **Copy ID** neben der Ticketnummer kopiert sie.
- Bei mehreren betroffenen Objekten zeigt die Spalte das erste Objekt und _(+N more)_.
    Ein Klick darauf zeigt alle Objekte.
- **Create ticket** legt ein Ticket für Objekte Ihrer Wahl an.

![Die Seite „Zammad tickets“ mit dem Button „Create ticket“, dem Statusfilter „All statuses“ und dem Feld „Search tickets“. Die Tabelle hat die Spalten „ID“, „Title“, „Affected objects“, „Status“ und „Updated“ und zeigt ein Ticket. Unter der Tabelle stehen die Anzahl der Tickets und die Seitennavigation.](../img/admin/zammad-ticket-overview.png)

<!-- REVIEW: Die Tickettitel in den Screenshots stammen aus den QA-Testdaten; vor der Veröffentlichung durch Demodaten ersetzen. -->

### In Zammad

- Die Seitenleiste **i-doit up** eines Tickets zeigt seine Objekte.
    Agenten suchen, verknüpfen und entfernen dort Objekte, und ein Klick auf ein Objekt öffnet es in i-doit up, ohne erneute Anmeldung.
- Auf der Anmeldeseite von i-doit up meldet **Anmelden mit Zammad** Sie mit Ihrer Zammad-Sitzung an.

<!-- REVIEW (QA-Befund F13, kritisch): „Anmelden mit Zammad“ legt für jede Zammad-Identität, auch für Kunden, ein Konto von i-doit up in der Gruppe „Zammad users“ an. Diesen Ablauf erst nach der Korrektur als empfohlen beschreiben, gegebenenfalls Warnhinweis ergänzen. QA-Befund F10: Nach der Anmeldung landet der Benutzer auf „Seite nicht gefunden“ (nur auf rc.3 geprüft). Der Buttontext kommt aus dem Kern von i-doit up (`messages.de.json`: „Anmelden mit {{ provider }}“). -->

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| Sie wissen nicht, warum etwas nicht funktioniert. | Beginnen Sie mit **Test connection** auf dem Reiter **Connection**. |
| _Zammad could not be connected_ nach dem Speichern von URL oder Token | Dem Token fehlt **Integrations** (`admin.integration`), oder das Zammad hat keine i-doit-up-Integration. |
| **Default Group** zeigt keine Gruppen. | URL oder Token sind falsch oder noch nicht gespeichert. |
| Widget: _Zammad is not connected yet, so there are no tickets to show here._ | Zammad URL oder API Token fehlen. Richten Sie die Verbindung ein. |
| Widget: _Zammad is taking longer than usual to respond …_ oder _The tickets from Zammad cannot be loaded right now._ | Zammad hat nicht rechtzeitig geantwortet oder ist nicht erreichbar. Versuchen Sie es später erneut und prüfen Sie, ob das Token noch gültig ist. |
| Widget: _The Zammad add-on cannot be reached right now._ | Das Add-on selbst ist von i-doit up aus nicht erreichbar. Wenden Sie sich an den Betreiber Ihrer Instanz. |
| Das Token funktioniert nicht mehr. | Es wurde in Zammad gelöscht oder ist abgelaufen. Legen Sie ein neues Token an und tragen Sie es in **API Token** ein. |

## Weiterführende Informationen

- [Add-on-Verwaltung](addons.md)
- [Lizenzen](licenses.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Objektdetailseite](../user/basics/object-details.md)
- [Anmeldung](../user/login.md)
- [Zammad-Dokumentation](https://docs.zammad.org/)
