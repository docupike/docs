---
title: Anwendungsfall Datenschutz
description: Anwendungsfall für Datenschutz erstellen / Anwendungsfall für die Datenschutz-Grundverordnung
icon: :bootstrap-data-protection:
lang: de
---

# :bootstrap-data-protection: Anwendungsfall Datenschutz

<!-- REVIEW (`cpm358`, 2026-12-10): gegen den Code von addon-gdpr v1.2.0-rc.0 geprüft (Manifest `public/addon.json`, `frontend/src/pages/*`): Menü, Kollektion, Klassen, Kategorien, Attribute und Buttons. Bilder folgen, wenn das Add-on auf der Doku-Instanz installiert ist. -->

Dieser Anwendungsfall führt mit zwei Beispielen durch das Add-on [Data Protection](../gdpr.md): einem Newsletter als Verarbeitungstätigkeit und einer Gebäudeversicherung als Maßnahme.
Das Add-on bringt keine deutschen Texte mit; Klassen, Kategorien, Attribute und Buttons heißen auch in der deutschen Oberfläche englisch und stehen hier deshalb englisch.

Das Add-on finden Sie im Hauptmenü unter **Inventar > Data protection**.
Die Klassen des Add-ons finden Sie im [Finder](../finder/finder.md) in der Kollektion **Data protection**, die alle Klassen für eine DSGVO-konforme Dokumentation enthält.

Das Add-on bietet zwei wichtige Bereiche: die **Processing activities** (Verarbeitungstätigkeiten mit personenbezogenen Daten) und die **Implemented measures (TOMs)** (technische und organisatorische Maßnahmen).

Beginnen wir mit der Übersicht über das Add-on. Im Wesentlichen unterscheiden wir zwei Organisationseinheiten, für die die DSGVO-Dokumentation geführt werden kann: die **Organisation** und die **Information security domain** (Informationssicherheitsdomäne). Eine **Organisation** ist in der Regel das gesamte Unternehmen oder mehrere Unternehmen, für die Sie die Informationssicherheit dokumentieren möchten. **Information security domains** sind Untereinheiten, zum Beispiel wenn Abteilungen wie `Verwaltung` und `Produktion` unterschiedliche Anforderungen an die Informationssicherheit haben und Sie sie getrennt dokumentieren möchten.
Klicken Sie in der Liste **Controllers** links auf **Add**, um eine Organisation oder eine Information security domain anzulegen, und wählen Sie sie aus.

## Verarbeitungstätigkeiten

In diesem Abschnitt dokumentieren wir alle notwendigen Informationen zu allen Verarbeitungstätigkeiten. Dazu legen wir ein Objekt der Klasse **Process** an und füllen die Kategorien **Processed data**, **Processing purpose and management** und bei Bedarf **External processors** aus.
In diesem Abschnitt möchten wir folgende Fragen beantworten:

- Warum benötigen wir diesen Prozess?
- Welche Daten sind enthalten?
- Wessen Daten verwenden wir?
- Wer hat Zugriff auf diese Daten?
- Wurde ein Auftragsverarbeitungsvertrag geschlossen?

Zuerst legen wir mit **Add** einen neuen Eintrag unter **Processing activities** an. Im geöffneten Dialog erstellen wir ein Objekt der Klasse **Process** mit dem Namen `Newsletter`, wählen es aus und speichern den Eintrag. Das Objekt ist nun als Verarbeitungstätigkeit der Organisation verknüpft. Im nächsten Schritt klicken wir auf das Info-Symbol in der Zeile von `Newsletter`; es öffnet **Details of Newsletter**. **Processed data** legt fest, welche Informationen verarbeitet werden. **Processing purpose and management** dokumentiert, warum diese Daten erhoben werden. **External processors** dokumentiert die Weitergabe von Daten an externe Stellen.

### Kategorie Processed data

