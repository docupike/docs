# IP-Adressverwaltung

i-doit up dokumentiert IP-Netze als **Netzwerk**-Objekte.
Ein Netzwerk-Objekt enthält die Netzwerkdefinition (Adresse, Subnetzmaske, Standard-Router), seine [DHCP-Bereiche](dhcp-scopes.md), seine Subnetze und die Tabelle aller IP-Adressen im Netzwerk.
Die Seite **Netzwerke** zeigt einen Baum aller Netzwerke des Mandanten, ihre Auslastung und die Werkzeuge, um Adressen zuzuordnen und Zuordnungen aufzuheben.

Die Kategorie je Objekt, die die Adressen eines Servers, Clients oder anderen Geräts erfasst, beschreibt [IP-Vernetzung](ip-networking.md).

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`NetworkBundle`, `js/src/pages/Network`, Übersetzungen `NetworkBundle/Resources/translations`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die Bilder ipam-overview.png, ipam-donut.png und ipam-network-detail.png müssen neu aufgenommen werden, sobald die Musterdaten ein zweites Netzwerk als Subnetz enthalten und Adressbereich, Sortierung und Nutzungszahlen der Netzwerkansicht dem hier beschriebenen Verhalten entsprechen (Findings in R3-G2). -->

## Seite Networks öffnen

Öffnen Sie in der oberen Leiste **Inventar > Netzwerke**.
Die Seite hat zwei Bereiche:

- Links die Seitenleiste **Übersicht** mit dem Baum **Alle Netzwerke**, dem Button **Hinzufügen** und einer Suche (*In allen Netzwerken suchen*).
- Rechts den Inhalt des im Baum gewählten Eintrags: für **Alle Netzwerke** oder einen Abschnitt die Übersicht aller Netzwerke, für ein Netzwerk seine Detailseite.

![Die Seite Networks: links die Seitenleiste Overview mit Add, der Suche und dem Baum „All networks“ mit dem Netzwerk „Clients Arbeitsplätze (10.0.16.0/22)“. Rechts der Bereich „Networks“ mit den Buttons New network und Edit und einer Tabelle mit den Spalten Actions, Network definition, Description, Address range, Usage total und Usage %, darunter der Bereich „IP addresses usage details“ mit je einer Tabelle für IPv4 und IPv6.](../../img/user/basics/ipam-overview.png)

## Rechte

Die Seite Netzwerke hat kein eigenes Recht.
Was Sie sehen und ändern dürfen, hängt von Ihren Berechtigungen für die Netzwerk-Objekte und ihre Kategorien ab:

- Um ein Netzwerk im Baum und seine Statistik zu sehen, brauchen Sie die Leseberechtigung für das Netzwerk-Objekt.
    Ein Abschnitt zeigt seine Informationen und Statistiken nur, wenn Sie für **alle** Netzwerke darin die Leseberechtigung haben; sonst zeigt die Seite das Banner *Berechtigung erforderlich*.
- Um Netzwerke anzulegen, brauchen Sie die Berechtigung, Objekte der Klasse **Netzwerk** anzulegen.
- Um Adressen zuzuordnen, Zuordnungen aufzuheben oder DHCP-Bereiche anzulegen, brauchen Sie die Schreibberechtigung für das Netzwerk.

Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md) und [Berechtigungen](../../admin/permissions.md).

## Der Baum: Abschnitte und Netzwerke

Der Baum beginnt immer mit **Alle Netzwerke**.
Darunter stehen Abschnitte und Netzwerke:

