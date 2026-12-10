# App-Tokens

Mit einem App-Token meldet sich ein Programm ohne Benutzername und Passwort an i-doit up an.
Clients wie Skripte für die [API](../dev/api.md), UPSCAN und das [MCP-Add-on](mcp.md) verwenden ein App-Token.
Diese Seite beschreibt, wie Sie App-Tokens erstellen, kopieren, umbenennen und löschen.

## So funktionieren App-Tokens

Ein App-Token gehört immer zu genau einem Benutzerkonto.
Eine Anfrage mit dem Token läuft als dieser Benutzer und hat daher genau dessen [Rechte und Berechtigungen](rights-and-permissions.md).
Erstellen Sie das Token auf dem Konto, als das der Client handeln soll.
Verwenden Sie dafür besser einen eigenen Benutzer mit nur den Rechten, die der Client braucht, als ein Administratorkonto.

In der Benutzeroberfläche erscheint jedes Token als App im Reiter **Apps** seines Benutzers.
In der Dokumentation der [API](../dev/api.md) heißen App-Tokens auch API-Tokens.

![Der Reiter Apps des Benutzers admin in i-doit up. Die Liste enthält eine App mit dem Namen "Documentation example". Beim Überfahren der Zeile mit der Maus erscheinen links neben dem Namen das Löschen-Symbol und das Bearbeiten-Symbol. Über der Liste steht der Button "Add app".](../img/admin/app-tokens-apps-tab.png)

- Ein Benutzerkonto kann mehrere Apps haben, jede mit einem eigenen Token.
- Ein App-Token ist eine Zeichenkette aus 32 Zeichen.
- Ein App-Token hat kein Ablaufdatum.
    Es bleibt gültig, bis Sie seine App löschen.

## Benötigte Rechte

App-Tokens verwalten Sie unter **Einstellungen > Benutzerverwaltung > Benutzer**.
Um diese Seite zu öffnen, benötigen Sie mindestens eines der Rechte **Benutzer hinzufügen**, **Benutzer bearbeiten** oder **Benutzer entfernen**.
Um eine App umzubenennen oder zu löschen, benötigen Sie **Benutzer hinzufügen** oder **Benutzer bearbeiten**.
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

