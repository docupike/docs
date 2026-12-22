# JDisc einrichten

Mit dem Einrichtungsassistenten verbinden Sie das JDisc-Add-on mit JDisc.
Diese Seite beschreibt die vier Schritte des Einrichtungsassistenten.
Wie die Bridge als Dienst läuft, beschreibt [i-doit up jdisc bridge](bridge.md).

Das Add-on richtet sich in i-doit up selbst ein, ohne dass Sie etwas tun müssen:

-   Es legt die Rechte des Add-ons an und gibt der Admin-Rolle alle Rechte des Add-ons.
-   Es legt die Vorgabeprofile sowie die Klassen und Kategorien an, die es braucht.

Spätere Updates des Add-ons lassen die Rechte so, wie Sie sie gesetzt haben.

## Die erste Bridge einrichten

Öffnen Sie **JDisc** in der Navigation unter **Add-ons**.
Solange keine Bridge eingerichtet ist, zeigt die Seite **i-doit up jdisc bridge einrichten** mit vier Schritten: **Downloads**, **Einrichten & Verbinden**, **JDisc-Server** und **Abschluss**.
Für weitere Bridges klicken Sie in der Bridge-Liste auf **Neue i-doit up jdisc bridge**, das öffnet dieselben Schritte in einem Dialog.

Jeder Schritt besteht aus nummerierten Teilen, die Sie nacheinander erledigen.
Der aktuelle Teil ist blau und mit **Aktueller Schritt** markiert, spätere Teile sind grau und als nächste Teile markiert, und erledigte Teile sind grün mit einem Häkchen und mit **Erledigt** markiert.
Ein Teil, der auf die Bridge wartet, ist gelb, pulsiert und ist mit **Wartet** markiert.
**Weiter** ist verfügbar, sobald alle Teile des Schritts erledigt sind.
In Schritt 1 nennt sein Tooltip, was noch fehlt.
Die Adresse der Seite merkt sich den Schritt und die Bridge, daher bleibt der Name nach einem Neuladen erhalten.
Die Downloads werden dabei zurückgesetzt, laden Sie daher beide Dateien erneut herunter, bevor Sie auf **Next** klicken.
Öffnen Sie **JDisc** unter **Add-ons** erneut, bevor sich die Bridge verbunden hat, zeigt die Einrichtung Schritt 1 mit leerem Namen.
Die Einrichtung braucht das Recht **i-doit up jdisc bridges verwalten**.

### Schritt 1: Downloads

1.  **i-doit up jdisc bridge benennen**: Geben Sie den Namen der Bridge in i-doit up ein.
    Sie können ihn später in den Einstellungen der Bridge ändern.
2.  **i-doit up jdisc bridge herunterladen**: Der Teil nennt die Adresse und den WebSocket-Port, zu denen sich die Bridge verbindet, damit Sie Ihr Firewall-Team um die Freigabe bitten können.
    Klicken Sie auf **Programm herunterladen** und wählen Sie die Plattform: Linux, Windows oder macOS, jeweils für x64 oder arm64.
    Das Programm ist für jede Bridge dasselbe, und die Programme für Windows und macOS sind signiert.
3.  **Registrierungsdatei herunterladen**: Klicken Sie auf **Registrierungsdatei herunterladen**.
    Dadurch wird die Bridge angelegt und `i-doit-up-jdisc-bridge-registration.json` gespeichert, die dem Programm mitteilt, welche Bridge es ist.
    **Erneut herunterladen** speichert die Datei derselben Bridge noch einmal und legt keine neue Bridge an.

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

![Schritt 2 "Einrichten & Verbinden" der Einrichtung mit dem Teil "Bridge einrichten", dem Betriebssystem "Linux x64", den Downloads, den Befehlen mit "Befehl kopieren" und dem Teil "Bridge verbinden".](../../img/admin/jdisc/jdisc-setup-step2.png)

Wenn Sie die Einrichtung geschlossen haben, bevor die Bridge lief, erscheint eine laufende, noch nicht registrierte Bridge oben in der Bridge-Liste als _i-doit up jdisc bridge … läuft und wartet auf die Registrierung_, mit **i-doit up jdisc bridge registrieren**.

### Schritt 3: JDisc-Server

1.  **Verbindung konfigurieren**: Geben Sie ein, wie die Bridge JDisc erreicht: Host, Benutzername, Passwort, Port und optional ein CA-Zertifikat.
    Wenn die Bridge auf dem JDisc-Server läuft, geben Sie `localhost` als Host ein.
    Die Bridge braucht JDisc Discovery 5.0 (Build 5276) oder neuer.
2.  **Verbindungsparameter prüfen**: Klicken Sie auf **Verbindung prüfen**, um die Werte mit der Bridge zu testen.
    **Weiter** speichert die geprüfte Verbindung.
    Nachdem Sie ein Feld geändert haben, prüfen Sie erneut.

![Schritt 3 "JDisc-Server" der Einrichtung mit den Feldern "Hostadresse", "Benutzername", "Passwort", "Port" und "CA-Zertifikat" und der Schaltfläche "Verbindung prüfen".](../../img/admin/jdisc/jdisc-setup-step3.png)

Fügen Sie das CA-Zertifikat von JDisc hinzu, damit die Bridge das Zertifikat von JDisc überprüft.
Ohne das Zertifikat ist die Verbindung verschlüsselt, aber nicht überprüft.

### Schritt 4: Abschluss

Die Bridge ist mit i-doit up und mit Ihrem JDisc-Server verbunden.
Wählen Sie unter **Wie geht es weiter?** eine von vier Karten und klicken Sie dann auf **Abschließen**:

-   **Zur Bridge** öffnet die Seite der Bridge.
-   **JDisc-Geräte durchsuchen** öffnet die **Geräteliste** der Bridge.
-   **Daten synchronisieren** öffnet den Dialog **Synchronisierung starten** mit den Vorgabeprofilen.
-   **Discovery ausführen** öffnet **Discovery-Info** mit dem Dialog **Discovery starten**.

![Schritt 4 "Abschluss" der Einrichtung mit "Wie geht es weiter?", den Karten "Zur Bridge", "JDisc-Geräte durchsuchen", "Daten synchronisieren" und "Discovery ausführen" sowie den Schaltflächen "Zurück" und "Abschließen".](../../img/admin/jdisc/jdisc-setup-step4.png)

Eine Karte ist grau, wenn Ihnen die Rechte dafür fehlen.
Die Einrichtung braucht keine Klassenzuordnungen: Die Vorgabeprofile ordnen die JDisc-Gerätetypen den Klassen von i-doit up zu, und das Add-on legt die Klassen und Kategorien an, die es braucht.

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [i-doit up jdisc bridge](bridge.md)
-   [Geräte synchronisieren](syncs.md)
-   [JDisc-Rechte](rights.md)
-   [Add-ons](../addons.md)
