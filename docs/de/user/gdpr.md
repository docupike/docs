---
title: Data Protection
description: Verarbeitungstätigkeiten und technische und organisatorische Maßnahmen nach der DSGVO dokumentieren und ein Datenschutzprotokoll exportieren
icon: :bootstrap-data-protection:
lang: de
---

# :bootstrap-data-protection: Data Protection

<!-- REVIEW (`cpm358`, 2026-12-10): aus dem Code von addon-gdpr v1.2.0-rc.0 geschrieben (Manifest `public/addon.json`, `frontend/src/pages/*`). Bilder folgen, wenn das Add-on auf der Doku-Instanz installiert ist. -->

Die **Datenschutz-Grundverordnung (DSGVO)** legt detaillierte Anforderungen für Unternehmen und Organisationen zur Erhebung, Speicherung und Verwaltung personenbezogener Daten fest. Sie gilt für europäische Organisationen, die personenbezogene Daten von Personen in der EU verarbeiten, sowie für Organisationen außerhalb der EU, die sich an Personen mit Wohnsitz in der EU richten. Weitere Informationen finden Sie auf der [offiziellen Website](https://europa.eu/youreurope/business/dealing-with-customers/data-protection/data-protection-gdpr/index_en.htm) der EU.

Das Add-on **Data protection** dokumentiert in i-doit up, was die DSGVO verlangt:

- die **Verarbeitungstätigkeiten**: welche personenbezogenen Daten eine Organisation verarbeitet, warum, auf welcher Rechtsgrundlage, wer Zugriff hat und welche externen Auftragsverarbeiter beteiligt sind;
- die **technischen und organisatorischen Maßnahmen (TOMs)**: welche Bedrohungen bestehen, welche Maßnahmen ihnen begegnen und wie weit sie umgesetzt und überprüft sind.

Aus dieser Dokumentation erstellt das Add-on für jede Organisation oder Informationssicherheitsdomäne ein **Datenschutzprotokoll** als PDF.

Diese Seite beschreibt die Klassen und die Seite des Add-ons.
Ein vollständiges Beispiel finden Sie im [Anwendungsfall Datenschutz](usecases/data-protection.md).

## Add-on öffnen

Ist das Add-on installiert, siehe [Add-on-Verwaltung](../admin/addons.md), finden Sie es an zwei Stellen:

- **Inventar > Data protection** öffnet die Seite des Add-ons, siehe [Die Seite Data protection](#die-seite-data-protection).
- Im [Finder](finder/finder.md) enthält die [Kollektion](basics/collections.md) **Data protection** alle Klassen des Add-ons.
    Das Symbol neben der Überschrift der Add-on-Seite öffnet den Finder mit dieser Kollektion in einem neuen Tab.

Das Add-on hat keine eigenen Rechte.
Was Sie sehen und ändern, richtet sich nach Ihren [Rechten und Berechtigungen](../admin/rights-and-permissions.md) für die Klassen und Kategorien der CMDB.
Um auf der Add-on-Seite eine Organisation oder eine Informationssicherheitsdomäne anzulegen, brauchen Sie die Berechtigung, Objekte dieser Klasse anzulegen; sonst erscheint die Meldung _Limited permissions_.

Die Texte des Add-ons sind englisch; auch die deutsche Oberfläche zeigt sie englisch.
Diese Seite nennt deshalb die englischen Bezeichnungen.

## Organisationen und Informationssicherheitsdomänen

Das Add-on dokumentiert den Datenschutz je **Verantwortlichem** (Controller).
Ein Verantwortlicher ist entweder:

- eine **Organisation**, meist ein Unternehmen oder eine Unternehmensgruppe, oder
- eine **Information security domain** (Informationssicherheitsdomäne), ein Teil einer Organisation mit eigenen Anforderungen, zum Beispiel die Abteilungen _Verwaltung_ und _Produktion_.

Informationssicherheitsdomänen ordnen Sie einer Organisation in deren Kategorie **Information security domains** zu.
Beide Klassen tragen die Kategorien, in denen die Verarbeitungstätigkeiten und die Maßnahmen erfasst werden.

## Klassen und Kategorien

Die Kollektion **Data protection** enthält diese Klassen:

| Klasse | Zweck | Kategorien des Add-ons |
|---|---|---|
| **Organisation** | Verantwortlicher (Klasse von i-doit up, vom Add-on erweitert). | Processing activities, Risk management, Measure implementation status, Measure implementation review, Information security domains |
| **Information security domain** | Verantwortlicher innerhalb einer Organisation. | Processing activities, Risk management, Measure implementation status, Measure implementation review; außerdem _Standort (verknüpfte Objekte)_ |
| **Process** | Eine Verarbeitungstätigkeit, zum Beispiel ein Newsletter. | Processing purpose and management, Processed data, External processors; außerdem _Kontakte_ |
| **Data category** | Eine Art personenbezogener Daten, zum Beispiel E-Mail-Adressen. | Category of data |
| **Data transfer** | Eine Übermittlung von Daten an ein Drittland oder eine internationale Organisation. | Data transfer |
| **External data processor** | Ein Dienstleister, der Daten im Auftrag des Verantwortlichen verarbeitet. | Data processing agreement; außerdem _Adresse und Kontakt_, _Mitarbeiter (verknüpfte Objekte)_, _Kontakte (verknüpfte Objekte)_ |
| **Measure (TOM)** | Eine technische oder organisatorische Maßnahme. | Security measure |
| **Threat** | Eine Bedrohung, zum Beispiel Feuer. | keine |

Die Kategorien und ihre Attribute:

| Kategorie | Attribute |
|---|---|
| **Processing activities** (mehrwertig) | **Processing activity** (Objekt der Klasse Process, Pflicht). |
| **Information security domains** (mehrwertig) | **Information security domain**. |
| **Processing purpose and management** | **Purposes of the processing** (Zwecke der Verarbeitung), **Deletion strategy** (Löschkonzept), **Protection requirement confidentiality**, **Protection requirement availability**, **Protection requirement integrity** (Schutzbedarf Vertraulichkeit, Verfügbarkeit, Integrität; jeweils Normal, High oder Very high). |
| **Processed data** (mehrwertig) | **Title**, **Data categories** (Objekte der Klasse Data category), **Affected persons** (betroffene Personen), **Who can access the data?**, **Legal basis** (die Fälle aus Art. 6 DSGVO), **Legal basis description**, **Is the data collected directly from the data subject?**, **Data origin (if not collected from the data subject)**, **Transfer to third countries or international organisations** (Objekte der Klasse Data transfer). |
| **External processors** (mehrwertig) | **Data processor** (eine Organisation oder ein External data processor). |
| **Category of data** | **Special category under Article 9 of the EU GDPR** (ja/nein), **Data protection classification** (Low or no protection needed, High protection requirement, Very high protection requirements), **Personal data relating to criminal convictions and offences or related security measures** (ja/nein). |
| **Data transfer** | **Purpose of the transmission**, **Data transfer to a third country** (ja/nein), **Recipient of the data**, **Guarantees referred to in the second subparagraph of Article 49(1)**. |
| **Data processing agreement** | **Concluded data processing agreement** (Auftragsverarbeitungsvertrag geschlossen, ja/nein), **Link to DPA**. |
| **Security measure** | **Category** (Werte legen Sie selbst fest), **Implementation details**, **Reasons**. |
| **Risk management** (mehrwertig) | **Threat**, **Security objectives** (Availability, Confidentiality, Integrity, Intervenability, Transparency, Unlinkability), **Risk assessment** (Normal, High, Very high), **Measures for adequate protection (Article 32 EU GDPR)**, **Detailed risk analysis**. |
| **Measure implementation status** (mehrwertig) | **Measure** (Pflicht), **Implementation date**, **Implementation status** (In planning, Not implemented, Partially implemented, Implemented), **Implementation by**. |
| **Measure implementation review** (mehrwertig) | **Measure**, **Review date**, **Reviewed by**, **Result of last review** (Correctly implemented, Not correctly implemented, Needs attention), **Details**. |

## Die Seite Data protection

**Inventar > Data protection** öffnet die Seite des Add-ons.

Links listet **Controllers** die Organisationen und unter jeder Organisation ihre Informationssicherheitsdomänen.
**Add** legt eine neue **Organisation** oder **Information security domain** an: Geben Sie den **Name** ein und klicken Sie auf **Save**.
Gibt es noch keinen Verantwortlichen, zeigt die Seite _No organization objects documented_ mit demselben Button **Add**.

Wählen Sie einen Verantwortlichen, um seine Datenschutzdokumentation zu sehen:

- Die Überschrift zeigt Name und Klasse; das Symbol daneben öffnet das Objekt.
- **Export PDF** lädt das Datenschutzprotokoll herunter, **Preview** zeigt es in i-doit up an, siehe [Datenschutzprotokoll](#datenschutzprotokoll).
- **Processing activities** listet die Prozesse des Verantwortlichen mit den Spalten **Name**, **Purposes of the processing**, **Data categories**, **Affected persons**, **Who can access data?**, **External data processors** und **Has concluded DPA?**.
    **Add** legt einen Eintrag in der Kategorie **Processing activities** an; im Dialog wählen Sie einen vorhandenen Prozess oder legen einen neuen an.
- **Implemented measures (TOMs)** listet die Maßnahmen mit den Spalten **Measure**, **Implementation status**, **Threats**, **Risk assessment**, **Review date** und **Result of last review**.
    **Add** legt einen Eintrag in der Kategorie **Measure implementation status** an.

Das Info-Symbol in einer Zeile öffnet das Panel **Details of _Name_**.
Es zeigt die Kategorien des Prozesses oder der Maßnahme, deren Einträge Sie dort direkt hinzufügen oder bearbeiten:

- bei einem Prozess: die allgemeinen Daten, **Processed data**, **Processing purpose and management** und **External processors** mit deren Adressen und Auftragsverarbeitungsverträgen;
- bei einer Maßnahme: die allgemeinen Daten, **Security measure**, **Risk management**, **Measure implementation status** und **Measure implementation review**.

## Datenschutzprotokoll

**Export PDF** lädt das Protokoll des gewählten Verantwortlichen als `Data_protection_protocol_for_<Name>.pdf` herunter.
**Preview** zeigt dasselbe PDF auf einer eigenen Seite in i-doit up; der Zurück-Pfeil führt zur Add-on-Seite.

Das Protokoll enthält:

1. Eine Titelseite _Data protection protocol for <Name>_ mit dem Namen des Benutzers, der es erstellt hat, und dem Datum.
2. Ein Inhaltsverzeichnis.
3. **Processing activities**: ein Kapitel je Prozess mit den Zwecken der Verarbeitung, dem Löschkonzept, dem Verantwortlichen und den Auftragsverarbeitern im Sinne der DSGVO, den verarbeiteten Datenkategorien und betroffenen Personen, den Übermittlungen und den Rechtsgrundlagen der Verarbeitung.
4. **Technical and organizational measures**: ein Kapitel je Maßnahme.

Das Protokoll ist englisch.

## Kurzanleitung

Die beiden Bereiche der Seite entsprechen den beiden Teilen der DSGVO-Dokumentation.

### Verarbeitungstätigkeiten

Dokumentieren Sie alle Verarbeitungstätigkeiten des Verantwortlichen.
Legen Sie ein Objekt der Klasse **Process** an und füllen Sie die Kategorien **Processed data**, **Processing purpose and management** und, wenn externe Stellen beteiligt sind, **External processors** aus.
Der Abschnitt beantwortet diese Fragen:

- Warum benötigen wir diesen Prozess?
- Welche Daten sind enthalten?
- Wessen Daten verwenden wir?
- Wer hat Zugriff auf diese Daten?
- Wurde ein Auftragsverarbeitungsvertrag geschlossen?

### Technische und organisatorische Maßnahmen (TOMs)

Dokumentieren Sie die Maßnahmen, die die Daten schützen.
Legen Sie Objekte der Klasse **Threat** und der Klasse **Measure (TOM)** an und füllen Sie bei der Maßnahme die Kategorie **Security measure** aus.
Öffnen Sie dann die **Organisation** oder die **Information security domain**: Ordnen Sie die Bedrohung in der Kategorie **Risk management** zu und die Maßnahme in der Kategorie **Measure implementation status**.
Ist die Umsetzung überprüft, erfassen Sie das Ergebnis in der Kategorie **Measure implementation review**.
Der Abschnitt beantwortet diese Fragen:

- Welche Bedrohungen gibt es?
- Welche Maßnahmen möchten wir umsetzen?
- Wie hoch ist das Risiko?

[Ausführlicher Anwendungsfall](usecases/data-protection.md){ .md-button .md-button--primary }

## Weiterführende Informationen

- [Anwendungsfall Datenschutz](usecases/data-protection.md): ein vollständiges Beispiel mit einem Newsletter und einer Gebäudeversicherung.
- [Kollektionen](basics/collections.md) und [Klassen](basics/classes.md).
- [Rechte und Berechtigungen](../admin/rights-and-permissions.md).
