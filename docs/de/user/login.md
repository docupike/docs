---
title: Erste Anmeldung
description: Übersicht zur ersten Anmeldung
lang: de
---

# Erste Anmeldung

Hier finden Sie eine Übersicht über die ersten Schritte bei der Anmeldung. Sie können mit dem folgenden URL-Schema auf Ihre i-doit up.cloud-Instanz zugreifen:

~~~
https://<Ihre_Subdomain>.docupike.cloud/
~~~

Ihre Subdomain wird bei der Bestellung einer i-doit up-Instanz von Ihrem Administrator angefordert und entspricht in der Regel dem Namen Ihrer Organisation. Wenn Sie die Subdomain Ihrer Organisation nicht kennen, wenden Sie sich an Ihren Administrator oder den [i-doit up Support][helpdesk].

Rufen Sie in Ihrem Webbrowser die Weboberfläche von i-doit up auf, um den Anmeldebildschirm anzuzeigen:

[![Anmeldebildschirm](../img/screenshots/login.png)](../img/screenshots/login.png)

[helpdesk]: mailto:help@docupike.com

!!! note "Die Anmeldung mit Google oder Microsoft ist verfügbar, wenn Ihre E-Mail-Adresse mit einem Benutzer verknüpft ist."

!!! info "Keine Standardanmeldung"
    i-doit up hat keine Standard-Anmeldedaten. Stattdessen wird während der Installation automatisch der erste einzelne Benutzer angelegt. Sie erhalten eine E-Mail mit einem Link zum Erstellen eines Passworts. Dieser Benutzer hat die Administratorrolle mit allen Rechten und Berechtigungen.

!!! success "Passwort zurücksetzen"
    Wenn Sie Ihr Passwort vergessen haben oder es einfach ändern möchten, können Sie die Schaltfläche "Passwort zurücksetzen" auf dem Anmeldebildschirm verwenden.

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
