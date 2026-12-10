---
title: Documents Creator mit KI
description: Dokumente erstellen, Kapitel generieren und Texte verbessern mit KI im Documents Creator
lang: de
---

# Documents Creator mit KI

<!-- REVIEW (`cpm358`, 2026-12-10): aus dem Code von addon-documents v2.0.1-rc.1 geschrieben (`frontend/src/pages/Documents/*`, `frontend/src/api/useAiAction.ts`, `src/agent/*`, `frontend/src/locales/{en,de}.json`). Die Bilder stammen aus einer früheren Version des Add-ons; neue Bilder folgen, wenn das Add-on auf der Doku-Instanz installiert ist. -->

Der [Documents Creator](documents-creator.md) kann ein KI-Modell nutzen, um aus einer kurzen Beschreibung ein ganzes Dokument zu entwerfen, einem bestehenden Dokument ein Kapitel hinzuzufügen und einen von Ihnen geschriebenen Text zu verbessern.
Die generierten Kapitel sind gewöhnliche Kapitel mit Markdown-Abschnitten, Sie bearbeiten, sortieren und exportieren sie also wie jeden anderen Inhalt.
Alles, was die KI geschrieben hat, bleibt als solches gekennzeichnet, in der Dokumentübersicht, im Editor und im PDF.

Diese Seite beschreibt die drei KI-Funktionen, wie KI-generierte Inhalte gekennzeichnet werden, was Sie für die Funktionen benötigen und wie Nutzungslimits funktionieren.
Alles Weitere zu Dokumenten, Kapiteln und Abschnitten beschreibt [Documents Creator](documents-creator.md).

## Was die KI-Funktionen leisten

- **Mit KI erstellen** baut die Struktur und die Kapitel eines neuen Dokuments aus Ihrer Beschreibung auf.
- **Mit KI generieren** fügt einem bestehenden Dokument ein Kapitel mit Inhalt hinzu.
- **Mit KI verbessern** formuliert den Text eines Markdown-Abschnitts nach Ihrer Anweisung um, zum Beispiel präziser oder formeller.

Die KI liest die Klassen und Kategorien Ihrer CMDB, um Markdown-Abschnitte zu schreiben, die Ihre Objekte abfragen, sodass die generierten Tabellen und Listen beim Erzeugen des PDFs aus Ihren Daten gefüllt werden.
Die KI ändert nie CMDB-Daten.

## Voraussetzungen

- **KI ist verfügbar.**
    Der Documents Creator ist an ein KI-Modell angebunden.
    Ist er es nicht, sind die KI-Funktionen ausgeblendet: **Hinzufügen** legt direkt ein leeres Dokument an, die Spalte **KI** fehlt in der Liste, und die Einträge **Mit KI generieren** und **Verbessern** erscheinen nicht.
- **Sie haben das Recht _Use AI features_** des Documents Creator.
    Ohne dieses Recht sind die KI-Funktionen sichtbar, ein Klick zeigt aber die Meldung _Eingeschränkte Berechtigung_.