In der Kategorie **Processed data** wird ein neuer Eintrag angelegt. Unter **Title** geben wir an, was verarbeitet wird, zum Beispiel `E-Mails versenden`. Anschließend wählen wir unter **Data categories** die Arten von Daten, die verarbeitet werden, zum Beispiel `E-Mail-Adressen`, `Vorname` und `Nachname`.
Das sind Objekte der Klasse **Data category**; es kann auch ein weiter gefasster Bereich verwendet werden, zum Beispiel `Allgemeine Daten`.
Damit haben wir festgelegt, was verarbeitet wird. Unter **Affected persons** geben wir an, wessen Daten verarbeitet werden, zum Beispiel `Kunden`.

Als Nächstes dokumentieren wir unter **Who can access the data?**, wer diese Daten einsehen kann, zum Beispiel eine Personengruppe `Team Marketing`.
Nun legen wir unter **Legal basis** die Rechtsgrundlage fest, auf der die Daten verarbeitet werden; sie begründet, warum personenbezogene Daten verarbeitet werden dürfen.
Das Add-on bietet die Fälle aus Artikel 6 DSGVO an. In diesem Beispiel haben wir einen Vertrag, der uns den Versand von E-Mails erlaubt, und zusätzlich eine Einwilligung über die Website.
Weitere Informationen können unter **Legal basis description** hinterlegt werden.

Danach fragt **Is the data collected directly from the data subject?**, woher die Daten stammen, zum Beispiel von einem `Partner`, oder ob wir sie selbst erhoben haben. In unserem Fall haben wir die Daten direkt vom Kunden erhalten.
Wurden die Daten nicht bei der betroffenen Person erhoben, erklärt **Data origin (if not collected from the data subject)**, woher sie stammen.
Der letzte Punkt, **Transfer to third countries or international organisations**, verweist auf Objekte der Klasse **Data transfer**. Ein solches Objekt dokumentiert in seiner Kategorie **Data transfer** den Zweck der Übermittlung, ob die Daten in ein Drittland gehen, die Empfänger und die Garantien nach Artikel 49 Absatz 1.

### Kategorie Processing purpose and management

Der Zweck wird in der Kategorie **Processing purpose and management** unter **Purposes of the processing** dokumentiert, zum Beispiel `Ich möchte meinen Kunden regelmäßig einen Newsletter senden`.
Unter **Deletion strategy** wird dokumentiert, ob und wann die verarbeiteten Daten gelöscht werden, zum Beispiel `Kündigt ein Kunde, wird die E-Mail-Adresse nach 2 Jahren gelöscht`.
Es ist wichtig zu dokumentieren, wann Daten gelöscht werden, die nicht mehr verwendet werden.

Unter **Protection requirement confidentiality** wird dokumentiert, wie wichtig es ist, dass die Daten vertraulich bleiben. E-Mail-Adressen würden wir als `Normal` einstufen, da sie keine hochsensiblen Daten sind.
Unter **Protection requirement availability** dokumentieren wir, wie wichtig die Verfügbarkeit der Daten ist. Für E-Mail-Adressen wählen wir `Normal`, da die Adressen nur für den Versand des Newsletters wichtig sind.
**Protection requirement integrity** dokumentiert, wie wichtig die Richtigkeit der Daten ist. Auch hier wählen wir für E-Mail-Adressen `Normal`, da die E-Mail bei falschen Daten nicht zugestellt werden kann.

### Kategorie External processors

Ein **Data processor** kann eine **Organisation** oder ein Objekt der Klasse **External data processor** sein. Wir legen einen **External data processor** an, zum Beispiel einen Dienst, der den Newsletter für uns versendet. Wir nennen diesen Dienst `Ext Pro`; es ist ein SaaS-Dienst, der die E-Mails versendet und Kampagnen verwaltet. Im neuen Objekt dokumentieren wir in der Kategorie **Data processing agreement**, ob ein Auftragsverarbeitungsvertrag geschlossen wurde, und hinterlegen den **Link to DPA**.

## Technische und organisatorische Maßnahmen (TOMs)

