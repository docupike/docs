# Lizenzen

Die Seite **Lizenzen** zeigt die Lizenzen Ihrer Instanz, die gekauften Produkte und die Metriken mit ihrer aktuellen Nutzung.
Diese Seite erklärt, was die Seite zeigt und welche Buttons sie bietet.

Eine Lizenz besteht aus **Metriken**.
Eine Metrik ist entweder ein Limit, zum Beispiel die Anzahl der Benutzer, oder eine Funktion, die enthalten ist oder nicht, zum Beispiel die [mobile Oberfläche](../user/mobile.md) oder das [Whitelabeling](whitelabeling.md).

## Benötigte Rechte

Um die Seite **Lizenzen** zu öffnen, brauchen Sie das Recht **Lizenzen verwalten** in den Rechten **Administration**.
Die Administratorrolle hat dieses Recht von Anfang an.
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Seite Lizenzen öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **Administration > Lizenzen**.

<!-- REVIEW (`cpm358`, 2026-12-10): Die beiden Screenshots unten stammen von der Doku-Instanz mit Lizenz-Attrappe (4.0.0-rc.4, englische Oberfläche). Der Lizenzname ist unkenntlich gemacht, und jedes Limit zeigt „–/∞“, weil die Attrappe keine Nutzung meldet. Beide Screenshots vor der Veröffentlichung mit einer echten Lizenz neu aufnehmen. -->

![Die Seite Licenses in den Einstellungen von i-doit up. Neben der Überschrift „Licenses“ stehen die Buttons „Open shop“, „Refresh now“ und „Push usage now“. Der Abschnitt „Licenses“ listet eine Lizenz mit „Active from“ und „Active to“ (open-ended); ihr Name ist unkenntlich gemacht. Darunter folgen der Abschnitt „Purchased products“ mit dem Text „No products purchased under this subscription yet.“ und der Abschnitt „Metrics“ mit einem Suchfeld und den Spalten „Metric“ und „Status“.](../img/admin/licenses.png)

Die Seite enthält die folgenden Abschnitte:

