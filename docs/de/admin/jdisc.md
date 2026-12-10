# JDisc-Add-on

Das JDisc-Add-on verbindet i-doit up mit JDisc Discovery und überträgt die Geräte, die JDisc erkannt hat, in Ihre CMDB.
Diese Seite beschreibt, wie das Add-on arbeitet, was es voraussetzt und wo es in i-doit up erscheint.
Die übrigen Seiten dieses Abschnitts beschreiben die Einrichtung, die Syncs, die Profile und die Rechte im Detail.

## So arbeitet das Add-on

Das Add-on läuft als eigener Dienst neben i-doit up.
Ein kleines Programm, die **i-doit up jdisc bridge**, läuft in Ihrem Netzwerk neben JDisc und gibt die Anfragen des Add-ons an JDisc weiter.

-   Die Bridge baut eine ausgehende WebSocket-Verbindung zum Add-on auf, zu der Adresse und dem Port, die die Einrichtung anzeigt, in der Regel Port 443.
    Läuft i-doit up über HTTPS, ist die Verbindung verschlüsselt.
    Von außen muss nichts die Bridge erreichen, und JDisc muss nicht aus dem Internet erreichbar sein.
-   Die Bridge liest JDisc über die GraphQL-API von JDisc mit einem JDisc-Benutzer, den Sie bei der Einrichtung eingeben.
-   Ein Sync liest die Geräte über die Bridge aus JDisc und schreibt sie als Objekte in i-doit up.
    Ein Sync-Profil legt fest, welche Geräte in welche Klasse synchronisiert werden.
    Ein Matching-Profil legt fest, ob ein Gerät bereits als Objekt existiert.
-   Für jedes Objekt, das ein Sync schreibt, merkt sich das Add-on, zu welchem JDisc-Gerät, welcher Person oder welcher Anwendung es gehört.
    Diese Einträge gelten je Mandant, Bridge und JDisc-ID, daher verwechseln zwei Bridges für zwei JDisc-Server nie ihre Geräte.

Sie können mehrere Bridges betreiben, zum Beispiel eine je JDisc-Server.
Wenn Sie eine Bridge in i-doit up löschen, ändert sich in JDisc nichts.

## Voraussetzungen

-   Ein JDisc-Discovery-Server mit JDisc Discovery 5.0 (Build 5276) oder neuer.
-   JDisc hat bereits Geräte erkannt.
    Mit einem leeren JDisc gibt es nichts zu synchronisieren.
-   Ein JDisc-Benutzer, der die JDisc-API verwenden darf, siehe [Was der JDisc-Benutzer braucht](jdisc/bridge.md#was-der-jdisc-benutzer-braucht).
-   Ein Windows-, Linux- oder macOS-Rechner für die Bridge, idealerweise der JDisc-Server selbst, siehe [Wo die Bridge laufen sollte](jdisc/bridge.md#wo-die-bridge-laufen-sollte).
    Unter Linux braucht die Bridge glibc 2.28 oder neuer (zum Beispiel RHEL 8, Debian 10, Ubuntu 20.04) und systemd, um als Dienst zu laufen.
-   Eine ausgehende Verbindung vom Rechner der Bridge zur WebSocket-Adresse, die die Einrichtung anzeigt, in der Regel über Port 443.
    Bitten Sie Ihr Firewall-Team, sie freizugeben, bevor Sie die Bridge einrichten, oder verwenden Sie einen HTTP-Proxy, siehe [Einen Proxy verwenden](jdisc/bridge.md#einen-proxy-verwenden).
-   Genügend Platz im Objektlimit Ihres i-doit up.
    Jedes synchronisierte Gerät ist ein Objekt, ebenso Anwendungen, Betriebssysteme, Netze, Personen, Datenbanken, VLANs, Cluster sowie Kubernetes-Namespaces und -Workloads.

## Wo JDisc in i-doit up erscheint

Das Add-on ergänzt i-doit up um diese Einträge:

-   **JDisc** erscheint in der Navigation unter **Add-ons**.
    Der Eintrag öffnet die Liste der Bridges oder die Einrichtung der ersten Bridge.
-   Die Gruppe **JDisc** erscheint in der linken Seitenleiste der Einstellungen, mit **Sync-Profile** und **Matching-Profile**.
    Ohne eines der Profilrechte wird die Gruppe nicht angezeigt.
-   Neun Add-on-Rechte erscheinen, siehe [JDisc-Rechte](jdisc/rights.md).
-   Das Widget **JDisc** erscheint auf Objekten, siehe [JDisc-Objekte und Widget](jdisc/objects.md).

Das Add-on folgt der Sprache von i-doit up, Englisch oder Deutsch, auch bei seinen Einträgen in der Navigation, in der Seitenleiste der Einstellungen und in den Rechteeinstellungen.
Namen aus JDisc und i-doit up, etwa Gerätetypen, Klassen und Kategorien, werden nicht übersetzt.

## Bevor Benutzer loslegen

1.  Richten Sie die erste Bridge mit dem Einrichtungsassistenten ein, siehe [JDisc einrichten](jdisc/setup.md).
2.  Vergeben Sie die JDisc-Rechte an die Benutzer, die mit dem Add-on arbeiten.
    Die Admin-Rolle erhält alle Rechte des Add-ons automatisch.
3.  Prüfen Sie vor dem ersten Sync die Schätzung, siehe [Geräte synchronisieren](jdisc/syncs.md).

Die Vorgabeprofile funktionieren ohne weitere Einstellungen, siehe [Sync- und Matching-Profile](jdisc/profiles.md).

## Weiterführende Informationen

-   [JDisc einrichten](jdisc/setup.md)
-   [i-doit up jdisc bridge](jdisc/bridge.md)
-   [Geräte synchronisieren](jdisc/syncs.md)
-   [Sync- und Matching-Profile](jdisc/profiles.md)
-   [JDisc-Objekte und Widget](jdisc/objects.md)
-   [JDisc-Rechte](jdisc/rights.md)
-   [Fehlerbehebung bei JDisc](jdisc/troubleshooting.md)
-   [Add-ons](addons.md)
