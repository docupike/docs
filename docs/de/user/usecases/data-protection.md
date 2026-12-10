---
title: Anwendungsfall Datenschutz
description: Anwendungsfall für Datenschutz erstellen / Anwendungsfall für die Datenschutz-Grundverordnung
icon: :bootstrap-data-protection:
lang: de
---

# :bootstrap-data-protection: Anwendungsfall Datenschutz

<!-- REVIEW (`cpm358`, 2026-12-10): Nicht auf i-doit up 4.0 geprüft: Das Datenschutz-Add-on ist auf der 4.0-Doku-Instanz nicht installiert (GET /api/v2/addon listet nur das DMS-Add-on). Korrigiert wurden nur der Menüname (Inventory statt „Bestandsaufnahme“) und Tippfehler. Die Begriffe wurden mit dem Add-on-Quellcode der Version 1.1.0 verglichen (Menü „Data protection“ im Menü Inventory, Collection „Data protection“, Klassen und Kategorien wie Processing activities, Implemented measures (TOMs), Information security domain, Measure (TOM), Threat, External data processor, Button „Export PDF“). Diese deutsche Seite verwendet übersetzte Bezeichnungen, die Oberfläche des Add-ons ist englisch; ob das Add-on unverändert auf 4.0 läuft und wie die Vorschau-Schaltfläche heißt, bitte mit der aktuellen Add-on-Version bestätigen. -->

!!! note "Alt"
    Datenschutz (Data protection) ist ein Alt-Add-on.
    Es ist nur sichtbar, wenn die Instanz mit eingeschalteter Variable `DOCU_LEGACY_ADDONS_ENABLED` betrieben wird (Standard: aus).

Das Add-on **Datenschutz** (in der Oberfläche **Data protection**) finden Sie in der Navigation unter **Inventar**.

Die Klassen des Add-ons finden Sie unter "Finder → Datenschutz". Dies ist eine Kollektion, die alle Klassen enthält, die für eine DSGVO-konforme Dokumentation erforderlich sind.

Das Add-on **Datenschutz** bietet zwei wichtige Bereiche: die **Verarbeitungsaktivitäten** (Datenverarbeitung von Informationen) und die **Implementierten Maßnahmen** (implementierte Maßnahmen TOMS).

Beginnen wir mit der Übersicht über das Add-on. Im Wesentlichen unterscheiden wir zwischen zwei Organisationseinheiten, die zur Durchführung der DSGVO-Dokumentation verwendet werden können. Die eine ist die **Organisation** und die andere die **Informationssicherheitsdomäne**. **Organisation** sind in der Regel das gesamte Unternehmen oder mehrere Unternehmen, für die Sie die Informationssicherheit dokumentieren möchten, während **Informationssicherheitsdomänen** Untereinheiten sind, z. B. wenn Sie unterschiedliche Anforderungen an die Informationssicherheit haben, die in verschiedene Abteilungen wie "Verwaltung" und "Produktion" unterteilt sind, möchten Sie hier unterschiedliche Dokumentationen erstellen.

## Verarbeitungsaktivitäten

In diesem Abschnitt sollen alle notwendigen Informationen zu allen Verarbeitungsaktivitäten dokumentiert werden. Hier erstellen wir ein Objekt der Klasse **Prozess** und füllen die Kategorien **Verarbeitete Daten**, **Verarbeitungszweck und -verwaltung** und gegebenenfalls die **Externe Verarbeiter** aus.

In diesem Abschnitt möchten wir folgende Fragen beantworten:

- Warum benötigen wir diesen Prozess?
- Welche Daten sind enthalten?
- Wessen Daten haben wir verwendet?
- Wer hat Zugriff auf diese Daten?
- Wurde eine Datenverarbeitungsvereinbarung unterzeichnet?

Zunächst müssen wir einen neuen Eintrag für **Verarbeitungsaktivitäten** erstellen. In der geöffneten Maske müssen wir ein Objekt der Klasse **Prozess** mit dem Namen "Newsletter" erstellen. Nach der Erstellung verknüpfen Sie das Objekt und schließen Sie die Erstellung des Eintrags ab. Dieses Objekt ist nun mit der **Verarbeitungsaktivität** verknüpft. Im nächsten Schritt öffnen Sie die **Aktionen** über die Schaltfläche vor "Newsletter", wo Sie **Details zu** dem dokumentierten Objekt sehen können. **Verarbeitete Daten** legen fest, welche Informationen verarbeitet werden. **Verarbeitungszweck** und Verwaltungsdokumente dokumentieren, warum diese Daten erhoben werden. **Externe Verarbeiter** dokumentieren die Übermittlung von Daten an externe Parteien.

### Kategorie Verarbeitete Daten

