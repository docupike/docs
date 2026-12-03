# Ihr Profil

Die Seite **Profil** enthält Ihre persönlichen Anzeigeeinstellungen: Zeitzone, Sprache und die Formate für Datum, Uhrzeit und Zahlen.
Es handelt sich um die erste Unterseite in der Seitenleiste **Einstellungen** (unter der Gruppe *Einstellungen*).

Öffnen Sie die Seite über das Benutzermenü (Avatar oben rechts) → **Einstellungen** → **Profil**.

## Sprache und Region

Die Seite zeigt die Karte **Sprache und Region** mit diesen Einstellungen.

| Einstellung | Anmerkungen |
| --- | --- |
| **Zeitzone** | Die Zeitzone, in der i-doit up Datum und Uhrzeit anzeigt. |
| **Sprache** | Die Sprache der Benutzeroberfläche: **Browserstandard**, **English** oder **Deutsch**. |
| **Datumsformat** | Wie Datumsangaben angezeigt werden. |
| **Zeitformat** | Wie Uhrzeiten angezeigt werden. |
| **Nummernformat** | Wie Zahlen angezeigt werden. |

Um eine Einstellung zu ändern, klicken Sie daneben auf **Bearbeiten**.

![Die Seite "Profile" (Profil) in den Einstellungen von i-doit up mit der Karte "Language and region" (Sprache und Region) und den Feldern "Time zone" (Zeitzone), "Language" (Sprache), "Date format" (Datumsformat), "Time format" (Zeitformat) und "Number format" (Nummernformat).](../../img/user/basics/profile-page.png)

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
