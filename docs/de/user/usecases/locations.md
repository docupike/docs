---
title: Standortdokumentation
description: Wie Sie einen Standortbaum vom Land bis zum Schrank aufbauen und Objekte darin platzieren
lang: de
---

# Standorte

Der Standort von Hardware und anderen Komponenten ist ein wesentlicher Teil jeder IT-Dokumentation.
In i-doit up bauen Sie aus Objekten wie Land, Stadt, Gebäude, Etagen und Räumen einen Standortbaum auf und platzieren alle anderen Objekte darin.
Dieser Anwendungsfall zeigt, wie Sie einen solchen Baum einrichten und das Ergebnis in der Ansicht **Standorte** prüfen.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von `4.0.0-rc.5` (Klassenformular `app/js/src/modules/CmdbConfiguration/containers/LocationClass.js`, Übersetzungen `modules.settings.cmdb-configuration.classifications.is-location`, `categories.LOCATION.*`) und geprüft auf der Doku-Instanz mit ihren Musterdaten (Hauptverwaltung Hamburg). Die Screenshots entstanden rein lesend: Es wurde kein Objekt angelegt oder verschoben und keine Klasseneinstellung geändert. -->

Die Ansicht Locations selbst (Baum, Tabelle, **Umziehen**, Drag & Drop) ist ausführlich unter [Standorte](../basics/locations.md) beschrieben.

## Standortklassen

Nur Objekte einer **Standortklasse** können andere Objekte enthalten.
Die Standardinstallation von i-doit up bringt diese Standortklassen mit:

| Klasse | Typische Verwendung |
|---|---|
| **Land** | Oberste Ebene, zum Beispiel _Deutschland_ |
| **Stadt** | Stadt oder Bezirk, zum Beispiel _Hamburg-Mitte_ |
| **Gebäude** | Gebäude oder Liegenschaft, zum Beispiel _Hauptverwaltung Hamburg_ |
| **Etage** | Etage eines Gebäudes, zum Beispiel _HQ - EG_ |
| **Fläche** | Teil einer Etage oder eines Geländes |
| **Raum** | Büro, Serverraum, Lager |
| **Rack** (Schrank) | Schrank im Serverraum |
| **Standort** (Klasse _Position_) | Position innerhalb eines Raums oder Schranks |
| **Blade-Chassis** | Nimmt Blade-Server auf |
| **Rack-Montage** | Einbaueinheit in einem Schrank |

Alle anderen Klassen, zum Beispiel **Client**, **Drucker**, **Server** oder **Arbeitsplatz**, können in einem Standort _platziert_ werden, aber selbst keine Objekte enthalten.

### Eine andere Klasse als Standort verwenden

Sie können jede Klasse zur Standortklasse machen, zum Beispiel wenn Sie Geräte an einem **Arbeitsplatz** oder in einem **Vehicle** (Fahrzeug) platzieren möchten.

1. Öffnen Sie **Einstellungen > CMDB-Konfiguration > Klassen** (Avatar-Menü oben rechts > **Einstellungen**).
2. Wählen Sie die Klasse in der Liste.
3. Klicken Sie im Reiter **Details** auf den Wert unter **Standortklasse**.
4. Wählen Sie **Wird als Standort verwendet** und bestätigen Sie mit dem Häkchen.

Um das rückgängig zu machen, wählen Sie im selben Feld **Deaktivieren**.

![Die Klasse Room unter Settings > CMDB Configuration > Classes. Der Reiter Details zeigt das Feld Location Class mit dem Wert „Is used as location“, darunter Collections, die Tabellenspalten und die Liste der enthaltenen Kategorien.](../../img/screenshots/user/usecases/locations/location-class-setting.png)

!!! note "Standortklasse und Kategorie Location"
    Die Einstellung **Standortklasse** entscheidet, ob Objekte der Klasse als Standort ausgewählt werden können.
    Ob ein Objekt der Klasse selbst irgendwo platziert werden kann, hängt von der Kategorie **Standort** ab: Die Klasse braucht diese Kategorie (siehe **Enthält Kategorien** in derselben Ansicht).

## Die Kategorie Location

Jedes Objekt, das im Standortbaum erscheinen soll, braucht die Kategorie **Standort**.

| Feld | Beschreibung |
|---|---|
| **Standort** | Der übergeordnete Standort. Nur Objekte einer Standortklasse sind auswählbar. Das Symbol neben dem Feld öffnet das übergeordnete Objekt. |
| **Breitengrad** | Geografische Breite, zum Beispiel `53.5511`. |
| **Längengrad** | Geografische Länge, zum Beispiel `9.9937`. |

![Die Kategorie Location des Clients PC-GF-001. Das Feld Location zeigt „Büro GF 01“ mit einem Symbol zum Öffnen des Raums, darunter die leeren Felder Latitude und Longitude.](../../img/screenshots/user/usecases/locations/location-category.png)

