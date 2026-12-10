# Obere Leiste

Die dunkle Leiste am oberen Rand jeder Seite enthält die Hauptnavigation, den Mandantenwechsler und die Menüs für Verlauf, Hilfe, Sprache, Darstellungsdichte und Ihr Benutzerkonto.
Diese Seite beschreibt jedes Element von links nach rechts.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`js/src/containers/NavigationTop.js` und die dort verwendeten Komponenten, Routen in `src/App/config/routes/spa.yaml`, `AddonBundle`, `WorldsAndIslandsBundle`, `ReportBundle`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die Doku-Instanz hat eine gekaufte Lizenz, daher ist der Button Upgrade auf dem Bild nicht zu sehen. -->

![Die obere Leiste von i-doit up von links nach rechts: das i-doit-up-Logo, der Mandantenwechsler mit „Default“ und „Tenant“, die Menüs Inventory, Reporting, Worlds und Add-ons, rechts History mit Uhr-Symbol, das Hilfe-Symbol (Fragezeichen), die Sprachauswahl EN, das Symbol des View Mode Menu und der runde Avatar mit dem Buchstaben A.](../../img/user/basics/top-bar.png)

Die Beschriftungen auf dieser Seite folgen der deutschen Oberfläche; das Bild zeigt die englische Oberfläche.

## Logo

Das Logo ganz links öffnet den [Finder](../finder/finder.md).
Mit dem [Whitelabeling](../../admin/whitelabeling.md) kann ein Administrator es durch das Firmenlogo ersetzen.

## Mandantenwechsler

Neben dem Logo zeigt der [Mandantenwechsler](tenant-switcher.md) den Namen des aktiven Mandanten, darunter die Beschriftung *Mandant*.
Klicken Sie darauf, um einen anderen Mandanten zu suchen und zu ihm zu wechseln.

## Inventory

**Inventar** öffnet ein Menü mit den Ansichten auf Ihre Dokumentation:

| Eintrag | Beschreibung |
|---|---|
| **Finder** | Objekte nach Klasse und Kollektion, siehe [Finder](../finder/finder.md). |
| **Standorte** | Objekte im Standortbaum, siehe [Standorte](locations.md). |
| **Netzwerke** | Netzwerke und IP-Adressen, siehe [IP-Adressverwaltung](ipam.md). |

![Das geöffnete Menü Inventory mit den Einträgen Finder, Locations und Networks.](../../img/user/basics/top-bar-inventory.png)

## Reporting

**Berichte** öffnet ein Menü mit dem **Berichtsmanager**, siehe [Report Manager](../reporting/report-manager.md).

<!-- REVIEW (`cpm358`, 2026-12-10): Die Einträge „Data Protection“ (Inventory) und „Documents Creator“ (Reporting) früherer Versionen sind Teaser-Routen des alten Add-on-Bereichs. In 4.0 gibt es sie nur, wenn die Servervariable `DOCU_LEGACY_ADDONS_ENABLED` gesetzt ist (Vorgabe `false`, `config/packages/parameters.yaml`). Entscheidung Martin, ob die Doku sie überhaupt erwähnt. -->

## Worlds

**Worlds** öffnet die erste Welt, auf die Sie Zugriff haben, zum Beispiel die [Lizenz-Welt](../license-world-and-island.md).
Siehe [Welten und Inseln](../worlds-and-islands.md).
Der Eintrag erscheint nur, wenn Ihnen mindestens eine Welt zur Verfügung steht; das Öffnen von Welten setzt das Recht **Zugriff auf alle Welten** voraus.

## Add-ons

**Add-ons** öffnet ein Menü mit den installierten Add-ons, die eigene Seiten haben, zum Beispiel **DMS**, siehe [Dokumente (DMS)](../dms.md).
Wie Sie Add-ons installieren und konfigurieren, beschreibt die [Add-on-Verwaltung](../../admin/addons.md).

## Upgrade