- Ein **Netzwerk** erscheint im Baum, sobald es eine [Netzwerkdefinition](ip-networking.md#netzwerkdefinition) hat.
    Netzwerke, die in einem anderen Netzwerk liegen, erscheinen darunter als Subnetze.
- Ein **Abschnitt** ist ein Ordner für Netzwerke, zum Beispiel je Standort oder Zweck.
    Jedes Netzwerk gehört zu genau einem Abschnitt; Vorgabe ist **Alle Netzwerke**.

### Abschnitte

Mit **Hinzufügen > Abschnitt** legen Sie einen Abschnitt an.
Der Dialog **Neuen Abschnitt erstellen** fragt nur nach einem **Name**.
Einem Abschnitt ordnen Sie ein Netzwerk über das Attribut **Abschnitt** seiner Netzwerkdefinition zu.

Ein Abschnitt, der noch Netzwerke enthält, lässt sich nicht löschen: i-doit up meldet *Abschnitt kann nicht gelöscht werden, da er mindestens ein Netzwerk enthält.*
Verschieben oder archivieren Sie die Netzwerke vorher.

![Das Menü Add der Seitenleiste Overview mit den Einträgen Section und Network.](../../img/user/basics/ipam-add-menu.png)

## Übersicht aller Netzwerke

Wenn Sie **Alle Netzwerke** (oder einen Abschnitt) wählen, sehen Sie zwei Bereiche.

### Networks

Eine Tabelle aller Netzwerke im gewählten Eintrag:

| Spalte | Beschreibung |
|---|---|
| **Aktionen** | Öffnet die Detailseite des Netzwerks; ein zweites Symbol öffnet sie in einem neuen Tab. |
| **Netzwerkdefinition** | Netzwerkadresse und Präfix, zum Beispiel `10.0.16.0/22`. |
| **Beschreibung** | Beschreibung des Netzwerk-Objekts. |
| **Adressbereich** | Erste und letzte Adresse des Netzwerks. |
| **Gesamtnutzung** | Belegte Adressen und Größe des Netzwerks, zum Beispiel `3/1K`. |
| **Nutzung %** | Belegte Adressen in Prozent. |

Über der Tabelle:

- **Neues Netzwerk +** öffnet den Dialog **Neues Netzwerk erstellen**, siehe [Netzwerk anlegen](#netzwerk-anlegen).
- **Bearbeiten ⌄** wirkt auf die markierten Zeilen: **Bearbeiten**, **Klasse ändern** und unter *Status ändern* **Wiederherstellen**, **Archivieren** und **Löschen**.
    Die Zahl in Klammern zeigt, für wie viele markierte Zeilen die Aktion gilt.

![Das Menü Edit der Tabelle Networks mit einem markierten Netzwerk: unter „Edit“ die Einträge Edit (1) und Change class (1), unter „Change state“ Restore (0), Archive (1) und Delete (1).](../../img/user/basics/ipam-edit-menu.png)

Wenn Sie ein Netzwerk archivieren, erklärt i-doit up vor dem Bestätigen die Folgen:

- das Netzwerk ist in der Netzwerkansicht nicht mehr sichtbar,
- seine Subnetze werden Subnetze des übergeordneten Netzwerks oder von **Alle Netzwerke**,
- sein Adressbereich ist wieder frei.

Beim Wiederherstellen werden die Subnetze neu ermittelt und der Bereich wieder reserviert.
Wird der Bereich inzwischen von einem anderen Netzwerk belegt, lässt sich das Netzwerk nicht wiederherstellen (*Netzwerk kann nicht wiederhergestellt werden*, mit **Konflikte anzeigen**).

### IP addresses usage details

Unter der Tabelle zeigt der Bereich **Details zur IP-Adressnutzung** die Auslastung aller Netzwerke der Auswahl in zwei Tabellen, **Nutzung von IPv4-Adressen** und **Nutzung von IPv6-Adressen**.
Jede Tabelle hat die Zeilen **Gesamt**, **In DHCP-Bereichen** und **Nicht in DHCP-Bereichen** und die Spalten **IP-Adressen**, **Gesamt**, **Verwendet** und **Nutzung %**.
Mit **Ausblenden** und **Anzeigen** klappen Sie den Bereich ein und aus.

## Netzwerk anlegen

1. Klicken Sie in der Seitenleiste auf **Hinzufügen > Netzwerk** oder über einer Netzwerktabelle auf **Neues Netzwerk +**.
2. Füllen Sie im Dialog **Neues Netzwerk erstellen** aus:
    - **Name**: der Objektname, zum Beispiel `Clients 10.0.20.0/24`.
    - **Klasse**: vorbelegt mit **Netzwerk**.
    - **Abschnitt**: vorbelegt mit **Alle Netzwerke**.
    - **Version**: **IPv4** oder **IPv6**.
    - **Netzwerkadresse** und **Subnetzmaske**.
    - Optional den **Standard-Router** und unter **1 weiteres Attribut** das **Supernetz**.
3. Klicken Sie auf **Speichern**.

Die Benachrichtigung *Netzwerk erstellt* bietet **Anzeigen** an, um das neue Netzwerk zu öffnen.
i-doit up ordnet das Netzwerk anhand seines Adressbereichs in den Baum ein: Liegt es in einem anderen Netzwerk des Abschnitts, wird es dessen Subnetz, und das Attribut **Supernetz** wird automatisch gesetzt.
Starten Sie aus einer Netzwerktabelle, sind **Abschnitt** und **Version** passend vorbelegt.
Auf einer Seite mit dem Button **Neues Netzwerk +** öffnet die Taste `n` denselben Dialog.

![Der Dialog „Create new network“ mit den Feldern Name, Class (vorbelegt mit Network), Section (vorbelegt mit All networks), Version (IPv4), Network address, Subnetmask und Default router, dem eingeklappten Bereich „1 more attribute“ und den Buttons Save und Cancel.](../../img/user/basics/ipam-create-network.png)

## Detailseite eines Netzwerks

Klicken Sie im Baum auf ein Netzwerk oder in der Spalte **Aktionen** auf den Pfeil, um seine Detailseite zu öffnen.
Die Kopfzeile zeigt Objektname, Klasse und Adressbereich, zum Beispiel *Netzwerk (10.10.10.0 - 10.10.10.255)*.
Der Bereich reicht von der Netzwerkadresse bis zur letzten Adresse des Netzes, wie sie sich aus Netzwerkadresse und Subnetzmaske ergibt.
Das Symbol neben dem Namen öffnet die [Objektdetailseite](object-details.md) mit allen Kategorien.

Die Detailseite hat drei Tabs:

- **IP-Adressen**: die Adresstabelle des Netzwerks, siehe unten.
- **DHCP-Bereiche**: die [DHCP-Bereiche](dhcp-scopes.md) des Netzwerks.
- **Netzwerke**: die Subnetze (Bereich **Subnetze**) mit denselben Spalten wie die Übersicht und den Buttons **Neues Netzwerk +** und **Bearbeiten ⌄**.

Unter jedem Tab zeigt der Bereich **Nutzungsdetails** die Tabelle **Nutzung von IP-Adressen** (Zeilen **Gesamt**, **In DHCP-Bereichen**, **Nicht in DHCP-Bereichen**) neben einem Ringdiagramm mit denselben Werten.
Mit **Ausblenden** und **Anzeigen** klappen Sie den Bereich ein und aus.

![Der Bereich „Usage details“ eines Netzwerks: die Tabelle „Usage of IP addresses“ mit den Zeilen Total, In DHCP scopes und Not in DHCP scopes, jeweils mit Gesamtzahl, belegten Adressen und Nutzung in Prozent, daneben ein Ringdiagramm mit denselben Werten und der Legende „Not in DHCP scopes“.](../../img/user/basics/ipam-donut.png)

![Die Detailseite des Netzwerks „Clients Arbeitsplätze (10.0.16.0/22)“ mit dem Tab IP addresses: die Buttons Add und Unassign, der Filter „All IP addresses“ und „Expand ranges“, eine Tabelle mit dem Standard-Router 10.0.16.1 (Router-Symbol), den Adressen 10.0.16.10 und 10.0.16.11, statisch zugeordnet zu PC-GF-001 und NB-MOBIL-001, und gruppierten freien Bereichen; darunter der Bereich „Usage details“ mit Tabelle und Ringdiagramm.](../../img/user/basics/ipam-network-detail.png)

## Netzwerkdefinition ist Voraussetzung

Die IP-Adressen eines Netzwerks lassen sich erst verwalten, wenn seine Netzwerkdefinition gespeichert ist.
Solange die Kategorie **Netzwerkdefinition** leer ist, zeigen die Tabs *Fehlende Netzwerkdefinition* mit dem Text *Bitte geben Sie zuerst die Netzwerkdefinition ein, um IP-Adressen erstellen zu können.* und einen Button **Hinzufügen**, der die Netzwerkdefinition öffnet.
Die Attribute der Netzwerkdefinition stehen in [IP-Vernetzung](ip-networking.md#netzwerkdefinition).

## Die Tabelle IP-Adressen { #die-tabelle-ip-addresses }

Dieselbe Tabelle erscheint im Tab **IP-Adressen** der Detailseite und in der Kategorie **IP-Adressen** des Netzwerk-Objekts.

| Spalte | Beschreibung |
|---|---|
| (Kontrollkästchen) | Markiert Zeilen für **Zuweisung aufheben**. |
| **Aktionen** | Der Stift öffnet den Dialog **IP-Zuweisung bearbeiten**. |
| **IP-Adresse** | Die Adresse oder ein Bereich freier Adressen wie `10.0.16.12 - 10.0.19.254` mit der Anzahl der Adressen (`1011 IPs`). Der Standard-Router ist mit einem Router-Symbol markiert. |
| **Konfiguration** | Ein farbiger Balken und der Status, zum Beispiel **Statisch zugewiesen**, ein DHCP-Eintragstyp oder **Nicht konfiguriert** für freie Adressen. |
| **Objekte** | Das Objekt, dem die Adresse zugeordnet ist, mit Link dorthin. |

Bedienelemente über der Tabelle:

- **Hinzufügen +** öffnet den Dialog **IP-Adresse hinzufügen**.
- **Zuweisung aufheben** hebt die Zuordnung der markierten Adressen auf. Der Button ist deaktiviert, bis Sie eine zugeordnete Adresse markieren.
- **Alle IP-Adressen ⌄** filtert die Tabelle: **Alle IP-Adressen**, **Zugewiesene IP-Adressen**, **Nicht zugewiesene IP-Adressen**.
- **Bereiche aufklappen** zeigt jede freie Adresse als eigene Zeile; **Bereiche gruppieren** fasst aufeinanderfolgende freie Adressen wieder zu einer Zeile zusammen.

Die Tabelle ist numerisch nach IP-Adresse sortiert, zum Beispiel 10.0.16.2 vor 10.0.16.10.
Sie umfasst das ganze Netz bis zur letzten nutzbaren Adresse.
Unter der Tabelle stehen die Anzahl der Ergebnisse, die Blätterfunktion und die Auswahl der Seitengröße.

### Adresse zuordnen

1. Klicken Sie in der Zeile einer freien Adresse in der Spalte **Aktionen** auf den Stift.
2. Wählen Sie im Dialog **IP-Zuweisung bearbeiten** das **Objekt**.
    Der Button neben dem Feld öffnet einen Objekt-Browser.
    **IP-Adresse** ist mit der Adresse der Zeile vorbelegt.
3. Klicken Sie auf **Speichern**.

Die Benachrichtigung *IP-Adresse … erfolgreich zugewiesen* bestätigt die Zuordnung.
Die Adresse erscheint nun in der Kategorie [IP-Netzwerk](ip-networking.md) des Objekts.

### Adresse für ein Objekt hinzufügen

1. Klicken Sie über der Tabelle auf **Hinzufügen +**.
2. Wählen Sie im Dialog **IP-Adresse hinzufügen** das **Objekt**.
3. Geben Sie die **IP-Adresse** ein oder setzen Sie das Häkchen bei **Nächste freie IP-Adresse auswählen**.
4. Klicken Sie auf **Speichern**.

![Der Dialog „Add IP address“ mit den Pflichtfeldern Object (mit Button für den Objekt-Browser) und IP address, dem Kontrollkästchen „Select next free IP address“ und den Buttons Save und Cancel.](../../img/user/basics/ipam-add-ip.png)

### Zuordnung aufheben

1. Markieren Sie die Adressen über ihre Kontrollkästchen.
2. Klicken Sie auf **Zuweisung aufheben**.
3. Bestätigen Sie den Dialog **IP-Zuweisung aufheben** mit **Bestätigen**.
    Der Dialog erklärt, dass das verknüpfte Objekt entfernt und die Adresse auf „nicht zugeordnet“ gesetzt wird.

Bei archivierten Netzwerken ist **Zuweisung aufheben** deaktiviert (*Stellen Sie dieses Objekt wieder her, um Änderungen vornehmen zu können.*).

## Kategorien eines Netzwerk-Objekts

Auf der Objektdetailseite hat ein Netzwerk-Objekt diese Kategorien:

| Kategorie | Inhalt |
|---|---|
| **Allgemein** | Name, Beschreibung und die übrigen allgemeinen Attribute. |
| **Netzwerkdefinition** | Abschnitt, Version, Netzwerkadresse, Subnetzmaske, Standard-Router, Supernet. Siehe [IP-Vernetzung](ip-networking.md#netzwerkdefinition). |
| **IP-Adressen** | Die oben beschriebene Adresstabelle. |
| **DHCP-Bereiche** | Siehe [DHCP-Bereiche](dhcp-scopes.md). |
| **Subnetze** | Die Netzwerke innerhalb dieses Netzwerks, mit **Neues Netzwerk** und **Bearbeiten**. |

## Grenzen und Fallstricke

- Ein Netzwerk erscheint erst mit gespeicherter Netzwerkdefinition im Baum.
    Objekte anderer Klassen, zum Beispiel einer selbst angelegten Klasse *Supernetwork*, erscheinen nicht auf der Seite Netzwerke, auch wenn ihr Name wie ein Netzwerk aussieht.
- Eine Adresse kann je Netzwerk nur einmal zugeordnet werden.
- Die Statistik zählt belegte Adressen gegen die Größe des Netzwerks; Netzwerk- und Broadcast-Adresse zählen nicht als nutzbar.
    Übersicht, Bereich **Nutzungsdetails** und Spalte **Gesamtnutzung** zeigen für ein Netzwerk dieselben Zahlen.

## Weiterführende Informationen

- [IP-Vernetzung](ip-networking.md), die Kategorie je Objekt und die Netzwerkdefinition
- [DHCP-Bereiche](dhcp-scopes.md)
- [Objektdetailseite](object-details.md)
- [Objekte](objects.md)
- [Kategorien und Attribute](categories-and-attributes.md)
