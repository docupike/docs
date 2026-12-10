# Mobile Oberfläche

<!-- REVIEW (`cpm358`, 2026-12-09): neu in i-doit up 4.0, aus dem Code von `4.0.0-rc.5` geschrieben (mobile/, `docs/frontend/mobile.md`, `MobileController`, `MobileRedirectSubscriber`). Screenshots von der Doku-Instanz (4.0.0-rc.4 mit Lizenz-Attrappe, 09.12.2026). Am 10.12.2026 erneut geprüft und ergänzt (Menü Object groups, Filter, Mehrwert-Kategorien, Netzwerk, Konto; zweiter Screenshot mit einem 390 × 844 großen Smartphone-Viewport). Die Quellen der mobilen Oberfläche (`mobile/`) sind im rc.5-Export vom 10.12.2026 nicht enthalten; die Ergänzungen stammen von der Instanz. Die deutschen Bezeichnungen auf dieser Seite sind nicht gegen die deutsche mobile Oberfläche geprüft (die Instanz läuft auf Englisch); die englischen Originale stehen in den Screenshots. -->

i-doit up hat eine eigene Oberfläche für Smartphones und Tablets.
Mit der mobilen Oberfläche suchen und öffnen Sie Objekte, durchsuchen Standorte und Netze, bearbeiten Einträge und legen unterwegs Objekte an.
Diese Seite erklärt, wie Sie die mobile Oberfläche öffnen, was Sie damit tun können und wo ihre Grenzen liegen.

## Voraussetzungen

