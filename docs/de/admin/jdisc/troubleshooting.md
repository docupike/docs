# Fehlerbehebung bei JDisc

Wenn das JDisc-Add-on nicht tun kann, worum Sie es gebeten haben, nennt es, was schiefgegangen ist und was Sie tun können.
Diese Seite listet die Meldungen des Add-ons, die Gründe, aus denen ein Gerät nicht geschrieben wurde, und wie Sie ein Debug-Protokoll für den i-doit-Support erstellen.

## Wenn JDisc nicht erreichbar ist

Die Geräteliste, **Discovery-Info**, die Schätzung und die Matching-Vorschau lesen ihre Daten über die Bridge aus JDisc.
Schlägt das fehl, zeigt die Seite das Problem, **Was ist schiefgegangen** und **Was Sie tun können**, mit den Schaltflächen **JDisc-Server-Einstellungen öffnen** und **Erneut versuchen**.
Kann ein Sync oder eine Discovery wegen eines solchen Problems nicht starten, nennt eine Fehlermeldung die Lösung und bietet eine Schaltfläche zur passenden Stelle, meist **JDisc-Server-Einstellungen öffnen**.
Diese Meldung bleibt 30 Sekunden offen.

| Anzeige | Bedeutung | Was zu tun ist |
| --- | --- | --- |
| **JDisc hat die Anmeldung abgelehnt** | Benutzername oder Passwort der JDisc-Verbindung sind falsch, oder der JDisc-Benutzer ist gesperrt oder darf die JDisc-API nicht verwenden. | Korrigieren Sie sie unter **JDisc-Server** in den Einstellungen der Bridge, klicken Sie auf **Verbindung prüfen**, dann auf **Erneut versuchen**. |
| **Dem Zertifikat des JDisc-Servers wird nicht vertraut** | Die Bridge vertraut dem Zertifikat des JDisc-Servers nicht. | Fügen Sie in den Einstellungen das CA-Zertifikat des JDisc-Servers hinzu, oder verwenden Sie den Hostnamen, für den das Zertifikat ausgestellt ist. |
| **Der JDisc-Server ist nicht erreichbar** | Hostadresse oder Port sind falsch, JDisc läuft nicht, oder eine Firewall blockiert die Verbindung. | Prüfen Sie Hostadresse und Port und ob JDisc läuft und vom Rechner der Bridge aus erreichbar ist. |
| **Kein JDisc-Server eingerichtet** | Die Bridge hat noch keine JDisc-Verbindung. | Geben Sie in den Einstellungen den JDisc-Server ein und prüfen Sie die Verbindung. |
| **JDisc hat die Anfrage abgelehnt** | Die Bridge hat JDisc erreicht, aber JDisc hat die Anfrage nicht angenommen. | Prüfen Sie die Verbindung in den Einstellungen, dann die Version von JDisc und die Rechte des JDisc-Benutzers. |
| **Die i-doit up jdisc bridge antwortet nicht** | Die Bridge läuft nicht oder erreicht i-doit up nicht. | Starten Sie die Bridge oder ihren Dienst. |

Die Einstellungen der Bridge zu öffnen, erfordert die Rechte **i-doit up jdisc bridges verwalten** und **JDisc-Einstellungen verwalten**.

## Wenn die Matching-Vorschau nicht vergleichen kann

Liefert i-doit up weniger Objekte, als es hat, meldet die Matching-Vorschau das, zum Beispiel 527 von 528 Objekten, und kann nicht zuverlässig vergleichen.
Entweder war i-doit up ausgelastet, zum Beispiel während eines Syncs, oder Ihr i-doit up-Benutzer darf nicht jedes Objekt lesen.
Starten Sie die Vorschau später erneut, oder bitten Sie einen Administrator von i-doit up um das Recht, alle Objekte zu lesen.

## Wenn eine Einstellungsseite nicht lädt

Dauert eine Einstellungsseite länger als 10 Sekunden, meldet sie **Das Laden dauert länger als üblich** und bietet **Erneut versuchen** an.
Nach 30 Sekunden ohne Antwort hört sie auf zu warten und nennt, was schiefgegangen ist:

| Anzeige | Bedeutung | Was zu tun ist |
| --- | --- | --- |
| **Das JDisc-Add-on antwortet nicht** | Das Add-on hat nicht rechtzeitig geantwortet, zum Beispiel während es nach einem Update startet. | Warten Sie eine Minute und klicken Sie auf **Erneut versuchen**. Antwortet es weiterhin nicht, wenden Sie sich an den i-doit-Support unter [help@i-doit.com](mailto:help@i-doit.com). |
| **Sie können diese Seite nicht öffnen** | Ihnen fehlt das Recht, das die Meldung nennt. | Bitten Sie einen Administrator um dieses Recht und laden Sie die Seite dann neu. |
| **Die i-doit up jdisc bridge antwortet nicht** | Die Seite brauchte eine Bridge, die offline ist oder nicht antwortet. | Prüfen Sie auf dem Rechner der Bridge, ob sie läuft und i-doit up erreicht. |
| **JDisc hat die Anfrage abgelehnt** | Die Bridge hat JDisc erreicht, aber JDisc hat die Anfrage abgelehnt. | Prüfen Sie die JDisc-Verbindung der Bridge und ob der JDisc-Server läuft. |
| **Die Seite konnte nicht geladen werden** | Ein anderer Fehler. | Versuchen Sie es erneut und laden Sie die Seite neu. Bleibt der Fehler, geben Sie die Meldung an Ihren Administrator weiter. |

