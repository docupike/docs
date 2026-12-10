---
title: Erste Anmeldung
description: Übersicht zur ersten Anmeldung
lang: de
---

# Erste Anmeldung

Diese Seite erklärt, wie Sie sich zum ersten Mal bei i-doit up anmelden, wie Sie ein vergessenes Passwort zurücksetzen und wie die Anmeldung mit einem zweiten Faktor funktioniert.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/User/containers/LoginForm.js`, `SsoLogin.js`, `providers.ts`, `pages/Login/ForgotPassword`, `pages/Login/Activation`, Übersetzungen `modules.settings.forgot-password.*`, `mails.login-activation.*`, `mails.forgot-password.*`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026; Screenshot der Anmeldeseite ohne Anmeldung, keine Anmeldung mit Google oder Microsoft eingerichtet). -->

## i-doit up öffnen

Ihre i-doit-up-Cloud-Instanz erreichen Sie unter dieser Adresse:

~~~
https://<your_subdomain>.docupike.cloud/
~~~

Die Subdomain entspricht meist dem Namen Ihrer Organisation.
Kennen Sie sie nicht, fragen Sie Ihren Administrator oder den [i-doit-up-Support][helpdesk].
Bei einer selbst betriebenen Instanz verwenden Sie die Adresse, die Ihnen Ihr Administrator nennt.

Öffnen Sie die Adresse im Webbrowser, um die Anmeldeseite zu sehen:

[![Die Anmeldeseite von i-doit up mit der Sprachauswahl EN oben rechts über dem Formular, dem i-doit-up-Logo, den Feldern Username („Enter username“) und Password („Enter password“) mit einem Augensymbol, dem Link Reset Password und dem Button Login und unten den Links Imprint, Terms of Service, Data Processing Agreement, Privacy Policy und i-doit up. Rechts das Hintergrundbild mit „Welcome to i-doit up. The easy cloud based documentation“.](../img/screenshots/login.png)](../img/screenshots/login.png)

[helpdesk]: mailto:help@i-doit.com

| Element | Beschreibung |
|---|---|
| **EN** / **DE** | Sprache der Anmeldeseite. |
| **Benutzername** | Ihr Benutzername. |
| **Passwort** | Ihr Passwort. Das Augensymbol zeigt oder verbirgt die Eingabe. |
| **Passwort zurücksetzen** | Startet das Zurücksetzen des Passworts, siehe [Passwort zurücksetzen](#passwort-zurucksetzen). |
| **Login** | Meldet Sie an. |
| **Anmelden mit Google**, **Anmelden mit Microsoft** | Erscheinen unter dem Formular nach **Oder**, nur wenn Ihre Instanz dafür eingerichtet ist. |

Logo, Hintergrund, Texte und Links kann ein Administrator anpassen, siehe [Whitelabeling](../admin/whitelabeling.md).

## Ihre erste Anmeldung

i-doit up hat keine Standard-Anmeldedaten.
Ein Administrator legt Ihren Benutzer an und teilt Ihnen den Benutzernamen und das Anfangspasswort mit, siehe [Benutzerverwaltung](../admin/user-management.md#benutzer-anlegen).
i-doit up verschickt keine Einladungsmail.

1. Öffnen Sie die Adresse Ihrer Instanz.
2. Geben Sie den Benutzernamen und das Anfangspasswort ein.
3. Klicken Sie auf **Login**.

Bei der ersten Anmeldung verlangt i-doit up nicht, dass Sie das Anfangspasswort ändern.
Ein eigenes Passwort legen Sie über [Passwort zurücksetzen](#passwort-zurucksetzen) fest.

## Mit Google oder Microsoft anmelden

Ist Ihre Instanz dafür eingerichtet, zeigt die Anmeldeseite **Anmelden mit Google** oder **Anmelden mit Microsoft**.
Das funktioniert nur, wenn Ihre E-Mail-Adresse mit einem Benutzer in i-doit up verknüpft ist.
Klicken Sie auf den Button; i-doit up zeigt _Weiterleitung zu Google..._ und kehrt nach der Anmeldung zu i-doit up zurück.

## Passwort zurücksetzen

1. Klicken Sie auf der Anmeldeseite auf **Passwort zurücksetzen**.
2. Geben Sie unter **E-Mail** Ihre E-Mail-Adresse ein und bestätigen Sie.
    i-doit up zeigt _Überprüfen Sie Ihre E-Mails._
3. Öffnen Sie den Link in der E-Mail _Ihr Passwort für i-doit up cloud zurücksetzen_.
    Der Link ist zwei Stunden gültig.
4. Geben Sie unter **Legen Sie Ihr neues Passwort fest.** das neue Passwort in **Neues Passwort** und **Passwort wiederholen** ein.
5. Melden Sie sich mit dem neuen Passwort an.

Das Passwort muss 8 bis 64 Zeichen lang sein; verwenden Sie mindestens eine Ziffer und Groß- und Kleinbuchstaben.
Sonderzeichen machen es stärker.
Nach der Änderung schickt i-doit up Ihnen eine E-Mail _Ihr Passwort für Ihr i-doit up cloud-Konto wurde geändert._.

Geben Sie einen falschen Benutzernamen oder ein falsches Passwort ein, zeigt i-doit up _Ihr Benutzername oder Ihr Passwort ist ungültig. Haben Sie Ihr Passwort vergessen?_

## Mit Zwei-Faktor-Authentifizierung anmelden

Wenn Ihr Administrator die [Zwei-Faktor-Authentifizierung](../admin/two-factor-authentication.md) (2FA) eingeschaltet hat und Sie Ihren zweiten Faktor eingerichtet haben, fragt i-doit up nach dem Passwort einen Code ab.

1. Geben Sie Ihren Benutzernamen und Ihr Passwort ein.
2. Geben Sie den sechsstelligen Code ein:
    -   Bei der Methode Authenticator-App geben Sie den aktuellen Code aus Ihrer Authentifikator-App ein.
    -   Bei der Methode E-Mail geben Sie den Code aus der E-Mail ein, die i-doit up Ihnen sendet.
        Klicken Sie auf **Code erneut senden**, um einen neuen Code zu erhalten.
3. Klicken Sie auf **Bestätigen**.

Wenn Sie Ihren zweiten Faktor nicht zur Hand haben, klicken Sie auf **Stattdessen Wiederherstellungscode verwenden** und geben Sie Ihren Wiederherstellungscode ein.
Nach der Anmeldung zeigt i-doit up einen neuen Wiederherstellungscode an, den Sie speichern müssen, bevor Sie fortfahren können.
Wenn Sie keinen Wiederherstellungscode haben, wenden Sie sich an Ihren Administrator, der die 2FA für Ihr Konto zurücksetzen kann.
Nach fünf falschen Wiederherstellungscodes sperrt i-doit up weitere Versuche für 15 Minuten und zeigt an, wann Sie es erneut versuchen können.

Wenn Sie die 2FA noch nicht eingerichtet haben, lesen Sie [Ihr Profil](basics/profile.md#zwei-faktor-authentifizierung).

## i-doit up auf dem Smartphone

Öffnen Sie i-doit up auf einem Smartphone, sehen Sie die mobile Oberfläche, siehe [Mobile Oberfläche](mobile.md).

## Weiterführende Informationen

- [Ihr Profil](basics/profile.md)
- [Zwei-Faktor-Authentifizierung](../admin/two-factor-authentication.md)
- [Benutzerverwaltung](../admin/user-management.md)
- [Whitelabeling](../admin/whitelabeling.md)
