# Standorte

Die Ansicht **„Standorte“** ist ein Browser im Finder-Stil, der sich auf die *physische* Anordnung von Objekten konzentriert.
Sie verwendet dieselben Tabellen-, Filter- und Spaltensteuerelemente wie der Finder, doch in der linken Seitenleiste wird anstelle einer flachen Klassenliste ein hierarchischer **Standortbaum** angezeigt.

Öffnen Sie es über **Bestand > Standorte** in der oberen Navigationsleiste.

## Rechte

Sie können Standorte mit Lesezugriff auf Objekte durchsuchen.
Um Standorte an Objekten zu bearbeiten, benötigen Sie Schreibzugriff auf das Objekt.
Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).

## Layout

Die Seite besteht aus zwei nebeneinander angeordneten Bereichen.

### Seitenleiste, Verzeichnisbaum

Eine hierarchische Baumstruktur, die zeigt, wo sich jedes Objekt befindet.
Eine typische Kette lautet *Land → Gebäude → Raum → einzelne Objekte*.

- Der oberste Eintrag **Alle Objekte** listet alle Objekte unabhängig von ihrem Speicherort auf.
- Durch Klicken auf einen beliebigen Knoten in der Baumstruktur werden im rechten Fensterbereich nur die Objekte angezeigt, die unterhalb dieses Knotens angeordnet sind.
- Durch Klicken auf einen Knoten wird die Baumstruktur ein- bzw. ausgeklappt.

In der unteren Hälfte der Seitenleiste wird die Liste *Alle Klassen* aus dem Finder übernommen, sodass Sie einen Standortfilter mit einem Klassenfilter kombinieren können.

### Hauptfenster

Der Hauptbereich verhält sich wie die Finder-Tabelle:

- **Neues Objekt +** erstellt ein Objekt und ordnet dessen Position automatisch dem aktuell ausgewählten Knoten zu, siehe [Objekt erstellen](create-object.md).
- **Bearbeiten ⌄** führt Sammelaktionen für ausgewählte Zeilen aus.
- **Verschieben ⌘** ist die ortsspezifische Aktion, siehe *Objekte zwischen Orten verschieben* weiter unten.
- **Klassenstandard ⌄**, das Symbol **Bearbeiten** (Bleistift auf Liste) und **Widgets** funktionieren genau wie im Finder; siehe [Voreingestellte Konfiguration](../finder/preset-configuration.md).

## Objekte zwischen Standorten verschieben

Die Schaltfläche **Move ⌘** ersetzt die Upload-Schaltfläche *Aus CSV-Datei importieren*, die Sie im normalen Finder sehen.

1. Markieren Sie die Zeilen der Objekte, die Sie verschieben möchten.
2. Klicken Sie oben in der Tabelle auf **Verschieben ⌘**.
3. Wählen Sie im Dialogfeld den neuen übergeordneten Speicherort aus.
4. Bestätigen Sie.

Die Kategorie *Standort* jedes verschobenen Objekts wird auf das neue übergeordnete Objekt aktualisiert.

## Objekte per Drag & Drop verschieben

<!-- REVIEW (`cpm358`, 2026-12-09): neu in i-doit up 4.0, aus dem Code von `4.0.0-rc.5` (`app/js/src/modules/LocationDragMove`). Die Rechteprüfung für Drag & Drop ist nicht gesondert belegt; die Bestätigung führt dieselbe Verschiebung aus wie der Button Move ⌘. Screenshot von der Doku-Instanz (4.0.0-rc.4, 09.12.2026). -->

Sie können Objekte auch mit der Maus verschieben:

- **Im Baum:** Ziehen Sie einen Standort auf einen anderen Standort im Baum.
- **Aus der Tabelle:** Fahren Sie mit der Maus über eine Zeile und ziehen Sie sie am erscheinenden Griff (_In einen Standort im Baum ziehen, um zu verschieben_) auf einen Standort im Baum.
    Ist die Zeile ausgewählt, werden alle ausgewählten Zeilen gemeinsam verschoben.

Halten Sie ein Objekt einen Moment über einen zugeklappten Standort, klappt der Standort auf, sodass Sie das Objekt tiefer im Baum ablegen können.

Beim Ablegen wird noch nichts geändert.
i-doit up zeigt zuerst den Dialog **Objekt verschieben** (oder **_n_ Objekte verschieben**) mit dem bisherigen Standort unter **Von**, dem neuen Standort unter **Nach** und der Anzahl der Objekte, die unter den verschobenen liegen.
Klicken Sie auf **Verschieben**, um die Objekte zu verschieben, oder auf **Abbrechen**, um alles zu lassen, wie es ist.

![Der Dialog „Move object“ für einen Raum: unter „From“ die bisherige Etage, unter „To“ der Raum, auf den er gezogen wurde, dazu die Buttons „Move“ und „Cancel“.](../../img/user/basics/locations-move-object-dialog.png)

Sie können Objekte nicht auf ihrem aktuellen Standort, auf sich selbst, auf einem Standort unterhalb von sich selbst oder auf dem obersten Eintrag **Alle Objekte** ablegen.

## Siehe auch

- [Klassenliste](../finder/class-list.md)
- [Objektdetailseite](object-details.md)
- [Kategorien und Attribute](categories-and-attributes.md)
