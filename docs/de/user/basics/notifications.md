# Benachrichtigungen

Nach vielen Aktionen zeigt i-doit up unten links auf der Seite eine **Benachrichtigung**: eine kurze Meldung, die die Aktion bestätigt, eine Folgeaktion anbietet oder einen Fehler meldet.
Diese Seite erklärt, wie sich Benachrichtigungen verhalten, und listet die häufigsten auf.

Zur Aufzeichnung von Änderungen siehe den Abschnitt *Verlauf* in der [oberen Leiste](top-bar.md#history) und die [Objekt-Tools](object-tools.md).

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`js/src/modules/NotificationPopups`, `components/NotificationPopup.js`, `scss/modules/NotificationPopup.scss`, die Sagas, die die Benachrichtigungen erzeugen) und den Übersetzungsdateien. Korrigiert: Benachrichtigungen schließen sich nicht nach einigen Sekunden von selbst. Kein Bild: Jede Benachrichtigung auf dieser Seite ist Folge eines Schreibvorgangs, der auf der Doku-Instanz nicht erlaubt ist. Ein Bild (zum Beispiel „New object has been created.“ mit Filter und Open) sollte auf einer Testinstanz aufgenommen werden. -->

Die Meldungstexte folgen der deutschen Oberfläche.

## Aufbau einer Benachrichtigung

Eine Benachrichtigung hat:

- ein **Symbol**: meist ein grünes Häkchen bei Erfolg, ein rotes Warnzeichen bei Fehlern;
- eine **Überschrift** in Fettschrift;
- einen optionalen **Text** mit Details;
- optionale **Buttons** für eine Folgeaktion, zum Beispiel **Öffnen** oder **Anzeigen**;
- einen Button **×** zum Schließen.

## Verhalten

- Benachrichtigungen erscheinen unten links untereinander, die neueste unten.
- Sie bleiben sichtbar, bis Sie sie schließen: entweder mit **×** oder mit einem Klick irgendwo auf die Seite außerhalb der Benachrichtigungen.
    Ein Klick außerhalb schließt alle offenen Benachrichtigungen auf einmal.
- Buttons in einer Benachrichtigung lassen sich klicken, solange sie offen ist; viele davon schließen die Benachrichtigung zugleich.
- Manche Benachrichtigungen erscheinen nur einmal, auch wenn die Ursache sich wiederholt, zum Beispiel *Verbindungsfehler* während eines Netzausfalls.

## Häufige Benachrichtigungen

### Objekte

| Aktion | Überschrift | Text | Buttons |
|---|---|---|---|
| Ein Objekt mit **Neues Objekt +** angelegt | *Neues Objekt wurde erstellt.* | *Ein neues Objekt wurde erfolgreich erstellt.* | **Filter**, **Öffnen** |
| Mehrere Objekte angelegt | *Neue Objekte wurden erstellt.* | *… neue Objekte wurden erfolgreich erstellt.* | **Filter** |
| Objekt dupliziert | *Ein Objekt wurde dupliziert.* | *Ein neues Objekt "…" wurde erfolgreich erstellt.* | **Öffnen** |
| Objekte im Finder oder in der Standortansicht archiviert oder wiederhergestellt | zum Beispiel *2 Objekte wurden archiviert*, bei einem einzelnen Objekt dessen Name, zum Beispiel *PC-GF-001 wurde archiviert* | *Sehen Sie Ihre archivierten Einträge, indem Sie den Filter für das Attribut „Status“ setzen oder auf Anzeigen klicken.* | **Anzeigen** |
| Objekte im Finder oder in der Standortansicht gelöscht | zum Beispiel *2 Objekte wurden gelöscht* | — | — |
| Netzwerke auf der Seite Netzwerke archiviert, gelöscht oder wiederhergestellt | zum Beispiel *Clients 10.0.20.0/24 wurde archiviert* (ein Netzwerk) oder *2 Objekte wurden archiviert* | bei Archivieren und Wiederherstellen: *Sehen Sie Ihre archivierten Einträge, indem Sie den Filter für das Attribut „Status“ setzen.* | — |

