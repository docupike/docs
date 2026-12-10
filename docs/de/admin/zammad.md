# Zammad-Integration

<!-- REVIEW (`cpm358`, 2026-12-10): geschrieben aus dem Add-on-Repository `i-doit-up-zammad`, Tag `v1.0.0-rc.1` (Commit `3ba09f2`, Manifest meldet `1.0.0`), seinem Benutzerhandbuch und einem Blick (nur lesend) auf die QA-Instanz (i-doit up 4.0.0-rc.3, 09.12.2026). Faktenblatt mit Quellen: `fakten-up/zammad.md`. -->

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: deutsche Oberflächentexte des Add-ons. Das Add-on hat in `v1.0.0-rc.1` keine Übersetzung, deshalb nennt diese Seite seine Beschriftungen englisch, die der Kernoberfläche deutsch. Beschriftungen angleichen, sobald das Add-on übersetzt ist. -->

Das Add-on **Zammad Interface** verbindet i-doit up mit dem Helpdesk Zammad.
Damit legen Sie Zammad-Tickets direkt an einem Objekt an, sehen an jedem Objekt, welche Tickets es betreffen, und sehen in Zammad, welche Objekte ein Ticket betrifft.
Diese Seite erklärt die Einrichtung für Administratoren und die tägliche Arbeit mit Tickets.

## Voraussetzungen

- **Zammad mit der i-doit-up-Integration:** Das Add-on benötigt ein Zammad, das die i-doit-up-Integration enthält.
    Ein Standard-Zammad enthält sie nicht.
