# i-doit up jdisc bridge

Die i-doit up jdisc bridge ist das Programm, das die Anfragen des JDisc-Add-ons an JDisc weitergibt.
Diese Seite beschreibt, wo Sie sie betreiben, was der JDisc-Benutzer braucht, wie sie als Dienst läuft und wie Sie Bridges in i-doit up verwalten.
Die erste Einrichtung beschreibt [JDisc einrichten](setup.md).

## Wo die Bridge laufen sollte

Betreiben Sie die Bridge nach Möglichkeit auf dem JDisc-Server selbst, als Windows-Dienst installiert:

-   **Weniger Netzwerkverkehr.**
    Ein Sync fragt bei JDisc die Details jedes Geräts ab, oft Tausende Anfragen.
    Auf dem JDisc-Server bleiben sie auf dem Rechner, mit `localhost` als JDisc-Host, und nur die Ergebnisse gehen an i-doit up.
-   **Weniger Firewall-Regeln.**
    Die Bridge baut die Verbindung zum Add-on immer selbst auf, nur ausgehend, über den Port, den die Einrichtung anzeigt, in der Regel 443.
    Nichts muss die Bridge erreichen, und der Web-Port von JDisc muss für keinen anderen Rechner geöffnet werden.
-   **Nur ein Rechner zu betreuen.**
    Der Dienst startet mit dem JDisc-Server und startet nach einem Absturz neu.

Wenn die Bridge nicht auf dem JDisc-Server laufen kann, verwenden Sie einen beliebigen Windows-, Linux- oder macOS-Rechner, der den Web-Port von JDisc (standardmäßig 443) und die WebSocket-Adresse des Add-ons aus der Einrichtung erreicht.
Halten Sie diesen Rechner nah an JDisc, im selben Netzwerk oder am selben Standort: Jede Anfrage eines Syncs wartet auf die Antwort von JDisc, eine langsame Verbindung macht Syncs also spürbar langsamer.
Fügen Sie in diesem Fall das CA-Zertifikat von JDisc zur JDisc-Verbindung hinzu.
Nur dann überprüft die Bridge das Zertifikat von JDisc.
Ohne das Zertifikat ist die Verbindung verschlüsselt, aber nicht überprüft, sodass ein Rechner in Ihrem Netzwerk, der sich als JDisc ausgibt, an das JDisc-Passwort gelangen könnte.

Mehrere Bridges auf einem Rechner, zum Beispiel eine je JDisc-Server, kommen sich nicht in die Quere.
Jede Bridge hat ihre eigene ID und ihre eigene Registrierungsdatei, und ihr Dienst und ihre Ordner sind nach der ID benannt.
Richten Sie jede mit **Neue i-doit up jdisc bridge** und ihrer eigenen Registrierungsdatei ein.

## Was der JDisc-Benutzer braucht

Die Bridge liest JDisc über die GraphQL-API von JDisc mit dem JDisc-Benutzer, den Sie im Einrichtungsschritt **JDisc-Server** eingeben.
Legen Sie dafür einen JDisc-Benutzer an, oder verwenden Sie einen, der diese JDisc-Berechtigungen hat:

| Was Sie tun möchten | JDisc-Berechtigung, die der Benutzer braucht |
| --- | --- |
| Verbindung prüfen, Geräteliste durchsuchen, synchronisieren, **Discovery-Info** sehen | Anmeldung an der JDisc-API und **ViewData** |
| **Discovery starten** (Discovery-Jobs in **Discovery-Info**) | Zusätzlich **ControlDiscovery** |
| **Erfassen und synchronisieren** für ein einzelnes Gerät (Widget eines synchronisierten Objekts) | Zusätzlich **DiscoverSingleDevice** und **ControlDiscovery** |

Ohne die Discovery-Berechtigungen funktioniert der Sync trotzdem.
JDisc lehnt nur die Discovery-Aktionen ab, und das Add-on zeigt die Ablehnung von JDisc an.
Ein Benutzer, der sich nicht an der API anmelden kann, scheitert bei **Verbindung prüfen** mit **JDisc hat die Anmeldung abgelehnt**, siehe [Fehlerbehebung bei JDisc](troubleshooting.md).

