# Leere Zustände

Ein **leerer Zustand** ist das, was i-doit up statt eines Inhalts anzeigt, wenn es nichts anzuzeigen gibt: eine Suche ohne Treffer, eine Kategorie ohne Einträge, eine Seite, die es nicht gibt.
Die meisten leeren Zustände erklären, warum der Bereich leer ist, und bieten einen Button an, der weiterhilft.

Diese Seite listet die leeren Zustände auf, die Ihnen bei der normalen Arbeit begegnen.
Die Texte folgen der deutschen Oberfläche.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`components/EmptyObjectsTable`, `modules/Errors`, `pages/Network/components/MissingNetworkBanner`, `modules/ObjectDetails/containers/Multivalue/CreateNewOnboarding.js`, `modules/TenantsSelect`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Entfernt, weil im Code und in den Übersetzungen nicht vorhanden: „No saved searches yet“, „No reports yet“ und „You do not have access to this page“ samt Texten. Die Texte der 404-Seite wurden korrigiert. -->

## No objects found (Finder und andere Objekttabellen)

Erscheint im [Finder](../finder/finder.md), in den [Standorten](locations.md) und in anderen Objekttabellen, wenn Suche oder Filter kein Objekt liefern.

- **Überschrift:** *Keine Objekte gefunden*
- **Text:** *Überprüfen Sie Ihre Suchbegriffe oder löschen Sie Ihre Suche, um es erneut zu versuchen.*
- **Button:** **Filter löschen** setzt Suche und [Filter](../finder/set-filter.md) der Tabelle zurück.

![Der Finder nach einer Suche ohne Treffer: die Klassenliste zeigt „All objects 0“, der Tabellenbereich eine Illustration mit Lupe, die Überschrift „No objects found“, den Text „Check your search terms or clear your search to try again.“ und den Button „Clear filters“.](../../img/user/basics/empty-no-objects.png)

## Mehrwertige Kategorie ohne Einträge

Erscheint auf der [Objektdetailseite](object-details.md), wenn eine mehrwertige Kategorie noch keinen Eintrag hat, zum Beispiel **DHCP-Bereiche**, **Verträge** oder **Speicher**.

- **Überschrift:** *Definieren Sie …* mit dem Namen der Kategorie, zum Beispiel *Definieren Sie DHCP-Bereiche*
- **Text:** Für dieses Objekt sind noch keine Einträge in dieser Kategorie definiert, verbunden mit der Aufforderung, den ersten Eintrag anzulegen.
- **Button:** **Neuer Eintrag** öffnet den Dialog für den ersten Eintrag.

Das Bild auf der Seite [DHCP-Bereiche](dhcp-scopes.md) zeigt diesen leeren Zustand.

## Missing network definition

Erscheint an einem Netzwerk-Objekt in den Tabs und Kategorien, die eine Netzwerkdefinition brauchen, zum Beispiel **IP-Adressen**, solange die Kategorie **Netzwerkdefinition** leer ist.
Siehe [IP-Adressverwaltung](ipam.md#netzwerkdefinition-ist-voraussetzung).

- **Überschrift:** *Fehlende Netzwerkdefinition*
- **Text:** *Bitte geben Sie zuerst die Netzwerkdefinition ein, um IP-Adressen erstellen zu können.* (mit dem Namen der jeweiligen Kategorie)
- **Button:** **Hinzufügen** öffnet die Netzwerkdefinition.

## Tabellen ohne Daten

Manche Tabellen zeigen statt Zeilen nur eine Textzeile:

| Text | Wo |
|---|---|
| *Keine Ergebnisse gefunden* | Berichtsmanager ohne Berichte, mehrwertige Tabellen nach einer Suche. |
| *Leider keine Daten verfügbar* | Tabellen auf der Seite Netzwerke, zum Beispiel ein Netzwerk ohne Subnetze. |
| *Keine Daten verfügbar* | Widgets einer Welt ohne Daten, zum Beispiel in der [Lizenz-Welt](../license-world-and-island.md). |
| *Keine Ergebnisse für „…“ gefunden. Versuchen Sie, Ihre Suche anzupassen.* | Suche innerhalb eines Objekts (**Suche in …** auf der Objektdetailseite). |

## Seite nicht gefunden (404)

Erscheint, wenn eine Adresse zu keiner Seite führt, zum Beispiel bei einer vertippten URL oder einem Objekt, das es nicht mehr gibt.

- **Überschrift:** *Leider konnten wir Ihre Seite nicht finden*
- **Text:** *Die von Ihnen angeforderte Seite ist nicht verfügbar. Bitte überprüfen Sie Ihre URL und versuchen Sie es erneut. (Code: 404)*
- **Button:** **Zurück zum Finder**

![Die 404-Seite: eine Illustration eines Detektivs mit Lupe, die Überschrift „Sorry, we could not find your page“, der Text „The page you requested is not available. Please check your URL and try again. (Code: 404)“ und der Button „Back to Finder“.](../../img/user/basics/empty-404.png)

## Keine Berechtigung (403)

Erscheint, wenn Sie eine Seite oder ein Objekt öffnen, für das Ihnen das Recht oder die Berechtigung fehlt.
Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).

- **Überschrift:** *Das dürfen Sie nicht sehen!*
- **Text:** *Sie haben keine Berechtigung, auf diese URL zuzugreifen. Wenden Sie sich an Ihren Administrator, um erweiterte Berechtigungen anzufordern. (Code: 403)*
- **Button:** **Zurück zum Finder**

## Kein Mandant zugewiesen

Erscheint, wenn Ihr Benutzerkonto keinem Mandanten zugewiesen ist.
Siehe [Zwischen Mandanten wechseln](tenant-switcher.md#kein-mandant-zugewiesen).

- **Überschrift:** *Kein Mandant zugewiesen*
- **Text:** *Ihr Benutzerkonto ist keinem Mandanten zugewiesen, daher können Sie auf keine Objekte zugreifen.*
- Mit administrativen Rechten: *Gehen Sie zu den Einstellungen oder wenden Sie sich für weitere Unterstützung an Ihren Administrator.* und der Link **Zu den Anwendungseinstellungen gehen**.
- Sonst: *Wenden Sie sich für weitere Unterstützung an Ihren Administrator.*

## Unerwarteter Fehler

Erscheint als rotes Banner, wenn ein Teil der Seite mit einem unerwarteten Fehler abbricht.

- **Überschrift:** *Da ist etwas schiefgelaufen*
- **Text:** *i-doit up ist auf einen unerwarteten Fehler gestoßen. Bitte versuchen Sie, die Seite neu zu laden.*
- **Button:** **Seite neu laden**

Manche Bereiche zeigen in diesem Banner eine eigene Überschrift und einen eigenen Text statt der Standardtexte.

## Weiterführende Informationen

- [Finder](../finder/finder.md)
- [IP-Adressverwaltung](ipam.md)
- [Report Manager](../reporting/report-manager.md)
- [Benachrichtigungen](notifications.md), für kurze Meldungen nach einer Aktion
