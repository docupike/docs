# Freigaben

Bei einer Freigabe prüfen eine oder mehrere Personen ein Dokument nacheinander und geben es frei oder lehnen es ab.
Diese Seite beschreibt, wie Sie ein Dokument zur Freigabe senden, wie Sie über eine Freigabeanfrage entscheiden und was während und nach der Freigabe mit dem Dokument geschieht.

## Ein Dokument zur Freigabe senden

Sie können eine Datei zur Freigabe senden, wenn Sie ihr Besitzer sind.
Links und Ordner können nicht zur Freigabe gesendet werden.

1.  Wählen Sie im Aktionsmenü des Dokuments **Zur Freigabe senden**.
    Der Dialog **Zur Freigabe senden** öffnet sich.
2.  Fügen Sie unter **Freigeber** mit **Person suchen und hinzufügen…** die Freigeber hinzu.
3.  Bringen Sie die Freigeber in die richtige Reihenfolge.
    Ziehen Sie sie, oder verwenden Sie **Nach oben** und **Nach unten**.
4.  Geben Sie optional unter **Nachricht hinzufügen** eine Nachricht ein.
5.  Klicken Sie auf **Senden**.

Die Freigeber geben das Dokument in der festgelegten Reihenfolge frei.
Nach dem Senden können Sie die Reihenfolge nicht mehr ändern.

Sie können pro Freigabe bis zu 10 Freigeber hinzufügen.
Wenn Sie mehr hinzufügen, zeigt DMS **Maximal 10 Freigeber zulässig.**

## Gesperrte Dokumente

Sobald Sie ein Dokument zur Freigabe senden, ist es gesperrt, bis die Freigabe endet.
Solange das Dokument gesperrt ist:

-   Niemand kann es im Editor bearbeiten oder seine Datei ersetzen.
-   Niemand kann es umbenennen, verschieben, archivieren oder löschen.
-   Es kann nicht erneut zur Freigabe gesendet werden.

Der Status des Dokuments ist **In Bearbeitung**.
Die Sperre wird aufgehoben, wenn der letzte Freigeber das Dokument freigibt oder ein Freigeber es ablehnt.

## Freigabeanfragen

**Aktion erforderlich** > **Freigaben** listet die Freigaben, an denen Sie beteiligt sind.
Die Zahl neben **Freigaben** zeigt, wie viele Freigaben auf Ihre Entscheidung warten.

Sie können die Liste filtern:

-   **Anfragen**: **Angefordert** zeigt Freigaben, in denen Sie Freigeber sind, **Gesendet** zeigt Freigaben, die Sie gestartet haben.
-   **Status**: **Läuft**, **Freigegeben**, **Abgelehnt** oder **Abgebrochen**.
-   **Nach Dokument oder Antragsteller suchen…** filtert nach dem Namen des Dokuments oder nach der Person, die die Freigabe gestartet hat.

Jede Karte zeigt das Dokument, **Angefordert von**, den Fortschritt als **Schritt {current}/{total}** und die Freigeber.
Für jeden Freigeber zeigt die Karte, ob er **Nächster Freigeber** ist, noch **Wartet** oder bereits entschieden hat.

## Freigeben oder ablehnen

**Freigeben** und **Ablehnen** erscheinen auf der Karte nur, wenn Sie an der Reihe sind.

Zum Freigeben:

1.  Klicken Sie auf **Freigeben**.
    Der Dialog **Diesen Schritt freigeben** öffnet sich.
2.  Geben Sie optional einen **Kommentar** für den nächsten Freigeber ein.
3.  Klicken Sie auf **Freigeben**.

Die Freigabe geht zum nächsten Freigeber weiter.
Das Dokument bleibt gesperrt, bis der letzte Freigeber es freigegeben hat.

Zum Ablehnen:

1.  Klicken Sie auf **Ablehnen**.
    Der Dialog **Freigabe ablehnen** öffnet sich.
2.  Geben Sie einen **Kommentar** ein, der erklärt, warum Sie das Dokument ablehnen.
    Der Kommentar ist Pflicht.
3.  Klicken Sie auf **Ablehnen**.

Eine Ablehnung beendet die Freigabe.
Der Status des Dokuments wechselt auf **Abgelehnt**, und die Sperre wird aufgehoben.

## Nach der Freigabe

Wenn der letzte Freigeber das Dokument freigibt, wechselt sein Status auf **Freigegeben**.
DMS veröffentlicht das Dokument und speichert es als neue Version im [Versionsverlauf](files.md#versionsverlauf).

Wenn Sie später die Datei eines freigegebenen Dokuments ersetzen oder es im Editor speichern, wechselt sein Status zurück auf **Entwurf**.
Für eine neue Freigabe senden Sie das Dokument erneut zur Freigabe.

## Weiterführende Informationen

-   [Dokumente (DMS)](../dms.md)
-   [DMS-Grundlagen](basics.md)
-   [Dateien und Ordner](files.md)
-   [Dokumente teilen](sharing.md)
