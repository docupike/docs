# Zwei-Faktor-Authentifizierung

Die Zwei-Faktor-Authentifizierung (2FA) verlangt bei der Anmeldung zusätzlich zum Passwort einen zweiten Faktor.
Diese Seite beschreibt, wie Administratoren die 2FA einschalten, die Methode wählen, die Karenzzeit festlegen und Benutzern helfen, die ihren zweiten Faktor verloren haben.
Die Schritte, die Benutzer selbst ausführen, finden Sie unter [Ihr Profil](../user/basics/profile.md#zwei-faktor-authentifizierung) und [Erste Anmeldung](../user/login.md#mit-zwei-faktor-authentifizierung-anmelden).

## So funktioniert die 2FA

Wenn die 2FA aktiv ist, benötigt jeder Benutzer zusätzlich zum Passwort einen zweiten Faktor.
Als zweiter Faktor steht eine von zwei Methoden zur Verfügung, die für das gesamte System gilt:

-   **Authenticator-App**: Der Benutzer scannt einen QR-Code mit einer Authenticator-App auf einem Smartphone oder einem anderen Gerät.
    Die App zeigt einen sechsstelligen Code, der sich regelmäßig ändert.
-   **E-Mail**: i-doit up sendet einen sechsstelligen Code an die E-Mail-Adresse des Benutzers.
    Für diese Methode muss im Benutzerkonto eine E-Mail-Adresse hinterlegt sein.

Jeder Benutzer erhält außerdem einen Wiederherstellungscode im Format `XXXXX-XXXXX`.
Mit dem Wiederherstellungscode kann sich ein Benutzer einmal ohne zweiten Faktor anmelden, zum Beispiel nach dem Verlust des Smartphones mit der Authenticator-App.

Benutzer richten ihren zweiten Faktor selbst auf ihrer Profilseite ein.
Danach fragt i-doit up bei jeder Anmeldung nach dem Passwort einen Code ab.

## Erforderliches Recht

Um die 2FA zu konfigurieren, benötigen Sie das Recht **Zwei-Faktor-Authentifizierung verwalten**.
Um es zu vergeben, öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen**, navigieren Sie zu **Benutzerverwaltung > Rechte**, wählen Sie unter **i-doit up** den Eintrag **Administration** und klicken Sie auf **Neues Recht**.

![Der Dialog "Create new right" (Neues Recht erstellen) für die Rechte "Administration" von i-doit up. Das Feld "User / Role / Group" ist leer. Darunter stehen die Option "All available Rights (Including future updates)" und die Kontrollkästchen "Manage Licenses", "Shop", "Manage Permissions", "Manage Rights", "Manage Roles", "Manage two-factor authentication" und "Manage whitelabeling".](../img/admin/two-factor-authentication/right-manage-2fa-dialog.png)

Um die 2FA eines Benutzers zurückzusetzen, benötigen Sie das Recht **Benutzer bearbeiten**, siehe [2FA eines Benutzers zurücksetzen](#2fa-eines-benutzers-zurucksetzen).

Die Seite **Zwei-Faktor-Authentifizierung** setzt außerdem die Lizenzmetrik **Rechteverwaltung** voraus, die jede Lizenz enthält, solange sie sie nicht ausdrücklich ausschließt, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).

## 2FA konfigurieren

Öffnen Sie im Benutzermenü die **Einstellungen** und navigieren Sie zu **Administration > Zwei-Faktor-Authentifizierung**.
Die Seite enthält die folgenden Einstellungen:

| Einstellung | Beschreibung | Standard |
|---|---|---|
| **Zwei-Faktor-Authentifizierung** | Schaltet die 2FA für alle Benutzer ein (**Aktiv**) oder aus (**Inaktiv**). | **Inaktiv** |
| **Authentifizierungsmethode** | Der zweite Faktor für alle Benutzer: **Authenticator-App** oder **E-Mail**. | **Authenticator-App** |
| **Karenzzeit (Tage)** | Die Anzahl der Tage, die Benutzer zur Einrichtung des zweiten Faktors haben. | 14 |

![Die Einstellungsseite "Two-Factor Authentication" (Zwei-Faktor-Authentifizierung) in i-doit up, geöffnet über die Gruppe "Administration" in der Seitenleiste der Einstellungen. "Two-factor authentication" steht auf "Inactive", "Authentication method" auf "Authenticator app" und "Grace period (days)" auf 14.](../img/admin/two-factor-authentication/settings-page.png)

Sie bearbeiten jede Einstellung direkt in ihrem Feld.
Wenn Sie die Änderung bestätigen, speichert i-doit up die Einstellung und zeigt eine Bestätigung an.
Nach einem Upgrade auf i-doit up 3.4.0 bleibt die 2FA inaktiv, bis ein Administrator sie einschaltet.

### 2FA einschalten

1. Öffnen Sie **Einstellungen > Administration > Zwei-Faktor-Authentifizierung**.
2. Wählen Sie die **Authentifizierungsmethode**.
3. Geben Sie die Anzahl der Tage für die **Karenzzeit (Tage)** ein.
4. Setzen Sie **Zwei-Faktor-Authentifizierung** auf **Aktiv**.

Mit dem Einschalten der 2FA beginnt die Karenzzeit für alle Benutzer.

### 2FA ausschalten

Setzen Sie **Zwei-Faktor-Authentifizierung** auf **Inaktiv**.
Benutzer melden sich danach nur mit ihrem Passwort an.
Wenn Sie die 2FA später wieder einschalten, beginnt eine neue Karenzzeit und alle Benutzer müssen ihren zweiten Faktor erneut einrichten.

## Karenzzeit

Die Karenzzeit gibt Benutzern Zeit, ihren zweiten Faktor einzurichten.
Sie beginnt für das gesamte System, wenn Sie die 2FA einschalten oder die Methode ändern, nicht für jeden Benutzer einzeln.
Ihr Ende ergibt sich aus dem Startdatum plus der konfigurierten Anzahl von Tagen.

Während der Karenzzeit:

-   Benutzer, die ihren zweiten Faktor noch nicht eingerichtet haben, melden sich mit ihrem Passwort an.
-   Nach der Anmeldung sehen sie den Dialog **2FA einrichten** mit dem Datum, bis zu dem sie die 2FA einrichten müssen.
-   Sie können die 2FA sofort einrichten oder auf **Später erinnern** klicken.

Nach der Karenzzeit:

-   Benutzer, die ihren zweiten Faktor nicht eingerichtet haben, sehen nach der Anmeldung den Bildschirm **Einrichtung erforderlich**.
-   Sie können erst fortfahren, wenn sie den zweiten Faktor auf diesem Bildschirm eingerichtet haben, oder sie klicken auf **Abmelden**.

Ein Benutzer gilt als eingerichtet, wenn er den zweiten Faktor nach dem Beginn der aktuellen Karenzzeit eingerichtet und bestätigt hat, dass er den Wiederherstellungscode gespeichert hat.
Benutzer, die nach dem Ende der Karenzzeit angelegt werden, richten die 2FA bei ihrer ersten Anmeldung ein.

## Methode ändern

Wählen Sie eine andere **Authentifizierungsmethode**, während die 2FA aktiv ist.
Die Änderung hat folgende Auswirkungen:

-   Die bestehenden 2FA-Einrichtungen aller Benutzer sind nicht mehr gültig.
-   Eine neue Karenzzeit beginnt.
-   Alle Benutzer müssen die neue Methode einrichten, auch Benutzer, welche die bisherige Methode bereits eingerichtet hatten.

Planen Sie einen Methodenwechsel im Voraus und informieren Sie Ihre Benutzer, da alle die 2FA erneut einrichten müssen.

## 2FA eines Benutzers zurücksetzen

Setzen Sie die 2FA eines Benutzers zurück, wenn der Benutzer den zweiten Faktor und den Wiederherstellungscode verloren hat oder keinen Zugriff mehr auf die E-Mail-Adresse hat.

1. Navigieren Sie zu **Einstellungen > Benutzerverwaltung > Benutzer** und öffnen Sie den Benutzer.
2. Öffnen Sie **Sicherheit**.
3. Klicken Sie im Abschnitt **Zwei-Faktor-Authentifizierung** auf **Zwei-Faktor-Authentifizierung zurücksetzen**.
4. Bestätigen Sie mit **Zwei-Faktor-Authentifizierung zurücksetzen**.

![Die Seite "Security" (Sicherheit) eines Benutzers in i-doit up mit dem maskierten Feld "Password" und dem Abschnitt "Two-factor authentication" mit der Schaltfläche "Reset two-factor authentication".](../img/admin/two-factor-authentication/user-security-section.png)

Das Zurücksetzen entfernt Authenticator, E-Mail-Bestätigung und Wiederherstellungscode des Benutzers.
Der Benutzer muss die 2FA bei der nächsten Anmeldung erneut einrichten.
Der Abschnitt ist nur für Benutzer sichtbar, die Benutzer bearbeiten dürfen.

## Wiederherstellung bei verlorenem zweitem Faktor

Ein Benutzer, der keinen Zugriff mehr auf seinen zweiten Faktor hat, hat zwei Möglichkeiten:

-   Mit dem Wiederherstellungscode anmelden: Bei der Code-Abfrage klickt der Benutzer auf **Stattdessen Wiederherstellungscode verwenden** und gibt den Wiederherstellungscode ein.
    Nach der Anmeldung zeigt i-doit up einen neuen Wiederherstellungscode an, den der Benutzer speichern muss, bevor er fortfahren kann.
-   Einen Administrator fragen: Hat der Benutzer keinen Wiederherstellungscode mehr, setzt ein Administrator die 2FA des Benutzers zurück, siehe [2FA eines Benutzers zurücksetzen](#2fa-eines-benutzers-zurucksetzen).

Nach fünf falschen Wiederherstellungscodes sperrt i-doit up weitere Versuche mit einem Wiederherstellungscode für 15 Minuten.

## Auswirkung auf API-Tokens

API-Tokens werden unter **Einstellungen > Benutzerverwaltung > Benutzer > (Benutzer) > Apps** erstellt, siehe [API](../dev/api.md#authentifizierung).
Solange die 2FA aktiv ist, erfordert das Erstellen eines API-Tokens eine 2FA-Verifizierung:

-   Der Benutzer muss den zweiten Faktor eingerichtet haben.
    Andernfalls zeigt i-doit up einen Hinweis und die Schaltfläche **Zwei-Faktor-Authentifizierung einrichten**.
-   Beim Hinzufügen der App gibt der Benutzer einen aktuellen Code in **Zwei-Faktor-Code (2fa)** ein.
    Bei der Methode **E-Mail** sendet **Code senden** den Code an die registrierte E-Mail-Adresse.

Die Liste der Apps zeigt immer die Spalte **2FA-Status**, auch solange die 2FA inaktiv ist:

| Status | Bedeutung |
|---|---|
| **In einer 2FA-verifizierten Sitzung erstellt** | Das Token wurde mit einer 2FA-Verifizierung erstellt. |
| **Ohne 2FA-Verifizierung erstellt** | Das Token wurde erstellt, als keine 2FA erforderlich war. |
| **Legacy — Verifizierungsstatus unbekannt** | Das Token wurde erstellt, bevor i-doit up den 2FA-Status von Tokens gespeichert hat. |

![Die Seite "Apps" eines Benutzers in i-doit up mit den Spalten "Name" und "2FA status". Die App "Flows default actor" hat den Status "Legacy" mit "verification status unknown".](../img/admin/two-factor-authentication/apps-list-legacy-status.png)

Anhand des Status finden Sie Tokens, die ohne 2FA erstellt wurden, und können sie ersetzen, wenn Ihre Sicherheitsrichtlinie das verlangt.

Die Spalte gibt es nur auf der Seite **Apps** des jeweiligen Benutzers.
i-doit up hat keine Liste, die den 2FA-Status aller Tokens auf einmal zeigt, und keine Liste, die zeigt, welche Benutzer ihren zweiten Faktor eingerichtet haben.
Die Benutzerliste unter **Einstellungen > Benutzerverwaltung > Benutzer** hat keine 2FA-Spalte, auch nicht unter **Mehr**.

<!-- REVIEW (`cpm358`, 2026-12-10): auf der Doku-Instanz und im Code von 4.0.0-rc.5 geprüft: Die einzige 2FA-Status-Spalte steht in `modules/UserApplications/UserApplications.js:69-74` (`twoFactorVerified`); Spalten (`pages/Settings/UserSettings/constants/Columns.js`) und Filter der Benutzerliste haben keine. Martin wollte einen Screenshot einer Liste mit der Spalte „2FA-Status“: Der Screenshot oben (aus 3.4.0, App „Flows default actor“) entspricht weiterhin 4.0. Ein neuer 4.0-Screenshot mit einer App bräuchte ein neues App-Token auf der Doku-Instanz (Schreibzugriff, in dieser Runde nicht erlaubt); die Seite Apps des Benutzers admin zeigt nur den Spaltenkopf („No results found“). Eine Übersicht über die 2FA-Einrichtung je Benutzer ist als Vorschlag für die Entwicklung gemeldet. -->

## Weiterführende Informationen

-   [Benutzerverwaltung](user-management.md)
-   [Rechte und Berechtigungen](rights-and-permissions.md)
-   [Ihr Profil](../user/basics/profile.md)
-   [Erste Anmeldung](../user/login.md)
-   [API](../dev/api.md)
