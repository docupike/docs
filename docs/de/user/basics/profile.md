# Ihr Profil

Die Seite **Profil** enthält Ihre persönlichen Anzeigeeinstellungen: Zeitzone, Sprache und die Formate für Datum, Uhrzeit und Zahlen.
Ist die Zwei-Faktor-Authentifizierung eingeschaltet, richten Sie hier auch Ihren zweiten Faktor ein.
Die Einstellungen gelten für Ihr Benutzerkonto in jedem Mandanten und auf jedem Gerät.

<!-- REVIEW (`cpm358`, 2026-12-10): Abschnitt „Sprache und Region“ für i-doit up 4.0 erweitert aus dem Code von `4.0.0-rc.5` (`pages/Settings/Profile/components/UserProfilePage.tsx`, `modules/SettingsPage/definitions/Setting.js`, `SettingsBundle/config/default/definitions.yaml`, `DateFormatSelectDefinition.php`, `TimeFormatSelectDefinition.php`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026; nichts gespeichert). -->

## Seite öffnen

Öffnen Sie das [Benutzermenü](user-menu.md) (Avatar oben rechts), wählen Sie **Einstellungen** und dann in der Seitenleiste in der Gruppe **Einstellungen** den Eintrag **Profil**.
Jeder Benutzer kann die Seite öffnen; sie setzt kein Recht voraus.

## Sprache und Region

Die Karte **Sprache und Region** zeigt diese Einstellungen:

| Einstellung | Optionen | Vorgabe |
| --- | --- | --- |
| **Zeitzone** | Alle Zeitzonen, zum Beispiel *Europe/Berlin*. Datum und Uhrzeit werden in dieser Zeitzone angezeigt. | Die Zeitzone des Servers, festgelegt mit `DOCU_DEFAULT_TIMEZONE` (Vorgabe *UTC*). |
| **Sprache** | **Browserstandard**, **English**, **Deutsch**. Mit **Browserstandard** verwendet i-doit up die Sprache Ihres Browsers. | Die Standardsprache der Installation. |
| **Datumsformat** | `dd.MM.yy`, `dd/MM/yyyy`, `d/M/yyyy`, `M/d/yyyy`, `dd.MM.yyyy`, `dd-MM-yyyy`, `yyyy/M/d`, `yyyy.MM.dd`, `yyyy-MM-dd`. Jede Option zeigt das heutige Datum als Beispiel, zum Beispiel *2026-12-10 - yyyy-MM-dd*. | `yyyy-MM-dd` |
| **Zeitformat** | `HH:mm` (24 Stunden) oder `hh:mm a` (12 Stunden mit am/pm). | `HH:mm` |
| **Nummernformat** | *100.000,00*, *100,000.00*, *100 000.00*, *100 000,00* (Tausendertrennzeichen und Dezimaltrennzeichen). | *100.000,00* |

![Die Seite Profile in den Einstellungen von i-doit up: links die Seitenleiste der Einstellungen mit ausgewähltem Eintrag Profile, rechts die Karte „Language and region“ mit Time zone UTC, Language English, Date format „2026-12-10 - yyyy-MM-dd“, Time format „09:36 - HH:mm“ und Number format „100.000,00“.](../../img/user/basics/profile-page.png)

### Einstellung ändern

1. Zeigen Sie mit der Maus auf die Einstellung; daneben erscheint der Button **Bearbeiten** (Stift).
2. Klicken Sie auf **Bearbeiten**.
3. Wählen Sie den neuen Wert in der Liste.
4. Klicken Sie auf das Häkchen, um zu speichern, oder auf **×**, um die Änderung zu verwerfen.

![Die Einstellung „Date format“ im Bearbeitungsmodus: die geöffnete Liste der Datumsformate, jedes mit dem heutigen Datum als Beispiel, der aktuelle Wert „2026-12-10 - yyyy-MM-dd“ hervorgehoben, neben dem Feld die Buttons Häkchen (speichern) und × (verwerfen).](../../img/user/basics/profile-edit.png)

