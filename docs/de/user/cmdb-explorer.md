# CMDB-Explorer

<!-- REVIEW (`cpm358`, 2026-12-10): neu, geschrieben aus dem Add-on-Repository `addon-cmdb-explorer` (Branch `milestone/no-ref/release/v1.0.0`, Commit `b9fef6b` vom 08.12.2026): Benutzerdoku `docs/user/USER_DOCUMENTATION.md` und `docs/visio/user/USER_DOCUMENTATION.md`, Manifest `apps/addon-backend/src/manifest/manifest.ts`, Host-Bundle `apps/addon-frontend/src`, Oberflächentexte `apps/visio-web/src/i18n/de.ts`, e2e-Tests `e2e/standalone.spec.ts` und `deep-relations-handover.md`. Nicht auf einer Instanz geprüft: Das Add-on ist auf der Doku-Instanz nicht installiert, daher hat die Seite keine Bilder. Bilder vom Dialog „Auswählen, was geladen wird“, vom Graphen mit Seitenleiste, vom Bereich Filter und vom Widget Explorer aufnehmen, sobald das Add-on mit Musterdaten auf der Doku-Instanz läuft. Einige Oberflächentexte des Explorers gibt es nur auf Englisch; die Seite nennt sie so, wie sie angezeigt werden. Bilder folgen: Das Add-on kommt nächste Woche auf die Doku-Instanz, dann werden die Screenshots ergänzt. -->

Der CMDB-Explorer zeigt die Objekte Ihrer CMDB und ihre [Beziehungen](basics/relations.md) als interaktiven Graphen.
Sie beginnen bei einem Objekt und sehen über mehrere Ebenen, wovon es abhängt und was von ihm abhängt.
Im Bearbeitungsmodus legen Sie außerdem Objekte und Beziehungen an, ändern Objekte und planen Änderungen, bevor Sie sie in i-doit up schreiben.
Diese Seite erklärt, wie Sie den Explorer öffnen, festlegen, was er lädt, und mit dem Graphen arbeiten.

Der Explorer arbeitet mit Ihrer Anmeldung an i-doit up; eine eigene Anmeldung gibt es nicht.
Er liest und schreibt CMDB-Daten über i-doit up, daher sehen und ändern Sie nur Objekte, die Ihre Berechtigungen zulassen.

## Voraussetzungen