In der Kategorie **Verarbeitete Daten** wird ein neuer Eintrag angelegt. Dort geben wir an, was verarbeitet wird, zum Beispiel `E-Mails versenden`. Anschließend tragen wir unter **Datenkategorien** ein, welche Art von Daten verarbeitet wird, zum Beispiel `E-Mail-Adressen`, außerdem `Vorname` und `Nachname`.
Das sind Beispiele für **Datenkategorien**; hier kann auch ein Oberbegriff stehen, zum Beispiel `Allgemeine Daten`.
Damit ist festgelegt, was verarbeitet wird. Unter **Betroffene Personen** geben wir nun an, wessen Daten verarbeitet werden, zum Beispiel die von `Kunden`.

Als Nächstes dokumentieren wir unter **Organisation** oder **Informationssicherheitsbereich**, wer diese Daten einsehen kann, zum Beispiel eine Personengruppe namens `Team Marketing`.
Dann legen wir die **Rechtsgrundlage** fest, auf der die Daten verarbeitet werden; es muss begründet werden, warum personenbezogene Daten verarbeitet werden.
Es gibt vordefinierte Rechtsgrundlagen. In diesem Beispiel haben wir einen Vertrag, der den Versand von E-Mails erlaubt, und zusätzlich eine Einwilligung über die Website.
Weitere Angaben lassen sich unter **Beschreibung der Rechtsgrundlage** hinterlegen.

Danach fragt **Werden die Daten direkt bei der betroffenen Person erhoben?**, woher die Daten stammen, zum Beispiel von einem `Partner`, oder ob wir sie selbst erhoben haben. In unserem Fall haben wir die Daten direkt vom Kunden erhalten.
Wurden die Daten nicht bei der betroffenen Person erhoben, muss unter **Datenherkunft** erklärt werden, woher sie stammen.
Der letzte Punkt, **Übermittlung an Drittländer oder internationale Organisationen**, betrifft die Frage, ob die Daten in Länder außerhalb der EU oder an externe Stellen übermittelt werden; wohin sie übermittelt werden, wird hier dokumentiert.

<!-- REVIEW (`cpm358`, 2026-12-10): Absatz aus dem Englischen übersetzt (fehlte in der DE-Fassung seit 3.3.0). Die deutschen Feldnamen des GDPR-Add-ons sind nicht belegt: Das Add-on ist auf der Doku-Instanz nicht installiert, und die deutschen Texte stehen nicht im up-Quelltext. -->

### Verarbeitungszweck und Verwaltungskategorie

Der Grund wird in der Kategorie **Verarbeitungszweck und Verwaltung** dokumentiert, zum Beispiel **Ich möchte meinen Kunden regelmäßig einen Newsletter zusenden**.

Unter **Löschstrategie** wird dokumentiert, ob die verarbeiteten Daten auch gelöscht werden. Zum Beispiel **Wenn ein Kunde kündigt, wird die E-Mail-Adresse nach 2 Jahren gelöscht**.

Es ist wichtig zu dokumentieren, wann Daten gelöscht werden, wenn sie nicht mehr verwendet werden.

Unter "Schutzbedürfnis Vertraulichkeit" wird dokumentiert, wie wichtig es ist, dass die Daten vertraulich behandelt werden. Wir würden E-Mail-Adressen als "Normal" deklarieren, da E-Mail-Adressen beispielsweise keine besonders sensiblen Daten sind.

Unter "Schutzbedürfnis Verfügbarkeit" dokumentieren wir, wie wichtig die Verfügbarkeit der Daten ist. Für E-Mail-Adressen würden wir "Normal" deklarieren, da die Adressen nur für den Versand des Newsletters wichtig sind.

**Schutzbedürfnis Integrität** dokumentiert, wie wichtig die Richtigkeit der Daten ist. Auch für E-Mail-Adressen würden wir "Normal" angeben, da die E-Mail bei falschen Daten nicht zugestellt werden kann.

### Kategorie "Externe Prozessoren"

Ein **Externer Prozessor** kann eine **Organisation** sein, es gibt auch eine zusätzliche Klasse für den Link. Wir erstellen einen **Externen Datenprozessor**, zum Beispiel einen Dienst, der den Newsletter für uns versendet. Wir nennen diesen Dienst beispielsweise **Ext Pro** und es handelt sich um einen SaaS-Dienst, der die E-Mails versendet und Kampagnen verwaltet. In dem nun erstellten Objekt wird in der Kategorie unter **Datenverarbeitungsvereinbarung** eine Datenverarbeitungsvereinbarung ausgewählt und verknüpft.

## Implementierte Maßnahmen (TOMs)

In diesem Abschnitt sollen alle notwendigen Informationen zu den implementierten Maßnahmen dokumentiert werden. Hier erstellen wir Objekte der Klasse **Bedrohung** und **Maßnahme (TOM)** und füllen die Kategorie **Sicherheitsmaßnahme** aus.

