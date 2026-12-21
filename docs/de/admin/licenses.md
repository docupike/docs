# Lizenzen

Die Seite **Lizenzen** zeigt die Lizenzen Ihrer Instanz, die gekauften Produkte und die Metriken mit ihrer aktuellen Nutzung.
Diese Seite erklärt, was die Seite zeigt, welche Buttons sie bietet und wie Sie eine On-Premises-Installation lizenzieren.

Eine Lizenz besteht aus **Metriken**.
Eine Metrik ist entweder ein Limit, zum Beispiel die Anzahl der Benutzer, oder eine Funktion, die enthalten ist oder nicht, zum Beispiel der CSV-Import.

## Benötigte Rechte

Um die Seite **Lizenzen** zu öffnen, brauchen Sie das Recht **Lizenzen verwalten** in den Rechten **Administration**.
Die Administratorrolle hat dieses Recht von Anfang an.
Für **Shop öffnen** brauchen Sie zusätzlich das Recht **Shop** in den Rechten **Administration**.
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Seite Lizenzen öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **Administration > Lizenzen**.

![Die Seite "Lizenzen" in den Einstellungen von i-doit up. Neben der Überschrift "Lizenzen" stehen die Schaltflächen "Shop öffnen", "Jetzt aktualisieren" und "Nutzung jetzt senden". Der Abschnitt "Lizenzen" listet eine Lizenz mit "Gültig ab" und "Gültig bis" (unbefristet); ihr Name ist unkenntlich gemacht. Darunter folgen der Abschnitt "Gekaufte Produkte" mit einem Produkt im Status "aktiv" und der Abschnitt "Metriken" mit dem Suchfeld "Metriken durchsuchen", den Spalten "Metrik" und "Status" und Metriken wie "i-doit API calls per day" mit "0/∞".](../img/admin/licenses.png)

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
| **Shop öffnen** | Öffnet den Shop in einem neuen Browser-Tab. Ohne das Recht **Shop** ist der Button deaktiviert, sein Tooltip zeigt _Sie benötigen das Recht "Shop", um den Shop zu öffnen._ |
| **Jetzt aktualisieren** | Holt die Lizenzdaten erneut ab. i-doit up bestätigt mit _Anfrage akzeptiert_ und _Die Lizenzaktualisierung wurde akzeptiert und wird in Kürze ausgeführt._ |
| **Nutzung jetzt senden** | Meldet die aktuelle Nutzung an den Lizenzdienst. i-doit up bestätigt mit _Anfrage akzeptiert_ und _Die Nutzungsmeldung wurde akzeptiert und wird in Kürze ausgeführt._ |

Solange ein Limit überschritten oder die Lizenz ungültig ist, zeigt oben auf der Seite ein Hinweis den Status: **Lizenzlimit überschritten** bzw. **Lizenz ungültig**.

### Metrik-Tabelle lesen

![Der aufgeklappte Abschnitt "Weitere Metriken (43)" auf der Seite "Lizenzen" mit der Schaltfläche "Verstecken" und den Spalten "Metrik" und "Status". Jede Zeile zeigt den Namen einer Metrik, zum Beispiel "AI Documents Creator documents per month" mit einem grünen Status-Symbol und "0/∞" sowie "CMDB Explorer" und "CMDB Explorer: Dynamic view" mit einem grünen Häkchen.](../img/admin/licenses-metrics.png)

Die Spalte **Status** zeigt jede Metrik je nach Art:

| Anzeige | Bedeutung |
|---|---|
| Grünes oder rotes Kreissymbol und `genutzt/Limit` | Ein Limit. Das Symbol bedeutet **Innerhalb des Limits** (grün) oder **Limit überschritten** (rot); fahren Sie mit der Maus darüber, um den Text zu sehen. `∞` steht für unbegrenzt. `–` statt der Nutzung bedeutet, dass (noch) keine Nutzung gemeldet wurde. |
| Grünes Häkchen oder rotes Kreuz | Eine Funktion, die Ihre Lizenz enthält (_enthalten_) oder nicht enthält (_nicht enthalten_). |
| Aufklapp-Button vor dem Namen | Eine Metrik, die aus mehreren Werten berechnet wird. Klicken Sie auf den Button (**Aufschlüsselung von** und der Name der Metrik **anzeigen**), um die Werte zu sehen: Jede Zeile zeigt die Nutzung und, wenn ein Wert mehrfach zählt, `Nutzung × Gewicht = Ergebnis`. |

