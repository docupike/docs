# Lizenzen

<!-- REVIEW (`cpm358`, 2026-12-09): aus dem Code von i-doit up `4.0.0-rc.5` geschrieben (`IdoitGroupLicenseBundle`, `docs/framework/licensing.md`). Noch ohne Screenshots, weil die Doku-Instanz bisher keine Lizenz hat. Ersetzt „Abonnement, Abrechnung und Upgrade“ (`admin/subscription.md`); diese Seite beschreibt die in 4.0 entfernte Seite. -->

Ab i-doit up 4.0 kommt die Lizenz einer Instanz vom Lizenzdienst von i-doit.
Die Seite **Lizenzen** zeigt, was Ihr Abonnement enthält, wie viel davon Sie nutzen und ob ein Limit überschritten ist.
Diese Seite erklärt die Seite **Lizenzen**, die nötigen Rechte, was bei einem erreichten Limit passiert und wie Sie eine selbst betriebene Instanz mit dem Lizenzdienst verbinden.

## So funktioniert die Lizenzierung

i-doit up hat keine eigene Lizenzdatei.
Die Instanz holt ihre Lizenz regelmäßig beim Lizenzdienst von i-doit ab und speichert eine Kopie:

- Die Lizenz wird alle 5 Minuten aktualisiert.
- Die Nutzung der Instanz wird einmal pro Stunde gemeldet, zum Beispiel die Anzahl der Objekte, Benutzer und Mandanten.
- Ist der Lizenzdienst nicht erreichbar, arbeitet die Instanz bis zu 72 Stunden mit der gespeicherten Kopie weiter.

Eine Lizenz besteht aus **Metriken**.
Eine Metrik ist entweder ein Limit, zum Beispiel die Anzahl der Benutzer, oder eine Funktion, die enthalten ist oder nicht, zum Beispiel die [mobile Oberfläche](../user/mobile.md) oder das [Whitelabeling](whitelabeling.md).

## Benötigte Rechte

| Recht | Was es erlaubt |
|---|---|
| **Lizenzen verwalten** | Die Seite **Lizenzen** öffnen und den Button **Upgrade** in der oberen Leiste sehen. |
| **Shop** | Den Button **Shop öffnen** auf der Seite **Lizenzen** verwenden. |

Beide Rechte gehören zu den Rechten **Administration** von i-doit up.
Die Administratorrolle hat beide Rechte von Anfang an.
Benutzer ohne das Recht **Shop** sehen den Button **Shop öffnen**, er ist aber deaktiviert.
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Seite Lizenzen öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **Administration > Lizenzen**.

<!-- REVIEW: Der Screenshot der Seite Lizenzen braucht einen echten Lizenzdienst. Die Doku-Instanz läuft mit einer Lizenz-Attrappe (09.12.2026), die einen Demo-Lizenznamen und rohe Metrik-Schlüssel zeigt; ihre Screenshots eignen sich nicht zur Veröffentlichung. -->

<!-- REVIEW (`cpm358`, 2026-12-10): Die beiden Screenshots unten stammen von der Doku-Instanz mit Lizenz-Attrappe (4.0.0-rc.4, englische Oberfläche). Der Lizenzname ist unkenntlich gemacht, die Metriken zeigen ihre rohen Schlüssel, und jedes Limit zeigt „–/∞“, weil die Attrappe keine Nutzung meldet. Beide Screenshots vor der Veröffentlichung mit einer echten Lizenz neu aufnehmen. -->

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
| **Shop öffnen** | Öffnet den i-doit-Shop für Ihr Abonnement in einem neuen Browser-Tab. Sie sind im Shop automatisch angemeldet. Ohne das Recht **Shop** ist der Button deaktiviert. |
| **Jetzt aktualisieren** | Holt die Lizenz beim Lizenzdienst ab. i-doit up bestätigt mit _Anfrage akzeptiert_; die Aktualisierung läuft wenige Augenblicke später. |
| **Nutzung jetzt senden** | Meldet die aktuelle Nutzung an den Lizenzdienst. Auch das läuft wenige Augenblicke später. |