- Das Explorer-Add-on ist auf Ihrer Instanz verfügbar, siehe [Add-on-Verwaltung](../admin/addons.md).
- Um Objekte und Beziehungen zu sehen, brauchen Sie die Berechtigung **Lesen** für die Objekte, siehe [Berechtigungen](../admin/permissions.md).
- Um im Explorer Objekte und Beziehungen anzulegen, zu ändern, zu archivieren oder zu löschen, brauchen Sie dieselben Berechtigungen wie in i-doit up.
- Um die gemeinsamen Arbeitsbereich-Einstellungen und Formen zu ändern, brauchen Sie das Recht **Manage Explorer workspace settings and stencils**, siehe [Rechte](#rechte).

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: Der Endpunkt für tiefe Beziehungen (`GET /api/v2/relation/deep/{object}`) braucht laut `deep-relations-handover.md` das Recht, Beziehungen zu lesen (`docu.rights.relation.read`); `user/basics/relations.md` sagt, dass dieses Recht in 4.0.0-rc.5 nicht ausgewertet wird. Klären, ob der Explorer **Beziehungen lesen** braucht, und es dann bei den Voraussetzungen ergänzen. -->

## Explorer öffnen

Sie öffnen den Explorer auf zwei Wegen:

- **CMDB-Explorer** in der Hauptnavigation, neben **Inventar** und **Berichte**.
    Der Explorer fragt zuerst nach einem Startobjekt, siehe [Startobjekt wählen](#startobjekt-wahlen).
- **Open in Explorer** im Widget **Explorer** auf der Objektseite.
    Der Explorer öffnet mit diesem Objekt als Startobjekt.
    Wie Sie das Widget ein- und ausblenden, steht unter [Objektdetailseite](basics/object-details.md#widgets).

Das Startobjekt steht in der Adresse der Seite (`…/view?objectId=…`).
Sie können die Adresse als Lesezeichen speichern oder weitergeben; sie führt direkt zum Dialog **Auswählen, was geladen wird** für dieses Objekt.
Die Zurück-Schaltfläche Ihres Browsers führt zum vorherigen Startobjekt.

## Startobjekt wählen

Öffnen Sie den Explorer ohne Startobjekt, verdeckt ihn der Bildschirm **Select a starting object**, und darüber öffnet sich der Objektbrowser von i-doit up.

1. Suchen Sie das Objekt: nach Klasse blättern, suchen oder filtern, wie überall in i-doit up.
2. Wählen Sie das Objekt aus und klicken Sie auf **Show relations**.

Ein Startobjekt ist Pflicht.
Haben Sie den Objektbrowser geschlossen, öffnet **Select object** ihn erneut.
Um später bei einem anderen Objekt zu beginnen, klicken Sie in der Werkzeugleiste des Explorers auf **Startobjekt…**.

## Auswählen, was geladen wird

Nachdem Sie das Startobjekt gewählt haben, öffnet sich der Dialog **Auswählen, was geladen wird**.
Links stehen die Einstellungen, rechts die Vorschau:

| Einstellung | Inhalt |
|---|---|
| **Startobjekt** | Das gewählte Objekt. **Ändern…** wählt ein anderes. |
| **Ebenen** | Wie weit Beziehungen verfolgt werden: 1 bis 4 Ebenen oder **Alle**. Jede Option zeigt, wie viele Objekte sie lädt, zum Beispiel _2 Ebene — 10 Objekte_. Vorausgewählt ist Ebene 1. |
| **Klasse** | Ein Kontrollkästchen je Klasse der gewählten Ebenen, mit der Zahl der Objekte. |
| **Beziehung** | Ein Kontrollkästchen je Beziehungstyp, mit der Zahl der Objekte. |

- Wählen Sie eine Klasse oder einen Beziehungstyp ab, fallen ihre Objekte weg und auch jedes Objekt, das nur über sie erreichbar ist.
    Ist Objekt B zum Beispiel nur über eine Beziehung _Standort_ mit dem Startobjekt verbunden, fällt B weg, wenn Sie _Standort_ abwählen.
- Die Vorschau zeigt die Objekte als Baum.
    Wählen Sie einzelne Objekte aus oder ab, oder ziehen Sie einen Rahmen um mehrere.
    Die Schaltflächen darüber beschränken den Baum auf **Eltern** oder **Kinder** und ändern seine **Ausrichtung**.
- **Alle auswählen** ist standardmäßig eingeschaltet: Alles, was angezeigt wird, ist ausgewählt, auch wenn Sie die Ebene oder einen Filter ändern.
    Wählen Sie selbst ein Objekt aus oder ab, schaltet es sich aus.
- Die Zeile unter der Vorschau zählt die Auswahl, zum Beispiel _12 Objekte, 15 Beziehungen zum Laden ausgewählt_.

Klicken Sie auf **Auswahl laden**, um die gewählten Objekte und die Beziehungen zwischen ihnen zu laden.
**Abbrechen** führt zurück zur Wahl des Startobjekts.

**Alle** verfolgt Beziehungen bis zu zehn Ebenen weit.
Ist der Graph eines Objekts sehr groß, sagt der Dialog _Es wird eine begrenzte Teilmenge angezeigt (der Verknüpfungsgraph war groß)._

### Neu laden und zurückkehren

Laden Sie die Seite neu, zeigt der Explorer den Graphen des Startobjekts so, wie Sie ihn verlassen haben: die geladenen, hinzugefügten und entfernten Objekte und das Layout.
Der Explorer merkt sich einen Graphen auf einmal, nur in diesem Browser.
Nach einem Wechsel zu einem anderen Startobjekt fragt die Rückkehr zum vorherigen erneut, was geladen wird.

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: Die Add-on-Doku sagt sowohl, dass ein Neuladen „what you had hidden“ behält, als auch, dass ausgeblendete Elemente „until you reload the page“ erhalten bleiben (`docs/user/USER_DOCUMENTATION.md`, Abschnitte „Choosing the starting object“ und „Hiding and removing“). Hier festlegen, ob ausgeblendete Objekte ein Neuladen überstehen. -->

## Das Explorer-Fenster

| Bereich | Inhalt |
|---|---|
| Werkzeugleiste, links | **Seitenleiste anzeigen** / **Seitenleiste ausblenden**, die Ansichtsauswahl (siehe [Ansichten](#ansichten)) und das Layout-Menü der Ansicht. |
| Werkzeugleiste, Mitte | **Startobjekt…**, das Suchfeld **Suchen…** und die Zahl der Objekte und Beziehungen im Graphen. |
| Werkzeugleiste, rechts | **Exportieren** und **Einstellungen**. |
| Zeichenfläche | Der Graph. Ziehen Sie den Hintergrund, um ihn zu verschieben, und scrollen Sie zum Zoomen. |
| Seitenleiste | Die Bereiche, siehe [Bereiche der Seitenleiste](#bereiche-der-seitenleiste). |

Oben links auf der Zeichenfläche finden Sie **Edit**, um in den Bearbeitungsmodus zu wechseln, und im Bearbeitungsmodus **+ Objekt**, **Quick** und **Plan**, siehe [CMDB ändern](#cmdb-andern).

### Ansichten

| Ansicht | Zeigt |
|---|---|
| **Dynamisch** | Ein automatisches Layout des Graphen. Das Layout-Menü wählt die Variante, zum Beispiel ein kräftebasiertes, hierarchisches, kreisförmiges oder Raster-Layout. |
| **Baum** | Den Graphen als Baum, ausgehend vom Startobjekt. |
| **Ebenen** | Waagerechte Bänder, gruppiert nach einem Feld, zum Beispiel der Klasse. |
| **Netzwerk** | Eine freie Zeichenfläche für Netzwerkkarten, siehe [Netzwerkkarten](#netzwerkkarten). |

Ein Wechsel der Ansicht oder des Layouts ändert nie Daten in i-doit up.

### Bereiche der Seitenleiste

| Bereich | Inhalt |
|---|---|
| **Klassen & Beziehungen** | Die Klassen und Beziehungstypen im Graphen. Ein Klick auf einen Eintrag wechselt zwischen Anzeigen, Hervorheben und Ausblenden. |
| **CMDB-Objekte** | Die Klassen Ihrer CMDB mit der Zahl ihrer Objekte. Wählen Sie eine Klasse, um ihre Objekte aufzulisten, und ziehen Sie Objekte auf die Zeichenfläche. |
| **Filter** | Auswirkungsanalyse und Bedingungen, siehe [Graphen filtern](#graphen-filtern). |
| **Werkzeuge** | Pfadverfolgung zwischen zwei Objekten. |
| **Objekteigenschaften** | Die Daten des ausgewählten Objekts aus i-doit up, siehe [Objektdetails](#objektdetails). |
| **Canvas-Objekte** | Alle Objekte des Graphen und unter **Ausgeblendete Elemente** die ausgeblendeten Objekte und Beziehungen. |
| **Verlauf** | Die Bearbeitungen einer Netzwerkkarte, mit **Rückgängig**. |

## Mit dem Graphen arbeiten

- **Auswählen:** Klicken Sie auf ein Objekt oder eine Beziehung.
    Halten Sie <kbd>Umschalt</kbd> und ziehen Sie einen Rahmen, um mehrere auszuwählen; <kbd>Umschalt</kbd> + Klick fügt einzelne hinzu oder entfernt sie.
- **Suchen:** Tippen Sie in **Suchen…**, um Objekte und Beziehungen im Graphen zu finden und zu einem Treffer zu springen.
- **Kontextmenü:** Ein Rechtsklick auf ein Objekt bietet weitere Aktionen:

| Aktion | Wirkung |
|---|---|
| **Alle Nachbarn anzeigen** | Hebt die direkten Verbindungen des Objekts hervor. **Zurücksetzen** in der Hervorhebungsleiste beendet das. |
| **Eltern-Baum anzeigen** / **Kind-Baum anzeigen** | Hebt alles über oder unter dem Objekt hervor; die isolierten Varianten blenden den Rest aus. |
| **Pfad ab hier verfolgen** | Startet eine Pfadverfolgung; ein Klick auf das Ziel zeigt den kürzesten Pfad. Varianten nur für Eltern oder Kinder. |
| **Auswirkung analysieren (was hängt davon ab)** / **Abhängigkeiten analysieren (was wird benötigt)** | Öffnet die Auswirkungsanalyse des Bereichs **Filter** für das Objekt. |
| **Edit object**, **Open in i-doit up** | Siehe [Objektdetails](#objektdetails). |
| **Objekt ausblenden**, **Aus Ansicht entfernen** | Siehe [Objekte ausblenden und entfernen](#objekte-ausblenden-und-entfernen). |

### Objektdetails

Klicken Sie im Graphen auf ein Objekt.
Der Bereich **Objekteigenschaften** zeigt seine Daten aus i-doit up: Name, System-ID, Klasse, Lebenszyklusphase, Zweck, Tags und wann und von wem es angelegt und zuletzt geändert wurde.
Im Bereich lassen sich die Daten nicht bearbeiten.
Darunter stehen zwei Schaltflächen:

- **Edit object** öffnet einen Dialog über dem Explorer.
    Ändern Sie Name, System-ID, Lebenszyklusphase, Zweck und Tags mit denselben Feldern wie in i-doit up und klicken Sie auf **Speichern**.
    Der Explorer zeigt die neuen Werte sofort.
    Klasse, Anlage und letzte Änderung sind schreibgeschützt.
- **Open in i-doit up** öffnet die Objektseite in einem neuen Browser-Tab; der Explorer bleibt offen.

Beide Aktionen stehen auch im Kontextmenü des Objekts.
Ein Doppelklick auf ein Objekt öffnet ebenfalls **Edit object**.

### Graphen filtern

Der Bereich **Filter** hat drei Modi:

- **Auswirkung:** Wählen Sie ein Objekt (**Fokus-CI**) und sehen Sie, was davon abhängt (**Auswirkung**), was es braucht (**Abhängigkeiten**) oder **Beide**.
    Stellen Sie die **Tiefe** ein, wählen Sie **Hervorheben** oder **Isolieren** und klicken Sie auf **Anwenden**.
- **Suchen:** Fügen Sie mit **+ Bedingung hinzufügen** Bedingungen auf **ID**, **Label** oder **Object class** hinzu („Ist eines von“ einer kommagetrennten Liste).
    Mehrere Bedingungen müssen alle zutreffen.
    **Hervorheben** markiert die Treffer, **Nur anzeigen** blendet den Rest aus.
- **Ausdünnen:** Behalten Sie nur Objekte mit einer Mindestzahl an Verbindungen (**Mindestverbindungen**) oder nur das größte Cluster (**Nur größtes Cluster**), ausgeblendet oder abgeblendet.

Der Bereich **Klassen & Beziehungen** filtert nach Klasse und Beziehungstyp: Ein Klick auf einen Eintrag wechselt zwischen Anzeigen, Hervorheben und Ausblenden.

### Objekte ausblenden und entfernen

Klicken Sie mit der rechten Maustaste auf ein Objekt oder eine Beziehung:

- **Objekt ausblenden** / **Beziehung ausblenden** ist immer verfügbar.
    Ausgeblendete Elemente verschwinden aus dem Graphen, bleiben aber im Explorer.
- **Aus Ansicht entfernen** wird nur für Objekte angeboten, die Sie selbst hinzugefügt haben und die nicht über Beziehungen mit dem Startobjekt verbunden sind.
    Für **Beziehung aus Ansicht entfernen** gilt dieselbe Regel.
    Elemente, die zum Beziehungsgraphen des Startobjekts gehören, lassen sich nur ausblenden.

Ausblenden und Entfernen ändern nie i-doit up.
Um ausgeblendete Elemente wieder anzuzeigen, öffnen Sie den Bereich **Canvas-Objekte**: Klicken Sie unter **Ausgeblendete Elemente** auf das Auge neben einem Eintrag oder auf **Alle einblenden**.

## CMDB ändern

Klicken Sie oben links auf der Zeichenfläche auf **Edit**, um in den Bearbeitungsmodus zu wechseln; solange er an ist, heißt die Schaltfläche **Editing**, und ein weiterer Klick verlässt den Bearbeitungsmodus.
Im Bearbeitungsmodus werden Änderungen sofort in i-doit up geschrieben, außer **Plan** ist eingeschaltet.

### Objekte hinzufügen

Klicken Sie mit der rechten Maustaste auf die Zeichenfläche:

- **Vorhandenes Objekt hinzufügen** öffnet den Objektbrowser von i-doit up.
    Wählen Sie ein oder mehrere Objekte aus und klicken Sie auf **Select**; sie erscheinen dort, wo Sie geklickt haben.
- **Vorhandenes Objekt + verknüpfte** öffnet den Objektbrowser und danach den Dialog, den Sie von [Auswählen, was geladen wird](#auswahlen-was-geladen-wird) kennen, mit Startobjekten, Ebenen, Filtern und Vorschau.
    **Auswahl hinzufügen** fügt die gewählten Objekte und Beziehungen zum Graphen hinzu.
- **Hier Objekt hinzufügen…** legt ein neues Objekt an, siehe unten.

**+ Objekt**, **Hier Objekt hinzufügen…**, **Kind hinzufügen** und **Eltern hinzufügen** öffnen den Dialog **Neues Objekt erstellen** von i-doit up mit Name, Klasse, Anzahl der Objekte und Nummerierung.
Beim Speichern werden die Objekte in i-doit up angelegt und zum Graphen hinzugefügt.
Bei **Kind hinzufügen** und **Eltern hinzufügen** fragt der Explorer danach nach dem Beziehungstyp, der die Objekte verbindet.
Schließen Sie den Dialog, wird nichts hinzugefügt.
Siehe [Objekt erstellen](basics/create-object.md).

Nach dem Hinzufügen oder Anlegen springt der Graph zum neuen Objekt.

### Beziehungen anlegen

Ziehen Sie vom Anfasser eines Objekts zu einem anderen Objekt, oder nutzen Sie **Kind hinzufügen** / **Eltern hinzufügen** mit einem vorhandenen Objekt.
Den Beziehungstyp wählen Sie aus den Beziehungstypen, die in i-doit up definiert sind; vorausgewählt ist der erste Typ der Liste.
Nur manuelle Beziehungstypen sind verwendbar; Systembeziehungen pflegt i-doit up aus Kategoriedaten, sie lassen sich hier weder anlegen noch ändern.

### Archivieren und löschen

- **Objekt archivieren** und **Objekt löschen** im Kontextmenü ändern das Objekt in i-doit up, nachdem Sie bestätigt haben.
- **Beziehung aus Ansicht entfernen** entfernt eine Beziehung nur aus dem Graphen.
- Die Taste <kbd>Entf</kbd> (oder <kbd>Rücktaste</kbd>) auf ausgewählten Elementen löscht nie etwas in i-doit up.
    Nach Ihrer Bestätigung werden entfernbare Objekte aus der Ansicht entfernt, und mit dem Startobjekt verbundene Objekte werden ausgeblendet.

### Schnell bearbeiten

**Quick** (nur im Bearbeitungsmodus) setzt neue Objekte sofort als Platzhalter, ohne Dialog.
Neue Beziehungen bekommen den ersten Beziehungstyp der Liste.

### Änderungen planen

Mit **Plan** (nur im Bearbeitungsmodus) bereiten Sie Änderungen vor, ohne i-doit up schon anzufassen.
Alles, was Sie tun, wird nur vorgemerkt und im Explorer angezeigt: neue Objekte, neue Beziehungen, umbenannte oder umklassifizierte Objekte, geänderte Beziehungstypen, gelöschte Beziehungen sowie gelöschte oder archivierte Objekte.
Die Leiste oben zählt die vorgemerkten Änderungen; geplante Objekte tragen ein Abzeichen.

- Neue Objekte im Planmodus nutzen einen Dialog **Neues Objekt erstellen** im Stil von i-doit up; **Speichern** fügt sie nur dem Plan hinzu.
- **Save** in der Leiste führt den Plan aus: Der Explorer schreibt jede Änderung in i-doit up und zeigt den Fortschritt, zum Beispiel _Applying to i-doit up… 3/7_.
    Neue Objekte, Beziehungen (auch zu Objekten aus demselben Plan), geänderte Beziehungstypen, Löschungen und Archivierungen werden ausgeführt.
- **Cancel** verwirft den Plan; i-doit up bleibt unverändert.

Lässt sich eine Änderung nicht ausführen, zum Beispiel eine Beziehung, die i-doit up aus Kategoriedaten pflegt, etwa _Standort_, wird der Rest trotzdem ausgeführt.
Der Explorer listet, was fehlgeschlagen ist, und markiert die betroffenen Objekte und Beziehungen.

Das Verlassen des Bearbeitungsmodus schaltet den Planmodus aus; der Graph zeigt den aktuellen Stand von i-doit up.
Die vorgemerkten Änderungen bleiben erhalten und erscheinen wieder, wenn Sie mit eingeschaltetem **Plan** in den Bearbeitungsmodus zurückkehren.

## Netzwerkkarten

Die Ansicht **Netzwerk** ist eine Zeichenfläche für Netzwerkkarten.
Alles darauf dient nur der Darstellung und ändert nie Ihre CMDB-Objekte; so können Sie aus denselben Daten mehrere Karten bauen.

- Der Bereich **Netzwerkkarten** listet Ihre Karten mit **Neuer Entwurf**, **Umbenennen**, **Duplizieren** und **Löschen**.
- Platzieren Sie Formen aus dem Bereich **Formen**, zeichnen Sie Zonen und fügen Sie Text, Beschriftungen, Tabellen und Hintergrundbilder hinzu.
- Sperren oder blenden Sie einzelne Elemente aus; ausgeblendete Elemente stehen in **Canvas-Objekte**.
- **Verlauf** listet Ihre Bearbeitungen; <kbd>Strg</kbd>+<kbd>Z</kbd> macht die letzte rückgängig.
    Änderungen werden automatisch gespeichert.

Karten, die für Sie zum Ansehen freigegeben sind, öffnen schreibgeschützt (_Nur ansehen_): Sie können sie ansehen und duplizieren, aber nicht ändern oder löschen.
Nur der Eigentümer einer Karte kann sie löschen.

## Exportieren

**Exportieren** in der Werkzeugleiste speichert den Graphen als Datei:

| Eintrag | Ergebnis |
|---|---|
| **View as PNG**, **View as PDF**, **View as SVG** | Der sichtbare Teil des Graphen als Bild oder PDF. |
| **Whole graph as PNG**, **Whole graph as PDF**, **Whole graph as SVG** | Der ganze Graph. |
| **Graph as GEXF** | Die Objekte und Beziehungen als GEXF-Datei für andere Graph-Werkzeuge. |
| **Workspace as JSON** | Die ganze Sitzung: Graph, Filter, Darstellung und Layout. |

## Einstellungen

**Einstellungen** in der Werkzeugleiste ändert die Anzeige für Sie:

- **Lange Objektnamen:** **Unverändert lassen**, **Zeilenumbruch**, **Ende kürzen** oder **Anfang kürzen**.
- **Arrow markers**, **Minimap** und **Zoom controls** ein oder aus.
- **Background:** **Blank**, **Dots** oder **Grid** mit **Grid size**.

## Gespeicherte Daten

- Der Graph selbst wird jedes Mal aus i-doit up geladen.
    Das Layout und der Graph, an dem Sie gearbeitet haben, bleiben in Ihrem Browser.
- Netzwerkkarten, Formen und die Arbeitsbereich-Einstellungen speichert das Add-on für Ihren Mandanten.
- Eine gespeicherte Karte oder Form darf höchstens 2 MB groß sein, einschließlich Hintergrundbildern.
    Eine größere Karte wird nicht gespeichert, und der Explorer sagt das.
- Arbeitsbereich-Einstellungen (zum Beispiel Ebenen und Oberflächenoptionen) und Formen gelten für alle im Mandanten.

## Rechte

Der Explorer bringt ein eigenes Recht mit.
Sie finden es auf der Seite **Rechte** unter **Add-on rights > Explorer**, siehe [Rechte und Berechtigungen](../admin/rights-and-permissions.md).

| Recht | Erlaubt |
|---|---|
| **Manage Explorer workspace settings and stencils** | Die Arbeitsbereich-Einstellungen und Formen ändern, die für den ganzen Mandanten gelten. Ohne das Recht zeigt der Explorer einen Fehler und nimmt die Änderung zurück. |

Die Administrator-Rolle erhält das Recht, wenn das Add-on eingerichtet oder aktualisiert wird.
Alles andere hängt von Ihren Berechtigungen in i-doit up ab.

## Grenzen

- Der Explorer verfolgt Beziehungen bis zu zehn Ebenen weit ab dem Startobjekt.
- Beziehungen eines Objekts zu sich selbst werden im Graphen nicht angezeigt.
- Systembeziehungen lassen sich im Explorer weder anlegen noch ändern oder löschen.
- Aus der Ansicht entfernen, Ausblenden und Layout-Änderungen ändern nie i-doit up; das tun nur Anlegen, Bearbeiten, Archivieren, Löschen und Verknüpfen.
- Außerhalb von i-doit up geöffnet hat der Explorer keine CMDB-Daten und zeigt _Keine CMDB-Quelle verbunden. Explorer aus i-doit up öffnen._

## Weiterführende Informationen

- [Beziehungen](basics/relations.md)
- [Objektdetailseite](basics/object-details.md)
- [Objekt erstellen](basics/create-object.md)
- [Rechte und Berechtigungen](../admin/rights-and-permissions.md)