Die Anzahl der App-Tokens begrenzt die Metrik **API-Tokens** Ihrer Lizenz.
Ist das Limit erreicht, ist **App hinzufügen** deaktiviert, siehe [Lizenzen](licenses.md#wenn-ein-limit-erreicht-ist).

Ist die [Zwei-Faktor-Authentifizierung](two-factor-authentication.md) aktiv, bestätigen Sie Ihren zweiten Faktor, bevor i-doit up ein Token erzeugt.

Die Liste der Apps zeigt immer die Spalte **2FA-Status**.
Sie gibt an, ob ein Token in einer mit 2FA bestätigten Sitzung erstellt wurde (_In einer 2FA-verifizierten Sitzung erstellt_), ohne 2FA-Verifizierung (_Ohne 2FA-Verifizierung erstellt_) oder bevor i-doit up das gespeichert hat (_Legacy — Verifizierungsstatus unbekannt_), siehe [Auswirkung auf API-Tokens](two-factor-authentication.md#auswirkung-auf-api-tokens).

![Die Seite "Apps" eines Benutzers in i-doit up mit den Spalten "Name" und "2FA status". Die App "Flows default actor" hat den Status "Legacy — verification status unknown".](../img/admin/two-factor-authentication/apps-list-legacy-status.png)

<!-- REVIEW (`cpm358`): Screenshot `app-tokens-apps-tab.png` stammt von vor 3.4.0 und zeigt die 2FA-Spalte vermutlich nicht; an der 4.0-Instanz prüfen. -->
<!-- REVIEW (`cpm358`, 2026-12-10): geprüft: In 4.0.0-rc.4 hat die Seite Apps immer die Spalte „2FA status“ (`modules/UserApplications/UserApplications.js:69-74`), `app-tokens-apps-tab.png` oben ist also veraltet. Ein neuer Screenshot braucht eine App auf der Doku-Instanz, also ein neues Token (in dieser Runde nicht erlaubt). Bis dahin wird hier zusätzlich der 3.4.0-Screenshot `apps-list-legacy-status.png` verwendet, der die Spalte zeigt. Zum Erzeugen eines Tokens genügt eines der Rechte unter Benutzer (`docu/users/*`, `AdvancedSecurityBundle/config/routes/versions.yaml:26`); Umbenennen und Löschen erfordern Benutzer hinzufügen oder Benutzer bearbeiten. -->

## App-Token erstellen

1. Öffnen Sie das Benutzermenü (Avatar oben rechts) und wählen Sie **Einstellungen**.
2. Gehen Sie zu **Benutzerverwaltung > Benutzer** und öffnen Sie den Benutzer, als der der Client handeln soll.
3. Wechseln Sie in den Reiter **Apps** und klicken Sie auf **App hinzufügen**.
4. Geben Sie einen **Name** für die App ein, zum Beispiel den Namen des Clients, und klicken Sie auf **Speichern**.

![Der Dialog "Add app" in i-doit up. Das Pflichtfeld "Name" enthält "Documentation example", darunter stehen die Buttons "Save" und "Cancel".](../img/admin/app-tokens-add-app.png)

Der Dialog **Token kopieren** öffnet sich und zeigt das neue Token.

## Token kopieren

Klicken Sie auf **Token kopieren**, um das Token in die Zwischenablage zu kopieren, und dann auf **Schließen**.

![Der Dialog "Copy token" in i-doit up. Er zeigt den Text "Your token for app Documentation example was generated", darunter das Token (in diesem Screenshot unkenntlich gemacht) und einen Hinweis, dass das Token nur einmal angezeigt wird. Unten stehen die Buttons "Copy token" und "Close".](../img/admin/app-tokens-copy-token.png)

Das Token wird nur einmal angezeigt.
i-doit up speichert nur einen Hash des Tokens und kann das Token deshalb später nicht noch einmal anzeigen.
Wenn Sie das Token verlieren, löschen Sie die App und legen Sie eine neue an, um ein neues Token zu erhalten.

## App umbenennen

1. Öffnen Sie den Reiter **Apps** des Benutzers.
2. Fahren Sie mit der Maus über die Zeile der App und klicken Sie auf das Bearbeiten-Symbol.
3. Ändern Sie im Dialog **App bearbeiten** den **Name** und klicken Sie auf **Speichern**.

Das Umbenennen einer App ändert ihr Token nicht.

## App löschen und Token widerrufen

Löschen Sie eine App, um ihr Token zu widerrufen, zum Beispiel wenn ein Client nicht mehr verwendet wird oder ein Token in falsche Hände geraten sein könnte.

1. Öffnen Sie den Reiter **Apps** des Benutzers.
2. Fahren Sie mit der Maus über die Zeile der App und klicken Sie auf das Löschen-Symbol.
3. Bestätigen Sie den Dialog **Anwendung löschen** mit **Ja, löschen**.

![Der Dialog "Delete Application" in i-doit up. Er fragt "Are you sure you want to delete the application Documentation example?" und bietet ein Kontrollkästchen "Don't show again" sowie die Buttons "Yes, delete" und "Cancel".](../img/admin/app-tokens-delete-application.png)

Danach kann sich niemand mehr mit dem Token anmelden.
Clients, die das Token noch verwenden, benötigen ein neues.

## Wofür Sie App-Tokens brauchen

| Client | So verwendet er das App-Token |
|---|---|
| [API](../dev/api.md) | Senden Sie das Token bei jeder Anfrage im HTTP-Header `X-API-TOKEN`. |
| UPSCAN | Tragen Sie das Token in der UPSCAN-Konfiguration für den Export nach i-doit up ein. |
| [Model Context Protocol (MCP)](mcp.md) | Fügen Sie das Token im Reiter **How to connect** ein, der daraus das Verbindungssetup für Ihren KI-Client baut. |

## Siehe auch

- [Benutzerverwaltung](user-management.md): hier verwalten Sie die Benutzerkonten, zu denen die App-Tokens gehören.
- [Rechte und Berechtigungen](rights-and-permissions.md): steuern, was ein Client mit seinem App-Token tun darf.
- [API](../dev/api.md): die REST-API von i-doit up.
- [Model Context Protocol (MCP)](mcp.md): einen KI-Client mit einem App-Token verbinden.