- Ihre Lizenz muss die Metrik **Mobile Oberfläche** enthalten, siehe [Lizenzen](../admin/licenses.md#metriken-von-i-doit-up).
    Ohne sie zeigt die mobile Oberfläche _Die mobile Oberfläche ist nicht Teil Ihrer Lizenz_ und den Link **Desktop-Oberfläche öffnen**.
- Die mobile Oberfläche braucht eine Verbindung zu i-doit up.
    Offline können Sie keine Daten bearbeiten.

<!-- REVIEW (offen bei Martin): In welchen Produkten oder Tarifen die Metrik Mobile Oberfläche enthalten ist. Die Statustabelle sagt „Cloud: not applicable“, im Code ist es für jede Instanz eine lizenzpflichtige Funktion. -->

Die mobile Oberfläche hat keine eigenen Rechte.
Sie sehen und ändern genau das, was Ihre Rechte auch in der Desktop-Oberfläche erlauben.

## Mobile Oberfläche öffnen

Wenn Sie i-doit up auf einem Smartphone öffnen, wechselt es automatisch zur mobilen Oberfläche.
Sie können sie auch direkt öffnen, indem Sie `/m/` an die Adresse Ihrer Instanz anhängen, zum Beispiel `https://up.example.com/m/`.

Um die Oberfläche selbst zu wählen, hängen Sie `?ui=mobile` oder `?ui=desktop` an die Adresse an.
i-doit up merkt sich die Wahl auf diesem Gerät für ein Jahr (Cookie `docu_ui`).

!!! note "iPad"
    iPads geben sich als Desktop-Computer aus, daher wechselt i-doit up dort nicht automatisch zur mobilen Oberfläche.
    Öffnen Sie `/m/` oder hängen Sie einmal `?ui=mobile` an.

Die Desktop-Oberfläche enthält keinen Link zur mobilen Oberfläche.

## Navigation

Die mobile Oberfläche hat vier Bereiche, auf Smartphones als Reiter am unteren Bildschirmrand:

| Bereich | Was Sie dort tun |
|---|---|
| **Finder** | Objekte nach Titel suchen, filtern und öffnen. |
| **Standorte** | Den Standortbaum und die Objekte an jedem Standort durchsuchen. |
| **Netzwerk** | Ihre Netze durchsuchen und mit **Netz anlegen** neue anlegen. |
| **Konto** | **Sprache**, **Farbschema** und **Anzeigedichte** wählen, mit **Zur Desktop-Version wechseln** zur Desktop-Oberfläche wechseln und sich mit **Abmelden** abmelden. |

Das Menüsymbol oben links öffnet **Objektgruppen** (_Object groups_): Ihre [Kollektionen](basics/collections.md) mit der Zahl der Objekte in jeder.
Der Avatar oben rechts zeigt Ihre Initialen.

![Drei Bildschirme der mobilen Oberfläche auf einem Smartphone, unten die Tab-Leiste mit Finder, Locations, Network und Account. Links der Finder mit dem Button „Create object“, dem Feld „Search by title…“, dem Button „Filters“, Schnellfiltern für Objektklassen und den Treffern mit ihrem Lebenszyklus-Status. In der Mitte „Locations“ mit dem Button „Create object“ und der Liste der Standorte, jeweils mit der Zahl der Objekte darin. Rechts die Objektseite eines Servers mit Klasse, Status, dem Abschnitt „General“ und der Liste der Kategorien.](../img/user/mobile.png)

![Vier Bildschirme der mobilen Oberfläche auf einem Smartphone. Erstens: das Menü „Object groups“ mit den Kollektionen Contact, Display Device, End user system, Hardware, Information, Infrastructure, Input output device, Location, Network, Network device, Protection system, Software und Supply und der Zahl ihrer Objekte. Zweitens: das Feld Filters mit den Abschnitten „Object class“ und „Lifecycle status“ und den Buttons „Clear all“ und „Show results“. Drittens: die Mehrwert-Kategorie CPU des Servers SRV-RZ01-U01 mit „Showing 2 of 2“, dem Button „New entry“ und zwei Einträgen mit Model, Clock speed und Cores, jeweils mit Pfeil, Stift und Menüsymbol. Viertens: Account mit dem Benutzer, den Feldern Language, Colour scheme und Display density und den Buttons „Switch to desktop version“ und „Log out“.](../img/user/mobile-more.png)

## Objekte finden

Nach der Anmeldung öffnet sich der **Finder**.

- Geben Sie in **Nach Titel suchen…** einen Suchbegriff ein.
- Tippen Sie auf eine Klasse unter dem Suchfeld, um nur Objekte dieser Klasse anzuzeigen.
- Tippen Sie auf **Filter**, um nach **Objektklasse**, **Lebenszyklusstatus** oder Text in Titel oder Beschreibung zu filtern, und dann auf **Ergebnisse anzeigen**. **Alle löschen** entfernt die Filter.
- Ohne Suche zeigt der Finder unter **Zuletzt angesehen** die Objekte, die Sie zuletzt geöffnet haben.
- Die Liste zeigt jeweils 25 Objekte; tippen Sie auf **Mehr laden** für die nächsten.

Jeder Treffer zeigt den Namen, die Klasse und den Lebenszyklusstatus des Objekts.

Tippen Sie auf ein Objekt, um es zu öffnen.

## Objekt bearbeiten

Auf der Seite eines Objekts sehen Sie seine Kategorien.
Sie bearbeiten jeweils einen Eintrag:

1. Öffnen Sie die Kategorie und den Eintrag, den Sie ändern möchten.
2. Ändern Sie die Werte und tippen Sie auf **Speichern**.

In einer Mehrwert-Kategorie wie **CPU** zeigt die Seite _2 von 2_ (_Showing 2 of 2_, mit den tatsächlichen Zahlen) und eine Karte je Eintrag.
Tippen Sie auf den Pfeil, um einen Eintrag zu öffnen, auf den Stift, um ihn zu bearbeiten, oder auf das Menüsymbol für weitere Aktionen.
Mit **Neuer Eintrag** (_New entry_) fügen Sie einen Eintrag hinzu.

Sie können außerdem Einträge mit **Eintrag löschen** löschen, Dateien hochladen und die Optionen von Dialogfeldern ergänzen oder umbenennen.

Manche Felder und Kategorien haben einen besonderen Editor, den es nur in der Desktop-Oberfläche gibt.
Sie sind mit _Schreibgeschützt_ oder _In der mobilen App nicht bearbeitbar_ gekennzeichnet und bieten **In der Desktop-Version öffnen** an.
Archivierte Objekte lassen sich in der mobilen Oberfläche nicht ändern.

## Standorte durchsuchen

**Standorte** listet die Standorte der obersten Ebene, jeweils mit der Zahl der Objekte darin (_3 objects inside_).
Tippen Sie auf einen Standort, um die Standorte und Objekte darin zu sehen.

## Netze

**Netzwerk** zeigt die Seite **Netze** (_Networks_) mit

- **Netz anlegen**, das ein Netz anlegt,
- **Bereichen** (_Sections_), den Netzbereichen,
- **Allen Netzen** (_All networks_), den Netzen mit ihrem Adressbereich, zum Beispiel _Clients Arbeitsplätze (10.0.16.0/22)_,
- der **Nutzung der IP-Adressen** (_Usage of IP addresses_): **Gesamt** (_Total_), **In DHCP-Bereichen** (_In DHCP scopes_) und **Nicht in DHCP-Bereichen** (_Not in DHCP scopes_), jeweils mit belegten und freien Adressen.

Tippen Sie auf ein Netz, um es zu öffnen.
Zur Desktop-Ansicht der Netze siehe [IP-Adressverwaltung](basics/ipam.md).

## Kontoeinstellungen

| Einstellung | Werte | Beschreibung |
|---|---|---|
| **Sprache** | **Englisch**, **Deutsch** | Sprache der mobilen Oberfläche. |
| **Farbschema** | **Automatisch**, **Hell**, **Dunkel** | **Automatisch** folgt der Hell-/Dunkel-Einstellung Ihres Geräts. |
| **Anzeigedichte** | **Standard**, **Hoch** | **Hoch** passt jedes Attribut in eine Zeile: Name links, Wert rechts. |

**Zur Desktop-Version wechseln** öffnet die Desktop-Oberfläche; **Abmelden** meldet Sie ab.

## Objekt anlegen

1. Tippen Sie im **Finder** oder unter **Standorte** auf **Objekt anlegen**, oder tippen Sie in einem Standort auf **Hier anlegen**, um das Objekt direkt dort anzulegen.
2. Schritt 1: Wählen Sie den Objekttyp.
3. Schritt 2: Geben Sie einen **Titel** ein und wählen Sie bei Bedarf einen **Standort**.
4. Tippen Sie auf **Objekt anlegen**.

## Grenzen

Die mobile Oberfläche deckt nicht alles ab, was die Desktop-Oberfläche bietet:

- Keine Massenbearbeitung mehrerer Objekte oder Kategorien.
- Keine Bearbeitung ohne Verbindung.
- Seiten, die es in der mobilen Oberfläche noch nicht gibt, zeigen _Diese Seite ist in der mobilen App noch nicht verfügbar_ und bieten an, die Desktop-Version zu öffnen.

## Für Administratoren selbst betriebener Instanzen

Der automatische Wechsel zur mobilen Oberfläche lässt sich mit `DOCU_MOBILE_REDIRECT=0` in der Datei `.env` abschalten.
Die mobile Oberfläche bleibt dann unter `/m/` erreichbar.

## Weiterführende Informationen

- [Lizenzen](../admin/licenses.md)
- [Objekte](basics/objects.md)
- [Standorte](basics/locations.md)
- [Rechte und Berechtigungen](../admin/rights-and-permissions.md)
