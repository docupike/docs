# JDisc installieren und einrichten

Das JDisc-Add-on wird einmal je i-doit-up-System installiert, danach verbinden Sie es mit dem Einrichtungsassistenten mit JDisc.
Diese Seite beschreibt die Installation für die Cloud und für selbst betriebenes i-doit up sowie die vier Schritte des Einrichtungsassistenten.
Wie die Bridge als Dienst läuft, beschreibt [i-doit up jdisc bridge](bridge.md).

## Das Add-on installieren

### i-doit up in der Cloud

!!! info
    In der SaaS-Version von i-doit up übernimmt die i-doit GmbH die Installation von Add-ons.

Nach der Installation erscheint **JDisc** im Menü von i-doit up.
Die Lizenz Ihres i-doit up muss das Add-on enthalten, siehe [Lizenz](../jdisc.md#lizenz).

### Selbst betriebenes i-doit up

Das Add-on läuft als eigener Dienst.
Ein Systemadministrator von i-doit up registriert es einmal je i-doit-up-System, auf der Kommandozeile des i-doit-up-Servers:

```bash
bin/console docu:addons:register http://<addon-jdisc-address>/addon --force
```

Der Befehl gibt `Addon synetics.jdisc is successfully registered.` aus.
Innerhalb weniger Sekunden richtet sich das Add-on im Hintergrund selbst ein:

-   Es legt die Rechte des Add-ons an und gibt der Admin-Rolle alle Rechte des Add-ons.
-   Es verbindet sich sicher mit i-doit up.
-   Es legt die Vorgabeprofile sowie die Klassen und Kategorien an, die es braucht.

Das geschieht nur bei der ersten Registrierung.
Wenn das Add-on erneut aktiviert oder aktualisiert wird, bleiben die Rechte so, wie Sie sie gesetzt haben.

Die Adresse des Add-ons muss für die Bridges und für die Browser Ihrer Benutzer erreichbar sein.
Wenn Sie die Hostnamen Ihres i-doit up kennen, setzen Sie `IDOIT_UP_HOSTS` am Add-on auf diese Namen, zum Beispiel `IDOIT_UP_HOSTS=cmdb.example.com`.
Trennen Sie mehrere Namen durch Kommas, und verwenden Sie `*.example.com` für Subdomains.
Das Add-on lehnt dann Registrierungen von anderen Adressen ab.
Wenn der Registrierungsbefehl einen Fehler des Add-ons meldet, prüfen Sie, ob `DOCU_APP_URL` von i-doit up eine einfache `http://`- oder `https://`-Adresse ist und, bei gesetztem `IDOIT_UP_HOSTS`, ob ihr Host dort aufgeführt ist.

### Das Add-on auf der Kommandozeile verwalten

| Aufgabe | Befehl |
| --- | --- |
| Add-on deaktivieren | `bin/console docu:addons:disable synetics.jdisc` |
| Add-on aktivieren | `bin/console docu:addons:enable synetics.jdisc` |
| Add-on entfernen | `bin/console docu:addons:unregister synetics.jdisc` |

Solange das Add-on deaktiviert ist, steht **JDisc** in i-doit up nicht zur Verfügung.
Beim Aktivieren läuft die Einrichtung im Hintergrund erneut, das Aktivieren repariert also auch eine unvollständige Einrichtung.

Führen Sie nach einem Update des Add-ons den Registrierungsbefehl erneut aus.
Browser laden die neue Version der JDisc-Seiten, sobald das nächste Mal eine JDisc-Seite geöffnet wird.

## Die erste Bridge einrichten

Öffnen Sie **JDisc** im Menü von i-doit up.
Solange keine Bridge eingerichtet ist, zeigt die Seite **i-doit up jdisc bridge einrichten** mit vier Schritten: **Downloads**, **Einrichten & Verbinden**, **JDisc-Server** und **Abschluss**.
Für weitere Bridges klicken Sie in der Bridge-Liste auf **Neue i-doit up jdisc bridge**, das öffnet dieselben Schritte in einem Dialog.

Jeder Schritt besteht aus nummerierten Teilen, die Sie nacheinander erledigen.
Der aktuelle Teil ist blau, spätere Teile sind grau, und erledigte Teile sind grün mit einem Häkchen.
**Weiter** ist verfügbar, sobald alle Teile des Schritts erledigt sind; sein Tooltip nennt, was noch fehlt.
Die Einrichtung braucht das Recht **Manage i-doit up jdisc bridges**.

### Schritt 1: Downloads

1.  **i-doit up jdisc bridge benennen**: Geben Sie den Namen der Bridge in i-doit up ein.
    Sie können ihn später in den Einstellungen der Bridge ändern.
2.  **i-doit up jdisc bridge herunterladen**: Der Teil nennt die Adresse und den WebSocket-Port, zu denen sich die Bridge verbindet, damit Sie Ihr Firewall-Team um die Freigabe bitten können.
    Klicken Sie auf **Programm herunterladen** und wählen Sie die Plattform: Linux, Windows oder macOS, jeweils für x64 oder arm64.
    Das Programm ist für jede Bridge dasselbe, und die Programme für Windows und macOS sind signiert.
3.  **Registrierungsdatei herunterladen**: Klicken Sie auf **Registrierungsdatei herunterladen**.
    Dadurch wird die Bridge angelegt und `i-doit-up-jdisc-bridge-registration.json` gespeichert, die dem Programm mitteilt, welche Bridge es ist.

!!! warning "Bewahren Sie die Registrierungsdatei wie ein Passwort auf"
    Die Registrierungsdatei enthält die Zugangsdaten der Bridge.
    Eine neue Bridge, die sich nie innerhalb von 60 Minuten verbindet, wird entfernt, und die Einrichtung beginnt erneut mit diesem Schritt.

Wenn i-doit up über HTTP statt HTTPS läuft, warnen Browser möglicherweise, dass der Download nicht sicher ist, oder blockieren ihn.
Lassen Sie den Download in diesem Fall in Ihrem Browser zu.

### Schritt 2: Einrichten & Verbinden

1.  **Bridge einrichten**: Wählen Sie das **Betriebssystem**.
    Der Teil zeigt die Befehle dafür, jeweils mit einer Schaltfläche zum Kopieren:
    -   Legen Sie das Programm und die Registrierungsdatei in einen gemeinsamen Ordner, denn das Programm liest seine Registrierungsdatei aus seinem eigenen Ordner.
    -   Machen Sie das Programm unter Linux und macOS mit `chmod +x` ausführbar.
    -   Installieren Sie die Bridge als Dienst, zum Beispiel mit `sudo ./i-doit-up-jdisc-bridge-linux-x64 install`.
        Führen Sie den Befehl unter Windows in einer Eingabeaufforderung aus, die Sie mit **Run as administrator** geöffnet haben.
    -   Optional installieren Sie sie mit `--proxy` für Rechner, die i-doit up nur über einen HTTP-Proxy erreichen.
2.  **Bridge verbinden**: Der Teil wartet auf die Bridge.
    Sobald die Bridge läuft, registriert das Add-on sie von selbst.
    Sie geben kein Registrierungstoken ein.

Wenn Sie die Einrichtung geschlossen haben, bevor die Bridge lief, erscheint eine laufende, noch nicht registrierte Bridge oben in der Bridge-Liste mit **i-doit up jdisc bridge registrieren**.

### Schritt 3: JDisc-Server

1.  **Verbindung konfigurieren**: Geben Sie ein, wie die Bridge JDisc erreicht: Host, Benutzername, Passwort, Port und optional ein CA-Zertifikat.
    Wenn die Bridge auf dem JDisc-Server läuft, geben Sie `localhost` als Host ein.
2.  **Verbindungsparameter prüfen**: Klicken Sie auf **Verbindung prüfen**, um die Werte mit der Bridge zu testen.
    **Weiter** speichert die geprüfte Verbindung.
    Nachdem Sie ein Feld geändert haben, prüfen Sie erneut.

Fügen Sie das CA-Zertifikat von JDisc hinzu, damit die Bridge das Zertifikat von JDisc überprüft.
Ohne das Zertifikat ist die Verbindung verschlüsselt, aber nicht überprüft.

### Schritt 4: Abschluss

Die Bridge ist mit i-doit up und mit Ihrem JDisc-Server verbunden.
Wählen Sie unter **Wie geht es weiter?** eine von vier Karten und klicken Sie dann auf **Abschließen**:

-   **Zur Bridge** öffnet die Seite der Bridge.
-   **JDisc-Geräte durchsuchen** öffnet die **Geräteliste** der Bridge.
-   **Daten synchronisieren** öffnet den Dialog **Synchronisierung starten** mit den Vorgabeprofilen.
-   **Discovery ausführen** öffnet **Discovery-Info** mit dem Dialog **Discovery starten**.

Eine Karte ist grau, wenn Ihnen die Rechte dafür fehlen.
Die Einrichtung braucht keine Klassenzuordnungen: Die Vorgabeprofile ordnen die JDisc-Gerätetypen den Klassen von i-doit up zu, und das Add-on legt die Klassen und Kategorien an, die es braucht.

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [i-doit up jdisc bridge](bridge.md)
-   [Geräte synchronisieren](syncs.md)
-   [JDisc-Rechte](rights.md)
-   [Add-ons](../addons.md)
