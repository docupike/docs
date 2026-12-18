# JDisc-Geräte synchronisieren

Ein Sync überträgt die Geräte, die JDisc erkannt hat, als Objekte in i-doit up.
Diese Seite beschreibt, wie Sie einen Sync starten, was Ihnen die Schätzung sagt, wie Sie einen laufenden Sync verfolgen und steuern, wie Sie Syncs planen und wie Sie die Sync-Protokolle lesen.
Die Profile, die ein Sync verwendet, beschreibt [Sync- und Matching-Profile](profiles.md).

## Einen Sync starten

Ein Sync legt mit einem Sync-Profil fest, welche Geräte in welche Klasse synchronisiert werden, und erkennt mit einem Matching-Profil Geräte, die in i-doit up bereits existieren.
Weil der Sync jedes Objekt von i-doit up liest, braucht die Person, die ihn startet, das i-doit-up-Recht, alle Objekte zu lesen.
Ohne dieses Recht ist **Synchronisierung starten** nicht verfügbar und nennt den Grund.

1.  Öffnen Sie die Bridge aus der Bridge-Liste und klicken Sie auf **Synchronisierung starten**.
2.  Wählen Sie das **Sync-Profil** und das **Matching-Profil**.
    Vorausgewählt sind die zuletzt gewählten Profile, sonst die Vorgabeprofile.