## Sichere Verbindung zum Add-on

Die Bridge verbindet sich über eine verschlüsselte WebSocket-Verbindung mit dem Add-on.
Die Bridge prüft das Zertifikat des Add-ons gegen die Zertifikate, die auf ihrem Rechner installiert sind, sodass niemand dazwischen ihr Geheimnis oder das JDisc-Passwort mitlesen kann.
Auf dem Rechner der Bridge muss nichts zusätzlich installiert werden.

Wenn die Bridge das Add-on nicht erreicht, versucht sie es immer wieder, und ihr Protokoll meldet _The i-doit up jdisc bridge server is temporarily unavailable_.
Prüfen Sie die Uhrzeit des Rechners sowie seinen Proxy und seine Firewall.
Wenn das Problem bestehen bleibt, wenden Sie sich an den i-doit-Support unter [help@i-doit.com](mailto:help@i-doit.com).

## Die Bridge als Dienst betreiben

Solange die Bridge nicht läuft, kann das Add-on JDisc nicht erreichen.
Als Dienst installiert läuft die Bridge im Hintergrund, startet mit dem Rechner und startet nach einem Absturz neu: als Windows-Dienst, als systemd-Dienst unter Linux oder als launchd-Daemon unter macOS.

Installieren Sie sie einmal, im Ordner mit dem Programm und seiner Registrierungsdatei:

-   Linux und macOS: `sudo ./i-doit-up-jdisc-bridge-linux-x64 install`, mit dem Namen Ihrer Datei, zum Beispiel `i-doit-up-jdisc-bridge-macos-arm64`.
-   Windows: Öffnen Sie die Eingabeaufforderung mit **Run as administrator**, wechseln Sie in den Ordner und führen Sie `.\i-doit-up-jdisc-bridge-windows-x64.exe install` aus.

Ohne Administratorrechte bricht der Befehl ab und gibt stattdessen den vollständigen Befehl aus, den Sie ausführen sollen.
Wenn macOS das Programm blockiert, erlauben Sie es unter **System Settings → Privacy & Security** und führen Sie den Befehl erneut aus.
`install` kopiert das Programm und die Registrierung in eigene Ordner, startet den Dienst und meldet, ob die Bridge registriert ist.
Ist sie noch nicht registriert, meldet der Befehl _Waiting for the registration in i-doit up..._ und dann _Registration successful._, sobald die Einrichtung in i-doit up sie registriert hat.
Danach können Sie die heruntergeladenen Dateien löschen.
Ein erneutes `install` aktualisiert den Dienst dieser Bridge, statt einen zweiten anzulegen.
Der Dienst heißt **i-doit up jdisc bridge (<die ersten 8 Zeichen der Bridge-ID>)**.

