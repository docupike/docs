# JDisc-Rechte

Das JDisc-Add-on bringt neun eigene Rechte mit.
Diese Seite listet sie auf, zeigt, welches Recht welche Seite öffnet, und erklärt, welche i-doit-up-Rechte ein Sync zusätzlich braucht.

## Die Rechte des Add-ons

| Recht | Erlaubt |
| --- | --- |
| **JDisc-Einstellungen verwalten** | Die JDisc-Seiten überhaupt zu öffnen: die Bridge-Liste, die Bridge-Seiten, die Geräteliste und die Sync-Protokolle. |
| **i-doit up jdisc bridges verwalten** | Bridges einzurichten, zu bearbeiten und zu löschen. |
| **JDisc-Synchronisierungen starten** | Syncs zu starten, zu pausieren, fortzusetzen und zu stoppen. |
| **Geplante Synchronisierungen verwalten** | Geplante Syncs anzulegen, zu bearbeiten und zu löschen. |
| **JDisc-Discovery-Info anzeigen** | **Discovery-Info** einer Bridge zu öffnen. |
| **JDisc-Discovery-Jobs starten** | Discovery-Jobs in JDisc zu starten, einzureihen und zu stoppen. |
| **Sync-Profile verwalten** | Sync-Profile zu bearbeiten, zu exportieren und zu importieren. |
| **Matching-Profile verwalten** | Matching-Profile zu bearbeiten und die Matching-Vorschau zu verwenden. |
| **JDisc-Synchronisierungen für Objekte starten** | **Jetzt synchronisieren** und **Erfassen und synchronisieren** im JDisc-Widget eines Objekts. |

**JDisc-Einstellungen verwalten** ist das Basisrecht.
Benutzer ohne dieses Recht sehen keine Bridges, keine JDisc-Geräte und keine Sync-Protokolle, auch nicht über die API des Add-ons.

Um die Rechte zu vergeben, öffnen Sie **Einstellungen → Benutzerverwaltung → Rechte** und wählen _Add-on rights → JDisc Add-on_, siehe [Rechte und Berechtigungen](../rights-and-permissions.md).
Wenn das Add-on zum ersten Mal eingerichtet wird, erhält die Admin-Rolle alle Rechte des Add-ons.
Spätere Updates des Add-ons lassen die Rechte so, wie Sie sie gesetzt haben.

![Die Rechte von "JDisc Add-on" unter Einstellungen, Benutzerverwaltung, Rechte mit der Schaltfläche "Neues Recht", den Filtern "Benutzer / Rolle / Gruppe" und "Recht" und einer Zeile, die dem Benutzer "admin" "Alle Rechte" gibt.](../../img/admin/jdisc/jdisc-rights.png)

## Welches Recht welche Seite öffnet

Das Add-on prüft die Rechte selbst, auch bei jeder Anfrage, die eine Seite sendet.
Ein Benutzer ohne das Recht sieht die Fehlerseite von i-doit up für fehlenden Zugriff oder eine Meldung, die das fehlende Recht nennt.

| Seite oder Funktion | Recht |
| --- | --- |
| **Add-ons > JDisc**: Bridge-Liste, Bridge-Seiten, Sync-Protokolle, Geräteliste, Schätzung, laufende Syncs | **JDisc-Einstellungen verwalten** |
| Einrichtung einer Bridge, Registrierung einer Bridge | **i-doit up jdisc bridges verwalten** |
| Einstellungen der Bridge: Name, JDisc-Verbindung, Löschen der Bridge | **i-doit up jdisc bridges verwalten** und **JDisc-Einstellungen verwalten** |
| **Synchronisierung starten**, **Auswahl synchronisieren**, Pausieren, Fortsetzen, Stoppen | **JDisc-Synchronisierungen starten** und **JDisc-Einstellungen verwalten** |
| Geplante Syncs auf der Bridge-Seite | **Geplante Synchronisierungen verwalten**, **JDisc-Synchronisierungen starten** und **JDisc-Einstellungen verwalten** |
| **Discovery-Info** | **JDisc-Discovery-Info anzeigen** und **JDisc-Einstellungen verwalten** |
| Discovery-Jobs starten, einreihen und stoppen | **JDisc-Discovery-Jobs starten**, **JDisc-Discovery-Info anzeigen** und **JDisc-Einstellungen verwalten** |
| Links von einem Sync-Protokoll oder Zeitplan zu seinen Profilen | **Sync-Profile verwalten** oder **Matching-Profile verwalten**, sonst ist der Name einfacher Text |
| Einstellungen, **Sync-Profile** | **Sync-Profile verwalten** |
| Einstellungen, **Matching-Profile** | **Matching-Profile verwalten** |
| Objekt-Widget: **Jetzt synchronisieren**, **Erfassen und synchronisieren** | **JDisc-Synchronisierungen für Objekte starten** und **JDisc-Synchronisierungen starten** |
| Objekt-Widget: **Synchronisierungsprotokoll öffnen** | **JDisc-Einstellungen verwalten** |
| Objekt-Widget: was angezeigt wird | Kein Add-on-Recht, jeder, der das Objekt öffnen darf |

Schaltflächen und Links für Aktionen, für die Ihnen das Recht fehlt, sind ausgeblendet, zum Beispiel die Kontrollkästchen der Geräteliste ohne **JDisc-Synchronisierungen starten**.
Ohne eines der Profilrechte wird die Gruppe **JDisc** in den Einstellungen nicht angezeigt.

## Das Add-on handelt in Ihrem Namen

Ein Sync, den Sie starten, die Aktionen des Objekt-Widgets und die Geräteliste lesen und schreiben i-doit up mit Ihren eigenen i-doit-up-Rechten, vom Anfang bis zum Ende.
Wenn jemand anderes in der Zwischenzeit eine JDisc-Seite öffnet, ändert das daran nichts.
Neben den Rechten des Add-ons braucht die Person, die einen Sync startet, daher die i-doit-up-Rechte, die Objekte und Kategorien zu lesen, anzulegen und zu ändern, die der Sync schreibt, siehe [Berechtigungen](../permissions.md).
Weil ein Sync jedes Objekt liest, braucht das Starten außerdem das i-doit-up-Recht, alle Objekte zu lesen.

-   Lehnt i-doit up nur einzelne Objekte ab, läuft der Sync mit den übrigen weiter, und das Sync-Protokoll nennt jedes abgelehnte Objekt.
-   Lehnt i-doit up Schreibvorgänge an drei verschiedenen Objekten nacheinander ab, ohne dazwischen etwas anzunehmen, hält der Sync an und schlägt mit einer Zeile fehl, die den Benutzer nennt, zum Beispiel _Synchronisierung fehlgeschlagen: Anna Admin darf in i-doit up keine Objekte anlegen oder ändern, deshalb wurde die Synchronisierung angehalten._

Geplante Syncs laufen als der Benutzer, der den Zeitplan gespeichert hat, mit einem API-Token, das zu diesem Zweck angelegt wird, siehe [Geplante Syncs](syncs.md#geplante-syncs).

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [JDisc-Geräte synchronisieren](syncs.md)
-   [Fehlerbehebung bei JDisc](troubleshooting.md)
-   [Rechte und Berechtigungen](../rights-and-permissions.md)
-   [Berechtigungen](../permissions.md)
