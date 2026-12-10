# Whitelabeling

<!-- REVIEW (`cpm358`, 2026-12-09): neu in i-doit up 4.0, aus dem Code von `4.0.0-rc.5` geschrieben (`WhitelabelBundle`, `pages/Settings/Whitelabeling`, `routes/settings/index.yaml`). Screenshot von der Doku-Instanz (4.0.0-rc.4, 09.12.2026). -->

Mit dem Whitelabeling passen Sie i-doit up an Ihre Marke an: das Logo in der Kopfzeile der Anwendung, die Anmeldeseite und den Feedback-Link im Benutzermenü.
Diese Seite erklärt, welche Einstellungen es gibt, wer sie ändern darf und was die Lizenz enthalten muss.

## Voraussetzungen

Für das Whitelabeling gelten zwei Voraussetzungen:

- **Lizenz:** Ihre Lizenz muss die Metrik **Whitelabeling** enthalten, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).
    Ohne sie zeigt die Seite statt der Einstellungen _Whitelabeling ist nicht Teil Ihrer Lizenz_, und Änderungen lassen sich nicht speichern.
    Eine zuvor gespeicherte Konfiguration bleibt wirksam.
- **Recht:** Sie benötigen das Recht **Whitelabeling verwalten** in den Rechten **Administration** von i-doit up, siehe [Rechte und Berechtigungen](rights-and-permissions.md).

<!-- REVIEW (offen bei Martin): In welchen Produkten oder Tarifen die Metrik Whitelabeling enthalten ist. Die Statustabelle sagt „Cloud: not applicable“, im Code ist es für jede Instanz eine lizenzpflichtige Funktion. -->

## Seite Whitelabeling öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **Administration > Whitelabeling**.

![Die Seite Whitelabeling in den Einstellungen von i-doit up mit den Standardwerten. Der Abschnitt „Application header“ zeigt das Logo mit dem Button „Choose image“. Der Abschnitt „Login page“ zeigt Logo und Hintergrundbild, den Schalter „Show headline and subline“, die Felder „Headline“ und „Subline“ mit ihren Farben und zwei Links, „Imprint“ und „Terms of Service“. Unten stehen die Buttons „Save“ und „Reset to defaults“.](../img/admin/whitelabeling.png)

Leere Felder und Bilder ohne Upload verwenden die Standards von i-doit up.
Die Änderungen gelten für alle Benutzer und alle Mandanten der Instanz.

## Einstellungen

### Kopfzeile der Anwendung

| Einstellung | Beschreibung |
|---|---|
| **Logo** | Logo oben links in der Anwendung. |

### Anmeldeseite

| Einstellung | Beschreibung |
|---|---|
| **Logo** | Logo auf der Anmeldeseite. |
| **Hintergrundbild** | Hintergrund der Anmeldeseite. |
| **Überschrift und Unterzeile anzeigen** | Blendet die beiden Texte auf der Anmeldeseite ein oder aus. |
| **Überschrift** | Erster Text auf der Anmeldeseite. |
| **Farbe der Überschrift** | Farbe der Überschrift. |
| **Unterzeile** | Zweiter Text unter der Überschrift. |
| **Farbe der Unterzeile** | Farbe der Unterzeile. |
| **Copyright-Firma** | Firmenname im Copyright-Hinweis. |
| **Links** | Bis zu acht Links mit **Linktext** und **URL**, zum Beispiel zu Ihrem Impressum. Mit **Link hinzufügen** und **Link entfernen** bearbeiten Sie die Liste, mit **Standard-Links verwenden** kehren Sie zu den Links von i-doit up zurück. |

Geben Sie Farben als sechs Hexadezimalziffern ein, zum Beispiel `1B2A49`, oder wählen Sie sie mit **Farbe wählen**.

### Benutzermenü

| Einstellung | Beschreibung |
|---|---|
| **"Feedback geben" anzeigen** | Blendet den Eintrag _Feedback geben_ im Benutzermenü ein oder aus. |
| **Text** | Text des Eintrags. |
| **Link** | Ziel des Eintrags. |

Im unteren Teil der Seite stehen die Links der Anmeldeseite, **Copyright-Firma** und der Abschnitt **Benutzermenü**:

![Der untere Teil der Seite Whitelabeling. Unter „Links“ stehen die fünf Standardlinks „Imprint“, „Terms of Service“, „Data Processing Agreement“, „Privacy Policy“ und „i-doit up“ mit je einem Löschsymbol, darunter „Add link“ und „Use default links“. Es folgen das Feld „Copyright company“ mit dem Platzhalter „i-doit GmbH“ und der Abschnitt „User menu“ mit dem Schalter „Show "Give feedback"“ und den Feldern „Text“ und „Link“. Unten stehen die Buttons „Save“ und „Reset to defaults“.](../img/admin/whitelabeling-user-menu.png)

## Bilder hochladen

1. Klicken Sie neben der Einstellung auf **Bild auswählen**.
2. Wählen Sie eine PNG-, JPEG-, WebP- oder SVG-Datei mit höchstens 2 MB.

Mit **Standard verwenden** kehren Sie zum Standardbild zurück.

## Speichern oder zurücksetzen

- Klicken Sie auf **Speichern**, um Ihre Änderungen zu übernehmen.
    i-doit up bestätigt mit _Whitelabeling gespeichert_.
- Klicken Sie auf **Auf Standard zurücksetzen** und bestätigen Sie den Dialog **Whitelabeling zurücksetzen**, um alle Logos, Texte und Links auf die Standards von i-doit up zurückzusetzen.

## Weiterführende Informationen

- [Lizenzen](licenses.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Anmeldung](../user/login.md)
- [Benutzermenü](../user/basics/user-menu.md)