**Filter** setzt im Finder einen vorübergehenden Filter *Kürzlich*, der nur die gerade angelegten Objekte zeigt.
**Öffnen** öffnet die Detailseite des Objekts.
**Anzeigen** setzt einen Filter auf den Zustand, sodass die Tabelle die archivierten oder wiederhergestellten Objekte zeigt.
Siehe [Objekt erstellen](create-object.md) und [Massenaktionen](../finder/bulk-actions.md).

### Kategorieeinträge

| Aktion | Überschrift |
|---|---|
| Neuer Eintrag in einer mehrwertigen Kategorie gespeichert | *Eintrag erstellt* |
| Einträge gelöscht | *Eintrag erfolgreich gelöscht.* oder *… Einträge erfolgreich gelöscht.* |

### Netzwerke und IP-Adressen

| Aktion | Überschrift | Text | Buttons |
|---|---|---|---|
| Adresse in der IP-Adresstabelle zugeordnet | *IP-Adresse … erfolgreich zugewiesen* | *IP-Adresse … wurde Objekt … erfolgreich zugewiesen* | — |
| Adresse mit **Hinzufügen +** in der IP-Adresstabelle hinzugefügt | *IPv4-Adresse erfolgreich hinzugefügt* | *IPv4-Adresse … wurde Objekt … zugewiesen* | — |
| Nächste freie Adresse in **IP-Netzwerk** vergeben | *Neue IPv4-Adresse erfolgreich hinzugefügt* | *Die nächste freie IPv4-Adresse … wurde diesem Objekt zugewiesen.* | **Anzeigen** |
| Netzwerk für eine neue Adresse automatisch angelegt | *Neue IPv4-Adresse erfolgreich hinzugefügt* | *Ein geeignetes Netzwerk … wurde erstellt* | **Netzwerk anzeigen** |
| Zuordnungen aufgehoben | *IP-Zuweisung erfolgreich aufgehoben.* | — | — |
| Netzwerk angelegt | *Netzwerk erstellt* | *Netzwerk „…“ wurde erfolgreich erstellt.* | **Anzeigen** |

Siehe [IP-Adressverwaltung](ipam.md) und [IP-Vernetzung](ip-networking.md).

### Fehler

| Situation | Überschrift | Text | Buttons |
|---|---|---|---|
| Fehlende Berechtigung für eine Aktion | *Zugriff verweigert* | *Leider haben Sie keine Berechtigung, diese Aktion für dieses Objekt auszuführen.* (bzw. *… für diese Kategorie auszuführen.*) | — |
| Serverfehler | *Serverfehler* | *Der Vorgang ist aufgrund von Serverfehlern fehlgeschlagen. Bitte wenden Sie sich an das Support-Team.* | **Support kontaktieren** |
| Server nicht erreichbar | *Verbindungsfehler* | *Der Server ist nicht erreichbar. Bitte überprüfen Sie Ihre Netzwerkverbindung und versuchen Sie es erneut.* | — |

## Meldungen in Dialogen

Fehler in einem Formular erscheinen nicht als Benachrichtigung, sondern im Dialog.
Speichern Sie zum Beispiel einen Dialog mit fehlenden oder ungültigen Werten, zeigt er das Banner *Ein Fehler ist aufgetreten, bitte überprüfen Sie die markierten Felder*, und die betroffenen Felder sind markiert.

## Weiterführende Informationen

- [Obere Leiste](top-bar.md), globaler Verlauf
- [Objekt-Tools](object-tools.md), Verlauf eines Objekts
- [Massenaktionen](../finder/bulk-actions.md)
- [Objekt erstellen](create-object.md)
- [Leere Zustände](empty-states.md)