| | Linux | macOS | Windows |
| --- | --- | --- | --- |
| Programm | `/opt/jdisc-agent/<agent ID>/` | `/Library/Application Support/jdisc-agent/<agent ID>/` | `C:\Program Files\JDisc Agent\<agent ID>\` |
| Registrierung und JDisc-Verbindung | `/var/lib/jdisc-agent/<agent ID>/` | `/Library/Application Support/jdisc-agent/<agent ID>/data/` | `C:\ProgramData\JDisc Agent\<agent ID>\` |
| Läuft als | Systembenutzer `jdisc-agent` | root | Local System |
| Meldungen | `journalctl -u jdisc-agent-<agent ID>` | `/Library/Logs/jdisc-agent/<agent ID>.log` | Ereignisanzeige, **Windows Logs → Application**, Quelle "JDisc Agent" |

Nur das Dienstkonto und Administratoren können den Datenordner lesen, daher ist das JDisc-Passwort für andere Benutzer des Rechners nicht lesbar.
Unter Linux und macOS gehören das Programm und sein Ordner root, daher kann der Dienst sein eigenes Programm nicht ändern.

Wenn das Fenster _The i-doit up jdisc bridge runs in this window and is not installed as a service_ meldet, funktioniert das Programm, endet aber, sobald das Fenster geschlossen wird oder der Rechner neu startet.
Um daraus einen Dienst zu machen, drücken Sie in diesem Fenster Strg+C und führen Sie den dort angezeigten `install`-Befehl mit Administratorrechten aus.
Die Bridge bleibt registriert.

### Den Dienst prüfen und steuern

-   `status` zeigt, ob der Dienst läuft und mit dem Rechner startet, wo seine Dateien und Meldungen liegen und ob die Bridge registriert ist.
    Führen Sie den Befehl mit Administratorrechten und dem installierten Programm aus, zum Beispiel `sudo /opt/jdisc-agent/<agent ID>/jdisc-agent status`, unter Windows `"C:\Program Files\JDisc Agent\<agent ID>\jdisc-agent.exe" status`.
-   `start`, `stop` und `restart` steuern den Dienst.
    Die Systemwerkzeuge funktionieren ebenfalls: `systemctl`, `launchctl` oder **Services** unter Windows.
-   Verfolgen Sie die Meldungen mit `journalctl -u jdisc-agent-<agent ID> -f` unter Linux oder `tail -f /Library/Logs/jdisc-agent/<agent ID>.log` unter macOS.
    Unter Windows zeigt `sc query jdisc-agent-<agent ID>` den Zustand.
-   `uninstall` stoppt und entfernt den Dienst und sein Programm.
    Die Registrierung und die JDisc-Verbindung bleiben, eine erneute Installation verwendet sie also wieder.
-   `uninstall --purge` entfernt auch die Registrierung und die JDisc-Verbindung.
    Führen Sie `uninstall` unter Windows aus der heruntergeladenen Datei aus, denn ein laufendes Programm kann seinen eigenen Ordner nicht löschen.

Bei mehreren Bridges auf einem Rechner ergänzen Sie `--bridge <bridge ID>`, wenn der Befehl nicht erkennen kann, welche gemeint ist.
Ohne Befehl oder mit `run` gestartet, läuft die Bridge in der Konsole.

### Signierte Programme

Die Windows-Programme sind mit Authenticode signiert, die macOS-Programme mit einer Developer ID und notarisiert, sodass Windows SmartScreen und macOS Gatekeeper den Herausgeber kennen.

## Registrierungsdatei

**Registrierungsdatei** in den **Einstellungen der i-doit up jdisc bridge** lädt `i-doit-up-jdisc-bridge-registration.json` dieser Bridge erneut herunter.
Laden Sie die Datei erneut herunter, wenn sie verloren gegangen ist oder der i-doit-Support Sie darum bittet.
Es bleibt dieselbe Bridge: Ihr Name, ihre Sync-Protokolle, Zeitpläne und ihre JDisc-Verbindung bleiben erhalten.
Die Datei enthält das Geheimnis der Bridge, bewahren Sie sie also wie ein Passwort auf.

Legen Sie die Datei neben das Programm und ersetzen Sie die alte, dann:

-   Als Dienst: Führen Sie den Installationsbefehl in diesem Ordner erneut mit Administratorrechten aus.
    Der Dienst übernimmt die neue Datei und startet neu.
-   In einem Terminal- oder Konsolenfenster: Starten Sie das Programm neu.

## Einen Proxy verwenden

Die Bridge kann i-doit up über einen HTTP-Proxy erreichen, für Netzwerke, in denen der Rechner keinen direkten Weg nach außen hat.
Geben Sie den Proxy mit `--proxy` an:

-   Als Dienst, empfohlen: `sudo ./i-doit-up-jdisc-bridge-linux-x64 install --proxy http://proxy.example.com:3128`.
    Unter Windows führen Sie `.\i-doit-up-jdisc-bridge-windows-x64.exe install --proxy http://proxy.example.com:3128` in einer Eingabeaufforderung aus, die Sie mit **Run as administrator** geöffnet haben.
