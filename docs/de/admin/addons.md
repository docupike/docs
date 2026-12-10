# Add-on-Verwaltung

Add-ons erweitern i-doit up um zusätzliche Funktionen.
Sie können Menüeinträge, Widgets, Inseln, CMDB-Kategorien, Rechte und API-Endpunkte hinzufügen.
Diese Seite erklärt, wie Administratoren Add-ons auf der Seite **Add-on-Verwaltung** ein- und ausschalten.

## Benötigtes Recht

Für die Seite **Add-on-Verwaltung** benötigen Sie das Recht **Verwalten** im Rechtebereich **Add-ons** von i-doit up.
Die Administratorrolle hat dieses Recht.
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Seite Add-on-Verwaltung öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **Administration > Add-on-Verwaltung**.

![Die Seite Add-on-Verwaltung in den Einstellungen von i-doit up. Die Tabelle hat die Spalten „Add-on“, „Description“, „Status“ und „Action“. Sie enthält das DMS Add-on und Flows von i-doit sowie das suite plus Add-on von synetics, jeweils mit dem Status „Enabled“ und dem Button „Disable“. Über der Tabelle steht der Button „Refresh“.](../img/admin/addon-management.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Screenshot auf der Doku-Instanz neu aufgenommen (10.12.2026) mit den Add-ons DMS, Flows und suite plus. Er zeigt neben jedem Add-on den Hinweis „Not in subscription“ aus der Lizenzierung der Instanz, den diese Seite nicht beschreibt. Ein Zuschnitt auf lizenzierte Add-ons ist nicht möglich: Am 10.12.2026 zeigen alle drei Add-ons der Instanz den Hinweis. Auf einer Instanz mit passender Lizenz neu aufnehmen. -->

Die Tabelle listet die Add-ons der Instanz:

| Spalte | Inhalt |
|---|---|
| **Add-on** | Name und Hersteller. Der Hinweis _Eingestellt_ kennzeichnet ein Add-on, das nicht mehr angeboten wird. |
| **Beschreibung** | Kurzbeschreibung des Add-ons. |
| **Status** | _Aktiviert_ oder _Deaktiviert_. |
| **Aktion** | **Aktivieren** oder **Deaktivieren**. |

Klicken Sie auf **Aktualisieren**, um die Liste neu zu lesen.

## Add-on aktivieren oder deaktivieren

1. Öffnen Sie **Administration > Add-on-Verwaltung**.
2. Klicken Sie in der Zeile des Add-ons auf **Aktivieren** oder **Deaktivieren**.
3. Beim Deaktivieren bestätigen Sie den Dialog **Add-on deaktivieren?** mit **Deaktivieren**.

![Der Dialog „Disable add-on?“ auf der Seite Add-on management. Er lautet „DMS Add-on is switched off. Its pages and menu entries disappear until you enable it again.“ und bietet die Buttons „Disable“ und „Cancel“.](../img/admin/addon-management-disable-dialog.png)

i-doit up bestätigt die Änderung mit _Add-on aktiviert_ oder _Add-on deaktiviert_.
Meldet das Add-on selbst beim Umschalten einen Fehler, zeigt i-doit up _Add-on hat einen Fehler gemeldet_; die Änderung ist trotzdem gespeichert, prüfen Sie das Add-on.

Ein deaktiviertes Add-on behält seine Daten.
Seine Seiten und Menüeinträge verschwinden, bis Sie es wieder aktivieren.
Die Änderung ist ohne Neuladen der Seite sichtbar.

## Rechte von Add-ons

Add-ons steuern den Zugriff auf ihre Funktionen mit dem normalen Rechtesystem.
Nach der Installation erscheinen die Rechte eines Add-ons auf der Seite **Rechte** in der Gruppe **Add-on-Rechte**, mit einem Eintrag je Add-on, zum Beispiel **DMS Add-on** mit dem Recht **Access DMS**, **Flows** mit **Manage Flows** und **Select Flow Operator** oder **suite plus Add-on** mit **Manage settings**.
Vergeben Sie sie an Benutzer, Gruppen oder Rollen wie andere Rechte.
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Weiterführende Informationen

- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Flows-Add-on](flows.md)
- [Model Context Protocol (MCP)](mcp.md)
- [Suite+-Bridge](suite-plus.md)