Solange ein Limit überschritten oder die Lizenz ungültig ist, erscheint oben auf der Seite ein Hinweis, siehe [Wenn ein Limit erreicht ist](#wenn-ein-limit-erreicht-ist).
Der Hinweis hat die Buttons **Vertrieb kontaktieren** und **Shop öffnen**.
**Vertrieb kontaktieren** öffnet die Kontaktseite des i-doit-Vertriebs in einem neuen Browser-Tab; der Button erscheint nur, wenn eine Vertriebsadresse konfiguriert ist.

### Metrik-Tabelle lesen

![Die Metrik-Tabelle auf der Seite Licenses. Jede Zeile zeigt den Schlüssel einer Metrik, zum Beispiel „api-calls-per-day“, „objects“, „users“ oder „white-labeling“. Limits zeigen ein grünes Status-Symbol und „–/∞“, Funktionen ein grünes Häkchen. Unter der Tabelle steht der zugeklappte Abschnitt „Reported usage“ mit dem Button „Hide“.](../img/admin/licenses-metrics.png)

Die Spalte **Status** zeigt jede Metrik je nach Art:

| Anzeige | Bedeutung |
|---|---|
| Grünes oder rotes Kreissymbol und `genutzt/Limit` | Ein Limit. Das Symbol bedeutet **Innerhalb des Limits** (grün) oder **Limit überschritten** (rot); fahren Sie mit der Maus darüber, um den Text zu sehen. `∞` steht für unbegrenzt. `–` statt der Nutzung bedeutet, dass (noch) keine Nutzung gemeldet wurde. |
| Grünes Häkchen oder rotes Kreuz | Eine Funktion, die Ihre Lizenz enthält (_enthalten_) oder nicht enthält (_nicht enthalten_). |
| Aufklapp-Button vor dem Namen | Eine Metrik, die aus mehreren Werten berechnet wird. Klicken Sie auf den Button, um die Werte zu sehen: Jede Zeile zeigt die Nutzung und, wenn ein Wert mehrfach zählt, `Nutzung × Gewicht = Ergebnis`. |

Überschrittene Metriken stehen immer oben.
Die Spalte **Metrik** zeigt den Namen, den der Lizenzdienst liefert.
Liefert der Lizenzdienst keinen Namen, zeigt die Spalte den Schlüssel der Metrik, zum Beispiel `api-calls-per-day`.

<!-- REVIEW (`cpm358`, 2026-12-10): Die Metrik-Tabelle fällt auf den rohen Schlüssel zurück (`build-metric-rows.ts:102`, `title: metric.title || raw?.title || key`), obwohl i-doit up übersetzte Namen für seine Metriken hat (`modules.license.metric-titles.*`, in Tooltips und Bannern über `licenseMetricTitle()` verwendet). Als Befund für die Entwicklung gemeldet. Ob der echte Lizenzdienst Namen liefert, ist nicht bekannt; mit der Attrappe zeigen alle Metriken ihre Schlüssel. -->

## Metriken von i-doit up

Die folgende Tabelle erklärt jede Metrik von i-doit up: den Schlüssel in der Metrik-Tabelle, den Namen, den i-doit up in Tooltips, Meldungen und Bannern verwendet, und was gezählt oder freigeschaltet wird.

| Schlüssel | Name | Art | Bedeutung |
|---|---|---|---|
| `objects` | Objekte | Limit | Die Anzahl der Objekte in dieser Instanz, über alle Mandanten. Archivierte und gelöschte Objekte zählen mit, solange sie existieren. Der Wert wird an den Lizenzdienst gemeldet; das Anlegen von Objekten sperrt i-doit up nicht. |
| `object-bucket` | Objekte | Berechnetes Limit | Das Objekt-Kontingent Ihres gesamten Abonnements. Der Lizenzdienst berechnet es aus den Objekten mehrerer Produkte, zum Beispiel mehrerer Instanzen. Klappen Sie die Zeile auf, um die Anteile zu sehen. i-doit up sperrt deswegen nichts. |
| `users` | Benutzer | Limit | Die Anzahl der Benutzerkonten, einschließlich System- und API-Benutzer. Geprüft beim Anlegen eines Benutzers. |
| `tenants` | Mandanten | Limit | Die Anzahl der [Mandanten](tenants.md). Geprüft beim Anlegen eines Mandanten. |
| `classes` | Benutzerdefinierte Klassen | Limit | Die Anzahl der aktiven Klassen, die Sie selbst angelegt haben (Klassen ohne Systemkonstante). Geprüft beim Anlegen einer Klasse. |
| `categories` | Benutzerdefinierte Kategorien | Limit | Die Anzahl der aktiven benutzerdefinierten Kategorien. Geprüft beim Anlegen einer Kategorie. |
| `properties` | Benutzerdefinierte Attribute | Limit | Die Anzahl der aktiven Attribute, ohne die internen Attributtypen für verknüpfte Einträge und dynamische Werte. Geprüft beim Anlegen eines Attributs. |
| `reports` | Berichte | Limit | Die Anzahl der aktiven Berichte. Geprüft beim Anlegen eines Berichts. |
| `api-tokens` | API-Tokens | Limit | Die Anzahl der [App-Tokens](app-tokens.md) aller Benutzer. Geprüft beim Hinzufügen einer App. |
| `api-calls-per-day` | API-Aufrufe pro Tag | Limit | Die Anzahl der API-Aufrufe des laufenden Tages (Serverzeit); der Zähler beginnt um Mitternacht neu. Ist das Limit erreicht, lehnt i-doit up weitere API-Aufrufe bis zum nächsten Tag mit dem HTTP-Status 403 ab. |
| `rights` | Rechteverwaltung | Funktion | Die Seiten **Benutzergruppen**, **Rollen**, **Rechte**, **Berechtigungen** und **Zwei-Faktor-Authentifizierung** sowie das Zuweisen von Rollen, Gruppen und Mandanten an Benutzer. Enthalten, solange Ihre Lizenz sie nicht ausdrücklich ausschließt. |
| `csv` | CSV-Import und -Export | Funktion | Der CSV-Import. |
| `required-properties` | Pflichtattribute | Funktion | Attribute im [Kategorie-Generator](category-builder.md) als Pflicht markieren. Enthalten, solange Ihre Lizenz sie nicht ausdrücklich ausschließt. |
| `validation` | Validierung | Funktion | [Validierungsregeln](attribute-validation.md) für Attribute. Enthalten, solange Ihre Lizenz sie nicht ausdrücklich ausschließt. |
| `mobile-ui` | Mobile Oberfläche | Funktion | Die [mobile Oberfläche](../user/mobile.md). |
| `white-labeling` | Whitelabeling | Funktion | Die Seite [Whitelabeling](whitelabeling.md). |

Metriken von Add-ons erscheinen unter **Weitere Metriken**.

<!-- REVIEW (`cpm358`, 2026-12-10): Tabelle aus dem Code von 4.0.0-rc.5 abgeleitet: Zähler in `IdoitGroupLicenseBundle/Usage/UsageChecker/*.php` und `IdoitGroupLicenseBundle/README.md` („Usage: the 13 keys“), Standardfunktionen `rights`, `required-properties`, `validation` (README „Enforcement“), `object-bucket` in `AnalyticsBundle/MetricType/LicensedType.php`, Durchsetzung von `api-calls-per-day` in `ApiBundle/Listener/ApiCallsCounterEventSubscriber.php`. Ob `csv` auch den CSV-Export abdeckt, ist im Code nicht erkennbar (nur der Import-Button prüft `i-doit:csv`, `pages/Import/components/Trigger.js:46`). -->

<!-- REVIEW: Welche Metriken zu welchem Produkt oder Tarif gehören, legt der Shop bzw. das `SFM` fest, nicht i-doit up. Martin: Link auf Preisliste oder Shop ergänzen? -->

## Wenn ein Limit erreicht ist

i-doit up prüft die Lizenz immer dann, wenn Sie etwas anlegen, das eine Metrik begrenzt, zum Beispiel einen Benutzer, einen Mandanten, eine benutzerdefinierte Klasse, einen Bericht oder ein API-Token.

- Ist ein Limit erreicht oder eine Funktion nicht enthalten, ist der Button zum Anlegen deaktiviert.
    Sein Tooltip zeigt _{Metrik} ist nicht verfügbar_ und die aktuelle Nutzung, daneben steht der Link **Vertrieb kontaktieren**.
- Versuchen Sie es trotzdem, zeigt i-doit up die Meldung **Lizenzlimit erreicht**.

API-Tokens, Add-ons und andere Integrationen arbeiten in jedem Lizenzzustand weiter.
Einzige Ausnahme ist die Metrik **API-Aufrufe pro Tag**: Ist ihr Limit erreicht, werden API-Aufrufe bis zum nächsten Tag abgelehnt.

### Karenzzeit

Überschreitet die Nutzung Ihres Abonnements ein Limit, kann der Lizenzdienst eine Karenzzeit gewähren.
Während der Karenzzeit sehen alle Benutzer in der oberen Leiste ein Banner mit dem Enddatum und den überschrittenen Metriken, zum Beispiel _Lizenzlimit überschritten — die Karenzzeit endet am …_.
Benutzer mit dem Recht **Lizenzen verwalten** erhalten im Banner den Button **Lizenz verwalten**, alle anderen Benutzer **Vertrieb kontaktieren**.

Ist die gespeicherte Lizenz älter als die oben genannten 72 Stunden, sehen Benutzer mit dem Recht **Lizenzen verwalten** ein Banner mit dem Zeitpunkt der letzten Aktualisierung und dem letzten Fehler.

Nach dem Ende der Karenzzeit zeigt i-doit up statt der Anwendung einen Hinweis über den ganzen Bildschirm:

| Hinweis | Bedeutung |
|---|---|
| **Lizenzlimit überschritten** | Die Karenzzeit ist abgelaufen und die Nutzung überschreitet die Lizenz weiterhin. |
| **Lizenz ungültig** | Das Abonnement hat keine aktive Lizenz. |
| **Keine Lizenz konfiguriert** | Die Instanz hat noch keine verwendbaren Lizenzinformationen. |

Administratoren öffnen die Seite **Lizenzen** direkt aus dem Hinweis mit **Lizenz verwalten**.
Andere Benutzer sehen _Bitte wenden Sie sich an Ihre Administratorin oder Ihren Administrator._

## Der Button Upgrade

Bei einem kostenlosen oder einem Test-Abonnement zeigt die obere Leiste den Button **Upgrade**.
Er öffnet die Seite **Lizenzen**.
Den Button sehen nur Benutzer mit dem Recht **Lizenzen verwalten**, und er ist ausgeblendet, solange das Banner zur Karenzzeit angezeigt wird.

## Selbst betriebene Instanz verbinden

<!-- REVIEW: Umgebungsvariablen aus `docker/.env.dist` von `4.0.0-rc.5`. Die Werte für Kunden (URL des Shops, woher der API-Schlüssel kommt) stehen nicht im Code; Martin/TechOps liefern. -->

Eine selbst betriebene Instanz braucht in ihrer Datei `.env` zwei Einstellungen, um den Lizenzdienst zu erreichen:

```
DOCU_IDOIT_GROUP_LICENSE_SERVER=<URL des Lizenzdienstes>
DOCU_IDOIT_GROUP_LICENSE_API_KEY=<API-Schlüssel dieser Instanz>
```

Ist einer der beiden Werte leer, hat die Instanz keine Lizenz und zeigt **Keine Lizenz konfiguriert**.

!!! warning "Update von i-doit up 3.x"
    Die Variablen `DOCU_LICENSE_TOKEN`, `DOCU_SFM_SERVER` und `DOCU_DEFAULT_LIMITS_*` früherer Versionen werden nicht mehr gelesen.
    Entfernen Sie sie und setzen Sie stattdessen die beiden Variablen oben.

Diese optionalen Einstellungen gibt es:

| Variable | Standard | Bedeutung |
|---|---|---|
| `DOCU_LICENSE_REFRESH_INTERVAL` | `300` | Sekunden zwischen zwei Aktualisierungen der Lizenz, mindestens `60`. |
| `DOCU_LICENSE_USAGE_INTERVAL` | `3600` | Sekunden zwischen zwei Nutzungsmeldungen, mindestens `60`. |
| `DOCU_LICENSE_OFFLINE_TOLERANCE_SECONDS` | `259200` | Wie lange die gespeicherte Lizenz gilt, wenn der Lizenzdienst nicht erreichbar ist (72 Stunden). |
| `DOCU_LICENSE_SALES_URL` | `https://i-doit.com` | Ziel der Links **Vertrieb kontaktieren**. Leer blendet die Links aus. |

Zwei Konsolenbefehle führen Aktualisierung und Nutzungsmeldung sofort aus:

```bash
php bin/console docu:license:refresh
php bin/console docu:license:usage:push --dry-run
```

Mit `--dry-run` wird die Nutzung nur ermittelt und ausgegeben, gesendet wird nichts.

## Weiterführende Informationen

- [Add-on-Verwaltung](addons.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Whitelabeling](whitelabeling.md)
- [Mobile Oberfläche](../user/mobile.md)
- [Installationsanleitung](../installation/index.md)
