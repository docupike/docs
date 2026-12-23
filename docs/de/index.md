# i-doit-Dokumentation

Diese Dokumentation beschreibt, wie Sie i-doit up installieren, nutzen und verwalten.
Sie beginnt mit den Neuerungen des aktuellen Release und zeigt dann, wo Sie anfangen und wie die Handbücher aufgebaut sind.

## Neu in i-doit up 4.1.0

- **Time-Travel-Add-on**: Das Time-Machine-Add-on heißt jetzt Time Travel.
    Es speichert die Änderungen an Ihren Objekten, zeigt ein Objekt so, wie es zu einem früheren Zeitpunkt war, und stellt frühere Versionen und gelöschte Objekte wieder her, siehe [Time-Travel-Add-on](admin/time-travel.md).

## Neu in i-doit up 4.0.0

- **Lizenzen**: Die neue Seite **Lizenzen** zeigt Ihre Lizenzen, die gekauften Produkte und die Metriken mit ihrer aktuellen Nutzung, siehe [Lizenzen](admin/licenses.md).
    Sie ersetzt die bisherige Abonnement-Seite.
- **Add-on-Verwaltung**: Administratoren schalten die Add-ons der Instanz auf einer Seite ein und aus, siehe [Add-on-Verwaltung](admin/addons.md).
    Die Liste der Add-ons im Benutzermenü entfällt.
- **Mobile Oberfläche**: i-doit up hat eine eigene Oberfläche für Smartphones und Tablets, mit der Sie Objekte suchen, bearbeiten und anlegen sowie in Standorten und Netzen navigieren, siehe [Mobile Oberfläche](user/mobile.md).
- **Beziehungen** verbinden Objekte; Beziehungsregeln legen sie aus Attributen an, und Benutzer ergänzen eigene, siehe [Beziehungen](user/basics/relations.md).
- **Whitelabeling** passt das Logo, die Anmeldeseite und den Feedback-Link im Benutzermenü an Ihre Marke an, siehe [Whitelabeling](admin/whitelabeling.md).
- **Drag & Drop für Standorte** verschiebt Objekte im Standortbaum mit der Maus, nach einer Bestätigung, siehe [Standorte](user/basics/locations.md#objekte-per-drag-drop-verschieben).
- **Widgets pro Benutzer**: Jeder Benutzer wählt, welche Widgets auf der Objektseite erscheinen und in welcher Reihenfolge, siehe [Objektdetailseite](user/basics/object-details.md#widgets).
- **CMDB-Explorer-Add-on (Beta)**: Das neue Add-on zeigt ein Objekt und seine Beziehungen als interaktiven Graphen, siehe [CMDB-Explorer](user/cmdb-explorer.md).
- **DMS-Add-on**: Das neue Add-on bringt das Dokumentenmanagementsystem DMS in i-doit up, damit Sie Dokumente ablegen, teilen, freigeben und Objekten zuordnen, siehe [DMS-Add-on](user/dms.md).
- **Documents-Creator-Add-on**: Das neue Add-on erstellt PDF-Dokumente aus Ihren CMDB-Daten, verwendet sie als Vorlage wieder und versendet sie per E-Mail nach Zeitplan, siehe [Documents Creator](user/documents-creator.md).
- **Flows-Add-on**: Das neue Add-on automatisiert wiederkehrende Aufgaben: Ein Flow reagiert auf einen Auslöser, etwa einen Button an einem Objekt, einen Zeitplan oder eine Änderung in der CMDB, und führt Aktionen aus, siehe [Flows](user/flows.md).
- **JDisc-Add-on**: Das neue Add-on übernimmt die von JDisc Discovery gefundenen Geräte über eine JDisc Bridge in Ihre CMDB, siehe [JDisc-Add-on](admin/jdisc.md).
- **MCP-Add-on**: Mit dem neuen Add-on liest und bearbeitet ein KI-Client wie Claude Ihre CMDB über das Model Context Protocol, siehe [Model Context Protocol (MCP)](admin/mcp.md).
- **UPSCAN-Add-on**: Der neue Inventarscanner für Windows scannt Computer in Ihrem Netz und exportiert sie nach i-doit up, siehe [UPSCAN](admin/upscan.md).
- **Zammad-Add-on**: Mit dem neuen Add-on legen Sie Zammad-Tickets direkt an einem Objekt an und sehen an jedem Objekt, welche Tickets es betreffen, siehe [Zammad-Integration](admin/zammad.md).

Neu beschrieben ist außerdem [Data Protection](user/gdpr.md).

## Erste Schritte

- [Installationsanleitung](installation/index.md) beschreibt, wie Sie i-doit up auf Ihrem eigenen Server installieren.
- [Erste Anmeldung](user/login.md) zeigt, wie Sie sich zum ersten Mal anmelden.
- [Schnelltouren](user/basics/quick-tours.md) stellen die Oberfläche Schritt für Schritt vor.
- [Einstieg in die Dokumentation](user/usecases/how-to-start.md) schlägt einen Weg für Ihre erste Dokumentation vor.

## Aufbau der Dokumentation

Die Reiter oben gruppieren die Seiten nach Aufgabe:

- **Installationsanleitung** beschreibt, wie Sie i-doit up installieren.
- **Benutzerhandbuch** erklärt die tägliche Arbeit: Objekte, Klassen und Standorte, den Finder, Berichte, Welten und Inseln, Dokumente, Flows, Importe und Anwendungsfälle.
- **Administratorhandbuch** fasst alles zusammen, wofür Administratorrechte nötig sind: CMDB-Konfiguration, Benutzer und Zugriff, Mandant und Abonnement, Daten sowie Integrationen wie Add-ons, MCP und n8n.
- **Entwicklerhandbuch** beschreibt, wie Sie Add-ons entwickeln.

Jede Seite ist in sich abgeschlossen.
Die Liste "Siehe auch" am Ende jeder Seite verlinkt verwandte Themen.

## Siehe auch

- [Objekte](user/basics/objects.md)
- [Finder](user/finder/finder.md)
- [Klassenreferenz](user/basics/class-reference/index.md)
- [Model Context Protocol (MCP)](admin/mcp.md)
- [n8n-Integration](admin/n8n.md)
