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

Die Seite enthält die folgenden Abschnitte:

| Abschnitt | Inhalt |
|---|---|
| **Lizenzen** | Die Lizenzen Ihres Abonnements mit **Gültig ab** und **Gültig bis**. Eine Lizenz ohne Enddatum zeigt _unbefristet_. |
| **Gekaufte Produkte** | Die Produkte Ihres Abonnements mit **Produkt**, **Variante**, **Gültigkeit**, **Menge** und **Status** (_aktiv_, _geplant_, _abgelaufen_). Angezeigt werden nur aktive Produkte; mit **Alle anzeigen** sehen Sie auch geplante und abgelaufene. |
| **Metriken** | Jede Metrik Ihrer Lizenz mit ihrer Nutzung und dem Status **Innerhalb des Limits** oder **Limit überschritten**. Funktionen zeigen _enthalten_ oder _nicht enthalten_. Mit **Metriken durchsuchen** filtern Sie die Liste. |
| **Gemeldete Nutzung** | Die Nutzungswerte, die der Lizenzdienst für diese Instanz und für Ihr gesamtes Abonnement gespeichert hat, mit dem Zeitpunkt der letzten Meldung. |

Manche Metriken werden aus mehreren Werten berechnet, zum Beispiel aus den Objekten mehrerer Produkte.
Klicken Sie auf den Aufklapp-Button in der Zeile einer solchen Metrik, um zu sehen, wie sich der Wert zusammensetzt.

Die Seite bietet außerdem diese Buttons:

- **Jetzt aktualisieren** holt die Lizenz sofort beim Lizenzdienst ab.
- **Nutzung jetzt senden** meldet die aktuelle Nutzung sofort.
- **Shop öffnen** öffnet den i-doit-Shop für Ihr Abonnement in einem neuen Browser-Tab.
- **Vertrieb kontaktieren** öffnet die Kontaktseite des i-doit-Vertriebs.

## Metriken von i-doit up

Der Abschnitt **Metriken** zeigt jede Metrik mit dem Namen, den der Lizenzdienst liefert.
In Tooltips, Meldungen und Bannern verwendet i-doit up für seine eigenen Metriken die folgenden Namen:

| Metrik | Art |
|---|---|
| Objekte | Limit |
| Benutzer | Limit |
| Mandanten | Limit |
| Benutzerdefinierte Klassen | Limit |
| Benutzerdefinierte Kategorien | Limit |
| Benutzerdefinierte Attribute | Limit |
| Berichte | Limit |
| API-Tokens | Limit |
| API-Aufrufe pro Tag | Limit |
| Rechteverwaltung | Funktion |
| CSV-Import und -Export | Funktion |
| Pflichtattribute | Funktion |
| Validierung | Funktion |
| Mobile Oberfläche | Funktion |
| Whitelabeling | Funktion |

Metriken von Add-ons erscheinen unter **Weitere Metriken**.

<!-- REVIEW: Welche Metriken zu welchem Produkt oder Tarif gehören, legt der Shop bzw. das `SFM` fest, nicht i-doit up. Martin: Link auf Preisliste oder Shop ergänzen? -->

## Wenn ein Limit erreicht ist

i-doit up prüft die Lizenz immer dann, wenn Sie etwas anlegen, das eine Metrik begrenzt, zum Beispiel einen Benutzer, einen Mandanten, eine benutzerdefinierte Klasse, einen Bericht oder ein API-Token.

- Ist ein Limit erreicht oder eine Funktion nicht enthalten, ist der Button zum Anlegen deaktiviert.
    Sein Tooltip zeigt _{Metrik} ist nicht verfügbar_ und die aktuelle Nutzung, daneben steht der Link **Vertrieb kontaktieren**.
- Versuchen Sie es trotzdem, zeigt i-doit up die Meldung **Lizenzlimit erreicht**.

API-Tokens, Add-ons und andere Integrationen arbeiten in jedem Lizenzzustand weiter.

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
