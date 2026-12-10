# JDisc-Add-on

<!-- REVIEW (`cpm358`, 2026-12-10): neu, geschrieben aus dem Add-on-Repository `addon-jdisc` (Branch `rc/v1.0.0`, Commit `3f2009e` vom 02.12.2026): Benutzerdoku `docs/user/USER_DOCUMENTATION.md`, Rechte `docs/dev/ACCESS-RIGHTS.md`, Manifest `apps/backend/src/addon-docupike/queries/get-addon.ts`, Oberflächentexte `apps/addon/src/i18n/messages.de.json` und `packages/agent-protocol/src/server-messages.de.ts`. Nicht auf einer Instanz geprüft: Das Add-on ist auf der Doku-Instanz nicht installiert, daher hat die Seite keine Bilder. Bilder von Bridge-Liste, Einrichtungsschritten, Dialog „Synchronisierung starten“ mit Schätzung, Sync-Protokoll, Sync-Profil-Editor und Widget JDisc aufnehmen, sobald das Add-on mit Musterdaten auf der Doku-Instanz läuft. Bilder folgen: Das Add-on kommt nächste Woche auf die Doku-Instanz, dann werden die Screenshots ergänzt. -->

Das JDisc-Add-on verbindet i-doit up mit JDisc Discovery.
Es übernimmt die Geräte, die JDisc erkannt hat, als Objekte in i-doit up, hält sie aktuell und zeigt an jedem Objekt, was JDisc darüber weiß.
Diese Seite erklärt, wie das Add-on arbeitet, wie Sie es mit Ihrem JDisc-Server verbinden und wie Sie steuern, was es in i-doit up schreibt.

## So arbeitet das Add-on

Drei Teile arbeiten zusammen:

- **JDisc Discovery** erkennt die Geräte in Ihrem Netz.
- Die **i-doit up jdisc bridge** ist ein kleines Programm, das in Ihrem Netz läuft, am besten auf dem JDisc-Server.
    Sie liest JDisc und gibt die Daten weiter.
    Sie öffnet eine ausgehende, verschlüsselte WebSocket-Verbindung zum Add-on; von außen muss nichts die Bridge erreichen.
- Das **JDisc-Add-on** in i-doit up hält die Einstellungen, führt die Synchronisierungen aus und schreibt die Objekte in i-doit up.

Eine **Synchronisierung** liest die Geräte aus JDisc und schreibt sie in i-doit up.
Zwei Profile steuern sie:

