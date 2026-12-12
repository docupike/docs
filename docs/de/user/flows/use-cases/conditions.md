---
title: Anwendungsfälle für Bedingungen
description: Beispiel-Anwendungsfälle für jede Flows-Bedingung, mit Screenshots
lang: de
---

# Anwendungsfälle für Bedingungen

Bedingungen sind optional und müssen _alle_ erfüllt sein. Ist eine nicht erfüllt, wird der Lauf als
_Übersprungen_ mit Begründung im Log festgehalten. Die vollständige Referenz finden Sie unter
[Auslöser, Bedingungen und Aktionen](../reference.md).

## Objektbasiert: nur für Objekte in Betrieb

**Szenario:** Ein Flow soll nur laufen, wenn das Auslöser-Objekt eine bestimmte Lebenszyklusphase oder
einen bestimmten Attributwert hat.

- Wählen Sie die Bedingung **Objektbasiert**.
- Klicken Sie auf **Filter hinzufügen** und wählen Sie das Attribut (zum Beispiel **Allgemein → Lebenszyklusphase**), den **Operator** (zum Beispiel **is**) und den **Wert** (zum Beispiel **In Betrieb**); mehrere Filter werden mit _Und_ verknüpft.

[![Die objektbasierte Bedingung mit visuellem Filterbauer](../../../img/screenshots/flows/condition-object.png)](../../../img/screenshots/flows/condition-object.png)
**Objektbasierte Bedingung:** ein visueller Filterbauer mit _Und_-Verknüpfung und Operationen.

## Zeitbasiert: nur während der Geschäftszeiten

**Szenario:** Der Flow soll nur montags bis freitags zwischen 08:00 und 16:00 laufen.

- Wählen Sie die Bedingung **Zeitbasiert**.
- Wählen Sie die Wochentage (keine Auswahl bedeutet jeden Tag) und setzen Sie die Zeiten **Von** und **Bis**.
- Ergänzen Sie weitere Fenster mit **Zeitfenster hinzufügen**.

[![Die zeitbasierte Bedingung mit Wochentagen und Von/Bis-Fenster](../../../img/screenshots/flows/condition-time.png)](../../../img/screenshots/flows/condition-time.png)
**Zeitbasierte Bedingung:** Wochentage plus ein Von/Bis-Zeitfenster.

## Benutzer / Benutzergruppe: nur bestimmte Personen zulassen

**Szenario:** Der Flow soll nur laufen, wenn bestimmte Personen ihn auslösen, zum Beispiel zwei Administratoren der IT-Abteilung.

- Wählen Sie die Bedingung **Benutzer / Benutzergruppe**.
- Wählen Sie unter **Benutzer / Benutzergruppen** Benutzer und Benutzergruppen aus (die Gruppenmitgliedschaft wird automatisch aufgelöst).

[![Die Benutzer- und Benutzergruppen-Bedingung](../../../img/screenshots/flows/condition-user.png)](../../../img/screenshots/flows/condition-user.png)
**Benutzer- / Benutzergruppen-Bedingung:** grenzt ein, wer den Flow auslösen darf.

!!! note
    Bei Button-Flows wird der Button für Personen ausgeblendet, die die Personen-Bedingung nie erfüllen
    können. Bei objektbasierten und zeitbasierten Bedingungen bleibt der Button sichtbar, aber inaktiv, mit
    einem Tooltip, der den Grund erklärt.

## Weiterführende Themen

- [Anwendungsfälle für Auslöser](triggers.md)
- [Anwendungsfälle für Aktionen](actions.md)