- **Add-on aktiviert:** Das Add-on **Zammad Interface** steht auf der Seite [Add-on-Verwaltung](addons.md) mit dem Status _Aktiviert_.
- **Recht:** Für die Einrichtung benötigen Sie das Recht **Manage Zammad settings**, siehe [Rechte des Add-ons](#rechte-des-add-ons).
- **Zammad-Administrator:** Eine Person, die Zammad administriert, legt das API-Token an.
- **Gleiche E-Mail-Adresse:** Eine Person benötigt in i-doit up und in Zammad dieselbe E-Mail-Adresse.
    Das Add-on ordnet Benutzer über die E-Mail-Adresse zu, sowohl für Tickets, die in ihrem Namen angelegt werden, als auch für die Anmeldung ohne erneutes Passwort (Single Sign-on).

<!-- REVIEW (`cpm358`, 2026-12-10): offen: welche Zammad-Varianten unterstützt werden und unter welchem öffentlichen Namen die i-doit-up-Integration von Zammad angeboten wird. Das README des Add-ons nennt den Zammad-Fork `docupike/zammad`; ob dieser Name öffentlich ist, ist nicht bekannt, deshalb nennt ihn die Seite nicht. -->

## Was das Add-on in i-doit up anlegt

Bei der Installation legt das Add-on in i-doit up Folgendes an:

- die Benutzergruppe **Zammad users**, in die die Benutzer kommen, die das Add-on für Zammad-Benutzer anlegt,
- den Benutzer **Zammad integration** mit der Administratorrolle und einem API-Token dafür.

Etwa zehn Sekunden nach der Installation vergibt das Add-on seine Rechte an die Administratorrolle.

!!! note
    Löschen Sie den Benutzer **Zammad integration** nicht.
    Das Add-on benötigt ihn, um für Zammad Objekte und Benutzer nachzuschlagen.

## Rechte des Add-ons

Das Add-on bringt zwei Rechte mit.
Sie finden sie auf der Seite **Rechte** in der Gruppe **Add-on-Rechte**, siehe [Rechte und Berechtigungen](rights-and-permissions.md).

| Recht | Erlaubt |
|---|---|
| **Create Zammad tickets** | Das Widget **Zammad** an Objekten sehen, Tickets anlegen, die Ticketübersicht unter **Add-ons > Zammad** öffnen und Tickets in Zammad öffnen. |
| **Manage Zammad settings** | Die Einstellungen des Add-ons öffnen und ändern. |

Benutzer ohne **Create Zammad tickets** sehen das Widget **Zammad** nicht.
Das Add-on beachtet die Objektberechtigungen von i-doit up: Benutzer sehen und verknüpfen nur Objekte, die sie lesen dürfen.

## API-Token in Zammad anlegen

Das Add-on spricht mit Zammad über ein API-Token.
Legen Sie das Token für ein eigenes Zammad-Konto mit der Rolle **Admin** an, damit die Verbindung nicht am Konto einer Person hängt.

1. Melden Sie sich als Administrator in Zammad an.
2. Öffnen Sie **Admin > System > API** und schalten Sie auf dem Reiter **Token access** die Option **Token Access (HTTP Token Authentication)** ein.
3. Melden Sie sich mit dem Konto an, das das Add-on verwenden soll, und öffnen Sie **Profile > Token Access**.
4. Klicken Sie auf **Create** und geben Sie einen **Name** ein, zum Beispiel `i-doit up add-on`.
    Lassen Sie **Expires** leer, denn ein abgelaufenes Token beendet die Verbindung.
5. Wählen Sie diese vier Berechtigungen:
    - **Users** (`admin.user`): findet den Zammad-Benutzer zu einem Benutzer von i-doit up und legt fehlende Benutzer an.
    - **Agent tickets** (`ticket.agent`): legt Tickets an und listet die Tickets eines Objekts.
    - **Objects** (`admin.object`): nur nötig, wenn Tickets über ein Zammad-Ticketfeld statt über die i-doit-up-Integration verknüpft werden.
    - **Integrations** (`admin.integration`): verbindet die i-doit-up-Integration von Zammad und schaltet sie ein.
6. Klicken Sie auf **Create** und kopieren Sie das Token.
    Zammad zeigt es nur einmal an.

<!-- REVIEW (`cpm358`, 2026-12-09): Die Zammad-Beschriftungen stammen aus dem Benutzerhandbuch des Add-ons (`docs/user/USER_GUIDE.de.md`, `v1.0.0-rc.1`) und seinem Screenshot des Token-Dialogs; die Zammad-Oberfläche wurde für diese Seite nicht erneut geprüft. Ob ein deutsches Zammad andere Beschriftungen zeigt, ist offen. -->

## Zammad in i-doit up verbinden

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **Zammad > Settings**.
Die Seite **Zammad Connection Settings** hat zwei Reiter, **Connection** und **Ticket behaviour**.

Um ein Feld zu ändern, klicken Sie auf das Stiftsymbol daneben, geben den Wert ein und bestätigen mit dem Häkchen.

![Die Seite „Zammad Connection Settings“ in den Einstellungen von i-doit up vor der ersten Einrichtung. Der Reiter „Connection“ ist geöffnet. Der Abschnitt „Connection details“ zeigt die Pflichtfelder „Zammad URL“ und „API Token“ und den Button „Test connection“ mit dem Hinweis „Save the Zammad URL and API token first“. Der Abschnitt „Extra“ zeigt die Felder „Default Group“ mit dem Wert „Users“ und „Zammad ticket creator email“.](../img/admin/zammad-settings-connection.png)

### Reiter Connection

| Feld | Beschreibung |
|---|---|
| **Zammad URL** | Adresse Ihres Zammad mit `https://` und ohne Schrägstrich am Ende, zum Beispiel `https://helpdesk.example.com`. Pflichtfeld. |
| **API Token** | Das Token aus Zammad. Pflichtfeld. Nach dem Speichern zeigt das Feld nur noch _(already configured — enter new value to replace)_. |
| **Default Group** | Zammad-Gruppe, der neue Tickets zugeordnet werden. Die Liste füllt sich, sobald URL und Token gespeichert sind. Standard: `Users`. |
| **Zammad ticket creator email** | Optional. E-Mail-Adresse eines vorhandenen Zammad-Benutzers. Wenn gesetzt, wird jedes Ticket mit dieser Person als Kunde angelegt. Wenn leer, ist der Benutzer von i-doit up, der das Ticket anlegt, der Kunde. |

Sobald **Zammad URL** und **API Token** gespeichert sind, verbindet das Add-on die i-doit-up-Integration von Zammad mit sich selbst und schaltet sie ein.
i-doit up bestätigt das mit _Zammad connected_.
Schlägt das fehl, zeigt i-doit up _Zammad could not be connected_.

### Verbindung testen

Klicken Sie unter dem API-Token auf **Test connection**.
Der Test prüft die gespeicherte URL und das Token und zeigt eine Zeile je Prüfung:

| Prüfung | Bestanden, wenn |
|---|---|
| **Zammad URL** | Zammad unter dieser Adresse antwortet. |
| **API token** | Zammad das Token akzeptiert. Die Zeile nennt das Konto, zu dem das Token gehört. |
| **Permission "Users"** und **Permission "Agent tickets"** | das Token diese Berechtigungen hat. |
| **i-doit up integration in Zammad** | die Integration vorhanden ist und das Token sie einrichten darf. |
| **Connection from Zammad to this add-on** | die Integration eingeschaltet und mit diesem Add-on verbunden ist. |
| **Permission "Objects"** | das Token diese Berechtigung hat. Fehlt sie, lautet die Zeile _Not granted. Only needed to link tickets through a ticket field._ |

Zu jedem Problem nennt der Test, was zu tun ist, zum Beispiel:

| Meldung | Was zu tun ist |
|---|---|
| _Zammad cannot be reached at this address. Check the URL and that Zammad is running._ | **Zammad URL** korrigieren oder Zammad starten. |
| _Zammad forwards to another address. Enter … as the Zammad URL._ | Die in der Meldung genannte Adresse eintragen. |
| _Something answers at this address, but it is not Zammad. Check the URL._ | **Zammad URL** korrigieren. |
| _The secure connection failed because Zammad's certificate is not trusted._ | Zammad ein vertrauenswürdiges Zertifikat geben. |
| _Zammad does not accept the token. …_ | Das Token ist falsch eingegeben, gelöscht oder abgelaufen, oder der Token-Zugriff ist in Zammad ausgeschaltet (**Admin > System > API**). |
| _This Zammad does not include the i-doit up integration. …_ | An die Stelle wenden, die Ihr Zammad betreibt. |
| _Not connected to this add-on yet. Save the API token again to connect it._ | Das **API Token** erneut speichern. |

Berechtigungen gehören zum Token: Fehlt eine, legen Sie in Zammad ein neues Token an und tragen es in **API Token** ein.

### Reiter Ticket behaviour

**Object Class Filter** beschränkt die Integration auf die gewählten Objektklassen.
Das Widget **Zammad** erscheint dann nur an Objekten dieser Klassen.
Ohne Auswahl zeigt das Feld _All classes (no filter)_, und alle Klassen sind eingeschlossen.

<!-- REVIEW (`cpm358`, 2026-12-10): offen: Neben der Standardverknüpfung über die i-doit-up-Integration von Zammad (`native`) kennt das Add-on die Verknüpfungsmodi `tag`, `field` und `both`, die nur über die Einstellungs-API gesetzt werden (README). In `field`/`both` zeigt dieser Reiter zusätzlich **Register / update i-doit up search field**. Entscheiden, ob diese Modi dokumentiert werden. -->

## Mit Tickets arbeiten

### Ticket an einem Objekt anlegen

1. Öffnen Sie das Objekt.
    Das Widget **Zammad** steht im Bereich **Widgets** rechts.
2. Klicken Sie auf **Create ticket**.
    Hat das Objekt noch keine Tickets, zeigt das Widget _No tickets yet_ mit diesem Button.
3. Geben Sie einen **Title** und optional eine **Description** (bis zu 2000 Zeichen) ein.
4. Prüfen Sie **Affected object(s)**.
    Das aktuelle Objekt ist bereits ausgewählt.
    Tippen Sie einen Teil eines Objektnamens, um weitere Objekte hinzuzufügen, entfernen Sie ein Objekt mit **×** an seinem Tag, oder klicken Sie neben dem Feld auf **Open object browser**.
5. Klicken Sie auf **Create ticket**.

![Der Dialog „Create ticket“ über einem Server-Objekt. Er enthält das Pflichtfeld „Title“, das Feld „Description“ mit dem Zähler „0 / 2000“ und das Feld „Affected object(s)“ mit dem aktuellen Objekt als Tag und daneben dem Button für den Objektbrowser. Unten stehen die Buttons „Create ticket“ und „Cancel“.](../img/admin/zammad-create-ticket.png)

i-doit up bestätigt das Ticket mit seiner Nummer.
Das Ticket wird in Ihrem Namen angelegt.
Haben Sie noch kein Zammad-Konto, legt das Add-on eines mit Ihrer E-Mail-Adresse in der Standardgruppe an.

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: In rc.1 legt das Add-on das fehlende Konto als Zammad-Agent mit Vollzugriff auf die Standardgruppe an (Produktfrage F19 des QA-Berichts: Agentenplätze, Einblick in alle Tickets der Gruppe). Kontoart beschreiben, sobald entschieden. -->

### Tickets eines Objekts

Das Widget **Zammad** listet die Tickets des Objekts mit Nummer, Titel und Status.
Neue Tickets erscheinen unter Umständen erst nach einigen Sekunden.
Das Suchfeld filtert die Liste nach dem Titel, und die Zeile unter der Liste zeigt die Anzahl der Tickets, zum Beispiel _3 tickets_ oder während der Suche _1 of 3 tickets_.
Der Button neben einem Ticket öffnet es in Zammad, und Sie sind dort automatisch angemeldet.

![Der Bereich Widgets eines Server-Objekts mit dem Zammad-Widget. Das Widget zeigt ein Suchfeld, den Button „Create ticket“, ein Ticket „#46002“ mit dem Status „new“ und einem Button zum Öffnen in einem neuen Tab sowie die Zeile „1 ticket“. Unten links steht die Benachrichtigung „Ticket created: Zammad ticket #46002 has been created successfully.“](../img/admin/zammad-widget.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Bild mit neutralen Testdaten neu aufnehmen: Der Screenshot stammt von der QA-Instanz und zeigt einen QA-Tickettitel. Auf der Doku-Instanz ist das Zammad-Add-on nicht installiert. -->

### Alle Tickets im Überblick

Öffnen Sie in der oberen Leiste **Add-ons > Zammad**.
Die Seite **Zammad tickets** listet alle Tickets, die mit Objekten von i-doit up verknüpft sind, mit den Spalten **ID**, **Title**, **Affected objects**, **Status** und **Updated**.

- **Search tickets** findet Tickets über den Titel, die Ticketnummer oder den Namen eines betroffenen Objekts.
- Der Statusfilter beschränkt die Liste auf einen oder mehrere Status.
    Ohne Auswahl zeigt er _All statuses_.
- **Copy ID** neben der Ticketnummer kopiert sie.
- Bei mehreren betroffenen Objekten zeigt die Spalte das erste Objekt und _(+N more)_.
    Ein Klick darauf zeigt alle Objekte.
    Ein Objekt, das es in i-doit up nicht mehr gibt, erscheint als _Deleted object_.
- **Create ticket** legt ein Ticket für Objekte Ihrer Wahl an.
- Passt nichts zur Suche oder zum Filter, zeigt die Seite _No tickets found_; **Clear search and filters** zeigt wieder alle Tickets.

![Die Seite „Zammad tickets“ mit dem Button „Create ticket“, dem Statusfilter „All statuses“ und dem Feld „Search tickets“. Die Tabelle hat die Spalten „ID“, „Title“, „Affected objects“, „Status“ und „Updated“ und zeigt ein Ticket. Unter der Tabelle stehen die Anzahl der Tickets und die Seitennavigation.](../img/admin/zammad-ticket-overview.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Bild mit neutralen Testdaten neu aufnehmen: Der Screenshot stammt von der QA-Instanz und zeigt einen QA-Tickettitel. Auf der Doku-Instanz ist das Zammad-Add-on nicht installiert. -->

### In Zammad

- Die Seitenleiste **i-doit up** eines Tickets zeigt seine Objekte.
    Agenten suchen, verknüpfen und entfernen dort Objekte, und ein Klick auf ein Objekt öffnet es in i-doit up, ohne erneute Anmeldung.
    Die Suche beachtet die Rechte und Objektberechtigungen des Kontos, das der Agent in i-doit up hat.
- Auf der Anmeldeseite von i-doit up meldet **Anmelden mit Zammad** Sie mit Ihrer Zammad-Sitzung bei i-doit up an.

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: welche Zammad-Benutzer „Anmelden mit Zammad“ verwenden dürfen und ob für sie automatisch Konten in i-doit up angelegt werden (QA-Befund F13 empfiehlt nur Agenten oder eine Freigabeliste). Regel beschreiben, sobald entschieden. -->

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
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Objektdetailseite](../user/basics/object-details.md)
- [Anmeldung](../user/login.md)
- [Zammad-Dokumentation](https://docs.zammad.org/)