- Das [Sync-Profil](#sync-profile) legt fest, welche JDisc-Geräte in welche Klasse von i-doit up synchronisiert und welche Kategorien geschrieben werden.
- Das [Matching-Profil](#matching-profile) legt fest, ob ein JDisc-Gerät ein Objekt ist, das es in i-doit up schon gibt.
    Wenn ja, wird das Objekt aktualisiert, sonst wird ein neues angelegt.

Bei der Einrichtung legt das Add-on das **Vorgabe-Sync-Profil** und das **Vorgabe-Matching-Profil** an, sodass die erste Synchronisierung ohne weitere Einstellungen funktioniert.

!!! note "Menüeinträge und Rechte auf Englisch"
    i-doit up zeigt die Menüeinträge des Add-ons (**JDisc**, **Sync Profile**, **Matching Profile**) und die Namen seiner Rechte auf Englisch, auch wenn i-doit up auf Deutsch eingestellt ist.
    Diese Seite nennt sie so, wie sie in der Oberfläche stehen.
    Die Seiten des Add-ons selbst folgen der Sprache von i-doit up (Englisch oder Deutsch).

## Voraussetzungen

- **JDisc-Version:** JDisc Discovery 5.0 (Build 5276) oder neuer.
- **JDisc-Daten:** JDisc hat bereits Geräte erkannt.
- **JDisc-Benutzer:** Die Bridge liest JDisc mit einem JDisc-Benutzer, der sich an der JDisc-API anmelden darf.
    Seine Berechtigungen bestimmen, was Sie tun können:

    | Was Sie tun möchten | JDisc-Berechtigung |
    |---|---|
    | Verbindung prüfen, Geräteliste ansehen, synchronisieren, **Discovery-Info** ansehen | Anmeldung an der API und **ViewData** |
    | **Discovery starten** und die Aktionen in **Discovery-Info** | zusätzlich **ControlDiscovery** |
    | **Erfassen und synchronisieren** an einem Objekt | zusätzlich **DiscoverSingleDevice** und **ControlDiscovery** |

    Ohne die Discovery-Berechtigungen funktionieren Synchronisierungen trotzdem; JDisc lehnt nur die Discovery-Aktionen ab.

- **Netzwerk:** Der Rechner der Bridge erreicht den Web-Port von JDisc (standardmäßig 443) und öffnet eine ausgehende WebSocket-Verbindung zum Add-on (meist Port 443).
    Die Einrichtung zeigt Adresse und Port an, sodass Sie die Verbindung vor der Installation der Bridge bei Ihrem Firewall-Team freigeben lassen können.
    Ein HTTP-Proxy, der `CONNECT` erlaubt, funktioniert ebenfalls, siehe [Proxy verwenden](#proxy-verwenden).
- **Rechte in i-doit up:** siehe [Rechte](#rechte).
    Eine Synchronisierung schreibt mit den Rechten des Benutzers in i-doit up, der sie startet, siehe [Das Add-on handelt in Ihrem Namen](#das-add-on-handelt-in-ihrem-namen).

## Wo Sie das Add-on finden

| Ort | Was Sie dort finden |
|---|---|
| **Add-ons > JDisc** im Hauptmenü | Die Liste der Bridges, die Einrichtung einer neuen Bridge und je Bridge ihre Sync-Protokolle, Geräteliste, geplanten Synchronisierungen, Discovery-Info und Einstellungen. |
| **Einstellungen > JDisc > Sync Profile** | Die Sync-Profile. Öffnen Sie die **Einstellungen** im Benutzermenü oben rechts; die Gruppe **JDisc** steht unten in der linken Seitenleiste. |
| **Einstellungen > JDisc > Matching Profile** | Die Matching-Profile. |
| Widget **JDisc** auf der Objektseite | Was JDisc über das Objekt weiß, und die Aktionen **Jetzt synchronisieren** und **Erfassen und synchronisieren**. |

Sie sehen nur die Einträge, für die Sie die Rechte haben.
Ohne eines der Profil-Rechte fehlt die Gruppe **JDisc** in den Einstellungen.

## Rechte

Das Add-on bringt neun Rechte mit.
Sie finden sie auf der Seite **Rechte** unter **Add-on rights > JDisc Add-on**, siehe [Rechte und Berechtigungen](rights-and-permissions.md).
Bei der ersten Einrichtung des Add-ons erhält die Administrator-Rolle **Alle Rechte** des Add-ons.

| Recht | Erlaubt |
|---|---|
| **Manage JDisc settings** | **Add-ons > JDisc** öffnen: die Bridge-Liste und die Bridge-Seiten mit Sync-Protokollen, Geräteliste und der Schätzung vor einer Synchronisierung. Voraussetzung für alle anderen Aktionen auf den Bridge-Seiten. |
| **Manage i-doit up jdisc bridges** | Neue Bridges einrichten und ihre Registrierungsdateien herunterladen, die JDisc-Verbindung setzen, Bridges umbenennen und löschen. Zusammen mit **Manage JDisc settings** auch der Bereich **Einstellungen der i-doit up jdisc bridge**. |
| **Start JDisc syncs** | Synchronisierungen starten (**Synchronisierung starten**, **Auswahl synchronisieren**) und eine laufende Synchronisierung pausieren, fortsetzen oder stoppen. Zusammen mit **Manage JDisc settings**. |
| **Manage scheduled syncs** | Der Bereich **Geplante Synchronisierungen**. Zusammen mit **Start JDisc syncs** und **Manage JDisc settings**. |
| **View JDisc discovery info** | Der Bereich **Discovery-Info**. Zusammen mit **Manage JDisc settings**. |
| **Start JDisc discovery jobs** | Discovery-Jobs starten, einreihen und stoppen. Zusammen mit **View JDisc discovery info** und **Manage JDisc settings**. |
| **Start JDisc syncs on objects** | **Jetzt synchronisieren** und **Erfassen und synchronisieren** im Widget **JDisc**. Zusammen mit **Start JDisc syncs**. |
| **Manage sync profiles** | **Einstellungen > JDisc > Sync Profile**, einschließlich Export und Import von Sync-Profilen. |
| **Manage matching profiles** | **Einstellungen > JDisc > Matching Profile**, einschließlich der Matching-Vorschau. |

Schaltflächen für Aktionen, für die Ihnen das Recht fehlt, sind ausgeblendet, und das Add-on lehnt die Aktion ab.
Was das Widget **JDisc** anzeigt (von JDisc verwaltet, letzte Synchronisierung, Ergebnis, Bridge), braucht kein Recht des Add-ons; jeder, der das Objekt öffnen darf, sieht es.
Der Link **Synchronisierungsprotokoll öffnen** im Widget braucht **Manage JDisc settings**.

### Das Add-on handelt in Ihrem Namen

Eine Synchronisierung, die Widget-Aktionen und die Geräteliste lesen und schreiben i-doit up mit den Rechten des Benutzers, der sie gestartet hat.
Neben den Rechten des Add-ons braucht dieser Benutzer deshalb die Berechtigung, alle Objekte zu lesen und die Objekte und Kategorien anzulegen und zu ändern, die die Synchronisierung schreibt, siehe [Berechtigungen](permissions.md).

- Lehnt i-doit up nur einzelne Objekte ab, läuft die Synchronisierung mit den übrigen weiter, und das Sync-Protokoll nennt jedes abgelehnte Objekt.
- Lehnt i-doit up Schreibvorgänge auf drei verschiedenen Objekten nacheinander ab, ohne dazwischen etwas anzunehmen, stoppt die Synchronisierung und schlägt mit einer Zeile fehl, die den Benutzer nennt.
- Darf der Benutzer nur einen Teil der Objekte lesen, stoppt die Synchronisierung, bevor sie etwas schreibt, damit kein Objekt doppelt angelegt wird.
- Geplante Synchronisierungen laufen als der Benutzer, der den Zeitplan gespeichert hat, siehe [Geplante Synchronisierungen](#geplante-synchronisierungen).

## i-doit up jdisc bridge verbinden

Öffnen Sie **Add-ons > JDisc**.
Solange es keine Bridge gibt, zeigt die Seite **i-doit up jdisc bridge einrichten**.
Gibt es Bridges, öffnet **Neue i-doit up jdisc bridge** über der Bridge-Liste dieselben Schritte in einem Dialog.
Zum Einrichten brauchen Sie das Recht **Manage i-doit up jdisc bridges**.

Die Einrichtung hat vier Schritte, oben angezeigt: **Downloads**, **Einrichten & Verbinden**, **JDisc-Server** und **Abschluss**.
Jeder Schritt besteht aus nummerierten Teilen, die Sie nacheinander erledigen.
Ein blauer Teil mit _Aktueller Schritt_ ist jetzt dran, ein grüner Teil mit _Erledigt_ ist fertig, und ein gelber, pulsierender Teil mit _Wartet_ wartet auf die Bridge.
**Weiter** wird verfügbar, wenn alle Teile des Schritts erledigt sind; der Tooltip sagt, was fehlt.
Die Adresse der Seite merkt sich den Schritt, sodass Sie nach einem Neuladen dort weitermachen, wo Sie waren.

1. **Downloads**
    1. **i-doit up jdisc bridge benennen:** Geben Sie den Namen ein, den die Bridge in i-doit up bekommt.
        Sie können ihn später ändern.
    2. **i-doit up jdisc bridge herunterladen:** Klicken Sie auf **Programm herunterladen** und wählen Sie die Plattform: Linux, Windows oder macOS, jeweils für x64 oder arm64.
        Der Teil nennt Adresse und Port, mit denen sich die Bridge verbindet.
    3. **Registrierungsdatei herunterladen:** Klicken Sie auf **Registrierungsdatei herunterladen**.
        Damit wird die Bridge in i-doit up angelegt und die Datei `i-doit-up-jdisc-bridge-registration.json` gespeichert, die dem Programm sagt, welche Bridge es ist.
        Die Datei enthält die Zugangsdaten der Bridge; bewahren Sie sie wie ein Passwort auf.
        **Erneut herunterladen** liefert die Datei derselben Bridge, keine neue Bridge.
2. **Einrichten & Verbinden**
    1. **Bridge einrichten:** Wählen Sie das **Betriebssystem**.
        Der Teil listet die Befehle dafür auf, jeden mit Kopier-Schaltfläche: Programm und Registrierungsdatei in einen Ordner legen, das Programm ausführbar machen (Linux und macOS) und es als Dienst installieren, siehe [Bridge als Dienst betreiben](#bridge-als-dienst-betreiben).
    2. **Bridge verbinden:** Der Teil wartet, bis die Bridge läuft.
        Sobald sie läuft, verbindet das Add-on sie selbst mit i-doit up; Sie geben kein Token ein.
3. **JDisc-Server**
    1. **Verbindung konfigurieren:** Geben Sie an, wie die Bridge JDisc erreicht: Host, Benutzername, Passwort, Port und optional das CA-Zertifikat von JDisc.
        Läuft die Bridge auf dem JDisc-Server, geben Sie `localhost` als Host ein.
    2. **Verbindungsparameter prüfen:** Klicken Sie auf **Verbindung prüfen**.
        **Weiter** speichert die geprüfte Verbindung; nach einer Änderung prüfen Sie erneut.
4. **Abschluss:** Wählen Sie unter **Wie geht es weiter?** eine der Karten **Zur Bridge**, **JDisc-Geräte durchsuchen**, **Daten synchronisieren** oder **Discovery ausführen** und klicken Sie auf **Abschließen**.
    **Daten synchronisieren** öffnet den Dialog **Synchronisierung starten** mit den Vorgabeprofilen.
    Eine Karte ist grau, wenn Ihnen ihre Rechte fehlen.

Eine Bridge, deren Registrierungsdatei Sie heruntergeladen haben, muss sich innerhalb von 60 Minuten verbinden; sonst wird sie entfernt, und die Einrichtung beginnt wieder bei **Downloads**.
Haben Sie die Einrichtung geschlossen, bevor die Bridge lief, steht die laufende Bridge oben in der Bridge-Liste als _i-doit up jdisc bridge … läuft und wartet auf die Registrierung_, mit der Schaltfläche **i-doit up jdisc bridge registrieren**.

### Wo die Bridge laufen sollte

Betreiben Sie die Bridge wenn möglich auf dem JDisc-Server selbst:

- Eine Synchronisierung fragt JDisc nach den Details jedes Geräts; auf dem JDisc-Server bleiben diese Anfragen auf dem Rechner.
- Die Bridge öffnet nur eine ausgehende Verbindung; der Web-Port von JDisc muss für keinen anderen Rechner geöffnet werden.
- Der Dienst startet mit dem JDisc-Server und startet nach einem Fehler neu.

Sonst verwenden Sie einen beliebigen Windows-, Linux- oder macOS-Rechner im selben Netz oder am selben Standort, der den Web-Port von JDisc und das Add-on erreicht.
Hinterlegen Sie im Schritt **JDisc-Server** das CA-Zertifikat von JDisc; nur dann prüft die Bridge das Zertifikat von JDisc.

Auf einem Rechner können mehrere Bridges laufen, zum Beispiel eine je JDisc-Server.
Jede Bridge hat ihre eigene ID, Registrierungsdatei, ihren eigenen Dienst und ihre eigene JDisc-Verbindung.

### Bridge als Dienst betreiben

Als Dienst installiert läuft die Bridge im Hintergrund, startet mit dem Rechner und startet nach einem Fehler neu.
Führen Sie die Befehle in dem Ordner mit dem Programm und seiner Registrierungsdatei aus; ersetzen Sie den Dateinamen durch den Ihrer Plattform.

| Aufgabe | Linux und macOS | Windows (Eingabeaufforderung mit **Als Administrator ausführen**) |
|---|---|---|
| Installieren oder aktualisieren | `sudo ./i-doit-up-jdisc-bridge-linux-x64 install` | `.\i-doit-up-jdisc-bridge-windows-x64.exe install` |
| Zustand anzeigen | `sudo /opt/jdisc-agent/<agent ID>/jdisc-agent status` | `"C:\Program Files\JDisc Agent\<agent ID>\jdisc-agent.exe" status` |
| Steuern | `start`, `stop`, `restart` | `start`, `stop`, `restart` |
| Entfernen | `uninstall` (behält Registrierung und JDisc-Verbindung), `uninstall --purge` (entfernt sie auch) | ebenso |

- Der Dienst heißt **i-doit up jdisc bridge (<erste 8 Zeichen der Bridge-ID>)**.
    Ein erneutes `install` aktualisiert diesen Dienst, statt einen zweiten anzulegen.
- `status` zeigt, ob der Dienst läuft und ob die Bridge registriert ist.
- Laufen mehrere Bridges auf einem Rechner, ergänzen Sie `--bridge <Bridge-ID>`.
- Der Dienst hält Registrierung und JDisc-Verbindung in einem eigenen Datenordner, den nur das Dienstkonto und Administratoren lesen können.
- Unter Linux braucht der Dienst systemd; seine Meldungen stehen in `journalctl -u jdisc-agent-<agent ID>`.
    Unter Windows stehen sie in der Ereignisanzeige unter **Windows-Protokolle > Anwendung**, Quelle **JDisc Agent**.

Startet man die Bridge ohne Befehl, läuft sie auch in einem Konsolenfenster; sie endet dann, wenn das Fenster geschlossen wird.

### Proxy verwenden

Erreicht der Rechner der Bridge i-doit up nur über einen HTTP-Proxy, ergänzen Sie den Proxy beim Installationsbefehl:

```bash
sudo ./i-doit-up-jdisc-bridge-linux-x64 install --proxy http://proxy.example.com:3128
```

- Unterstützt werden nur HTTP-Proxys, die `CONNECT` erlauben, keine SOCKS-Proxys.
- Zugangsdaten gehören in die Adresse: `http://user:password@proxy.example.com:3128`.
- Nur die Verbindung zu i-doit up läuft über den Proxy, die Verbindung zu JDisc nicht.
- `install --proxy <andere Adresse>` ändert den Proxy, `install --proxy none` entfernt ihn.

### Bridge aktualisieren

Die Spalte **Version** der Bridge-Liste zeigt die Version jeder Bridge.
**Update verfügbar** markiert Bridges, die älter sind als die Version, die das Add-on anbietet.
Ein Klick auf die Markierung öffnet den Dialog **i-doit up jdisc bridge aktualisieren**:

1. **Neues Programm herunterladen** für das Betriebssystem der Bridge.
    Die Registrierungsdatei bleibt dieselbe.
2. **Wählen Sie, wie die i-doit up jdisc bridge läuft:** **Dienst** oder **Terminal oder Windows-Prozess**.
3. **Neues Programm installieren:** Führen Sie die Befehle aus, die der Dialog zeigt.
    Bei einem Dienst ersetzt `install` das Programm und startet den Dienst neu; die Bridge behält Namen, Sync-Protokolle, Zeitpläne und JDisc-Verbindung.

## Bridges

**Add-ons > JDisc** listet die Bridges mit Status, Zeitpunkt der letzten Synchronisierung und Version.
Durchsuchen Sie die Liste mit **Suche**, sortieren Sie sie über einen Spaltenkopf und blättern Sie durch lange Listen.
Die Symbole am Anfang einer Zeile öffnen die Bridge, starten eine Synchronisierung, planen eine Synchronisierung, zeigen die Geräteliste oder löschen die Bridge.

| Status | Bedeutung |
|---|---|
| **Online** | Die Bridge läuft und ist mit JDisc verbunden. |
| **Keine Verbindung zu JDisc** | Die Bridge läuft, aber ihre JDisc-Verbindung ist nicht eingerichtet oder schlägt fehl. |
| **Offline** | Die Bridge antwortet nicht: Sie läuft nicht oder erreicht das Add-on nicht. |
| **Inaktiv seit …** | Die Bridge hat seit mehr als 30 Tagen nicht geantwortet. Sie wird nicht automatisch entfernt. |

### Die Bridge-Seite

Die Bridge-Seite zeigt oben Namen und Status der Bridge, dahinter **Synchronisierung starten** und **Discovery starten** sowie die Schaltflächen **Synchronisierungsprofile** und **Matching-Profile**, die die Profile in einem neuen Tab öffnen.
Die Seitenleiste wechselt zwischen den Bereichen der Bridge:

| Bereich | Inhalt |
|---|---|
| **Sync-Protokolle** | Die vergangenen Synchronisierungen der Bridge, siehe [Sync-Protokolle](#sync-protokolle-ansehen). Die Seite öffnet hier. |
| **Geräteliste** | Alle Geräte, die JDisc erkannt hat, siehe [JDisc durchsuchen und eine Auswahl synchronisieren](#jdisc-durchsuchen-und-eine-auswahl-synchronisieren). |
| **Geplante Synchronisierungen** | Die geplanten Synchronisierungen, siehe [Geplante Synchronisierungen](#geplante-synchronisierungen). |
| **Discovery-Info** | Was JDisc gerade tut, siehe [Discovery-Info](#discovery-info). |
| **Einstellungen der i-doit up jdisc bridge** | Die Abschnitte **Allgemein** (Name), **JDisc-Server** (Hostadresse, Benutzername, Passwort, Port, CA-Zertifikat, mit **Verbindung prüfen**) und **Registrierungsdatei** (Datei erneut herunterladen) sowie **i-doit up jdisc bridge löschen**. |

In **Einstellungen der i-doit up jdisc bridge** bearbeiten Sie jeden Wert einzeln wie ein Feld einer Kategorie: Doppelklicken Sie ihn oder klicken Sie auf den Stift, ändern Sie ihn und bestätigen Sie mit dem Häkchen oder der **Eingabetaste**.
Das Bestätigen speichert den Wert sofort.
Das gespeicherte Passwort wird nie angezeigt.
Ändern Sie die Hostadresse, öffnet sich darunter **Passwort**; geben Sie das JDisc-Passwort erneut ein und bestätigen Sie, damit das gespeicherte Passwort nie an einen anderen Server geht.
Die JDisc-Verbindung ist auf der Bridge gespeichert und kann daher nur angezeigt und geändert werden, solange die Bridge online ist.

Das Löschen einer Bridge entfernt sie in i-doit up, zusammen mit ihren Sync-Protokollen und Zeitplänen; in JDisc ändert sich nichts.
Eine laufende Bridge erfährt, dass sie gelöscht wurde, stellt die Arbeit ein und nennt den Befehl, der sie von ihrem Rechner entfernt.

## Geräte synchronisieren

1. Öffnen Sie die Bridge und klicken Sie auf **Synchronisierung starten**.
2. Wählen Sie das **Sync-Profil** und das **Matching-Profil**.
    Vorausgewählt sind die Profile, die Sie in diesem Browser zuletzt gewählt haben, sonst die Vorgabeprofile.
3. Prüfen Sie die Schätzung unter **Erwartetes Ergebnis** (siehe unten).
4. Klicken Sie auf **Synchronisierung starten**.
    Das Sync-Protokoll des Laufs öffnet sich auf seiner **Übersicht** und zeigt den Fortschritt.
    Sie können die Seite verlassen; die Synchronisierung läuft weiter.

In Ihrem i-doit up läuft immer nur eine Synchronisierung, für alle Bridges zusammen.
Solange eine Synchronisierung läuft oder pausiert ist, zeigt jede Bridge-Seite einen Hinweis mit Bridge, Fortschritt und wer sie gestartet hat; **Fortschritt anzeigen** öffnet ihr Sync-Protokoll.
Die Schaltflächen, die eine weitere Synchronisierung starten würden, sind bis zu ihrem Ende nicht verfügbar; ihr Tooltip sagt, warum.

### Schätzung vor der Synchronisierung

Wenn Sie ein Sync-Profil wählen, zeigt der Dialog unter **Erwartetes Ergebnis** eine Schätzung:

- **Neue Objekte**, **Vorhandene Objekte aktualisiert** und **Objekte nach der Synchronisierung**, jeweils ungefähr (zum Beispiel _~38_).
    **Objekte nach der Synchronisierung** wird mit dem Objektlimit der Instanz verglichen.
- Eine Zeile je Art mit neuen und aktualisierten Objekten: **Geräte** und je nach Sync-Profil **Anwendungen**, **Personen**, **Betriebssysteme**, **Netze** und **VLANs**.
- **Nicht mitgezählt: …** nennt die Arten, die die Synchronisierung anlegt, die Zahlen aber auslassen: Datenbanken, Cluster und Kubernetes-Objekte.

Die ersten Zahlen erscheinen nach wenigen Sekunden.
Danach gleicht der Dialog jedes Gerät mit dem gewählten Matching-Profil ab, wie es die Synchronisierung täte, und aktualisiert die Zahlen; Sie können die Synchronisierung währenddessen schon starten.

Warnungen unter den Zahlen:

- **Nahe an Ihrem Objektlimit** ab 80 % des Objektlimits; **Objektlimit überschritten**, wenn die Synchronisierung es überschreiten würde.
    Beide schlagen eine kleinere erste Synchronisierung vor: wenige Geräte mit **Auswahl synchronisieren** oder ein Sync-Profil ohne die Bereiche **Software und Softwarezuweisungen** und **Benutzer**.
- **i-doit up könnte der Speicher ausgehen**, wenn frühere Synchronisierungen an Geräten mit vielen installierten Anwendungen gescheitert sind.
    Erhöhen Sie `memory_limit` von PHP oder lassen Sie Anwendungen mit dem Softwarefilter weg.
- **Ausgelassene Zuordnungen** nennt zugeordnete Gerätetypen, die Ihr JDisc nicht kennt.

Jede Anwendung und jede Person ist ein eigenes Objekt.
Eine Software-Synchronisierung kann viele Objekte anlegen; prüfen Sie die Zeile **Anwendungen** und nutzen Sie den [Softwarefilter](#softwarefilter).

### Was die Synchronisierung mit jedem Gerät tut

| Ergebnis | Bedeutung |
|---|---|
| **Angelegt** | Kein Objekt passt; ein neues Objekt wird in der Klasse angelegt, die das Sync-Profil nennt. |
| **Aktualisiert** | Ein vorhandenes Objekt passt, auch ein von Hand angelegtes. Es behält Titel und Klasse; nennt das Sync-Profil eine andere Klasse, vermerkt das Protokoll das (**Klasse weicht ab**). |
| **Unverändert** | In JDisc hat sich seit der letzten Synchronisierung nichts geändert; das Objekt wird nicht angefasst und bekommt keine Logbucheinträge. |
| **Übersprungen** | Die Zuordnung ist nicht sicher: Das Gerät passt zu mehreren Objekten, oder ein anderes Gerät derselben Synchronisierung passt zum selben Objekt. Nichts wird geändert. |
| **Fehlgeschlagen** | Das Schreiben ist fehlgeschlagen; das Protokoll sagt warum, und die nächste Synchronisierung versucht es erneut. |

- Ein neues Objekt bekommt den Gerätenamen aus JDisc als Titel; ohne Namen den Computernamen, dann Hersteller und Modell, dann die Seriennummer.
- Die Synchronisierung schreibt die Kategorien, die das Sync-Profil auswählt, soweit die Klasse des Objekts sie hat.
    Bei von Hand dokumentierten Objekten ergänzt sie keine CPUs, keinen Speicher und keine Hostnamen, wenn das Objekt schon welche hat.
- Jedes Objekt, das die Synchronisierung anlegt oder aktualisiert, bekommt das Tag **JDisc**; Ihre eigenen Tags bleiben.
- Würde eine Synchronisierung viele neue Objekte anlegen, während die meisten Objekte früherer Synchronisierungen in JDisc nicht mehr vorkommen (zum Beispiel nach einem Neuaufbau der JDisc-Datenbank), stoppt sie, bevor sie etwas ändert, und sagt warum.

**Neu beginnen:** Filtern Sie die Objekte in i-doit up nach dem Tag **JDisc** und löschen Sie sie dort.
Auch Objekte, die es vorher gab und die eine Synchronisierung aktualisiert hat, tragen das Tag; prüfen Sie die Liste daher zuerst.
Klassen, Kategorien und Profile, die das Add-on angelegt hat, bleiben.

### JDisc durchsuchen und eine Auswahl synchronisieren

**Geräteliste** auf der Bridge-Seite listet alle Geräte, die JDisc erkannt hat: Name, Gerätetyp, Bereich, Betriebssystem, IP-Adresse, Seriennummer, das Objekt in i-doit up (**i-doit up-Objekt**) und wann JDisc das Gerät zuletzt gesehen hat.

- **Filter** durchsucht Name, Typ, Betriebssystem, Hersteller, Modell, Seriennummer, IP-Adresse, Objekttitel und JDisc-ID.
- **Bereiche**, **Synchronisierungsstatus** (**Nicht synchronisiert**, **Synchronisiert**) und **Betriebssystem-Support** grenzen die Liste ein.
- Zeigen Sie auf einen Namen und klicken Sie auf das Tab-Symbol, um das Gerät im JDisc-Webclient zu öffnen; zeigen Sie auf ein Objekt, um es in i-doit up zu öffnen.
- Das Add-on hält die Liste eine Minute lang vor; **Daten neu laden** liest sie erneut.

Mit dem Recht **Start JDisc syncs** wählen Sie Geräte über die Kontrollkästchen aus und klicken auf **Auswahl synchronisieren**, oder Sie klicken in der Zeile eines Geräts auf **„<Name>“ synchronisieren**.
Der Dialog fragt nach Sync-Profil und Matching-Profil und startet die Synchronisierung.
Die Auswahl wird genau wie bei einer vollständigen Synchronisierung synchronisiert; Geräte, die das Sync-Profil nicht abdeckt, bleiben außen vor.
Benutzer synchronisiert nur eine vollständige Synchronisierung.

### Laufende Synchronisierung verfolgen und steuern

Während eine Synchronisierung läuft, zeigt die **Übersicht** ihres Sync-Protokolls die Zeit seit dem Start, einen Fortschrittsbalken, den aktuellen Schritt und die neuesten Protokollzeilen.
Mit dem Recht **Start JDisc syncs**:

- **Pausieren** hält die Synchronisierung nach dem aktuellen Geräteblock an.
    Eine pausierte Synchronisierung wird nach 24 Stunden automatisch gestoppt.
- **Fortsetzen** setzt eine pausierte Synchronisierung dort fort, wo sie angehalten hat.
- **Stoppen** beendet die Synchronisierung nach dem aktuellen Schritt, nachdem Sie bestätigt haben.
    Bereits geschriebene Objekte bleiben; das Protokoll wird mit dem Status **Gestoppt** gespeichert.

Das Verlassen der Seite stoppt die Synchronisierung nicht.

## Geplante Synchronisierungen

Synchronisierungen können von selbst laufen, zum Beispiel jede Nacht.
Klicken Sie in der Bridge-Liste auf **Synchronisierung planen** oder im Bereich **Geplante Synchronisierungen** der Bridge auf **Neuer Zeitplan**.
Der Bereich braucht die Rechte **Manage scheduled syncs**, **Start JDisc syncs** und **Manage JDisc settings**.

Der Dialog **Synchronisierung planen** hat diese Felder:

| Feld | Inhalt |
|---|---|
| **Name** | Optional. Leer ergibt einen Namen wie _Wöchentliche Synchronisierung (Montag 02:00)_. |
| **Sync-Profil**, **Matching-Profil** | Wie bei **Synchronisierung starten**. |
| **Wiederholung** | **Einmalig** (Datum und Uhrzeit), **Täglich** (Uhrzeit), **Wöchentlich** (Wochentage und Uhrzeit) oder **Monatlich** (Tag des Monats und Uhrzeit). Eine monatliche Synchronisierung an einem Tag, den der Monat nicht hat, läuft an seinem letzten Tag. |
| **Uhrzeit** | Die Uhrzeit in der Zeitzone Ihres Browsers beim Anlegen (_Zeitzone: Europe/Berlin_). Der Zeitplan behält diese Zeitzone. |
| **Benachrichtigungen** | **E-Mail senden, wenn die Synchronisierung beendet ist** und **E-Mail senden, wenn die Synchronisierung fehlschlägt**: Wählen Sie Benutzer von i-doit up mit E-Mail-Adresse. Ein leeres Feld sendet keine E-Mail. |

**Zeitplan speichern** speichert den Zeitplan.
Weil beim Ausführen niemand angemeldet ist, legt das Speichern ein API-Token von i-doit up für Sie an, das _JDisc scheduled syncs_ heißt; die Synchronisierungen laufen als Sie.
Zum Anlegen des Tokens braucht es das Recht von i-doit up, Benutzer zu verwalten; meist speichert daher ein Administrator die Zeitpläne.
Bearbeitet jemand anderes den Zeitplan, läuft er ab dann als diese Person.

Die Liste zeigt jeden Zeitplan mit Wiederholung, Profilen, **Nächste Ausführung**, **Letzte Ausführung** und **Status** (**Aktiv**, **Läuft**, **Nicht ausführbar**, **Inaktiv**, **Abgeschlossen**).
Die Symbole einer Zeile bearbeiten, deaktivieren oder aktivieren oder löschen den Zeitplan oder zeigen das Sync-Protokoll der letzten Ausführung.

- Läuft beim Fälligwerden eine andere Synchronisierung, wartet der Zeitplan (**Nach der laufenden Synchronisierung**) und startet innerhalb einer Minute nach deren Ende.
- Ein Zeitplan, dessen Profil gelöscht wurde, zeigt **Nicht ausführbar**; bearbeiten Sie ihn und wählen Sie ein anderes Profil.
- Verpasste Zeitpunkte, zum Beispiel während das Add-on gestoppt war, werden nicht nachgeholt.
- Die E-Mails brauchen einen Mailserver, den der Betreiber des Add-ons eingerichtet hat; ohne ihn sagt der Dialog das.

## Sync-Protokolle ansehen

**Sync-Protokolle** listet die vergangenen Synchronisierungen der Bridge, die neueste zuerst, mit **Status**, **Start**, **Ende**, **Auslöser** (**Manuell**, **Einzelnes Gerät**, **Geplant: <Name>**), **Gestartet von**, den Profilen und der Zahl der Geräte **Angelegt**, **Aktualisiert**, **Übersprungen** und **Fehlgeschlagen**.
Die Symbole am Anfang einer Zeile öffnen das Protokoll (**Protokoll öffnen**) oder speichern es als Textdatei (**Protokoll herunterladen**).
Ein Klick auf das Tab-Symbol neben einer Zahl öffnet die Geräte mit diesem Ergebnis.

| Status | Bedeutung |
|---|---|
| **Erfolgreich** | Die Synchronisierung ist ohne Fehler beendet. |
| **Mit Fehlern abgeschlossen** | Die Synchronisierung ist beendet, aber einige Geräte oder andere Daten konnten nicht geschrieben werden. |
| **Fehler** | Die Synchronisierung ist fehlgeschlagen. |
| **Gestoppt** | Jemand hat die Synchronisierung gestoppt. |
| **Läuft**, **Pausiert** | Die Synchronisierung ist noch nicht beendet. |

Ein geöffnetes Protokoll hat drei Teile:

- **Übersicht:** Status des Laufs, Auslöser, wer ihn gestartet hat, die Profile, Start und Ende, die benötigte Zeit und die Zahl der angelegten, aktualisierten und übersprungenen Geräte mit **Geräte anzeigen**.
    Ist die Synchronisierung fehlgeschlagen, nennt die Übersicht **Was ist schiefgegangen** und **Was Sie tun können** und bietet den nächsten Schritt als Schaltfläche an, zum Beispiel **JDisc-Server-Einstellungen öffnen** oder **Synchronisierung erneut starten**.
    **Leistung** zeigt, wofür die Synchronisierung ihre Zeit gebraucht hat.
- **Synchronisierte Geräte:** jedes Gerät mit seinem Ergebnis, JDisc-Gerät und Typ, Objekt und Klasse in i-doit up und dem Grund, zum Beispiel wie es erkannt wurde oder warum es übersprungen wurde.
    Filtern Sie mit **Suche**, **Gerätetyp** und **Ergebnis**.
- **Protokoll:** alle Protokollzeilen mit **Datum und Uhrzeit**, **Schweregrad** (**Fehler**, **Warnung**, **Info**) und **Meldung**.
    Filtern Sie mit **Suche**, **Schweregrad**, **Von** und **Bis**.

Für jedes angelegte oder aktualisierte Gerät sagt das Protokoll Kategorie für Kategorie, was die Synchronisierung geändert hat.
Die Werte vorher und nachher stehen in der Historie des Objekts in i-doit up.

Sync-Protokolle werden 30 Tage aufbewahrt; das neueste Protokoll jeder Bridge bleibt immer erhalten.
Laden Sie ein Protokoll herunter, wenn Sie es länger brauchen.

## Discovery-Info

**Discovery-Info** auf der Bridge-Seite zeigt, was JDisc gerade tut, live aus JDisc gelesen und alle 10 Sekunden aktualisiert.
Sie braucht das Recht **View JDisc discovery info**.

- Vier Karten: **Erkannte Geräte**, **Prozessstatus**, **Durchschn. Scandauer** und **Letzter Discovery-Scan**.
- **Geräte-Warteschlange:** ein Banner, solange ein Discovery-Job läuft, mit Laufzeit, Fortschrittsbalken und **Stoppen**; dazu **Wird gescannt**, **Geplante Warteschlange** und **Warteschlange auf Anforderung**.
- **Eingerichtete Discovery-Jobs:** jeder JDisc-Job mit **Job**, **Status**, **Letzte Ausführung**, **Dauer** und den Geräten **Erkannt** und **Gesehen** des letzten Laufs.

Mit dem Recht **Start JDisc discovery jobs**:

- **Jetzt ausführen** startet einen Job, wenn kein Job läuft.
- **Stoppen** stoppt einen laufenden Job.
- JDisc führt immer nur einen Job aus.
    Läuft ein Job, bieten die anderen Jobs **Einreihen** an; das Add-on startet eingereihte Jobs nacheinander.
    **Entfernen** nimmt einen Job wieder aus der Warteschlange.
- **Discovery starten** oben auf der Bridge-Seite öffnet einen Dialog, in dem Sie einen Job wählen und starten.

Ein Discovery-Job aktualisiert nur JDisc.
Um die Ergebnisse nach i-doit up zu holen, starten Sie eine Synchronisierung oder nutzen eine geplante Synchronisierung.

## Sync-Profile

Öffnen Sie **Einstellungen > JDisc > Sync Profile**.
Sie brauchen das Recht **Manage sync profiles**.
Die Liste zeigt die Sync-Profile mit Beschreibung, Informationsbereichen und Zahl der Zuordnungen; das Vorgabeprofil ist mit **Vorgabe** markiert.

- **Neues Profil** legt ein Profil an; die Symbole einer Zeile bearbeiten, duplizieren, exportieren oder löschen es.
- Löschen Sie ein Profil, das geplante Synchronisierungen verwenden, nennt die Rückfrage diese Zeitpläne; sie laufen erst wieder, wenn Sie darin ein anderes Profil wählen.
- **Name** durchsucht die Profilnamen, **Informationsbereiche** filtert die Liste.

Der Editor hat diese Reiter:

| Reiter | Inhalt |
|---|---|
| **Allgemein** | **Name** (Pflicht, eindeutig) und **Beschreibung**. Oben sagt **Vorschaudaten aus**, aus welcher Bridge die Vorschauen lesen und wie alt die Daten sind; **Daten neu laden** liest sie erneut. |
| **Informationsbereiche** | Die zu synchronisierenden Bereiche, je eine Karte. |
| **Gerätezuordnung** | In welche Klasse von i-doit up jeder JDisc-Gerätetyp synchronisiert wird, mit **Zuordnung hinzufügen**, **Auf vorgeschlagene Zuordnung zurücksetzen** und **CMDB-Struktur prüfen**. |
| **Kategorien** | Welche Kategorien die Synchronisierung für jedes Gerät schreibt. |
| **Softwarefilter** | Nur mit dem Bereich **Software und Softwarezuweisungen**. |
| **Benutzer** | Nur mit dem Bereich **Benutzer**. |

Ein Reiter, der Aufmerksamkeit braucht, zeigt ein Warnzeichen mit der Zahl der Probleme.
**Speichern** speichert das Profil und bleibt im Editor; es ist nicht verfügbar, bis alle Probleme behoben sind.
**Schließen** (oder **Abbrechen** bei ungespeicherten Änderungen) führt zurück zur Liste.
Verlassen Sie den Editor über das Menü, bleiben Ihre Änderungen für diesen Browser-Tab erhalten; öffnen Sie das Profil erneut, entscheiden Sie mit **Änderungen wiederherstellen** oder **Verwerfen**.

### Die Vorgabeprofile

Das **Vorgabe-Sync-Profil** synchronisiert jeden verfügbaren Informationsbereich mit seinen vorgeschlagenen Zuordnungen, jede Kategorie, jeden Benutzertyp und die 100 Anwendungen, die auf den meisten Geräten installiert sind.
Das **Vorgabe-Matching-Profil** vergleicht Seriennummer, MAC-Adressen und Objekttitel mit Klasse in dieser Reihenfolge; die IP-Adressen entscheiden zwischen Kandidaten.

Beide sind gewöhnliche Profile: Sie können sie bearbeiten, duplizieren oder löschen.
Enthält eine Liste kein Profil mehr, legt **Vorgabeprofil anlegen** die Vorgabe erneut an.

### Informationsbereiche

Ein Klick auf eine Karte wählt einen Bereich aus, ein weiterer Klick wählt ihn ab.
Eine Markierung sagt, wie viele Zuordnungen der Bereich hinzufügt und wie viele Geräte dieser Typen JDisc hat, zum Beispiel _335 Geräte in JDisc_.
**Zuordnungen anzeigen** listet die Gerätetypen des Bereichs und die Klasse, die jeder bekommt.

| Bereich | Synchronisiert als (Beispiele) |
|---|---|
| **Server und Clients** | Server, Blade-Server, Client, Blade-Chassis |
| **Virtualisierung** | Virtuelle Maschine, Virtualisierungshost, Cluster |
| **Netzwerkgeräte** | Switch, Router, Firewall, WLAN-Access Point, Stack, Patchpanel |
| **Speichersysteme** | Speichergerät, Tape library, Fibre-Channel-Switch |
| **Drucker und Peripherie** | Drucker, Multifunktionsgeräte, Scanner, USV, Tastatur, Maus, Gerät |
| **Mobilgeräte** | Mobiltelefon, die Klasse Tablet des Add-ons, Client |
| **Telefonie** | VoIP-Telefon, Telefon, Telefonsystem |
| **Strom und Gebäudetechnik** | Stromverteilereinheit, Stromquelle, Klimaanlage, Rack |
| **Audio, Video und Überwachung** | Videoüberwachungssysteme, Anzeige, Fernseher, Projektor, Lautsprecher |
| **Appliances** | Gerät, Firewall |
| **Industrie- und Gebäudeautomation** | Gerät |
| **Cloud**, **Container** | Die Cloud- und Container-Klassen des Add-ons, siehe [Klassen und Kategorien des Add-ons](#klassen-und-kategorien-des-add-ons) |
| **Software und Softwarezuweisungen** | Ein Objekt der Klasse **Anwendung** je installierter Anwendung, den Geräten in **Installierte Software** zugewiesen. Wählt auch **Server und Clients** und **Virtualisierung** aus. |
| **Benutzer** | Ein Objekt der Klasse **Person** je Verzeichnis- oder Cloud-Benutzer der gewählten Benutzertypen. |
| **Verkabelung und Ports** | Keine Objekte: wählt die Kategorien **Netzwerkports** und **Kabelverbindungen** aus. |

Container und Kubernetes-Pods werden nicht als Objekte synchronisiert; sie sind Einträge der Kategorien **Container** und **Kubernetes**.
Geräte, die JDisc nicht identifizieren konnte (_Unidentified Device_, _Unknown SNMP Device_, _Unassigned Device_), haben keine vorgeschlagene Zuordnung; hinterlegen Sie in JDisc Zugangsdaten für sie, dann legt die nächste Synchronisierung sie mit ihrer richtigen Klasse an.

### Gerätezuordnung

Jede Zuordnung weist einem JDisc-Gerätetyp eine Klasse von i-doit up zu, optional mit Betriebssystemfilter, Standort und Lebenszyklusphase.

- **Vorgeschlagen**e Zuordnungen kommen aus den gewählten Bereichen.
    Sie lassen sich weder bearbeiten noch entfernen; **Als eigene Zuordnung duplizieren** legt darüber eine bearbeitbare Kopie an, und die vorgeschlagene Zuordnung wird als **Ersetzt** markiert.
- Eigene Zuordnungen ändern Sie in der Tabelle (Stift oder Doppelklick) oder in einem Dialog (**Zuordnung bearbeiten**); Sie können sie duplizieren, verschieben und entfernen.
- Die Liste wird von oben nach unten geprüft, und die erste passende Zuordnung bestimmt die Klasse.
    Setzen Sie Zuordnungen mit Filter über die Zuordnung ohne Filter desselben Gerätetyps, zum Beispiel:
    - Desktop, Filter `^Linux.*` → Server
    - Desktop, Filter `^Windows.*` → Client
    - Desktop, ohne Filter → Client
- Der **Betriebssystemfilter** ist ein regulärer Ausdruck, der ohne Rücksicht auf Groß- und Kleinschreibung mit dem Betriebssystemnamen aus JDisc verglichen wird.
    **In JDisc gefundene Betriebssysteme** schlägt die Namen vor, die JDisc für den Gerätetyp meldet.
- **Standort** und **Lebenszyklusphase** werden gesetzt, wenn die Synchronisierung ein Objekt anlegt.
    Mit **Bei jeder Synchronisierung auch bei vorhandenen Objekten überschreiben** werden sie auch auf vorhandene Objekte geschrieben.
- **Zuordnung hinzufügen** ordnet jeden Gerätetyp zu, den JDisc kennt, auch außerhalb der gewählten Bereiche (Bereich **Andere Gerätetypen**).

Markierungen in der Spalte **Hinweise**:

| Markierung | Bedeutung |
|---|---|
| **Ersatzklasse** | Keine Klasse von i-doit up passt; die Zuordnung verwendet Client. Prüfen Sie sie. |
| **JDisc unbekannt** | JDisc kennt den Gerätetyp nicht. Synchronisierungen lassen die Zuordnung aus. |
| **Greift nie** | Eine Zuordnung darüber hat denselben Gerätetyp und denselben oder keinen Filter. |
| **Ersetzt** | Eine eigene Zuordnung darüber übernimmt die Geräte dieser vorgeschlagenen Zuordnung. |
| **Keine Software** | Die Klasse hat keine Kategorie **Installierte Software**; die Geräte werden ohne Software synchronisiert. |

**CMDB-Struktur prüfen** listet die Klassen, die das Profil beschreibt, zusammen mit den Kategorien, die ihnen fehlen.
**Zuweisen** ergänzt die fehlenden Kategorien einer Klasse, **Alle zuweisen** die aller Klassen.
Das Zuweisen ergänzt nur Kategorien.
Es braucht das Recht von i-doit up, Klassen zu verwalten, siehe [Benutzerdefinierte Klassen erstellen](custom-classes.md).

### Kategorien

Der Reiter **Kategorien** wählt, was die Synchronisierung für jedes Gerät schreibt; jede Kategorie ist eine Karte mit einem Info-Symbol, das sagt, was sie aus JDisc übernimmt.
**General** (Titel, Lebenszyklusphase, Tag **JDisc**) wird immer geschrieben; **Installierte Software** folgt dem Software-Bereich.

| Kategorie | Aus JDisc |
|---|---|
| **Modell** | Hersteller, Modell, Seriennummer, Firmware |
| **CPU** | Hersteller, Modell, Taktfrequenz, Kerne, Threads jedes Prozessors |
| **Speicher** | Hersteller, Modell, Größe jedes Moduls |
| **Hostadresse** | IP-Adressen mit Subnetz und MAC-Adresse |
| **Hostname** | Der Computername |
| **Grafikkarte** | Der Grafikcontroller mit dem meisten Speicher; alle Karten in **Graphics adapters** |
| **Speichergeräte** | Die physischen Festplatten; ihre Partitionen in **Disk partitions** |
| **Volumes** | Name, Einhängepunkt, Dateisystem, Größe |
| **Garantie** | Beginn und Dauer der Support-Ansprüche |
| **Buchhaltung** | Die Inventarnummer (Asset-Tag) |
| **Netzwerkports** | Die Schnittstellen mit MAC-Adresse, Typ, Geschwindigkeit, Status und VLANs |
| **Kabelverbindungen** | Welcher Port mit welchem Port welches Geräts verbunden ist, mit dem Protokoll (LLDP, CDP und weitere) |
| **Betriebssystem** | Ein Objekt der Klasse Betriebssystem je Familie und Version, in **Installiertes Betriebssystem** mit Installationsdatum, Patchlevel und Kernel |
| **Netze** | Die IPv4- und IPv6-Netze als Objekte der Klasse Netzwerk |
| **WLAN-Netze** | SSID und Verschlüsselung |
| **Benutzerkonten** | Die lokalen und Systemkonten des Geräts |
| **Dienste**, **Prozesse**, **Lauschende Ports** | Was auf dem Gerät läuft |
| **Sicherheitsstatus** | TPM, Secure Boot, Boot-Modus |
| **Installierte Patches**, **Zertifikate**, **Geplante Aufgaben** | Wie JDisc sie meldet |
| **Mobilfunk** | Modems mit IMEI und SIM-Karte |
| **VM-Host und gehostete VMs** | Verknüpfungen zwischen virtuellen Maschinen und ihren Hosts |
| **Gerätebeziehungen** | Angeschlossene Geräte wie Management-Controller und Stack-Mitglieder |
| **Datenbankinstanzen**, **Datenbanken** | Datenbankinstanzen und jede Datenbank als Objekt der Klasse Datenbankschema |
| **Kontakte (Hauptbenutzer)** | Die Hauptbenutzer des Geräts als Kontakte mit der Rolle _User_ (braucht den Bereich **Benutzer**) |
| **Cloud-Ressource**, **Kubernetes**, **Container**, **Cluster**, **VLANs** | Cloud-Ressourcen, Kubernetes-Cluster mit Namespaces, Workloads und Pods, Container, Cluster und VLANs |

- Das **Vorgabe-Sync-Profil** hat jede Kategorie.
    Neue Profile beginnen mit **Modell**, **CPU**, **Speicher**, **Hostadresse** und **Hostname**.
- Eine Kategorie wird nur auf Objekte geschrieben, deren Klasse sie hat; das Sync-Protokoll zählt die ausgelassenen Geräte.
    Fehlende Kategorien ergänzen Sie mit **CMDB-Struktur prüfen**.
- Ist in JDisc die End-of-Life-Abfrage eingeschaltet, bekommen **Installiertes Betriebssystem** und **Installierte Software** die Felder _End of active support_, _End of security support_, _End of extended support_ und _Support status_ (**Unterstützt**, **Nur Sicherheitsupdates**, **End of Life**, **Unbekannt**), berechnet für den Tag der Synchronisierung.
- Das Abwählen einer Kategorie löscht nichts, was schon in i-doit up steht; die Synchronisierung schreibt sie nur nicht mehr.
- Mehrere Listen (zum Beispiel CPU, Speicher, Netzwerkports, Installierte Software) werden abgeglichen: Einträge, die das Gerät nicht mehr hat, werden entfernt, aber nur Einträge, die die Synchronisierung geschrieben hat.

### Softwarefilter

Mit dem Bereich **Software und Softwarezuweisungen** begrenzen drei Filter die Anwendungen:

| Filter | Wirkung |
|---|---|
| **Whitelist** | Behält nur passende Namen; `*` steht für beliebigen Text, zum Beispiel `Microsoft *`. Leer behält alle. |
| **Blacklist** | Entfernt passende Namen, zum Beispiel `lib*` oder `*-dev`. |
| **Limit für Softwareobjekte** | Behält nur die angegebene Zahl an Anwendungen, die auf den meisten Geräten installierten zuerst (1 bis 10.000; leer für kein Limit). |

Die Filter wirken in dieser Reihenfolge.
Ausgelassene Anwendungen werden weder angelegt noch zugewiesen.
Ein vorhandenes Objekt der Klasse Anwendung mit gleichem Titel wird verwendet, statt ein neues anzulegen.

### Benutzer

Mit dem Bereich **Benutzer** wählt der Reiter **Benutzer**, welche Arten von JDisc-Benutzern zu **Person**-Objekten werden, zum Beispiel **Microsoft-Entra-ID-Benutzer**, **Verzeichnisbenutzer (Active Directory, LDAP)** oder die Benutzer einzelner Cloud-Dienste.
Jede Karte zeigt, wie viele aktive Benutzer des Typs JDisc hat.
**Benutzer vorab ansehen** listet die Benutzer, die die Synchronisierung schreiben würde.

- Ein Benutzer wird über die E-Mail-Adresse, dann über den Namen als vorhandene Person erkannt.
- Deaktivierte Benutzer werden nicht angelegt; ein früher geschriebener Benutzer bekommt den Status Disabled.
- Lokale und Systemkonten sind keine Personen; sie sind Einträge der Kategorie **Benutzerkonten** an ihrem Gerät.

### Sync-Profile exportieren und importieren

- **Export:** Wählen Sie Profile über die Kontrollkästchen aus und klicken Sie auf **Auswahl exportieren (n)**, oder nutzen Sie das Export-Symbol einer Zeile.
    Die Datei enthält nur die Einstellungen der Profile.
- **Import:** Klicken Sie auf **Importieren** und wählen Sie die Datei (`.json`, bis 1 MB).
    Bevor etwas gespeichert wird, listet der Dialog jedes Profil mit dem, was der Import tut: **Neu**, **Neuer Name**, **Ersetzt vorhandenes** oder **Nicht importierbar** mit dem Grund.
    Für Namen, die es schon gibt, wählen Sie **Als neue Profile importieren** oder **Vorhandene Profile ersetzen**.

Matching-Profile lassen sich nicht exportieren oder importieren.

## Matching-Profile

Öffnen Sie **Einstellungen > JDisc > Matching Profile**.
Sie brauchen das Recht **Manage matching profiles**.
Die Liste zeigt die Profile mit der Spalte **Abgleich**, die die Merkmale in der Reihenfolge ihrer Prüfung nennt.

Der Editor ist eine Seite mit diesen Abschnitten:

| Abschnitt | Inhalt |
|---|---|
| **Allgemein** | **Name** (Pflicht, eindeutig) und **Beschreibung**. |
| **Abgleichsmerkmale** | **Seriennummer**, **MAC-Adresse**, **Objekttitel + Objektklasse** und **IP-Adresse**. Schalten Sie jedes ein oder aus und ändern Sie die Reihenfolge mit den Pfeil-Schaltflächen oder durch Ziehen. Mindestens eines muss eingeschaltet sein. |
| **Gerätefamilien** | **Cloud-Ressourcen über ihre JDisc-Ressourcen-ID erkennen** und **Kubernetes-Dienste über ihre JDisc-Ressourcen-ID erkennen**, beide standardmäßig eingeschaltet. |
| **Blacklist** | **Seriennummern-Blacklist** und **MAC-Adressen-Blacklist**: Werte, die viele Geräte teilen und die nie zum Abgleich verwendet werden dürfen. |
| **Weitere Optionen** | **Private IP-Adressen ignorieren**, für Standorte, die dieselben privaten Bereiche nutzen. |

So entscheidet der Abgleich:

1. Die eingeschalteten Merkmale werden von oben nach unten geprüft; das erste Merkmal, das genau ein Objekt findet, entscheidet.
2. Findet ein Merkmal mehrere Objekte, grenzen die folgenden Merkmale sie ein.
3. **IP-Adresse** erkennt nie allein; sie entscheidet nur zwischen Kandidaten.
4. Entscheidet kein Merkmal, wird das Objekt verwendet, das das Add-on bei einer früheren Synchronisierung für das Gerät vermerkt hat.
    Ohne einen solchen Vermerk ist das Gerät mehrdeutig und wird übersprungen, damit kein falsches Objekt überschrieben wird.

Platzhalter-Seriennummern wie „To be filled by O.E.M.“, unvollständige oder Multicast-MAC-Adressen und Loopback-Adressen werden immer ignoriert.
Ein Kurzname passt zu seinem vollständigen Namen (`srv01` = `srv01.example.com`).

### Abgleich prüfen

**Vorschau** neben dem Titel des Profils öffnet **Abgleich prüfen**.
Wählen Sie ein Sync-Profil (und eine Bridge, wenn mehrere online sind) und klicken Sie auf **Vorschau ausführen**.
Die Vorschau verwendet die aktuellen Einstellungen, auch ungespeicherte, und ändert nichts in i-doit up.

- **Ergebnis** zeigt je Gerät **Aktualisieren**, **Anlegen** oder **Mehrdeutig**.
- **Erkannt über** und **Abgleichswert** zeigen, über welches Merkmal und welchen Wert das Objekt gefunden wurde.
- **Nur was Aufmerksamkeit braucht** behält die mehrdeutigen Geräte und die, deren Objekt eine andere Klasse hat (**Klasse weicht ab**).
    **Grund** sagt, was zu ändern ist.
- Bei einem mehrdeutigen Gerät öffnet **2 im Finder zeigen** die passenden Objekte im Finder.

## Klassen und Kategorien des Add-ons

i-doit up hat keine Klassen für Tablets, Cloud-Ressourcen, Container sowie Kubernetes-Namespaces und -Workloads.
Das Add-on legt sie zusammen mit Kategorien für die Daten aus JDisc an, bei der Einrichtung und zu Beginn jeder Synchronisierung, falls eine fehlt:

| Klasse | Bereich |
|---|---|
| Tablet | Mobilgeräte |
| Cloud virtual machine, Cloud service, Cloud storage, Cloud Kubernetes service | Cloud |
| Container, Kubernetes service, Kubernetes namespace, Kubernetes workload | Container |

- Gibt es in i-doit up schon eine Klasse mit demselben Namen, wird sie verwendet.
- Das Add-on ändert nie die Kategorien einer vorhandenen Klasse.
    Fehlende Kategorien ergänzen Sie mit **CMDB-Struktur prüfen** oder in den Klasseneinstellungen, siehe [Benutzerdefinierte Klassen erstellen](custom-classes.md).
- Person ist eine Klasse von i-doit up; das Add-on legt ihre Kategorien **Directory account** und **Used devices** an, und **CMDB-Struktur prüfen** schlägt vor, sie zuzuweisen.
- Das Add-on pflegt eine Kollektion **JDisc** mit allen Klassen, die die Synchronisierungen verwenden, siehe [Klassen und Kollektionen verwalten](class-collection-management.md).
- Klassen und Kategorien, die das Add-on angelegt hat, bleiben, wenn Sie sie nicht mehr nutzen; entfernen Sie sie bei Bedarf in der CMDB-Konfiguration.

## Das Widget JDisc

Auf der Objektseite zeigt das Widget **JDisc**, was JDisc über das Objekt weiß.
Wie Sie Widgets ein- und ausblenden, steht unter [Objektdetailseite](../user/basics/object-details.md#widgets).

- Die Kopfzeile sagt **Von JDisc verwaltet** oder **Nicht mit JDisc verknüpft**.
    Das Info-Symbol nennt die JDisc-Geräte-ID und die Kategorien, die die Synchronisierung für das Objekt schreibt.
- **Letzte Synchronisierung:** wann die letzte Synchronisierung des Geräts endete, oder **Noch nicht synchronisiert**.
- **Ergebnis:** **Erfolgreich**, **Nicht synchronisiert** oder **Fehlgeschlagen** und was mit dem Objekt geschah.
- **Bridge:** die Bridge, die das Gerät erreicht, mit ihrem Status.
- **OS-Support:** der Supportstatus des Betriebssystems.

Sie können das Objekt weiterhin bearbeiten.
Die nächste Synchronisierung ersetzt die Daten, die JDisc schreibt; alles andere bleibt, wie Sie es festgelegt haben.

Über der Liste stehen die Aktionen:

- **In JDisc öffnen** öffnet das Gerät im JDisc-Webclient in einem neuen Tab.
- **Synchronisierungsprotokoll öffnen** öffnet das Sync-Protokoll der letzten Synchronisierung.
- **Jetzt synchronisieren** synchronisiert nur dieses Objekt mit den Daten, die JDisc jetzt hat.
- **Erfassen und synchronisieren** (im Menü **Weitere Synchronisierungsoptionen** neben **Jetzt synchronisieren**) lässt JDisc das Gerät zuerst neu erfassen und synchronisiert dann das Objekt.
    Dafür braucht der JDisc-Benutzer die Berechtigungen **DiscoverSingleDevice** und **ControlDiscovery**.

**Jetzt synchronisieren** und **Erfassen und synchronisieren** brauchen die Rechte **Start JDisc syncs on objects** und **Start JDisc syncs**.
Ein Dialog fragt zuerst nach Sync-Profil und Matching-Profil.
Ordnet das Matching-Profil das JDisc-Gerät einem anderen Objekt zu oder würde es ein neues anlegen, wird das Gerät übersprungen.
Für ein Objekt, das noch nie synchronisiert wurde, durchsucht das Widget das JDisc jeder Bridge, die online ist, nach Titel, Computername, MAC- und IP-Adresse; findet es mehrere Geräte, wählen Sie das richtige aus.

## Wenn JDisc nicht erreichbar ist

Kann das Add-on JDisc nicht über die Bridge lesen, sagt es, was schiefgegangen ist, und bietet **JDisc-Server-Einstellungen öffnen** und **Erneut versuchen** an:

| Meldung | Ursache | Was Sie tun |
|---|---|---|
| **JDisc hat die Anmeldung abgelehnt** | Benutzername oder Passwort falsch, oder der JDisc-Benutzer ist gesperrt oder darf die API nicht nutzen. | Korrigieren Sie die Werte in **JDisc-Server** und klicken Sie auf **Verbindung prüfen**. |
| **Dem Zertifikat des JDisc-Servers wird nicht vertraut** | Die Bridge vertraut dem Zertifikat von JDisc nicht. | Hinterlegen Sie das CA-Zertifikat von JDisc oder verwenden Sie den Hostnamen, auf den das Zertifikat ausgestellt ist. |
| **Der JDisc-Server ist nicht erreichbar** | Host oder Port falsch, JDisc läuft nicht, oder eine Firewall blockiert die Verbindung. | Prüfen Sie Host und Port und ob JDisc vom Rechner der Bridge erreichbar ist. |
| **Kein JDisc-Server eingerichtet** | Die Bridge hat noch keine JDisc-Verbindung. | Tragen Sie den JDisc-Server ein und prüfen Sie die Verbindung. |
| **JDisc hat die Anfrage abgelehnt** | JDisc hat die Anfrage nicht angenommen. | Prüfen Sie die JDisc-Version und die Berechtigungen des JDisc-Benutzers. |
| **Die i-doit up jdisc bridge antwortet nicht** | Die Bridge läuft nicht oder erreicht i-doit up nicht. | Starten Sie die Bridge oder ihren Dienst. |

## Grenzen

- Es läuft immer nur eine Synchronisierung, für alle Bridges.
- Synchronisierungen ausgewählter Geräte und aus dem Widget synchronisieren keine Benutzer und keine Kontakte.
- Eine Synchronisierung ändert nie die Klasse eines vorhandenen Objekts.
    Um ein Objekt umzuziehen, ändern Sie seine Klasse in i-doit up.
- Benutzer, die aus JDisc verschwinden, bleiben in i-doit up.
- Das Add-on führt verschiedene Schreibweisen einer Anwendung nicht zusammen; jeder Name, den JDisc meldet, ist eine eigene Anwendung.

<!-- REVIEW (`cpm358`, 2026-12-10): Geräte-URLs von JDisc, Bridge-Download, Mailserver für die Zeitplan-E-Mails und die Umgebungsvariablen des Add-ons sind Betreibereinstellungen des Add-on-Dienstes und hier nicht beschrieben. Offen, ob eine eigene Seite für Betreiber eines selbst betriebenen Add-ons gewünscht ist. -->

## Weiterführende Informationen

- [Add-on-Verwaltung](addons.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Benutzerdefinierte Klassen erstellen](custom-classes.md)
- [Klassen und Kollektionen verwalten](class-collection-management.md)
- [Objektdetailseite](../user/basics/object-details.md)