Standortobjekte zeigen zusätzlich die Kategorie **Standort (verknüpfte Objekte)**: Sie listet alle Objekte, die direkt in diesem Standort platziert sind.

## Einen Standortbaum aufbauen

Das Beispiel baut den Baum der Musterdaten auf:

    Deutschland (Country) → Hamburg-Mitte (City) → Hauptverwaltung Hamburg (Building) → HQ - EG (Floor) → Büro GF 01 (Room) → PC-GF-001 (Client)

**Voraussetzungen:** Sie brauchen die Berechtigung, Objekte in den verwendeten Klassen anzulegen und die Kategorie **Standort** zu bearbeiten, siehe [Rechtezuweisung](rights-assignment.md).

1. Legen Sie das oberste Objekt an, zum Beispiel das Land: Öffnen Sie **Inventar > Finder**, wählen Sie die Klasse **Land**, klicken Sie auf **Neues Objekt**, geben Sie den Namen ein und speichern Sie.
2. Legen Sie die nächste Ebene an, zum Beispiel die Stadt _Hamburg-Mitte_ in der Klasse **Stadt**.
3. Öffnen Sie das neue Objekt, wählen Sie die Kategorie **Standort** und wählen Sie im Feld **Standort** das übergeordnete Objekt (hier _Deutschland_).
4. Wiederholen Sie die Schritte 2 und 3 für jede Ebene bis zu den Räumen.
5. Platzieren Sie die Geräte: Öffnen Sie ein Gerät, zum Beispiel den Client _PC-GF-001_, wählen Sie die Kategorie **Standort** und wählen Sie den Raum.

!!! tip "Schnellere Wege"
    - **Vorhandene Objekte einem Standort hinzufügen:** Wählen Sie unter **Inventar > Standorte** den Standort, klicken Sie auf **Objekt hinzufügen**, haken Sie die Objekte an und klicken Sie auf **Umziehen**.
    - **Viele Objekte auf einmal platzieren:** Markieren Sie im Finder mehrere Objekte und setzen Sie über **Bearbeiten** die Kategorie **Standort** für alle, siehe [Massenaktionen](../finder/bulk-actions.md).
    - **Objekte umziehen:** Verwenden Sie unter **Inventar > Standorte** den Button **Umziehen** oder Drag & Drop, siehe [Standorte](../basics/locations.md).
    - **Einen ganzen Baum importieren:** Importieren Sie die Objekte mit einer Spalte für den Standort, siehe [Daten importieren](import-data.md).

## Das Ergebnis prüfen

Öffnen Sie **Inventar > Standorte**.
Der Baum beginnt mit **Wurzelstandort**; darunter stehen alle Objekte ohne übergeordneten Standort.
Klappen Sie die Ebenen über die Pfeile auf und wählen Sie einen Standort, um seine Objekte aufzulisten.

![Die Ansicht Locations mit dem gewählten Gebäude Hauptverwaltung Hamburg. Der Baum links zeigt Root location mit BC-RZS-01, Deutschland, Hamburg-Mitte und RM-RZS-01-U01; Hamburg-Mitte ist bis Hauptverwaltung Hamburg und seinen Etagen aufgeklappt. Rechts listet die Tabelle die Objekte, die im Gebäude platziert sind.](../../img/screenshots/user/usecases/locations/location-tree.png)

!!! info "Objekte ohne Standort"
    Objekte ohne übergeordneten Standort erscheinen direkt unter **Wurzelstandort**.
    In den Musterdaten sind das zum Beispiel das Blade-Chassis _BC-RZS-01_ und der Rack mount _RM-RZS-01-U01_: Sie müssen noch einem Schrank oder Raum zugeordnet werden.

## Tipps und Grenzen

- Ein Objekt kann nur **einen** übergeordneten Standort haben. Für andere Beziehungen (zum Beispiel „wird genutzt von“) verwenden Sie die Kategorie **Kontakte** oder Beziehungen.
- Halten Sie die Ebenen einheitlich, zum Beispiel immer Building → Floor → Room, damit Baum, Reports und Berechtigungen überall gleich funktionieren.
- Berechtigungen lassen sich auf einen Standort und seine Unterstandorte beschränken (Scope **Objekte am Standort (und Unterstandorte)**), siehe [Rechtezuweisung](rights-assignment.md#fall-2-externe-dienstleister-sehen-einen-standort).
- Hinterlegen Sie **Breitengrad** und **Längengrad** auf Gebäudeebene; Räume und Geräte findet man über den Baum.

## Weiterführende Informationen

- [Ansicht Standorte](../basics/locations.md)
- [Arbeitsplatzdokumentation](workplace-documentation.md)
- [Daten importieren](import-data.md)