- Um Dokumente anzulegen oder zu ändern, brauchen Sie zusätzlich das Recht **Manage documents**, siehe [Rechte](documents-creator.md#rechte).

### Recht vergeben

1. Öffnen Sie das Benutzermenü (Avatar oben rechts) und wählen Sie **Einstellungen**.
2. Gehen Sie zu **Benutzerverwaltung > Rechte**.
3. Wählen Sie unter _Add-on-Rechte_ den Eintrag **Documents Creator** und klicken Sie auf **Neues Recht**.
4. Wählen Sie den Benutzer, die Rolle oder die Gruppe, wählen Sie das Recht **Use AI features** und speichern Sie.

![Die Rechteseite in i-doit up mit dem Eintrag „Documents Creator“ unter Add-on rights. Das Formular „New right“ zeigt die Felder „User / Role / Group“ und „Right“. Die Auswahlliste „Right“ zeigt die vier Rechte des Documents Creator: „Download documents“, „Manage documents“, „Manage mailings“ und „Use AI features“.](../img/user/documents-creator/ai-right.png)

## Dokument mit KI erstellen

1. Öffnen Sie **Berichte > Documents Creator** und wählen Sie **Globale Dokumente** oder die Dokumente eines Mandanten.
2. Klicken Sie auf **Hinzufügen**.
    Der Dialog **Dokument erstellen** bietet **Leere Vorlage** und **Mit KI erstellen** an.

    ![Der Dialog „Create document“ im Documents Creator von i-doit up mit zwei Karten, „Blank template“ und „Create with AI“. Die Karte „Create with AI“ ist ausgewählt. Unten stehen die Schaltflächen „Next“ und „Close“.](../img/user/documents-creator/ai-create-document.png)

3. Wählen Sie **Mit KI erstellen** und klicken Sie auf **Weiter**.
4. Geben Sie einen **Dokumenttitel** ein.
5. Beschreiben Sie das Dokument unter **Was möchten Sie erstellen?**.
    Das Feld nimmt bis zu 3.000 Zeichen auf.
    Nennen Sie Zweck, Umfang, Struktur, Anforderungen wie Normen und die Tonalität.
    Alternativ klicken Sie auf einen der Vorschläge unter dem Feld, zum Beispiel _Notfallwiederherstellungsplan_ oder _IT-Onboarding-Leitfaden_, der eine vollständige Beschreibung einträgt, die Sie anpassen können.

    ![Der Dialog „Create document with AI“ im Documents Creator von i-doit up mit dem Feld „Document title“, dem Textfeld „What do you want to create?“ mit Platzhalter-Hinweisen und Vorschlags-Chips wie „Disaster recovery plan“, „Incident response report“ und „IT onboarding guide“. Unten stehen die Schaltflächen „Back“, „Generate“ und „Close“.](../img/user/documents-creator/ai-prompt.png)

6. Klicken Sie auf **Generieren**.

Die KI plant zuerst die Struktur und schreibt dann die Kapitel nacheinander.
Der Dialog zeigt den Fortschritt.
Wenn die Generierung abgeschlossen ist, öffnet sich das neue Dokument im Editor.
Die eingegebene Beschreibung wird als Dokumentbeschreibung gespeichert.

Jedes generierte Kapitel enthält eine Überschrift und einen Markdown-Abschnitt.
Wo es sinnvoll ist, enthält das Markdown eine Abfrage, die Objekte aus Ihrer CMDB liest, zum Beispiel eine Tabelle aller Services mit Zweck und Status.
Prüfen Sie die Kapitel, ändern Sie die Texte und entfernen Sie, was Sie nicht brauchen, wie bei einem manuell erstellten Dokument.

## Kapitel mit KI generieren

1. Öffnen Sie ein Dokument im Editor.
2. Klicken Sie neben **Kapitel** auf **Hinzufügen** und wählen Sie **Mit KI generieren**.

    ![Die Kapitelliste im Editor des Documents Creator von i-doit up. Das Menü „Add“ neben „Chapters“ ist geöffnet und bietet „Add manually“ und „Generate with AI“. Die vorhandenen Kapitel tragen das Abzeichen „AI generated“.](../img/user/documents-creator/ai-chapter-menu.png)

3. Beschreiben Sie, was das Kapitel abdecken soll.

    ![Der Dialog „Generate chapter with AI“ im Documents Creator von i-doit up mit einem Textfeld und dem Hinweis „Describe what the chapter should cover. AI will generate the content automatically.“ Unten stehen die Schaltflächen „Generate“ und „Cancel“.](../img/user/documents-creator/ai-chapter-dialog.png)

4. Klicken Sie auf **Generieren** oder auf **Abbrechen**, um den Dialog zu schließen.

Das Kapitel wird am Ende der Kapitelliste angefügt.
Verschieben Sie es mit **Reihenfolge ändern** wie jedes andere Kapitel.

## Text mit KI verbessern

1. Öffnen Sie ein Kapitel im Editor.
2. Klicken Sie in einem **Markdown**-Abschnitt auf **Verbessern**.
    Der Dialog **Mit KI verbessern** zeigt den aktuellen Text unter **Original**.

    ![Der Dialog „Improve with AI“ im Documents Creator von i-doit up. Die linke Spalte „Original“ zeigt den aktuellen Markdown-Text, darunter Chips wie „Make it more concise“, „Improve grammar and spelling“ und „Make it more formal“, ein Textfeld für eine Anweisung und die Schaltfläche „Generate“. Die rechte Spalte „Result“ ist noch leer. Unten stehen die Schaltflächen „Save“ und „Close“.](../img/user/documents-creator/ai-improve.png)

3. Klicken Sie auf einen der Chips, zum Beispiel **Präziser formulieren** oder **Sprache vereinfachen**, oder schreiben Sie eine eigene Anweisung mit bis zu 1.000 Zeichen.
4. Klicken Sie auf **Generieren**.
    Der umformulierte Text erscheint unter **Ergebnis**, die Änderungen gegenüber dem Original sind hervorgehoben.
5. Entscheiden Sie über das Ergebnis:
    - **Übernehmen** macht das Ergebnis zum neuen Arbeitstext, den Sie mit einer weiteren Anweisung verfeinern können; der Hinweis _Nicht gespeicherte Änderungen_ erscheint.
    - **Übernehmen und speichern** übernimmt das Ergebnis in den Abschnitt und schließt den Dialog.
    - **Verwerfen** verwirft das Ergebnis.
6. **Speichern** übernimmt den Arbeitstext in den Abschnitt; **Schließen** lässt den Abschnitt unverändert.

Speichern Sie das Dokument anschließend im Editor.

**Verbessern** formuliert nur den Text um.
Abfragen und Platzhalter im Markdown bleiben erhalten.
Die Funktion steht für Markdown- und Text-Abschnitte zur Verfügung, nicht für Objektdetails oder benutzerdefinierte Tabellen.

## So werden KI-generierte Inhalte gekennzeichnet

Der Documents Creator hält für jedes Kapitel und jeden Abschnitt fest, ob die KI ihn geschrieben hat:

- **KI-generiert** kennzeichnet Inhalte, die die KI geschrieben hat und die seitdem niemand geändert hat.
- **KI-gestützt** kennzeichnet Inhalte, die die KI geschrieben und ein Benutzer anschließend bearbeitet hat.

Die Abzeichen erscheinen in der Spalte **KI** der Dokumentliste, neben den Kapiteln im Editor und unter jedem Abschnitt.
Zeigen Sie mit der Maus auf ein Abzeichen, um die Begründung zu sehen: Die KI-Verordnung der EU verlangt, dass KI-generierte Inhalte als solche gekennzeichnet werden.

![Der Editor des Documents Creator von i-doit up mit dem geöffneten Kapitel „Executive Summary“. Das Kapitel und seine Abschnitte tragen das Abzeichen „AI generated“. Der Markdown-Abschnitt zeigt einen Text und eine Abfrage, die Services mit Zweck, Beschreibung und Status auflistet, darüber die Schaltflächen „Markdown editor“ und „Improve“.](../img/user/documents-creator/ai-chapter-badges.png)

Ein Dokument gilt als _KI-generiert_, wenn sein gesamter Inhalt von der KI stammt, und als _KI-gestützt_, wenn KI-Inhalte und Benutzerinhalte gemischt sind.
Das erzeugte PDF trägt einen entsprechenden Hinweis.
Inhalte, die Sie selbst schreiben, tragen kein Abzeichen.

## Markdown-Abschnitte mit CMDB-Abfragen

Kapitel, die die KI schreibt, verwenden den Abschnitt **Markdown**.
Neben Markdown versteht dieser Abschnitt eine Vorlagensyntax, mit der Sie beim Erzeugen des Dokuments Objekte aus der CMDB lesen:

- Variablen wie Dokumenttitel, Ersteller und Erstellungsdatum.
- Der Objektabfrage-Builder `object.find`, der Objekte nach Klasse oder Kategorie auswählt und die benötigten Felder liest.
- Filterhelfer wie `f.eq` oder `f.and`, um das Ergebnis einzugrenzen.

Klicken Sie in einem Markdown-Abschnitt auf **Syntax-Hilfe** für die vollständige Referenz mit Beispielen, und auf **Markdown-Editor**, um den Abschnitt mit Symbolleiste und Vorschau zu bearbeiten; dort öffnet **✎ Abfrage bearbeiten** einen visuellen Editor für die Abfrage.
Siehe [Markdown-Abschnitte und Vorlagen](documents-creator.md#markdown-abschnitte-und-vorlagen).

## Nutzungslimits

Die KI-Funktionen können nach Anfragen und Tokens pro Tag und pro Woche begrenzt sein.
Sind Limits gesetzt, zeigt die Liste der Dokumente oben rechts Ihre aktuelle Nutzung unter **KI-Nutzung**.

Ist ein Limit erreicht, erscheint anstelle der KI-Funktion der Dialog **KI-Nutzungslimit erreicht**.
Tägliche Limits werden um Mitternacht zurückgesetzt, wöchentliche Limits am Montag.

## Weiterführende Themen

- [Documents Creator](documents-creator.md), Kapitel, Abschnitte, Mailings und die Rechte des Add-ons.
- [Rechte und Berechtigungen](../admin/rights-and-permissions.md), wo das Recht _Use AI features_ vergeben wird.
- [Add-on-Verwaltung](../admin/addons.md), der Documents Creator ist ein Add-on Ihrer i-doit up Instanz.
- [Model Context Protocol (MCP)](../admin/mcp.md), einen KI-Client anbinden, der Ihre CMDB liest und schreibt.
