---
title: Anwendungsfälle für Aktionen
description: Beispiel-Anwendungsfälle für jede Flows-Aktion, mit Screenshots
lang: de
render_macros: false
---

# Anwendungsfälle für Aktionen

Eine Aktion kann ein Objekt erstellen, aktualisieren oder einstufen, eine E-Mail senden oder eine externe API
aufrufen. Mehrere Aktionen laufen der Reihe nach. Die vollständige Referenz finden Sie unter
[Auslöser, Bedingungen und Aktionen](../reference.md).

## Objekt erstellen: ein Notebook mit sprechendem Namen

**Szenario:** Der Button-Flow erstellt ein Notebook des Objekttyps **Client**, dessen Titel einen Zähler und das Auslöser-Objekt
enthält.

- Wählen Sie die Aktion **Objekt erstellen** und den **Objekttyp** aus der durchsuchbaren Liste, hier **Client**.
- Setzen Sie den **Objekttitel** mit Platzhaltern, zum Beispiel `Notebook {{counter}} für {{object-name}}`.
- Setzen Sie Felder über **Attribute hinzufügen** (der Attribut-Picker gruppiert sie nach Kategorie).

[![Die Aktion Objekt erstellen mit Objekttyp, Titel und Attributen](../../../img/screenshots/flows/action-create.png)](../../../img/screenshots/flows/action-create.png)
**Objekt erstellen:** Objekttyp, ein Titel mit Platzhaltern und die Attributauswahl.

## Objekt aktualisieren: ein Prüfdatum stempeln

**Szenario:** Bei einer Kategorie-Änderung soll ein Datum „zuletzt geprüft“ gesetzt werden.

- Wählen Sie die Aktion **Objekt aktualisieren**. Wählen Sie unter **Aktion anwenden auf** entweder **Im Auslöser referenziertes Objekt** (Standard) oder **Ausgewählte Objekte**.
- Wählen Sie Attribute über den Picker; bei Datumsfeldern setzen Sie **Datum der Ausführung verwenden**. Eine Mehrwert-Kategorie erhält pro Lauf einen neuen Eintrag.

[![Die Aktion Objekt aktualisieren mit Ziel und Attributen](../../../img/screenshots/flows/action-update.png)](../../../img/screenshots/flows/action-update.png)
**Objekt aktualisieren:** das Ziel (Auslöser-Objekt oder ausgewählte Objekte) und dessen Attribute.

## Objekt einstufen: ein ausgemustertes Gerät archivieren

**Szenario:** Ein Button setzt ein ausgemustertes Gerät auf den Lebenszyklus-Status „Archiviert“.

- Wählen Sie die Aktion **Objekt einstufen** und das Ziel (Auslöser-Objekt oder ausgewählte Objekte).
- Setzen Sie **Status setzen auf**: **Normal**, **Archiviert** oder **Gelöscht**.

[![Die Aktion Objekt einstufen mit dem Lebenszyklus-Status](../../../img/screenshots/flows/action-rank.png)](../../../img/screenshots/flows/action-rank.png)
**Objekt einstufen:** der Lebenszyklus-Status (Normal, Archiviert oder Gelöscht).

## E-Mail senden: den Service-Desk benachrichtigen

**Szenario:** Ein zeitbasierter Flow sendet eine formatierte Erinnerung.

- Wählen Sie die Aktion **E-Mail senden** und setzen Sie **Empfänger (kommagetrennt)** und einen **Betreff** (beides Pflichtfelder).
- Schreiben Sie den **Inhalt** im Markdown-Editor, links die Eingabe, rechts die Vorschau. Betreff und Inhalt akzeptieren Platzhalter.

[![Die Aktion E-Mail senden mit Markdown-Editor und Vorschau](../../../img/screenshots/flows/action-email.png)](../../../img/screenshots/flows/action-email.png)
**E-Mail senden:** Empfänger, Betreff und ein Markdown-Editor mit Vorschau.

!!! note
    Der SMTP-Versand wird serverseitig konfiguriert (`SMTP_URL` und `MAIL_FROM`); es gibt keine Einstellung
    je Instanz.

## API aufrufen: ein externes System per Webhook informieren

**Szenario:** Ein neu angelegtes Objekt wird per HTTP-POST an ein anderes System gemeldet.

- Wählen Sie die Aktion **API aufrufen** und setzen Sie die **Methode** (GET, POST, PUT, PATCH, DELETE) und die **URL**.
- Füllen Sie **Inhalt (optional)** mit Platzhaltern, zum Beispiel `{"neu":"{{object-name}}","id":"{{object-id}}"}`. Ausgehende Aufrufe lassen sich über einen Proxy leiten.

[![Die Aktion API aufrufen mit Methode, URL und Body](../../../img/screenshots/flows/action-callapi.png)](../../../img/screenshots/flows/action-callapi.png)
**API aufrufen:** die Methode, die URL und ein optionaler Body mit Platzhaltern.

## Weiterführende Themen

- [Anwendungsfälle für Auslöser](triggers.md)
- [Durchgängiges Beispiel](end-to-end.md)