In diesem Abschnitt möchten wir folgende Fragen beantworten:

- Welche Bedrohungen gibt es?
- Welche Maßnahmen möchten wir implementieren?
- Wie hoch ist die Wahrscheinlichkeit des Auftretens?

Zunächst müssen wir einen neuen Eintrag für **Implementierte Maßnahmen (TOMs)** erstellen. In der geöffneten Maske müssen wir ein neues Objekt der Klasse **Maßnahme** mit dem Namen "Gebäudeversicherung" erstellen. Wir tun dies, weil wir Risiken verwalten möchten. Wir bewerten, welche Risiken/Bedrohungen wir haben, z. B. "Feuer", und welche Maßnahmen wir dagegen ergreifen, z. B. eine "Gebäudeversicherung". Beim Erstellen des Eintrags "Implementierte Maßnahmen (TOMs)" können wir auch das "Implementierungsdatum" angeben, z. B. wann wir die "Gebäudeversicherung" abgeschlossen haben. Außerdem geben wir den "Implementierungsstatus" ein, z. B. "Implementiert".

Darüber hinaus kann unter **"Implementierung durch"** eine verantwortliche Person dokumentiert werden. Wenn die Person noch nicht dokumentiert ist, können Sie ein neues Objekt der Klasse **"Person"** erstellen.

In den Aktionsdetails können wir zu allen Kategorien springen und die erforderlichen Daten dokumentieren.

### Risikomanagement

Die Kategorie **Risikomanagement** befindet sich in der Objektklasse **Informationssicherheit** oder **Organisation**. Hier erstellen und ordnen wir Objekte der Klasse **Bedrohung** zu, wie z. B. "Feuer". "Feuer" ist eine **Bedrohung**, die wir

über die **Maßnahmen zur Gewährleistung eines angemessenen Schutzes (Artikel 32 EU-DSGVO)** der "Gebäudeversicherung" zuordnen. Das Risiko wird hier mit "Normal", "Hoch" und "Sehr hoch" bewertet. "Sehr hoch" ist in unserer Region kein so großes Risiko, daher würde ich es als "Normal" einstufen. In den **Sicherheitszielen** definiere ich, was betroffen ist, wenn mein Gebäude abbrennt, das ist sicherlich die "Verfügbarkeit", die Vertraulichkeit ist nicht betroffen, die Integrität der Daten ist nicht betroffen, Unverknüpfbarkeit, Eingriffsfreiheit und Transparenz sind in diesem Fall ebenfalls nicht betroffen, es geht eigentlich nur um die "Verfügbarkeit".

### Sicherheitsmaßnahme

Die Kategorie **Sicherheitsmaßnahme** befindet sich in der Klasse **Maßnahme (TOM)**. Hier können wir das Attribut **Kategorie** dokumentieren, das für "Gebäudeversicherung" "Versicherung" wäre. Außerdem können wir **Implementierungsdetails** und **Gründe** für diese **Maßnahme (TOM)** angeben. Hier können Sie weitere **Implementierungsdetails** dazu angeben, wie die Maßnahme durchgeführt werden soll. Mit wem Sie das Gebäude versichert haben, welche Vorgaben Sie für Ihre individuellen Maßnahmen am Standort haben und auch den Grund, warum Sie die Maßnahme durchführen.

### Status der Maßnahmenumsetzung

Die Kategorie "Status der Maßnahmenumsetzung" befindet sich in der Objektklasse "Informationssicherheitsdomäne" oder "Organisation" und kann mehrere Einträge enthalten. Hier dokumentieren Sie Informationen zum Status der Umsetzung der Maßnahme.

Zum Beispiel, wie der aktuelle Status der Umsetzung ist, wann die Maßnahme umgesetzt wurde oder wird und von wem.

### Überprüfung der Maßnahme

Die Kategorie **Überprüfung der Maßnahme** befindet sich in der Objektklasse **Informationssicherheit** oder **Organisation** und kann mehrere Einträge haben. Hier dokumentieren Sie Informationen darüber, wann die Umsetzung überprüft wurde.

Wir tragen das **Überprüfungsdatum**, den Namen der Person, die die Überprüfung durchgeführt hat, und das Ergebnis der Überprüfung ein.

## Exportieren oder Vorschau des Datenschutzprotokolls

Sie öffnen das Add-on über das Menü **Inventar → Data protection** und klicken auf die Schaltfläche "PDF exportieren" oder "Vorschau".

Die Schaltfläche "Vorschau" öffnet die PDF-Vorschau in i-doit up und die Schaltfläche "PDF exportieren" lädt die PDF-Datei herunter.