Bei einem kostenlosen Abonnement oder einem Testabonnement öffnet der violette Button **Upgrade** die Seite **Lizenzen**, siehe [Lizenzen](../../admin/licenses.md#der-button-upgrade).
Der Button erscheint nur für Benutzer mit dem Recht **Lizenzen verwalten**.
Er ist ausgeblendet, solange ein Banner zu Karenzzeit oder Ablauf angezeigt wird, und bei gekauften Abonnements.

## Verlauf {#history}

**Verlauf** öffnet ein Popup mit der Überschrift **Zuletzt geändert**.
Es listet die drei letzten Änderungen im aktiven Mandanten, jeweils mit Art der Änderung (zum Beispiel *Daten gesetzt:*), Objekt, Benutzer und Zeitpunkt.
**Vollständigen Verlauf anzeigen** öffnet die Verlaufsseite des Mandanten, auf der Sie nach **Änderungstyp**, **Geändert von** und **Betroffene Kategorien** filtern können.

![Das geöffnete Popup History mit der Überschrift „Last changed“, drei Einträgen „Set data:“ für die Objekte „Büro MKT 01“ und „HQ - EG“, jeweils von admin mit Datum und Uhrzeit, und dem Link „Show complete History“.](../../img/user/basics/top-bar-history.png)

Den Verlauf eines einzelnen Objekts zeigt das Widget **Verlauf** auf der [Objektdetailseite](object-details.md), siehe [Objekt-Tools](object-tools.md).

## Hilfe

Das Fragezeichen-Symbol öffnet ein Menü mit zwei Einträgen:

- **Anleitung erkunden** öffnet ein Seitenfenster mit allen [Schnelltouren](quick-tours.md) zum Nachlesen.
- **Dokumentation** öffnet die Dokumentation von i-doit up in einem neuen Browser-Tab.

![Das geöffnete Hilfe-Menü mit den Einträgen Explore guide und Documentation.](../../img/user/basics/top-bar-help.png)

## Sprache

Die Sprachauswahl zeigt die aktive Sprache (**EN** oder **DE**).
Das Menü bietet **English - EN** und **Deutsch - DE**.

Ihre Wahl wird als Einstellung **Sprache** Ihres Benutzerkontos gespeichert und gilt auf jedem Gerät, an dem Sie sich anmelden.
Es ist dieselbe Einstellung wie in Ihrem [Profil](profile.md); dort gibt es zusätzlich **Browserstandard**.

![Das geöffnete Sprachmenü mit den Einträgen „English - EN“ (ausgewählt) und „Deutsch - DE“.](../../img/user/basics/top-bar-language.png)

## View Mode Menu

Das Symbol mit den waagerechten Linien (Beschriftung **View Mode Menu**) stellt die Zeilendichte von Tabellen ein:

- **Kompakt**: kleinere Zeilen, mehr Einträge auf dem Bildschirm.
- **Komfortabel**: größere Zeilen. Das ist die Vorgabe.

Ein Häkchen zeigt den aktiven Modus, und das Symbol ändert sich mit.
Die Wahl wird in Ihrem Browser gespeichert, nicht in Ihrem Benutzerkonto: In einem anderen Browser oder an einem anderen Rechner beginnen Sie wieder mit **Komfortabel**.

![Das geöffnete View Mode Menu mit den Einträgen Compact und Comfortable; Comfortable trägt ein Häkchen.](../../img/user/basics/top-bar-view-mode.png)

## Benutzermenü

Der runde Avatar ganz rechts zeigt den ersten Buchstaben Ihres Namens und öffnet das [Benutzermenü](user-menu.md) mit **Feedback geben**, **Einstellungen** und **Abmelden**.

## Weiterführende Informationen

- [Mandantenwechsler](tenant-switcher.md)
- [Benutzermenü](user-menu.md)
- [Schnelltouren](quick-tours.md)
- [Ihr Profil](profile.md)
- [Lizenzen](../../admin/licenses.md)