Die Sprache lässt sich auch mit der Sprachauswahl in der [oberen Leiste](top-bar.md#sprache) ändern; beide ändern dieselbe Einstellung.

!!! note "Bearbeiten nur mit dem Recht Benutzer bearbeiten"
    In i-doit up 4.0 erscheinen die Buttons **Bearbeiten** auf der Seite Profil nur für Benutzer mit dem Recht **Benutzer bearbeiten** (Benutzerverwaltung).
    Benutzer ohne dieses Recht sehen ihre Einstellungen, können sie hier aber nicht ändern.
    Die Sprachauswahl in der oberen Leiste funktioniert für jeden Benutzer.

<!-- REVIEW (`cpm358`, 2026-12-10): `Setting.js` setzt `canEdit = useHasRight('docu/users/edit-users')` für alle Profileinstellungen, während `onChangeLanguage` (obere Leiste) die Einstellung `locale` ohne diese Prüfung schreibt. Als Befund an die Entwicklung gemeldet; Entscheidung Martin, ob der Hinweis in der Doku bleibt oder das Verhalten vor dem Release geändert wird. -->

## Name, E-Mail-Adresse und Passwort

Name, E-Mail-Adresse und Passwort gehören nicht zur Seite **Profil**.
Ein Benutzer mit Rechten für die Benutzerverwaltung ändert sie unter **Einstellungen > Benutzerverwaltung > Benutzer**: Name und E-Mail-Adresse auf der Registerkarte **Konto**, das Passwort auf der Registerkarte **Sicherheit**.
Siehe [Benutzerverwaltung](../../admin/user-management.md).

## Zwei-Faktor-Authentifizierung

Wenn Ihr Administrator die [Zwei-Faktor-Authentifizierung](../../admin/two-factor-authentication.md) (2FA) eingeschaltet hat, richten Sie Ihren zweiten Faktor auf der Seite **Profil** ein.
Die Seite zeigt eine Karte für die Methode, die Ihr Administrator gewählt hat.
Bis zu dem Datum, das im Dialog **2FA einrichten** angezeigt wird, können Sie sich weiterhin nur mit Ihrem Passwort anmelden.
Nach diesem Datum müssen Sie die 2FA einrichten, bevor Sie fortfahren können.

### Eine Authentifikator-App einrichten

1. Klicken Sie auf der Karte **Authentifikator-App** auf **Jetzt einrichten**.
2. Scannen Sie den QR-Code mit einer Authentifikator-App.
    Wenn Sie den Code nicht scannen können, geben Sie den unter dem QR-Code angezeigten Einrichtungsschlüssel manuell in der App ein.
3. Geben Sie den aktuellen sechsstelligen Code aus der App ein und klicken Sie auf **Prüfen**.
4. Speichern Sie Ihren Wiederherstellungscode, siehe [Wiederherstellungscode speichern](#wiederherstellungscode-speichern).

### E-Mail einrichten

1. Klicken Sie auf der Karte **Zwei-Faktor-Authentifizierung per E-Mail** auf **Jetzt einrichten**.
2. Klicken Sie auf **Bestätigungscode senden**.
    i-doit up sendet einen sechsstelligen Code an die E-Mail-Adresse Ihres Kontos.
    Der Code läuft nach 10 Minuten ab.
3. Geben Sie den Code ein und klicken Sie auf **E-Mail bestätigen**.
4. Speichern Sie Ihren Wiederherstellungscode, siehe [Wiederherstellungscode speichern](#wiederherstellungscode-speichern).

Wenn für Ihr Konto keine E-Mail-Adresse hinterlegt ist, bitten Sie einen Administrator, eine hinzuzufügen.

### Wiederherstellungscode speichern

Nach der Einrichtung zeigt i-doit up einen Wiederherstellungscode im Format `XXXXX-XXXXX` an.
Der Code wird nur einmal angezeigt.
Mit ihm können Sie sich anmelden, wenn Sie Ihren zweiten Faktor verlieren.

1. Klicken Sie auf **Kopieren**, **Herunterladen** oder **Drucken** und bewahren Sie den Code an einem sicheren Ort auf.
2. Klicken Sie auf **Ich habe den Code gespeichert**.

Die 2FA gilt erst als eingerichtet, wenn Sie bestätigt haben, dass Sie den Code gespeichert haben.
Jeder Wiederherstellungscode funktioniert einmal.
Nachdem Sie sich damit angemeldet haben, zeigt i-doit up einen neuen Code an, den Sie speichern müssen, bevor Sie fortfahren können.

Um Ihren Wiederherstellungscode zu ersetzen, klicken Sie auf der Seite **Profil** auf **Neuen Wiederherstellungscode erzeugen**.
Der bisherige Code ist ungültig, sobald Sie einen neuen erzeugen.

## Sitzungen und Abmeldung

Verwenden Sie im Benutzermenü die Option **Abmelden**, um die aktuelle Sitzung sofort zu beenden.

## Siehe auch

- [Zwischen Mandanten wechseln](tenant-switcher.md)
- [Benutzerverwaltung](../../admin/user-management.md), Verwaltung von Benutzern und Rollen auf der Administrationsseite.
- [Zwei-Faktor-Authentifizierung](../../admin/two-factor-authentication.md), Konfiguration der 2FA durch Administratoren.
