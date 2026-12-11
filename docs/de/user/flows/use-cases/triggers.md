---
title: Anwendungsfälle für Auslöser
description: Beispiel-Anwendungsfälle für jeden Flows-Auslöser, mit Screenshots
lang: de
---

# Anwendungsfälle für Auslöser

Ein Flow kann durch einen **Button**, einen **zeitbasierten** Zeitplan, ein **Objektereignis** oder ein
**Kategorieereignis** gestartet werden. Jedes Beispiel zeigt ein realistisches Szenario und die passende
Konfiguration. Die vollständige Referenz finden Sie unter
[Auslöser, Bedingungen und Aktionen](../reference.md).

## Button: Notebook an einem Personen-Objekt anlegen

**Szenario:** Beim Onboarding möchte das IT-Team an einem Personen-Objekt mit einem Klick ein neues Notebook
anlegen.

- Wählen Sie den Auslöser **Button** und setzen Sie **Button-Name** auf „Notebook ausgeben“.
- Vergeben Sie optional eine Button-Gruppe („IT-Onboarding“) und ein Icon.
- Legen Sie unter **Wo der Button angezeigt wird** die Sichtbarkeit fest: alle Objekte, ausgewählte Objekttypen oder ausgewählte Objekte, und optional bestimmte Kategorie-Ansichten.

[![Der Button-Auslöser mit Name, Icon, Gruppen und Platzierungsoptionen](../../../img/screenshots/flows/trigger-button.png)](../../../img/screenshots/flows/trigger-button.png)
**Button-Auslöser:** Name, Icon, Gruppen sowie Platzierungs- und Sichtbarkeitsoptionen.

## Zeitbasiert: ein wöchentlicher Wartungsbericht

**Szenario:** Jeden Montag um 08:00 soll eine automatische Erinnerung an den Service-Desk gehen.

- Wählen Sie den Auslöser **Zeitbasiert** und setzen Sie **Datum der ersten Ausführung** und **Uhrzeit der Ausführung**.
- Aktivieren Sie **Wiederholt sich alle** mit Intervall **1** und Einheit **Woche**; bei Wochen erscheint **Wiederholen an** mit den Wochentagen.
- Für einen einmaligen Lauf lassen Sie stattdessen **Nicht wiederholen**.

[![Der zeitbasierte Auslöser mit Datum, Uhrzeit und Wiederholung](../../../img/screenshots/flows/trigger-time.png)](../../../img/screenshots/flows/trigger-time.png)
**Zeitbasierter Auslöser:** Datum und Uhrzeit mit optionaler Wiederholung (Tag, Woche, Monat oder Jahr).

## Objektereignis: jedes neue Objekt an ein anderes System melden

**Szenario:** Sobald irgendwo ein Objekt angelegt wird, soll ein externes Compliance-System benachrichtigt
werden.

- Wählen Sie den Auslöser **Objektereignis** und das Ereignis **Erstellt** (weitere: aktualisiert, gelöscht, archiviert, wiederhergestellt).
    Objekte, die ein Import oder die API erstellt, starten den Flow nicht.
- Legen Sie unter **Ereignis hinzufügen zu** den Geltungsbereich fest: alle Objekte, ausgewählte Objekttypen oder ausgewählte Objekte (Letzteres nicht bei **Erstellt**).

[![Der Objektereignis-Auslöser mit Ereignistyp und Objektumfang](../../../img/screenshots/flows/trigger-object.png)](../../../img/screenshots/flows/trigger-object.png)
**Objektereignis-Auslöser:** der Ereignistyp und der betroffene Objektumfang.

## Kategorieereignis: auf Änderungen einer Kategorie reagieren

**Szenario:** Wenn ein Eintrag in der Kategorie **IP-Netzwerk** erstellt oder aktualisiert wird, soll ein Folgeschritt
laufen.

- Wählen Sie den Auslöser **Kategorieereignis** und die Ereignisse (erstellt, aktualisiert, gelöscht) unter **Ausführen, wenn ein Kategorieeintrag…**.
- Begrenzen Sie **Kategorien** (leer bedeutet jede Kategorie); ergänzen Sie danach einzelne **Attribute** als Bedingung (bei erstellt und aktualisiert).

[![Der Kategorieereignis-Auslöser mit Ereignissen und Kategorie- oder Attributumfang](../../../img/screenshots/flows/trigger-category.png)](../../../img/screenshots/flows/trigger-category.png)
**Kategorieereignis-Auslöser:** Ereignisse und der Kategorie- oder Attributumfang.

!!! warning
    Vermeiden Sie Endlosschleifen. Ein Ereignis-Flow, der Objekte anlegt oder ändert, erzeugt neue
    Ereignisse. Das Add-on ignoriert die soeben selbst verursachte Änderung, dennoch sollten Sie
    Ereignis-Flows mit Bedingungen eingrenzen.

## Weiterführende Themen

- [Anwendungsfälle für Bedingungen](conditions.md)
- [Anwendungsfälle für Aktionen](actions.md)
- [Durchgängiges Beispiel](end-to-end.md)
