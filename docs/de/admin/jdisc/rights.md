# JDisc-Rechte

Das JDisc-Add-on bringt neun eigene Rechte mit.
Diese Seite listet sie auf, zeigt, welches Recht welche Seite öffnet, und erklärt, welche i-doit-up-Rechte ein Sync zusätzlich braucht.

## Die Rechte des Add-ons

| Recht | Erlaubt |
| --- | --- |
| **Manage JDisc settings** | Die JDisc-Seiten überhaupt zu öffnen: die Bridge-Liste, die Bridge-Seiten, die Geräteliste und die Sync-Protokolle. |
| **Manage i-doit up jdisc bridges** | Bridges einzurichten, zu bearbeiten und zu löschen. |
| **Start JDisc syncs** | Syncs zu starten, zu pausieren, fortzusetzen und zu stoppen. |
| **Manage scheduled syncs** | Geplante Syncs anzulegen, zu bearbeiten und zu löschen. |
| **View JDisc discovery info** | **Discovery-Info** einer Bridge zu öffnen. |
| **Start JDisc discovery jobs** | Discovery-Jobs in JDisc zu starten. |
| **Manage sync profiles** | Sync-Profile zu bearbeiten, zu exportieren und zu importieren. |
| **Manage matching profiles** | Matching-Profile zu bearbeiten und die Matching-Vorschau zu verwenden. |
| **Start JDisc syncs on objects** | **Jetzt synchronisieren** und **Erfassen und synchronisieren** im JDisc-Widget eines Objekts. |

**Manage JDisc settings** ist das Basisrecht.
Benutzer ohne dieses Recht sehen keine Bridges, keine JDisc-Geräte und keine Sync-Protokolle, auch nicht über die API des Add-ons.

Um die Rechte zu vergeben, öffnen Sie die Rechteeinstellungen von i-doit up, wählen das Thema **Add-ons** und dann **JDisc add-on**.
Die Namen der Rechte bleiben Englisch, auch auf einer deutschen Oberfläche.
Wenn das Add-on zum ersten Mal registriert wird, erhält die Admin-Rolle alle Rechte des Add-ons.

## Welches Recht welche Seite öffnet

Das Add-on prüft die Rechte selbst, auch bei jeder Anfrage, die eine Seite sendet.
Ein Benutzer ohne das Recht sieht die Fehlerseite von i-doit up für fehlenden Zugriff oder eine Meldung, die das fehlende Recht nennt.

| Seite oder Funktion | Recht |
| --- | --- |
| **JDisc** im Menü: Bridge-Liste, Bridge-Seiten, Sync-Protokolle, Geräteliste, Schätzung, laufende Syncs | **Manage JDisc settings** |
| Einrichtung einer Bridge, Registrierung einer Bridge | **Manage i-doit up jdisc bridges** |
| Einstellungen der Bridge: Name, JDisc-Verbindung, Löschen der Bridge | **Manage i-doit up jdisc bridges** und **Manage JDisc settings** |
| **Synchronisierung starten**, **Auswahl synchronisieren**, Pausieren, Fortsetzen, Stoppen | **Start JDisc syncs** und **Manage JDisc settings** |
| Geplante Syncs auf der Bridge-Seite | **Manage scheduled syncs**, **Start JDisc syncs** und **Manage JDisc settings** |
| **Discovery-Info** | **View JDisc discovery info** und **Manage JDisc settings** |
| Discovery-Jobs starten | **Start JDisc discovery jobs** und **Manage JDisc settings** |
| Links von einem Sync-Protokoll oder Zeitplan zu seinen Profilen | **Manage sync profiles** oder **Manage matching profiles**, sonst ist der Name einfacher Text |
| Einstellungen, **Sync Profile** | **Manage sync profiles** |
| Einstellungen, **Matching Profile** | **Manage matching profiles** |
| Objekt-Widget: **Jetzt synchronisieren**, **Erfassen und synchronisieren** | **Start JDisc syncs on objects** und **Start JDisc syncs** |
| Objekt-Widget: **Synchronisierungsprotokoll öffnen** | **Manage JDisc settings** |
| Objekt-Widget: was angezeigt wird | Kein Add-on-Recht, jeder, der das Objekt öffnen darf |

Schaltflächen und Links für Aktionen, für die Ihnen das Recht fehlt, sind ausgeblendet, zum Beispiel die Kontrollkästchen der Geräteliste ohne **Start JDisc syncs**.

## Das Add-on handelt in Ihrem Namen

Ein Sync, den Sie starten, die Aktionen des Objekt-Widgets und die Geräteliste lesen und schreiben i-doit up mit Ihren eigenen i-doit-up-Rechten, vom Anfang bis zum Ende.
Wenn jemand anderes in der Zwischenzeit eine JDisc-Seite öffnet, ändert das daran nichts.
Neben den Rechten des Add-ons braucht die Person, die einen Sync startet, daher die i-doit-up-Rechte, alle Objekte zu lesen und die Objekte anzulegen und zu ändern, die der Sync schreibt.
Fehlen diese Rechte, nennt das Sync-Protokoll den Benutzer und die Objekte, die i-doit up abgelehnt hat.

Geplante Syncs laufen als der Benutzer, der den Zeitplan gespeichert hat, mit einem API-Token, das zu diesem Zweck angelegt wird.

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [JDisc-Geräte synchronisieren](syncs.md)
-   [Fehlerbehebung bei JDisc](troubleshooting.md)
-   [Rechte und Berechtigungen](../rights-and-permissions.md)