| Abschnitt | Inhalt |
|---|---|
| **Lizenzen** | Die Lizenzen Ihres Abonnements mit **Lizenz**, **Gültig ab** und **Gültig bis**. Eine Lizenz ohne Enddatum zeigt _unbefristet_. Ohne Lizenz zeigt der Abschnitt _Keine aktiven Lizenzen._ |
| **Gekaufte Produkte** | Die Produkte Ihres Abonnements mit **Produkt**, **Variante**, **Gültigkeit**, **Menge** und **Status** (_aktiv_, _geplant_, _abgelaufen_). Angezeigt werden nur aktive Produkte; mit **Alle anzeigen** sehen Sie auch geplante und abgelaufene. |
| **Metriken** | Jede Metrik Ihrer Lizenz mit ihrem **Status**, siehe [Metrik-Tabelle lesen](#metrik-tabelle-lesen). Mit **Metriken durchsuchen** filtern Sie die Liste. Metriken, die nicht zu i-doit up gehören, zum Beispiel Metriken von Add-ons, stehen gesammelt unter der Tabelle bei **Weitere Metriken** (mit ihrer Anzahl); klicken Sie auf **Zeigen**, um die Liste zu öffnen. |
| **Gemeldete Nutzung** | Zunächst zugeklappt; klicken Sie auf **Zeigen**. Die rohen Nutzungswerte, die der Lizenzdienst erfasst hat, in den Spalten **Aktuelle Instanz** und **Gesamtnutzung** (Ihr gesamtes Abonnement), mit **Zuletzt gemeldet am**. Ein Wert, den der Lizenzdienst nicht kennt, ist als _nicht erkannt_ markiert. Vor der ersten Meldung zeigt der Abschnitt _Diese Instanz hat noch keine Nutzung gemeldet._ |

Die Seite bietet diese Buttons:

| Button | Was er tut |
|---|---|
| **Jetzt aktualisieren** | Holt die Lizenzdaten erneut ab. i-doit up bestätigt mit _Anfrage akzeptiert_; die Aktualisierung läuft wenige Augenblicke später. |
| **Nutzung jetzt senden** | Meldet die aktuelle Nutzung. Auch das läuft wenige Augenblicke später. |

Solange ein Limit überschritten oder die Lizenz ungültig ist, zeigt oben auf der Seite ein Hinweis den Status: **Lizenzlimit überschritten** bzw. **Lizenz ungültig**.

### Metrik-Tabelle lesen

![Die Metrik-Tabelle auf der Seite Licenses. Jede Zeile zeigt den Schlüssel einer Metrik, zum Beispiel „api-calls-per-day“, „objects“, „users“ oder „white-labeling“. Limits zeigen ein grünes Status-Symbol und „–/∞“, Funktionen ein grünes Häkchen. Unter der Tabelle steht der zugeklappte Abschnitt „Reported usage“ mit dem Button „Hide“.](../img/admin/licenses-metrics.png)

Die Spalte **Status** zeigt jede Metrik je nach Art:

| Anzeige | Bedeutung |
|---|---|
| Grünes oder rotes Kreissymbol und `genutzt/Limit` | Ein Limit. Das Symbol bedeutet **Innerhalb des Limits** (grün) oder **Limit überschritten** (rot); fahren Sie mit der Maus darüber, um den Text zu sehen. `∞` steht für unbegrenzt. `–` statt der Nutzung bedeutet, dass (noch) keine Nutzung gemeldet wurde. |
| Grünes Häkchen oder rotes Kreuz | Eine Funktion, die Ihre Lizenz enthält (_enthalten_) oder nicht enthält (_nicht enthalten_). |
| Aufklapp-Button vor dem Namen | Eine Metrik, die aus mehreren Werten berechnet wird. Klicken Sie auf den Button, um die Werte zu sehen: Jede Zeile zeigt die Nutzung und, wenn ein Wert mehrfach zählt, `Nutzung × Gewicht = Ergebnis`. |

Überschrittene Metriken stehen immer oben.
Die Spalte **Metrik** zeigt den Namen der Metrik, siehe [Metriken von i-doit up](#metriken-von-i-doit-up).

## Metriken von i-doit up

Die folgende Tabelle erklärt jede Metrik von i-doit up: ihren Schlüssel, den Namen, den i-doit up dafür anzeigt, und was gezählt oder abgedeckt wird.

| Schlüssel | Name | Art | Bedeutung |
|---|---|---|---|
| `objects` | Objekte | Limit | Die Anzahl der Objekte in dieser Instanz, über alle Mandanten. Archivierte und gelöschte Objekte zählen mit, solange sie existieren. |
| `object-bucket` | Objekte | Berechnetes Limit | Die Objekte mehrerer Produkte zusammen, zum Beispiel mehrerer Instanzen. Klappen Sie die Zeile auf, um die Anteile zu sehen. |
| `users` | Benutzer | Limit | Die Anzahl der Benutzerkonten, einschließlich System- und API-Benutzer. |
| `tenants` | Mandanten | Limit | Die Anzahl der [Mandanten](tenants.md). |
| `classes` | Benutzerdefinierte Klassen | Limit | Die Anzahl der aktiven Klassen, die Sie selbst angelegt haben. |
| `categories` | Benutzerdefinierte Kategorien | Limit | Die Anzahl der aktiven benutzerdefinierten Kategorien. |
| `properties` | Benutzerdefinierte Attribute | Limit | Die Anzahl der aktiven Attribute, ohne die internen Attributtypen für verknüpfte Einträge und dynamische Werte. |
| `reports` | Berichte | Limit | Die Anzahl der aktiven Berichte. |
| `api-tokens` | API-Tokens | Limit | Die Anzahl der [App-Tokens](app-tokens.md) aller Benutzer. |
| `api-calls-per-day` | API-Aufrufe pro Tag | Limit | Die Anzahl der API-Aufrufe des laufenden Tages (Serverzeit); der Zähler beginnt um Mitternacht neu. |
| `rights` | Rechteverwaltung | Funktion | Die Seiten **Benutzergruppen**, **Rollen**, **Rechte**, **Berechtigungen** und **Zwei-Faktor-Authentifizierung** sowie das Zuweisen von Rollen, Gruppen und Mandanten an Benutzer. |
| `csv` | CSV-Import und -Export | Funktion | Der CSV-Import. |
| `required-properties` | Pflichtattribute | Funktion | Attribute im [Kategorie-Generator](category-builder.md) als Pflicht markieren. |
| `validation` | Validierung | Funktion | [Validierungsregeln](attribute-validation.md) für Attribute. |
| `mobile-ui` | Mobile Oberfläche | Funktion | Die [mobile Oberfläche](../user/mobile.md). |
| `white-labeling` | Whitelabeling | Funktion | Die Seite [Whitelabeling](whitelabeling.md). |

Metriken von Add-ons erscheinen unter **Weitere Metriken**.

<!-- REVIEW (`cpm358`, 2026-12-10): Tabelle aus dem Code von 4.0.0-rc.5 abgeleitet (`IdoitGroupLicenseBundle/Usage/UsageChecker/*.php`, `IdoitGroupLicenseBundle/README.md`, `AnalyticsBundle/MetricType/LicensedType.php`). Ob `csv` auch den CSV-Export abdeckt, ist im Code nicht erkennbar (nur der Import-Button prüft `i-doit:csv`, `pages/Import/components/Trigger.js:46`). -->

## Weiterführende Informationen

- [Add-on-Verwaltung](addons.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Whitelabeling](whitelabeling.md)
- [Mobile Oberfläche](../user/mobile.md)