Überschrittene Metriken stehen immer oben.
Die Spalte **Metrik** zeigt den Namen der Metrik, siehe [Metriken von i-doit up](#metriken-von-i-doit-up).

## Metriken von i-doit up

Die folgende Tabelle erklärt jede Metrik von i-doit up.
Die Spalte **Name** zeigt den Namen genau so, wie ihn die Spalte **Metrik** anzeigt; die Namen sind in jeder Oberflächensprache englisch.
Die Spalte **Schlüssel** zeigt den Schlüssel, unter dem der Abschnitt **Gemeldete Nutzung** den Wert auflistet.
Funktionen haben dort keinen Wert.

| Name | Art | Schlüssel | Bedeutung |
|---|---|---|---|
| i-doit API calls per day | Limit | `i-doit:api-calls-per-day` | Die Anzahl der API-Aufrufe des laufenden Tages (Serverzeit); der Zähler beginnt um Mitternacht neu. |
| i-doit API tokens count | Limit | `i-doit:api-tokens` | Die Anzahl der [App-Tokens](app-tokens.md) aller Benutzer. |
| i-doit CSV import/export | Funktion | | Der CSV-Import. |
| i-doit custom categories count | Limit | `i-doit:categories` | Die Anzahl der aktiven benutzerdefinierten Kategorien. |
| i-doit custom classes count | Limit | `i-doit:classes` | Die Anzahl der aktiven Klassen, die Sie selbst angelegt haben. |
| i-doit custom properties count | Limit | `i-doit:properties` | Die Anzahl der aktiven Attribute, ohne die internen Attributtypen für verknüpfte Einträge und dynamische Werte. |
| i-doit full feature scope | Funktion | | Eine Funktion, die Ihre Lizenz enthält oder nicht enthält. |
| i-doit objects count | Limit | `i-doit:objects` | Die Anzahl der Objekte in dieser Instanz, über alle Mandanten. Archivierte und gelöschte Objekte zählen mit, solange sie existieren. |
| i-doit reports count | Limit | `i-doit:reports` | Die Anzahl der aktiven Berichte. |
| i-doit required properties | Funktion | | Attribute im [Kategorie-Generator](category-builder.md) als Pflicht markieren. |
| i-doit rights management | Funktion | | Die Seiten **Benutzergruppen**, **Rollen**, **Rechte**, **Berechtigungen** und **Zwei-Faktor-Authentifizierung** sowie das Zuweisen von Rollen, Gruppen und Mandanten an Benutzer. |
| i-doit tenants count | Limit | `i-doit:tenants` | Die Anzahl der [Mandanten](tenants.md). |
| i-doit users count | Limit | `i-doit:users` | Die Anzahl der Benutzerkonten, einschließlich System- und API-Benutzer. |
| i-doit validation | Funktion | | [Validierungsregeln](attribute-validation.md) für Attribute. |
| Objects | Berechnetes Limit | | Die Objekte von i-doit up und die Zählwerte anderer Produkte zusammen. Klicken Sie auf **Aufschlüsselung von Objects anzeigen**, um die Anteile zu sehen, zum Beispiel **i-doit objects count** und Suite+-Zählwerte wie **Suite+ risks count** mit ihrem Gewicht. |

Auch die [mobile Oberfläche](../user/mobile.md) und das Bearbeiten auf der Seite [Whitelabeling](whitelabeling.md) hängen von Ihrer Lizenz ab.
Ihre Metriken erscheinen nur in der Tabelle, wenn Ihre Lizenz sie enthält.

Metriken von Add-ons und anderen Produkten, zum Beispiel Suite+, erscheinen unter **Weitere Metriken**.

## Lizenz einer On-Premises-Installation

Eine On-Premises-Installation von i-doit up erhält ihre Lizenz vom Lizenzdienst des i-doit Shops.
Nach Freigabe Ihrer On-Premises-Bestellung erhalten Sie den Lizenzschlüssel von Ihrem Ansprechpartner im Vertrieb.
Behandeln Sie ihn wie ein Passwort und zeigen Sie ihn nicht auf Screenshots.
Der Schlüssel beginnt mit `sfm_`.
Die On-Premises-Lizenz umfasst i-doit up selbst.
Add-ons sind für On-Premises-Installationen derzeit nicht erhältlich.

1. Öffnen Sie die Datei `.env` im Installationsverzeichnis, also dem Verzeichnis mit der Datei `compose.yaml`.
2. Setzen Sie die folgenden zwei Werte.
   Fehlt eine Zeile, ergänzen Sie sie.

    ```
    DOCU_IDOIT_GROUP_LICENSE_SERVER=https://i-doit.shop
    DOCU_IDOIT_GROUP_LICENSE_API_KEY=<Ihr Lizenzschlüssel>
    ```

3. Erstellen Sie im selben Verzeichnis die Container `app` und `messenger` neu, damit sie die neuen Werte lesen:

    ```bash
    docker compose up -d --force-recreate app messenger
    ```

4. Öffnen Sie die Seite **Lizenzen**.
   Der Abschnitt **Gekaufte Produkte** listet die Produkte Ihres Abonnements, zum Beispiel das Produkt _i-doit up_ mit der Variante _i-doit up SMALL_.
   Erscheinen die Produkte noch nicht oder zeigt die Seite noch die bisherige Lizenz, klicken Sie auf **Jetzt aktualisieren**.
   Die Seite zeigt die neuen Lizenzdaten kurz darauf an.

Der Lizenzschlüssel ist keine Anmeldung für Ihr Shop-Konto.
Die Anmeldung im Shop fragt Ihre E-Mail-Adresse und Ihr Passwort ab.

i-doit up liest die Variable `DOCU_LICENSE_TOKEN` nicht mehr.
Verwenden Sie stattdessen die beiden Werte oben.

## Weiterführende Informationen

- [Add-on-Verwaltung](addons.md)
- [Installationsanleitung](../installation/index.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Whitelabeling](whitelabeling.md)
- [Mobile Oberfläche](../user/mobile.md)