3.  Prüfen Sie die Schätzung unter den Profilen, siehe [Die Schätzung prüfen](#die-schatzung-prufen).
4.  Klicken Sie auf **Synchronisierung starten**.
    Das Sync-Protokoll des Laufs öffnet sich auf seiner **Übersicht** und zeigt den Fortschritt.
    Sie können die Seite verlassen, der Sync läuft weiter.

Einen Sync zu starten, erfordert das Recht **JDisc-Synchronisierungen starten**.

## JDisc durchsuchen und eine Auswahl synchronisieren

Öffnen Sie **Geräteliste** in der Seitenleiste der Bridge-Seite oder **Geräteliste anzeigen** in der Bridge-Liste, um alle Geräte zu durchsuchen, die JDisc erkannt hat.
Die Liste zeigt Name, Gerätetyp, Domäne, Betriebssystem, den Support-Status des Betriebssystems (**Betriebssystem-Support**), IP-Adresse, Seriennummer, das Objekt in i-doit up (**i-doit up-Objekt**) und wann JDisc das Gerät zuletzt gesehen hat.
Darf Ihr i-doit-up-Benutzer nicht jedes Objekt lesen, weist ein Hinweis über der Liste darauf hin, und die Sync-Aktionen sind nicht verfügbar.

-   **Filter** durchsucht Name, Typ, Betriebssystem, Hersteller, Modell, Seriennummer, IP-Adresse, Objekttitel und JDisc-ID.
-   **Bereiche** zeigt nur die gewählten Domänen, und **Synchronisierungsstatus** zeigt nur Geräte, die **Nicht synchronisiert** oder **Synchronisiert** sind.
-   **Betriebssystem-Support** zeigt nur Geräte, deren Betriebssystem einen der gewählten Support-Status hat.
-   Zeigen Sie auf einen Namen und klicken Sie auf das Tab-Symbol, um das Gerät im JDisc-Webclient zu öffnen.
    Dafür müssen Sie in JDisc angemeldet sein.
-   Zeigen Sie auf ein Objekt und klicken Sie auf das Tab-Symbol, um das Objekt in i-doit up zu öffnen.
-   **Daten neu laden** liest die Liste erneut aus JDisc.
    Das Add-on hält die Liste eine Minute lang vor.

![Die "Geräteliste" einer Bridge mit den Filtern "Bereiche", "Betriebssystem-Support" und "Synchronisierungsstatus", der Schaltfläche "Daten neu laden" und den Geräten mit Kontrollkästchen, Play-Symbol, Name, Gerätetyp, Bereich, Betriebssystem, IP-Adresse, Seriennummer und Objekt in i-doit up.](../../img/admin/jdisc/jdisc-device-list.png)

Mit dem Recht **JDisc-Synchronisierungen starten** wählen Sie Geräte über die Kontrollkästchen in der ersten Spalte aus.
Die Auswahl bleibt erhalten, während Sie blättern, sortieren oder filtern.
**Auswahl synchronisieren** öffnet denselben Dialog wie **Synchronisierung starten**, ohne die Schätzung.
Die Auswahl wird genau wie bei einem vollständigen Sync synchronisiert, mit denselben Zuordnungen, demselben Matching und denselben Schutzmechanismen.
Geräte, die das gewählte Sync-Profil nicht abdeckt, werden ausgelassen und im Protokoll gezählt.
Das Play-Symbol am Anfang einer Zeile synchronisiert dieses eine Gerät.
Benutzer und die Kontakte der Hauptbenutzer werden nur bei einem Sync aller Geräte synchronisiert, nicht bei einem Sync einer Auswahl.

## Die Schätzung prüfen

Wenn Sie ein Sync-Profil wählen, zeigt der Dialog die Schätzung unter **Erwartetes Ergebnis**:

-   Die ungefähren Zahlen **Neue Objekte** und **Vorhandene Objekte aktualisiert**.
    Der Dialog kann zusätzlich **Objekte nach der Synchronisierung** im Vergleich zum Objektlimit Ihres i-doit up zeigen.
-   Eine Zeile je Objektart, jeweils mit neuen und aktualisierten Objekten: **Geräte** sowie **Anwendungen**, **Personen**, **Betriebssysteme**, **Netze** und **VLANs**, wenn das Sync-Profil diese synchronisiert.
-   **Nicht mitgezählt** nennt die Objektarten, die die Zahlen auslassen: Datenbanken, Cluster und Kubernetes-Objekte.
    Der Sync legt auch diese Objekte an, er fügt also mehr Objekte hinzu, als die Zahlen zeigen.

Die ersten Zahlen erscheinen innerhalb weniger Sekunden.
Danach gleicht der Dialog jedes Gerät mit dem gewählten Matching-Profil ab, jede Anwendung über den Titel und jede Person über E-Mail und Titel, genau wie der Sync es täte, und aktualisiert die Zahlen.
Bis der Abgleich fertig ist, weist der Dialog darauf hin, und die Zahlen zählen die Geräte ohne Abgleich, sodass vorhandene Objekte als neue Objekte erscheinen können.
Mit Software dauert das Minuten, Sie können den Sync aber bereits starten.

Die Schätzung kann diese Warnungen zeigen:

-   **Nahe an Ihrem Objektlimit** erscheint ab 80 % Ihres Objektlimits.
-   **Objektlimit überschritten** erscheint, wenn der Sync das Limit überschreiten würde.
-   **i-doit up könnte der Speicher ausgehen** erscheint, wenn Geräte mit vielen installierten Anwendungen bei einem früheren Sync fehlgeschlagen sind.
    Bitten Sie den Administrator von i-doit up, das PHP-`memory_limit` zu erhöhen, zum Beispiel auf 512M, oder lassen Sie Anwendungen mit dem Softwarefilter aus.
-   **Ausgelassene Zuordnungen** nennt Gerätetypen des Sync-Profils, die Ihr JDisc nicht kennt.

Jede Anwendung wird zu einem Objekt und zählt gegen Ihr Objektlimit, ein Software-Sync kann es also schnell aufbrauchen.
Für einen kleineren ersten Sync wählen Sie einige Geräte in der **Geräteliste** aus und verwenden **Auswahl synchronisieren**, oder Sie verwenden ein Sync-Profil ohne die Bereiche **Software und Softwarezuweisungen** und **Benutzer**.

## Was der Sync mit jedem Gerät tut

| Ergebnis | Bedeutung |
| --- | --- |
| **Angelegt** | Kein vorhandenes Objekt passt, und ein neues Objekt wird in der Klasse angelegt, die das Sync-Profil nennt. |
| **Aktualisiert** | Ein vorhandenes Objekt passt, auch eines, das Sie zuvor von Hand angelegt haben. Es wird mit den JDisc-Daten aktualisiert und behält seinen Titel und seine Klasse. Nennt das Sync-Profil eine andere Klasse, vermerkt das Protokoll das (**Klasse weicht ab**). |
| **Unverändert** | Seit dem letzten Sync hat sich in JDisc nichts geändert, und das Objekt wird nicht angefasst und erhält keine Logbucheinträge. |
| **Übersprungen** | Der Abgleich ist nicht sicher: Das Gerät passt zu mehreren Objekten, oder ein anderes Gerät desselben Syncs passt zum selben Objekt. Nichts wird geändert, prüfen Sie diese Objekte also selbst. |
| **Fehlgeschlagen** | Das Schreiben des Geräts ist fehlgeschlagen. Das Protokoll nennt den Grund, und der nächste Sync versucht es erneut. |

Ein neues Objekt erhält den Gerätenamen aus JDisc als Titel.
Hat JDisc keinen Namen für ein Gerät, wird der Titel aus dem Computernamen gebildet, dann aus Hersteller und Modell, dann aus der Seriennummer.
Der Sync füllt die Kategorien, die das Sync-Profil auswählt, soweit die Klasse des Objekts diese Kategorien hat.
Bei Objekten, die Sie von Hand dokumentiert haben, ergänzt der Sync keine CPUs, keinen Arbeitsspeicher und keine Hostnamen, wenn das Objekt bereits welche hat, und keine IP-Adressen, die das Objekt bereits hat.

Mit dem Informationsbereich **Software und Softwarezuweisungen** legt der Sync außerdem je installierter Anwendung ein Objekt **Application** an und füllt **Installed software** auf den synchronisierten Geräten.
Das Add-on führt unterschiedliche Schreibweisen eines Produkts nicht zusammen: Jeder Name, den JDisc meldet, ist eine eigene Anwendung.
Lassen Sie mit dem Softwarefilter des Sync-Profils aus, was Sie nicht möchten.
Anwendungen, die ein Gerät nicht mehr hat, werden aus seiner **Installed software** entfernt, aber nur die Einträge, die der Sync geschrieben hat.

Wenn ein Sync viele neue Objekte anlegen würde, während die meisten Geräte früherer Syncs in JDisc nicht mehr existieren, zum Beispiel nachdem die JDisc-Datenbank neu aufgebaut wurde, hält er an, bevor er etwas ändert, und nennt den Grund.
Prüfen Sie das Ergebnis zuerst mit **Vorschau** im Matching-Profil.

## Einen laufenden Sync verfolgen und steuern

In Ihrem i-doit up läuft immer nur ein Sync gleichzeitig, für alle Bridges zusammen.
Solange ein Sync läuft oder pausiert ist, zeigen die Bridge-Seiten und die Bridge-Liste einen Hinweis mit der Bridge, dem Fortschritt und der Person, die ihn gestartet hat.
**Fortschritt anzeigen** öffnet das Sync-Protokoll dieses Syncs.
Bis er beendet ist, lässt sich kein weiterer Sync starten.

Die **Übersicht** eines laufenden Syncs zeigt die Zeit seit dem Start, einen Fortschrittsbalken, den aktuellen Schritt und die neuesten Protokollzeilen, mit diesen Schaltflächen:

-   **Pausieren**: Der Sync pausiert nach dem aktuellen Stapel von Geräten und wartet.
    Ein pausierter Sync wird nach 24 Stunden automatisch gestoppt.
-   **Fortsetzen**: Der pausierte Sync läuft dort weiter, wo er angehalten hat.
-   **Stoppen**: Nach Ihrer Bestätigung stoppt der Sync nach dem aktuellen Schritt, in der Regel innerhalb von zwei Minuten.
    Bis dahin geschriebene Objekte bleiben erhalten, und das Protokoll wird mit dem Status **Gestoppt** gespeichert.
    Ein Gerät, das gerade geschrieben wurde, wird als übersprungen aufgeführt, und der nächste Sync schreibt es vollständig.

**Synchronisierte Geräte** und **Protokoll** eines laufenden oder pausierten Syncs sind verfügbar, sobald der Sync beendet ist.

Das Verlassen der Seite stoppt den Sync nicht.
Wenn er endet, meldet eine Benachrichtigung das Ergebnis.

## Geplante Syncs

Syncs können selbstständig laufen, zum Beispiel jede Nacht oder einmal im Monat.
Öffnen Sie **Synchronisierung planen** in der Bridge-Liste oder **Neuer Zeitplan** im Bereich **Geplante Synchronisierungen** der Bridge-Seite.
Der Dialog fragt nach einem optionalen Namen, dem Sync-Profil, dem Matching-Profil und der Wiederholung.
Ohne Namen erhält der Zeitplan einen Namen wie _Wöchentliche Synchronisierung (Montag 02:00)_.

-   **Wiederholung**: **Einmalig** mit Datum und Uhrzeit, **Täglich** mit Uhrzeit, **Wöchentlich** mit einem oder mehreren Wochentagen und Uhrzeit oder **Monatlich** mit einem Tag des Monats und Uhrzeit.
    Ein monatlicher Sync an einem Tag, den ein Monat nicht hat, zum Beispiel am 31., läuft am letzten Tag dieses Monats.
-   **Zeitzone**: Ein Zeitplan läuft in der Zeitzone Ihres Browsers zum Zeitpunkt des Anlegens.
    Beim Bearbeiten bleibt sie erhalten, und die Liste zeigt sie immer zusammen mit der Wiederholung.
-   **Benachrichtigungen**: Wählen Sie i-doit-up-Benutzer mit einer E-Mail-Adresse für **E-Mail senden, wenn die Synchronisierung beendet ist** und **E-Mail senden, wenn die Synchronisierung fehlschlägt**.
    Solange ein Feld leer ist, wird diese E-Mail nicht gesendet.

**Zeitplan speichern** speichert den Zeitplan.
Der Bereich **Geplante Synchronisierungen** listet die Zeitpläne mit ihrer Wiederholung, ihren Profilen, **Nächste Ausführung**, **Letzte Ausführung** und **Status**: **Aktiv**, **Läuft**, **Nicht ausführbar**, **Inaktiv** oder **Abgeschlossen**.
Die Symbole in einer Zeile bearbeiten, deaktivieren oder aktivieren oder löschen den Zeitplan oder öffnen das Sync-Protokoll seiner letzten Ausführung.
Ein Zeitplan, dessen Sync-Profil oder Matching-Profil gelöscht wurde, zeigt **Nicht ausführbar**, bis Sie ein anderes Profil wählen.

Ein geplanter Sync läuft wie ein Sync, den Sie selbst starten, wartet aber nicht auf eine Bestätigung, wenn der Sync das Objektlimit überschreiten würde.
Läuft ein anderer Sync, wenn ein Zeitplan fällig wird, wartet der Zeitplan, **Nächste Ausführung** zeigt **Nach der laufenden Synchronisierung**, und der Zeitplan startet innerhalb einer Minute, nachdem dieser Sync beendet ist.
Verpasste Termine, zum Beispiel während das Add-on nicht lief, werden nicht nachgeholt.

Weil während der Ausführung niemand angemeldet ist, legt das Speichern eines Zeitplans für Sie ein API-Token von i-doit up mit dem Namen "JDisc scheduled syncs" an, und die Syncs laufen in Ihrem Namen.
Das Token anzulegen, erfordert das i-doit-up-Recht, Benutzer zu verwalten, daher speichert in der Regel ein Administrator die Zeitpläne.
Bearbeitet jemand anderes einen Zeitplan, läuft er ab dann in dessen Namen.
Geplante Syncs erfordern die Rechte **Geplante Synchronisierungen verwalten**, **JDisc-Synchronisierungen starten** und **JDisc-Einstellungen verwalten**.
Darf der Benutzer, als der der Zeitplan läuft, nicht alle Objekte in i-doit up lesen, schlägt der Lauf fehl, und sein Protokoll nennt den Grund.

## Sync-Protokolle

**Sync-Protokolle** auf der Bridge-Seite listet die bisherigen Syncs, die neuesten zuerst, mit ihrem Status, Start und Ende, Auslöser (**Manuell**, **Einzelnes Gerät** oder der Zeitplan), der Person, die sie gestartet hat, den Profilen und der Anzahl der Geräte **Angelegt**, **Aktualisiert**, **Übersprungen** und **Fehlgeschlagen**.
Unveränderte Geräte werden nicht mitgezählt.
Die Symbole am Anfang einer Zeile öffnen das Protokoll (**Protokoll öffnen**) oder speichern es als Textdatei (**Protokoll herunterladen**).
Klicken Sie auf das Tab-Symbol neben einer Anzahl, um die Geräte mit diesem Ergebnis zu öffnen.

![Der Bereich "Sync-Protokolle" einer Bridge mit den Protokollen in der Liste: Status "Erfolgreich", Start und Ende, Auslöser, der Benutzer, der den Sync gestartet hat, die Profile und die Zahlen der angelegten, aktualisierten, übersprungenen und fehlgeschlagenen Geräte.](../../img/admin/jdisc/jdisc-sync-logs.png)

Öffnen Sie ein Protokoll, um den Lauf nachzulesen.
Es hat drei Teile:

-   **Übersicht**: der Status und die Eckdaten des Laufs: Auslöser, wer ihn gestartet hat, Profile, Start und Ende, die benötigte Zeit und die Anzahl der angelegten, aktualisierten und übersprungenen Geräte mit **Geräte anzeigen**.
    Ist der Sync fehlgeschlagen, nennt das Banner **Was ist schiefgegangen** und was Sie tun können, und bietet den nächsten Schritt als Schaltfläche an, zum Beispiel **JDisc-Server-Einstellungen öffnen** oder **Synchronisierung erneut starten**.
    **Leistung** zeigt, wofür der Sync seine Zeit gebraucht hat.
-   **Synchronisierte Geräte**: die Geräte des Laufs mit ihrem Ergebnis, ihrem JDisc-Gerät und -Typ, dem Objekt und der Klasse in i-doit up und dem Grund, zum Beispiel wie das Gerät abgeglichen oder warum es übersprungen wurde.
    Je Seite erscheinen 50 Geräte, mit Filtern für Suche, Gerätetyp und Ergebnis.
-   **Protokoll**: das vollständige Protokoll mit Datum und Uhrzeit, Schweregrad (**Fehler**, **Warnung**, **Info**) und Meldung, mit Filtern für Suche, Schweregrad und Zeitraum.
    **Protokoll herunterladen** speichert es als Textdatei.

![Die "Übersicht" eines beendeten Sync-Protokolls mit dem Status "Erfolgreich", den Angaben zum Lauf, den Zahlen der angelegten, aktualisierten und übersprungenen Geräte mit "Geräte anzeigen" und dem Abschnitt "Leistung" mit den Teilen der Synchronisierung.](../../img/admin/jdisc/jdisc-sync-log-overview.png)

Das Protokoll nennt das Ergebnis jedes Geräts und wie es abgeglichen wurde, zum Beispiel `Updated "srv01" (#00000000abc) from "srv01" (JDisc ID 130), matched by serial number`.
Für jedes angelegte oder aktualisierte Gerät nennt die nächste Zeile, was der Sync in i-doit up geändert hat, Kategorie für Kategorie.
Die Werte vorher und nachher stehen in der Historie des Objekts in i-doit up.

Der Status eines Protokolls ist **Erfolgreich**, **Mit Fehlern abgeschlossen**, **Fehler** oder **Gestoppt**, sowie **Läuft** oder **Pausiert**, solange der Sync nicht beendet ist.
Warum ein Gerät fehlgeschlagen ist, beschreibt [Fehlerbehebung bei JDisc](troubleshooting.md#ein-gerat-wurde-nicht-geschrieben).

Sync-Protokolle werden 30 Tage aufbewahrt und dann automatisch gelöscht.
Das neueste Protokoll jeder Bridge bleibt immer erhalten, und Protokolle von Syncs, die noch laufen oder pausiert sind, werden nie gelöscht.
Laden Sie ein Protokoll herunter, wenn Sie es länger brauchen.
Das Löschen einer Bridge löscht alle ihre Protokolle und geplanten Syncs.

## Große JDisc-Installationen

Der Sync liest die Gerätedetails in kleinen Stapeln aus JDisc, daher funktioniert er auch für Tausende Geräte.
Ist ein Stapel zu groß für die Übertragung, wird er automatisch aufgeteilt.
Ein einzelnes Gerät, dessen JDisc-Daten allein schon zu groß sind, wird im Protokoll als fehlgeschlagen gemeldet.

Eine Bridge nimmt JDisc-Antworten bis 8 MB an.
Um das zu ändern, setzen Sie die Umgebungsvariable `JDISC_MAX_RESPONSE_BYTES` in Byte, bevor Sie die Bridge starten.

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [Sync- und Matching-Profile](profiles.md)
-   [JDisc-Objekte und Widget](objects.md)
-   [Fehlerbehebung bei JDisc](troubleshooting.md)