Wenn eine Bridge eine ältere Version als das Add-on verwendet, nennt die Meldung auch das, denn eine veraltete Bridge kann auf eine Weise antworten, die das Add-on nicht erwartet.
Aktualisieren Sie die Bridge, siehe [Eine Bridge aktualisieren](bridge.md#eine-bridge-aktualisieren).

Andere Anfragen des Add-ons hören spätestens nach 150 Sekunden auf zu warten und melden dann, dass das Add-on nicht rechtzeitig geantwortet hat.

## Ein Sync ist fehlgeschlagen

Ist ein Sync fehlgeschlagen, nennt die **Übersicht** seines Sync-Protokolls **Was ist schiefgegangen** und was Sie tun können:

-   JDisc hat die Anmeldung abgelehnt, vertraut dem Zertifikat nicht oder ist nicht erreichbar: Korrigieren Sie die JDisc-Verbindung in den Einstellungen der Bridge und starten Sie den Sync erneut.
-   Die Bridge hat nicht geantwortet: Starten Sie die Bridge oder ihren Dienst.
-   i-doit up hat nicht rechtzeitig geantwortet: Starten Sie den Sync später erneut.
-   Der Benutzer, der den Sync gestartet hat, darf in i-doit up keine Objekte anlegen oder ändern: Bitten Sie einen Administrator von i-doit up um die CMDB-Rechte, oder starten Sie den Sync als ein Benutzer, der sie hat, siehe [JDisc-Rechte](rights.md#das-add-on-handelt-in-ihrem-namen).
-   Der Benutzer eines Zeitplans darf nicht alle Objekte in i-doit up lesen: Bitten Sie einen i-doit-up-Administrator um dieses Recht, oder lassen Sie einen Benutzer mit diesem Recht den Zeitplan speichern.
-   Ein interner Fehler des Add-ons oder ein anderer Fehler: Starten Sie den Sync erneut.
    Schlägt er wieder fehl, senden Sie das heruntergeladene Protokoll an den i-doit-Support unter [help@i-doit.com](mailto:help@i-doit.com).

## Ein Gerät wurde nicht geschrieben

Ein Gerät, das nicht geschrieben werden konnte, wird im Sync-Protokoll als **Fehlgeschlagen** aufgeführt, mit dem Grund und dem, was als Nächstes geschieht:

| Grund im Protokoll | Bedeutung |
| --- | --- |
| _i-doit up refused the change (no right for this object)_ | Ihr Benutzer darf dieses Objekt oder diese Kategorie in i-doit up nicht ändern. |
| _i-doit up refused the change: no right to create objects of class Server_ | Ihr Benutzer darf keine Objekte dieser Klasse anlegen. |
| _i-doit up refused the change_ | i-doit up hat die Daten aus einem anderen Grund nicht angenommen. |
| _i-doit up stopped processing the request; its PHP worker probably ran out of memory or time. The next sync tries again_ | i-doit up ist für dieses Gerät der Speicher oder die Zeit ausgegangen. |
| _i-doit up didn't answer in time. The next sync tries again_ | i-doit up war zu langsam. |
| _i-doit up couldn't be reached. The next sync tries again_ | Es gab keine Verbindung zu i-doit up. |
| _i-doit up couldn't process the request. The next sync tries again_ | In i-doit up ist ein anderer Fehler aufgetreten. |

Wenn i-doit up eine Anfrage nicht beantwortet, sendet das Add-on sie zweimal erneut, bevor es das Gerät als fehlgeschlagen protokolliert.
Bei Geräten mit vielen installierten Anwendungen bitten Sie den Administrator von i-doit up, das PHP-Speicherlimit zu erhöhen, oder lassen Sie Anwendungen mit dem Softwarefilter des Sync-Profils aus.
Andere Geräte sind nicht betroffen, und der nächste Sync versucht das Gerät erneut.

## Debug-Protokoll für den Support

Wenn der i-doit-Support ein Debug-Protokoll der Bridge anfordert, starten Sie die Bridge mit Debug-Protokollierung:

-   In einer Konsole gibt `run --debug` die Debug-Zeilen aus, markiert mit `[debug]`, zum Beispiel `./i-doit-up-jdisc-bridge-linux-x64 run --debug`.
    Ergänzen Sie `--debug-file <file>`, um sie zusätzlich in eine Datei zu schreiben.
    Die Umgebungsvariable `JDISC_AGENT_DEBUG=1` wirkt wie `--debug`.
-   Als Dienst installieren Sie die Bridge mit `install --debug`.
    Der Dienst schreibt dann `i-doit-up-jdisc-bridge-debug.log` in den Datenordner der Bridge.
    Bei 10 MB wird die Datei in `i-doit-up-jdisc-bridge-debug.log.1` umbenannt, und eine neue Datei beginnt.
-   `status` meldet, ob die Debug-Protokollierung eingeschaltet ist und wo die Datei liegt.

Passwörter und Tokens werden im Debug-Protokoll durch `***` ersetzt.
Verwenden Sie `--debug bodies` nur, wenn der i-doit-Support darum bittet, denn dann werden auch die Antworten von JDisc geschrieben, die Ihre Inventardaten enthalten.

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [i-doit up jdisc bridge](bridge.md)
-   [JDisc-Geräte synchronisieren](syncs.md)
-   [JDisc-Rechte](rights.md)
