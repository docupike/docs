# Schnelltouren

i-doit up erklärt seine wichtigsten Bereiche mit **Schnelltouren** (Dialog *Schnellstart*).
Eine Schnelltour ist ein Dialog mit wenigen Seiten, jede mit einer Animation oder einem Bild und einem kurzen Text.
Sie öffnet sich automatisch, wenn Sie einen Bereich mit einer Tour zum ersten Mal öffnen.
Alle Touren lassen sich jederzeit über **Anleitung erkunden** nachlesen.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von `4.0.0-rc.5` (`js/src/modules/Onboarding`: `data.tsx`, `OnboardingModal.tsx`, `TutorialPage.tsx`, `FirstTime.tsx`, `OnboardingDrawer.tsx`, `onboarding.saga.js`; Benutzereinstellungen `onboarding.global` und `onboarding.page` in `SettingsBundle/config/default/definitions.yaml`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die frühere Fassung beschrieb drei Touren mit Pop-overs an einzelnen Bedienelementen und eine Wiedergabe, die zur Seite navigiert; beides gibt es im Code nicht. -->

Die Beschriftungen und Seitentitel folgen der deutschen Oberfläche.

## So verhält sich eine Tour

Wenn Sie einen Bereich mit einer Tour öffnen, die Sie noch nicht gesehen haben, öffnet sich über der Seite der Dialog **Schnellstart**.

![Der Dialog „Quick tour“ auf der Seite Report Manager: ein Bild des Bericht-Editors, die Überschrift „Create a report“, die Fragen „Which IT assets were purchased last quarter? How many laptops are in repair?“ und ein Text zum Filtern von Objekten und zur Wahl der Spalten. Unten „Step 1 / 2“, der Button Next und der Link „Skip tour“.](../../img/user/basics/quick-tours-modal.png)

Der Dialog zeigt jeweils eine Seite der Tour:

- **Schritt x / y** zeigt, wo Sie sind (nur bei Touren mit mehr als einer Seite).
- **Weiter** und **Zurück** blättern zwischen den Seiten.
- **Fertig** auf der letzten Seite schließt die Tour.
- **Tour überspringen** schließt die Tour vor der letzten Seite.
- **Esc** schließt die Tour ebenfalls.

Wie auch immer Sie sie schließen: Die Tour gilt als gesehen und öffnet sich für Ihr Benutzerkonto nicht wieder.
Das wird je Benutzer und je Tour gespeichert, sodass jeder Benutzer jede Tour einmal sieht, unabhängig vom Browser.

### Ihre allererste Tour

Die erste Tour, die Sie überhaupt sehen, beginnt mit einer Begrüßungsseite (*Glückwunsch!*) mit den Buttons **Tour starten** und **Tour überspringen**.
Nach der Tour oder wenn Sie sie überspringen, verweist eine letzte Seite *Eine letzte Sache* auf die Dokumentation und auf **Anleitung erkunden**; Sie schließen sie mit **Bestätigen**.
Die Begrüßungsseite erscheint nur einmal je Benutzer.

<!-- REVIEW (`cpm358`, 2026-12-10): Die letzte Seite sagt „Just click on the person icon in the upper right corner and press explore guide“. In 4.0 liegt der Explore guide im Hilfe-Menü (Fragezeichen-Symbol), nicht im Benutzermenü hinter dem Avatar (`OnboardingMenu.js`, `UserMenu.js`). An die Entwicklung gemeldet; der Text hier beschreibt den tatsächlichen Ort. -->

## Die Touren

| Tour | Öffnet sich auf | Seiten |
|---|---|---|
| **Finder** | [Finder](../finder/finder.md) | *Assets in Kollektionen gruppieren*, *Assets dokumentieren: Klassen und Kategorien*, *i-doit up befüllen: Import, API und neue Objekte*, *Vorhandenes Objekt bearbeiten* |
| **Objektdetails** | [Objektdetailseite](object-details.md) jedes Objekts (außer der Lizenz-Kategorie) | *Details deiner Assets*, *Favoriten*, *Widgets und Werkzeuge* |
| **Lizenz** | Kategorie **Lizenz Batches** eines Lizenz-Objekts | *Lizenzdaten anpassen*, *Lizenzhistorie erfassen* |
| **Berichte** | [Report Manager](../reporting/report-manager.md) und Berichtsseiten | *Bericht erstellen*, *Bericht ausführen* |
| **Einstellungen** | Jede Seite unter **Einstellungen** | *Die Datenstruktur von i-doit up anpassen*, *Benutzer, Rollen und Benutzergruppen verwalten*, *Rechte und Berechtigungen zuweisen* |
| **Documents Creator** | Seiten des Add-ons Documents Creator | *Benutzerfreundliche Dokumente erstellen*, *Gestalte deine Dokumente*, *Dokumente an andere senden* |
| **Data Protection** | Seiten des Add-ons Data Protection | *DSGVO-konformes Datenschutzmanagement* |

Die Touren **Documents Creator** und **Data Protection** öffnen sich nur, wenn das Add-on in Ihrer Installation verfügbar ist.
Die Standortansicht, die Seite Netzwerke und die Welten haben keine Tour.

## Eine Tour nachlesen: Explore guide

1. Klicken Sie in der [oberen Leiste](top-bar.md#hilfe) auf das Fragezeichen-Symbol.
2. Wählen Sie **Anleitung erkunden**.
    Rechts öffnet sich ein Seitenfenster.
3. Wählen Sie links in der Liste eine Seite.
    Die Liste ist nach Touren gruppiert und enthält jede Seite jeder Tour.
4. Schließen Sie das Fenster mit **Schließen** oder dem **×** oben.

![Das Seitenfenster „Explore guide“ über dem Finder: links die Liste aller Touren, gruppiert unter Finder, Object details, License, Reports, Settings und Documents Creator, mit ausgewähltem Eintrag „Group assets in collections“; rechts Bild und Text dieser Seite und der Button Close.](../../img/user/basics/quick-tours-explore-guide.png)

**Anleitung erkunden** zeigt nur den Inhalt.
Er führt Sie nicht zu der Seite, zu der die Tour gehört, und setzt nicht zurück, ob eine Tour als gesehen gilt.

## Touren abschalten

Es gibt keine Einstellung, um Touren für einen Mandanten oder für alle Benutzer abzuschalten.
Jeder Benutzer schließt jede Tour einmal.

<!-- REVIEW (`cpm358`, 2026-12-10): Ob ein Benutzer oder Administrator den Zustand „gesehen“ zurücksetzen kann, damit Touren wieder erscheinen, ist in der Oberfläche nicht vorgesehen; der Zustand liegt in den Benutzereinstellungen `onboarding.global` und `onboarding.page`. Entscheidung Martin, ob das erwähnenswert ist (zum Beispiel für Schulungen). -->

## Weiterführende Informationen

- [Obere Leiste](top-bar.md#hilfe), das Hilfe-Menü mit **Anleitung erkunden**
- [Objektdetailseite](object-details.md)
- [Finder](../finder/finder.md)
- [Report Manager](../reporting/report-manager.md)
