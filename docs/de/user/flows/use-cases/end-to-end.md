---
title: Durchgängiges Beispiel
description: Ein vollständiges Flows-Beispiel von der Anlage über einen Testlauf bis zur Aktivierung
lang: de
render_macros: false
---

# Durchgängiges Beispiel

<!-- REVIEW (`cpm358`, 2026-12-10): Auf der Doku-Instanz mit dem Beispiel-Flow „Stadtwerke Musterstadt – Wartungshinweis Server“ durchgespielt (10.12.2026): Schritte 1 bis 6 und beide Bilder. Nicht geprüft: die scharfe Ausführung in Schritt 6, weil der Flow-Benutzer „Flows“ auf der Instanz keine Rechte auf Objekte hat. -->

Dieses Kapitel führt einen vollständigen Flow von der Anlage über einen Testlauf bis zur Aktivierung durch.

**Szenario:** Die IT der Stadtwerke Musterstadt kündigt Wartungsfenster für ihre Server an.
Ein Button **Wartungshinweis setzen** am Server SRV-RZ01-U01 schreibt einen Wartungshinweis in die Beschreibung des Servers.
Der Flow handelt nur, solange der Server in Betrieb ist, und fragt vor der Ausführung nach.

## Schritt 1: Flow anlegen

1. Klicken Sie in der Übersicht auf **Flow hinzufügen**.
2. Geben Sie als **Name** „Stadtwerke Musterstadt – Wartungshinweis Server“ und eine **Beschreibung** ein.
3. Geben Sie unter **Flow-Gruppen** „Rechenzentrum“ ein und wählen Sie **„Rechenzentrum“ erstellen**.

## Schritt 2: Auslöser konfigurieren

1. Klicken Sie auf **Auslöser hinzufügen** und wählen Sie **Button**.
2. Geben Sie als **Button-Name** „Wartungshinweis setzen“ ein.
3. Legen Sie unter **Button-Gruppen** die Gruppe „Wartung“ an.
4. Wählen Sie unter **Button hinzufügen zu** die Option **Nur ausgewählte Objekte** und wählen Sie unter **Objekte** SRV-RZ01-U01 aus.
5. Schalten Sie **Bestätigung anzeigen, wenn der Button geklickt wird** ein und klicken Sie auf **Speichern**.

## Schritt 3: Bedingung konfigurieren

1. Klicken Sie auf **Bedingung hinzufügen** und wählen Sie **Objektbasiert**.
2. Wählen Sie in der Filterzeile das Attribut **Lebenszyklusphase (Allgemein)**, behalten Sie den Operator **in list** und wählen Sie den Wert **In Betrieb**.
3. Klicken Sie auf **Speichern**.

Der Flow läuft jetzt nur, solange die Lebenszyklusphase des Objekts **In Betrieb** ist.

## Schritt 4: Aktion konfigurieren

1. Klicken Sie auf **Aktion hinzufügen** und wählen Sie **Objekt aktualisieren**.
2. Lassen Sie **Aktion anwenden auf** auf **Im Auslöser referenziertes Objekt**.
3. Klicken Sie auf **Attribute hinzufügen**, wählen Sie **Allgemein** → **Beschreibung** und klicken Sie auf **Speichern**.
4. Geben Sie den Text für **Beschreibung** ein, zum Beispiel „Wartungshinweis: Nächstes Wartungsfenster Samstag, 22:00 bis 02:00 Uhr.“, und klicken Sie auf **Speichern**.

Die Flow-Ansicht zeigt die Kette **Auslöser → Bedingungen → Aktion → Ende**.
Ein Klick auf den Kopf einer Karte zeigt ihre Details.

## Schritt 5: speichern und testen

1. Klicken Sie oben auf **Speichern**.
    Der Dialog **Flow gespeichert — wie möchten Sie fortfahren?** öffnet sich.
2. Klicken Sie auf **Testen** und bestätigen Sie **Flow in den Testmodus versetzen?** mit **Ja, in den Testmodus wechseln**.
3. Öffnen Sie SRV-RZ01-U01.
    Im Widget **Flows** erscheint der Button **Wartungshinweis setzen** unter der Überschrift **Test-Flows**.
4. Klicken Sie auf den Button und bestätigen Sie den Dialog **Bestätigen** mit **OK**.
    Eine Meldung unten links zeigt, was der Flow tun würde: Das Objekt SRV-RZ01-U01 würde aktualisiert.
    Die Beschreibung des Servers ändert sich nicht.
5. Wählen Sie im Flow den Reiter **Logs**.
    Die Ausführung erscheint mit dem Status **Erfolgreich** und dem Auslöser „Schaltfläche "Wartungshinweis setzen"“, gekennzeichnet als Testlauf.
    **Logeintrag öffnen** (→) zeigt, wer die Ausführung ausgelöst hat und an welchem Objekt.

[![Der Reiter Logs des Flows, gefiltert auf den Status Erfolgreich, mit dem geöffneten Logeintrag des Testlaufs rechts](../../../img/screenshots/flows/end-to-end-logs.png)](../../../img/screenshots/flows/end-to-end-logs.png)
**Protokollierter Testlauf:** die im Testmodus per Button ausgelöste Ausführung mit auslösendem Benutzer und Auslöser-Objekt.

## Schritt 6: aktivieren

1. Klicken Sie in der Flow-Ansicht auf **Aktivieren** und bestätigen Sie **Flow aktivieren?** mit **Ja, aktivieren**.
    Der Status wechselt auf **Aktiv**.
2. An SRV-RZ01-U01 steht der Button jetzt im oberen Teil des Widgets **Flows**.
    Ein Klick, bestätigt mit **OK**, schreibt den Wartungshinweis in die Beschreibung des Servers.

[![Der aktivierte Flow im Reiter Konfiguration mit den aufgeklappten Karten des Button-Auslösers, der Objektbedingung und der Aktion Objekt aktualisieren](../../../img/screenshots/flows/end-to-end-flow.png)](../../../img/screenshots/flows/end-to-end-flow.png)
**Aktivierter Flow:** der Flow mit Button-Auslöser, objektbasierter Bedingung und der Aktion Objekt aktualisieren.

!!! note
    Aktionen, die die CMDB verändern (Objekt erstellen, aktualisieren oder einstufen), laufen als Flow Operator, standardmäßig als Flow-Benutzer „Flows“.
    Damit sie greifen, braucht dieser Benutzer Rechte auf die Objekte, siehe [Rechte und Flow-Benutzer](../../../admin/flows/rights.md).
    Ohne diese Rechte endet die Ausführung mit dem Status **Fehler**.

## Weiterführende Themen

- [Flows-Überblick](../../flows.md)
- [Flows erstellen und bearbeiten](../create.md)
- [Anwendungsfälle für Aktionen](actions.md)
