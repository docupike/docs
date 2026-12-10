# Export und Import

<!-- REVIEW (`cpm358`, 2026-12-10): Not verified against i-doit up 4.0: the Flows add-on is not installed on the 4.0 documentation instance (GET /api/v2/addon lists only the DMS add-on) and its source is not part of the up 4.0.0-rc.5 code. Only the touchpoints with the core UI were checked (Add-ons menu in the top bar, widgets panel on the object page, Settings > Rights > Add-on rights) and match 4.0. Text, field names and screenshots are from the 3.3 release of the add-on; please confirm with the current add-on version. -->

Sie können Flows in eine JSON-Datei exportieren und wieder importieren, zum Beispiel um Flows in eine andere i-doit-up-Instanz zu übertragen oder als Sicherung.
Diese Seite beschreibt beide Schritte.

## Flows exportieren

1. Markieren Sie in der Übersicht die Flows über die Kontrollkästchen.
2. Klicken Sie auf **Exportieren**.

i-doit up lädt die markierten Flows als JSON-Datei herunter.

## Flows importieren

1. Klicken Sie in der Übersicht auf **Importieren**.
2. Wählen Sie eine JSON-Datei, die aus Flows exportiert wurde.

Importierte Flows:

- sind **Inaktiv**, damit Sie sie prüfen können, bevor Sie sie aktivieren,
- laufen als **Standard-Flow-Benutzer**, weil der Flow Operator der Quellinstanz nicht importiert wird,
- erscheinen im [Verlauf](logs-history.md#verlauf) als **Importiert**.

Eine Meldung unten links zeigt das Ergebnis.
Bei mehreren Flows zeigt sie den Fortschritt und dann, wie viele Flows importiert wurden.
**Details anzeigen** listet jeden Flow mit **Öffnen** auf und fehlgeschlagene Flows mit **Erneut versuchen**.

## Weiterführende Informationen

-   [Flows](../flows.md)
-   [Flows erstellen und bearbeiten](create.md#flow-operator)
