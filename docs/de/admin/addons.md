# Add-on-Verwaltung

<!-- REVIEW (`cpm358`, 2026-12-09): für i-doit up 4.0 neu geschrieben, aus dem Code von `4.0.0-rc.5` (`AddonBundle`, `docs/framework/licensing.md` „Add-on management page“). Die bisherige Seite beschrieb die Liste „Add-ons“ im Benutzermenü mit Installieren/Deinstallieren und Testversionen; in 4.0 ist diese Liste standardmäßig abgeschaltet (`DOCU_LEGACY_ADDONS_ENABLED=false`). -->

Add-ons erweitern i-doit up um zusätzliche Funktionen.
Sie können Menüeinträge, Widgets, Inseln, CMDB-Kategorien, Rechte und API-Endpunkte hinzufügen.
Diese Seite erklärt, wie Add-ons auf Ihre Instanz kommen und wie Administratoren sie auf der Seite **Add-on-Verwaltung** ein- und ausschalten.

## So kommen Add-ons auf Ihre Instanz

Add-ons sind Teil Ihres Abonnements.
Sie kaufen sie im i-doit-Shop, siehe [Lizenzen](licenses.md#seite-lizenzen-offnen).
Ein gekauftes Add-on wird automatisch auf Ihrer Instanz installiert.
Bis die Installation abgeschlossen ist, steht das Add-on mit dem Status _Noch nicht installiert_ in der Liste.

<!-- REVIEW: Selbst betriebene Instanzen registrieren Add-ons mit dem Konsolenbefehl `docu:addons:register` (siehe `admin/flows/self-hosting.md`, `admin/mcp.md`). Ob die automatische Installation auch für selbst betriebene Instanzen gilt, ist offen. -->

## Benötigtes Recht

Für die Seite **Add-on-Verwaltung** benötigen Sie das Recht **Verwalten** im Rechtebereich **Add-ons** von i-doit up.
Die Administratorrolle hat dieses Recht.
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Seite Add-on-Verwaltung öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **Administration > Add-on-Verwaltung**.

![Die Seite Add-on-Verwaltung in den Einstellungen von i-doit up. Die Tabelle hat die Spalten „Add-on“, „Description“, „Status“ und „Action“. Sie enthält das DMS Add-on von i-doit mit dem Hinweis „Not in subscription“, dem Status „Enabled“ und dem Button „Disable“. Über der Tabelle steht der Button „Refresh“.](../img/admin/addon-management.png)

<!-- REVIEW: Screenshot von der Doku-Instanz mit Lizenz-Attrappe (09.12.2026). Das DMS-Add-on zeigt „Not in subscription“, weil die Attrappe keine Produkte verkauft; durch einen Screenshot mit regulärem Abonnement ersetzen, falls der Hinweis hier verwirrt. -->

Die Tabelle listet jedes Add-on Ihres Abonnements und jedes auf der Instanz installierte Add-on:

| Spalte | Inhalt |
|---|---|
| **Add-on** | Name und Hersteller. Der Hinweis _Nicht im Abonnement_ kennzeichnet ein installiertes Add-on, das Ihr Abonnement nicht (mehr) enthält. Der Hinweis _Eingestellt_ kennzeichnet ein Add-on, das nicht mehr angeboten wird. |
| **Beschreibung** | Kurzbeschreibung des Add-ons. |
| **Status** | _Aktiviert_, _Deaktiviert_ oder _Noch nicht installiert_. |
| **Aktion** | **Aktivieren** oder **Deaktivieren**. |

Klicken Sie auf **Aktualisieren**, um die Lizenz abzuholen und die Liste neu zu lesen, zum Beispiel nach einem Kauf.

## Add-on aktivieren oder deaktivieren

1. Öffnen Sie **Administration > Add-on-Verwaltung**.
2. Klicken Sie in der Zeile des Add-ons auf **Aktivieren** oder **Deaktivieren**.
3. Beim Deaktivieren bestätigen Sie den Dialog **Add-on deaktivieren?** mit **Deaktivieren**.

Ein deaktiviertes Add-on behält seine Daten.
Seine Seiten und Menüeinträge verschwinden, bis Sie es wieder aktivieren.
Die Änderung ist ohne Neuladen der Seite sichtbar.

Aktivieren können Sie ein Add-on nur, wenn es auf der Instanz installiert und Teil Ihres Abonnements ist.
Ist Ihre Lizenz nicht aktiv, zeigt die Seite _Ihre Lizenz ist nicht aktiv, daher können Add-ons nicht aktiviert werden_ mit einem Link **Zu den Lizenzen**.
Deaktivieren funktioniert immer.

## Rechte von Add-ons

Add-ons steuern den Zugriff auf ihre Funktionen mit dem normalen Rechtesystem.
Nach der Installation erscheinen die Rechte eines Add-ons in der Rechteverwaltung unter **Add-ons**.
Vergeben Sie sie an Benutzer, Gruppen oder Rollen wie andere Rechte.
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Weiterführende Informationen

- [Lizenzen](licenses.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Flows-Add-on](flows.md)
- [Model Context Protocol (MCP)](mcp.md)
- [Suite+-Bridge](suite-plus.md)