-   In einer Konsole: `./i-doit-up-jdisc-bridge-linux-x64 run --proxy http://proxy.example.com:3128`.
    Ein Lauf in der Konsole übernimmt stattdessen auch die Umgebungsvariable `JDISC_BRIDGE_PROXY`.

Zugangsdaten schreiben Sie in die Adresse, zum Beispiel `http://user:password@proxy.example.com:3128`.
Schreiben Sie Zeichen wie `@` oder `:` darin als `%40` und `%3A`.
Nur HTTP-Proxys werden unterstützt, weil die Bridge sie mit `CONNECT` um einen Tunnel bittet.
SOCKS-Proxys werden nicht unterstützt.

-   Die Verbindung zu i-doit up läuft über den Proxy.
    Läuft i-doit up über HTTPS, bleibt sie durchgehend verschlüsselt.
    Der Proxy muss `CONNECT` zum Host und Port des Add-ons erlauben.
-   Die Verbindung zu JDisc läuft nicht über den Proxy.
    Die Bridge erreicht JDisc direkt in Ihrem Netzwerk.
-   Der Dienst speichert den Proxy in seinem Datenordner.
    Ein Update mit `install` behält ihn, `install --proxy <other address>` ändert ihn, und `install --proxy none` entfernt ihn.
    `status` zeigt den Proxy mit verborgenem Passwort.
-   Wenn der Proxy Zugangsdaten verlangt, meldet die Bridge das (_asks for credentials (407)_).
    Wenn der Proxy nicht erreichbar ist oder den Tunnel ablehnt, nennt die Bridge den Proxy und versucht es weiter.

## Bridges in i-doit up verwalten

**Add-ons > JDisc** in der Navigation listet Ihre Bridges mit ihrem Status, ihrer Version und dem Zeitpunkt des letzten erfolgreichen Syncs.
Durchsuchen Sie die Liste mit **Suche**, sortieren Sie sie über einen Spaltenkopf und blättern Sie durch lange Listen.
Die Symbole am Anfang jeder Zeile öffnen die Bridge, starten einen Sync, planen einen Sync, zeigen die Geräteliste der Bridge oder löschen die Bridge.
**Neue i-doit up jdisc bridge** öffnet die Einrichtungsschritte für eine weitere Bridge.

![Die Seite JDisc mit der Schaltfläche "Neue i-doit up jdisc bridge", dem Suchfeld und einer Bridge in der Liste mit den Aktionssymbolen, dem Status, der Version und der letzten Synchronisierung.](../../img/admin/jdisc/jdisc-bridge-list.png)

Die Seite der Bridge zeigt den Namen und den Status der Bridge, die Schaltflächen **Synchronisierung starten** und **Discovery starten** sowie die Schaltflächen **Synchronisierungsprofile** und **Matching-Profile**, die diese Einstellungen in einem neuen Tab öffnen.
Die Seitenleiste wechselt zwischen diesen Bereichen:

-   **Sync-Protokolle**: die bisherigen Syncs dieser Bridge, siehe [Geräte synchronisieren](syncs.md#sync-protokolle).
    Die Seite der Bridge öffnet sich hier.
-   **Geräteliste**: alle Geräte, die JDisc erkannt hat, siehe [Geräte synchronisieren](syncs.md#jdisc-durchsuchen-und-eine-auswahl-synchronisieren).
-   **Geplante Synchronisierungen**: die geplanten Syncs dieser Bridge, siehe [Geräte synchronisieren](syncs.md#geplante-syncs).
-   **Discovery-Info**: der Stand der Discovery auf dem JDisc-Server und seine Discovery-Jobs.
-   **Einstellungen der i-doit up jdisc bridge**: der Name der Bridge, ihre JDisc-Verbindung und die Registrierungsdatei.

Jeder Bereich erscheint nur mit dem zugehörigen Recht, siehe [JDisc-Rechte](rights.md).

### Status der Bridge

| Status | Bedeutung |
| --- | --- |
| **Online** | Die Bridge läuft und ist mit JDisc verbunden. |
| **Keine Verbindung zu JDisc** | Die Bridge läuft, aber ihre JDisc-Verbindung ist nicht eingerichtet oder schlägt fehl. |
| **Offline** | Die Bridge antwortet nicht: Sie läuft nicht oder erreicht das Add-on nicht. |
| **Inaktiv seit** | Die Bridge hat seit mehr als 30 Tagen nicht geantwortet. |

Eine Bridge, die nicht mehr antwortet, bleibt in der Liste und wird nicht automatisch entfernt.
Löschen Sie sie, wenn Sie sie nicht mehr brauchen.
Verbindet sie sich erneut, wird sie wieder als online angezeigt und muss nicht erneut registriert werden.
Solange die Bridge-Liste oder eine Bridge-Seite geöffnet ist, wird der Status alle 15 Sekunden aktualisiert.

### Einstellungen der Bridge

**Einstellungen der i-doit up jdisc bridge** hat drei Abschnitte:

-   **Allgemein** mit dem Namen der Bridge.
-   **JDisc-Server** mit Hostadresse, Benutzername, Passwort, Port und optional einem CA-Zertifikat.
    **Verbindung prüfen** im Kopf des Abschnitts testet die gespeicherte Verbindung.
-   **Registrierungsdatei**, siehe [Registrierungsdatei](#registrierungsdatei).

![Die "Einstellungen der i-doit up jdisc bridge" mit dem Bereich "Allgemein", dem Namen der Bridge, dem Bereich "JDisc-Server" mit "Verbindung prüfen", "Hostadresse", "Benutzername", "Port", "Passwort" und "CA-Zertifikat" sowie dem Bereich "Registrierungsdatei".](../../img/admin/jdisc/jdisc-bridge-settings.png)

Jeder Wert wird einzeln bearbeitet, wie ein Feld einer Kategorie: Doppelklicken Sie darauf oder klicken Sie auf den Stift, ändern Sie ihn und bestätigen Sie mit dem Häkchen oder **Enter**.
Der Wert wird gespeichert, sobald Sie ihn bestätigen.
Das gespeicherte Passwort wird nie angezeigt oder an Ihren Browser gesendet.
Wenn Sie die Hostadresse ändern, öffnet sich darunter **Passwort**, sodass das gespeicherte Passwort nie an einen anderen Server gesendet wird.
Die Verbindung ist auf der Bridge gespeichert, sie lässt sich also nur ändern, solange die Bridge online ist.
Die Werkzeugleiste enthält **i-doit up jdisc bridge löschen**.

Das Löschen einer Bridge entfernt sie in i-doit up, zusammen mit ihren Sync-Protokollen und geplanten Syncs, und ändert nichts in JDisc.
Eine laufende Bridge erfährt, dass sie gelöscht wurde, stellt die Arbeit ein und gibt den Befehl aus, der sie vom Rechner entfernt, zum Beispiel `sudo /opt/jdisc-agent/<agent ID>/jdisc-agent uninstall --purge`.
Eine gelöschte Bridge lässt sich nicht wieder verwenden.

### Discovery-Info

**Discovery-Info** zeigt, was JDisc gerade tut, live vom JDisc-Server der Bridge gelesen und alle 10 Sekunden aktualisiert.
Dafür ist das Recht **JDisc-Discovery-Info anzeigen** nötig.

-   Vier Karten: **Erkannte Geräte**, **Prozessstatus**, **Durchschn. Scandauer** und **Letzter Discovery-Scan**.
-   **Geräte-Warteschlange**: ein Banner, solange ein Discovery-Job läuft, mit seiner Laufzeit, einem Fortschrittsbalken und **Stoppen**, danach **Wird gescannt**, **Geplante Warteschlange** und **Warteschlange auf Anforderung**.
-   **Eingerichtete Discovery-Jobs**: jeder Job von JDisc mit **Job**, **Status**, **Letzte Ausführung**, **Dauer** sowie den Geräten **Erkannt** und **Gesehen** seines letzten Laufs.

![Die "Discovery-Info" einer Bridge mit "Erkannte Geräte", "Prozessstatus", "Durchschn. Scandauer" und "Letzter Discovery-Scan", der "Geräte-Warteschlange" und den "Eingerichteten Discovery-Jobs" mit der Schaltfläche "Jetzt ausführen".](../../img/admin/jdisc/jdisc-discovery-info.png)

Mit dem Recht **JDisc-Discovery-Jobs starten** bietet die Spalte **Aktionen** die Einträge **Jetzt ausführen** und **Stoppen**.
JDisc führt immer nur einen Discovery-Job gleichzeitig aus.
Solange ein Job läuft, bieten die anderen Jobs **Einreihen** statt **Jetzt ausführen**, und das Add-on startet die eingereihten Jobs nacheinander.
**Entfernen** nimmt einen Job wieder aus der Warteschlange.
Lehnt JDisc den Start eines eingereihten Jobs ab, zeigt der Job **Abgelehnt** mit dem Grund, bis Sie ihn aus der Warteschlange entfernen.
Ein Job, der in JDisc deaktiviert ist, lässt sich weder starten noch einreihen.
**Discovery starten** oben auf der Seite der Bridge öffnet einen Dialog, in dem Sie einen Discovery-Job auswählen und starten.

JDisc führt die Jobs selbstständig aus.
Das Ergebnis in i-doit up zu synchronisieren, bleibt ein eigener Schritt, mit **Synchronisierung starten** oder einem geplanten Sync.
Der JDisc-Benutzer der Bridge braucht die Berechtigung, die Discovery zu steuern, siehe [Was der JDisc-Benutzer braucht](#was-der-jdisc-benutzer-braucht).

## Eine Bridge aktualisieren

Die Bridge aktualisiert sich nicht selbst.
**Update verfügbar** neben der Version in der Bridge-Liste oder auf der Seite der Bridge markiert Bridges, die älter sind als die Version, die das Add-on anbietet.
Die Bridge bleibt registriert und behält ihren Namen, ihre Sync-Protokolle, Zeitpläne und ihre JDisc-Verbindung.

Klicken Sie auf **Update verfügbar**, um den Dialog **i-doit up jdisc bridge aktualisieren** zu öffnen:

1.  Laden Sie das neue Programm mit **Programm herunterladen** herunter und wählen Sie das Betriebssystem, auf dem die Bridge läuft.
    Behalten Sie die Registrierungsdatei, die die Bridge bereits hat.
2.  Wählen Sie, wie die Bridge läuft: **Dienst** oder **Terminal oder Windows-Prozess**.
3.  Führen Sie die Befehle aus, die der Dialog anzeigt, jeweils mit einer Schaltfläche zum Kopieren.
    Für einen Dienst nennt der Installationsbefehl diese Bridge bereits mit `--bridge <bridge ID>`.

Für einen Dienst ersetzt der Installationsbefehl das Programm und startet den Dienst neu:

-   Linux und macOS: `chmod +x i-doit-up-jdisc-bridge-linux-x64`, dann `sudo ./i-doit-up-jdisc-bridge-linux-x64 install`.
-   Windows: `.\i-doit-up-jdisc-bridge-windows-x64.exe install` in einer Eingabeaufforderung, die Sie mit **Run as administrator** geöffnet haben.
    Wenn Windows SmartScreen das neue Programm blockiert, wählen Sie **More info → Run anyway**.

Eine Bridge, die in einem Terminal- oder Konsolenfenster läuft, beenden Sie, ersetzen das Programm im selben Ordner und starten es aus diesem Ordner neu.
Nach dem Update zeigt die Bridge-Liste die neue Version, sobald die Bridge wieder online ist, und **Update verfügbar** verschwindet.

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [JDisc einrichten](setup.md)
-   [Geräte synchronisieren](syncs.md)
-   [Fehlerbehebung bei JDisc](troubleshooting.md)