In diesem Abschnitt dokumentieren wir alle notwendigen Informationen zu den umgesetzten Maßnahmen. Dazu legen wir Objekte der Klassen **Threat** und **Measure (TOM)** an und füllen die Kategorie **Security measure** aus.
In diesem Abschnitt möchten wir folgende Fragen beantworten:

- Welche Bedrohungen gibt es?
- Welche Maßnahmen möchten wir umsetzen?
- Wie hoch ist das Risiko?

Zuerst legen wir mit **Add** einen neuen Eintrag unter **Implemented measures (TOMs)** an. Im geöffneten Dialog erstellen wir ein neues Objekt der Klasse **Measure (TOM)** mit dem Namen `Gebäudeversicherung`. Wir tun das, weil wir Risiken steuern wollen: Wir bewerten, welche Bedrohungen bestehen, etwa `Feuer`, und die Maßnahme dagegen ist eine `Gebäudeversicherung`. Beim Anlegen des Eintrags können wir außerdem das **Implementation date** angeben, zum Beispiel wann wir die `Gebäudeversicherung` abgeschlossen haben. Zusätzlich tragen wir den **Implementation status** ein, zum Beispiel **Implemented**.
Unter **Implementation by** kann eine verantwortliche Person dokumentiert werden; ist die Person noch nicht dokumentiert, können Sie ein neues Objekt der Klasse **Person** anlegen.

Das Info-Symbol in der Zeile der Maßnahme öffnet **Details of Gebäudeversicherung**; von dort aus dokumentieren wir alle notwendigen Kategorien.

### Risk management

Die Kategorie **Risk management** gehört zu den Klassen **Organisation** und **Information security domain**. Hier legen wir Objekte der Klasse **Threat** an, etwa `Feuer`, und ordnen ihnen unter **Measures for adequate protection (Article 32 EU GDPR)** die `Gebäudeversicherung` zu. Das **Risk assessment** bietet die Stufen `Normal`, `High` und `Very high`. Ein Brand ist in unserer Region kein großes Risiko, daher bewerten wir ihn mit `Normal`. Unter **Security objectives** legen wir fest, was betroffen ist, wenn das Gebäude abbrennt: die `Availability` (Verfügbarkeit). Vertraulichkeit, Integrität, Nichtverkettung, Intervenierbarkeit und Transparenz sind in diesem Fall nicht betroffen. **Detailed risk analysis** nimmt weitere Erläuterungen auf.

### Security measure

Die Kategorie **Security measure** gehört zur Klasse **Measure (TOM)**. Hier dokumentieren wir die **Category**, für die `Gebäudeversicherung` wäre das `Versicherung`; die Werte dieser Liste legen Sie selbst fest. Unter **Implementation details** beschreiben Sie, wie die Maßnahme umgesetzt wird, zum Beispiel bei wem das Gebäude versichert ist und welche Vorgaben am Standort gelten, und unter **Reasons**, warum Sie die Maßnahme ergreifen.

### Measure implementation status

Die Kategorie **Measure implementation status** gehört zu den Klassen **Organisation** und **Information security domain** und kann mehrere Einträge haben. Hier dokumentieren Sie die Umsetzung einer Maßnahme: den **Implementation status**, das **Implementation date** und wer sie umgesetzt hat (**Implementation by**).

### Measure implementation review

Die Kategorie **Measure implementation review** gehört zu den Klassen **Organisation** und **Information security domain** und kann mehrere Einträge haben. Hier dokumentieren Sie, wann die Umsetzung überprüft wurde.
Wir füllen das **Review date** aus, wer die Prüfung durchgeführt hat (**Reviewed by**), das **Result of last review** und weitere **Details**.

## Datenschutzprotokoll exportieren oder als Vorschau anzeigen

Öffnen Sie das Add-on über **Inventar > Data protection**, wählen Sie die Organisation oder Information security domain und klicken Sie auf **Export PDF** oder **Preview**.
**Preview** zeigt das Datenschutzprotokoll in i-doit up an, **Export PDF** lädt die PDF-Datei herunter.
Den Inhalt des Protokolls beschreibt [Datenschutzprotokoll](../gdpr.md#datenschutzprotokoll).
