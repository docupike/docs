# IP-Vernetzung

Die Kategorie **IP-Netzwerk** erfasst die IP-Adressen eines Objekts, zum Beispiel eines Clients, eines Servers oder eines Druckers.
Jeder Eintrag ist eine Adresse mit ihrer Subnetzmaske und dem **Netzwerk**-Objekt, zu dem sie gehört.
Das Netzwerk selbst beschreibt die Kategorie **Netzwerkdefinition** an einem Netzwerk-Objekt, siehe [IP-Adressverwaltung](ipam.md).

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von `4.0.0-rc.5` (`categoryConfiguration/cmdb.ip_networking.json`, `cmdb.network_definition.json`, `cmdb.object_ip.json`, `Entity/Category/Network/IpNetworking.php`, `js/src/modules/Network`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die frühere Aussage, die Kategorie **IP addresses** heiße „früher IP List“ und sei eine mehrwertige Variante mit einem Attribut **Host**, ist durch den Code nicht gedeckt: **IP addresses** ist die Adresstabelle eines Netzwerk-Objekts. -->

## Wo Sie die Kategorie finden

**IP-Netzwerk** ist eine mehrwertige Kategorie: Ein Objekt kann beliebig viele Adressen haben.
Sie ist Klassen zugeordnet, die sich mit einem Netzwerk verbinden, zum Beispiel **Client**, **Server** oder **Drucker**.
Öffnen Sie das Objekt und wählen Sie in der Kategorien-Seitenleiste unter **Alle Kategorien** den Eintrag **IP-Netzwerk**.

Die Kategorietabelle zeigt eine Zeile je Adresse.
Über der Tabelle stehen **IPv4 hinzufügen**, **IPv6 hinzufügen**, **Löschen**, **Spalten** und **Filter**.
Jede Zeile hat eine Aktion zum Öffnen des Eintrags und eine zum Duplizieren.

![Die Kategorie IP networking des Clients PC-GF-001: links die Kategorien-Seitenleiste mit ausgewähltem Eintrag IP networking, in der Mitte eine Tabelle mit einem Eintrag 10.0.16.10, Subnetzmaske 255.255.252.0/22, Netzwerk „Clients Arbeitsplätze (10.0.16.0/22)“, Configuration „Statically assigned“ und Version IPv4, darüber die Buttons Add IPv4, Add IPv6 und Delete, rechts die Widgets Documents, History und Information.](../../img/user/basics/ip-networking.png)

## Rechte

Für IP-Adressen gibt es kein eigenes Recht.
Zum Anlegen und Ändern von Einträgen brauchen Sie die Schreibberechtigung für die Kategorie **IP-Netzwerk** am Objekt.
Muss i-doit up für die Adresse ein neues Netzwerk-Objekt anlegen (siehe [IP-Adresse hinzufügen](#ip-adresse-hinzufügen)), brauchen Sie zusätzlich die Berechtigung, Objekte der Klasse **Netzwerk** anzulegen.
Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).

## Attribute

| Attribut | Beschreibung |
|---|---|
| **IP-Adresse** | Die Adresse. Pflichtfeld. Sie muss im gewählten Netzwerk liegen. |
| **Subnetzmaske** | Pflichtfeld. Sie können die Präfixlänge (`22`), die Präfixlänge mit Schrägstrich (`/22`) oder die Maske in Punktschreibweise (`255.255.252.0`) eingeben. i-doit up zeigt sie als `255.255.252.0/22` an. Wenn Sie ein Netzwerk wählen, wird das Feld mit der Subnetzmaske aus dessen Netzwerkdefinition gefüllt. |
| **Netzwerk** | Das Netzwerk-Objekt, zu dem die Adresse gehört. Pflichtfeld, außer i-doit up legt ein passendes Netzwerk für Sie an. Der Button neben dem Feld öffnet einen Netzwerk-Browser. |
| **Nächste freie IP-Adresse auswählen** | Kontrollkästchen im Dialog zum Hinzufügen. Verfügbar, sobald Sie ein Netzwerk gewählt haben. Beim Speichern vergibt i-doit up die nächste freie Adresse des Netzwerks statt der eingegebenen. |
| **Konfiguration** | Nur lesbar. Zeigt, wie die Adresse im Netzwerk verwendet wird: den **DHCP-Eintragstyp** des [DHCP-Bereichs](dhcp-scopes.md), in dem die Adresse liegt (**DHCP reserviert**, **DHCP-Bereich**, **DHCP ausgeschlossen**), sonst **Statisch zugewiesen**. |
| **Version** | Nur lesbar. **IPv4** oder **IPv6**, festgelegt durch den Button, mit dem Sie den Eintrag angelegt haben. |
| **Netzwerkkarte** | Freitext, zum Beispiel der Name der Netzwerkkarte. |
| **Port-Name** | Freitext. |
| **Port-Geschwindigkeit** | Zahl. |
| **Port-Geschwindigkeitseinheit** | Einheit der Port-Geschwindigkeit, Auswahl aus einer Liste. |
| **MAC-Adresse** | Freitext. |

## IP-Adresse hinzufügen

1. Öffnen Sie das Objekt und wählen Sie in der Kategorien-Seitenleiste **IP-Netzwerk**.
2. Klicken Sie auf **IPv4 hinzufügen** oder **IPv6 hinzufügen**.
    Der Dialog **Neue IPv4-Adresse hinzufügen** bzw. **Neue IPv6-Adresse hinzufügen** öffnet sich.
3. Wählen Sie das **Netzwerk**.
    Die **Subnetzmaske** wird aus der Netzwerkdefinition übernommen.
4. Geben Sie die **IP-Adresse** ein oder setzen Sie das Häkchen bei **Nächste freie IP-Adresse auswählen**.
5. Füllen Sie bei Bedarf **Netzwerkkarte**, **Port-Name**, **Port-Geschwindigkeit**, **Port-Geschwindigkeitseinheit** und **MAC-Adresse** aus.
6. Klicken Sie auf **Speichern**.

![Der Dialog „Add new IPv4 address“ mit den Pflichtfeldern IP address, Subnetmask und Network (daneben ein Button für den Netzwerk-Browser), dem deaktivierten Kontrollkästchen „Select next free IP address“, den Feldern Network interface card, Port name, Port speed, Port speed unit und MAC address sowie den Buttons Save und Cancel.](../../img/user/basics/ip-networking-add.png)

### Nächste freie Adresse

Mit **Nächste freie IP-Adresse auswählen** durchsucht i-doit up das Netzwerk von der niedrigsten Adresse aufwärts und nimmt die erste Adresse, die

- weder Netzwerkadresse noch Broadcast-Adresse ist,
- von keinem anderen Eintrag belegt ist und
- in keinem DHCP-Bereich des Netzwerks liegt.

Nach dem Speichern meldet eine Benachrichtigung *Die nächste freie IPv4-Adresse … wurde diesem Objekt zugewiesen.* mit dem Button **Anzeigen**.
Hat das Netzwerk keine freie Adresse mehr, zeigt der Dialog *Keine freie IP-Adresse in diesem Netzwerk verfügbar*, und das Kontrollkästchen bleibt deaktiviert.

### Ohne Netzwerk: Netzwerk wird automatisch angelegt

Wenn Sie Adresse und Subnetzmaske eingeben, aber **Netzwerk** leer lassen, sucht i-doit up ein Netzwerk-Objekt, dessen Netzwerkdefinition die Adresse enthält:

- **Kein passendes Netzwerk:** Der Dialog zeigt *Kein geeignetes Netzwerk gefunden. Ein neues Objekt wird erstellt.*
    Beim Speichern legt i-doit up ein Netzwerk-Objekt an, das nach Netzwerkadresse und Präfix benannt ist (zum Beispiel `10.0.20.0/24`), samt Netzwerkdefinition, und ordnet ihm die Adresse zu.
    Die Benachrichtigung *Ein geeignetes Netzwerk … wurde erstellt* bietet den Button **Netzwerk anzeigen**.
- **Mehrere passende Netzwerke:** Der Dialog bittet Sie, eines aus der Liste zu wählen.

Dürfen Sie keine Netzwerk-Objekte anlegen, schlägt das Speichern mit dem Hinweis fehl, dass Sie ein vorhandenes Netzwerk wählen müssen.

## Netzwerkdefinition

Die Kategorie **Netzwerkdefinition** gehört zu Netzwerk-Objekten und beschreibt das Netzwerk selbst, nicht eine einzelne Adresse.
Die IP-Adressen eines Netzwerks lassen sich erst verwalten, wenn seine Netzwerkdefinition gespeichert ist, siehe [IP-Adressverwaltung](ipam.md#netzwerkdefinition-ist-voraussetzung).

| Attribut | Beschreibung |
|---|---|
| **Abschnitt** | Pflichtfeld. Der Abschnitt im IPAM-Baum, zu dem das Netzwerk gehört. Vorgabe ist **Alle Netzwerke**. Abschnitte legen Sie auf der Seite **Netzwerke** an, siehe [IP-Adressverwaltung](ipam.md#abschnitte). |
| **Version** | Pflichtfeld. **IPv4** oder **IPv6**. |
| **Netzwerkadresse** | Pflichtfeld. Die erste Adresse des Netzwerks. Passt sie nicht zur Subnetzmaske, zeigt i-doit up *Diese Netzwerkadresse ist für die angegebene Subnetzmaske ungültig.* und bietet **Vorgeschlagene Adresse verwenden** an. |
| **Subnetzmaske** | Pflichtfeld. Dieselben Schreibweisen wie bei IP networking. |
| **Standard-Router** | Optional. Die Adresse des Standard-Gateways. In der IP-Adresstabelle des Netzwerks ist sie mit einem Router-Symbol markiert. |
| **Supernetz** | Verborgen unter **1 weiteres Attribut**. Das Netzwerk-Objekt, das dieses Netzwerk enthält. i-doit up setzt es automatisch anhand der Adressbereiche der Netzwerke. |

## IP-Adressen (an Netzwerk-Objekten)

Netzwerk-Objekte haben die Kategorie **IP-Adressen**.
Sie ist keine Liste, die Sie von Hand füllen, sondern die Adresstabelle des Netzwerks: Sie zeigt jede Adresse des Netzwerks zusammen mit dem Objekt, dem sie zugeordnet ist.
Eine Adresse, die Sie an einem Gerät in **IP-Netzwerk** hinzufügen, erscheint hier automatisch, und eine Adresse, die Sie hier zuordnen, erscheint in der Kategorie **IP-Netzwerk** des Geräts.
Die Tabelle, ihre Filter und das Zuordnen und Aufheben von Zuordnungen beschreibt [IP-Adressverwaltung](ipam.md#die-tabelle-ip-addresses).

## Grenzen und Fallstricke

- **Version** lässt sich im Dialog nicht wählen.
    Für eine IPv6-Adresse verwenden Sie **IPv6 hinzufügen**.
- **Konfiguration** lässt sich nicht bearbeiten.
    Um Adressen als DHCP-verwaltet zu kennzeichnen, legen Sie im Netzwerk einen [DHCP-Bereich](dhcp-scopes.md) an.
- Eine Adresse kann je Netzwerk nur einmal verwendet werden: Ein zweiter Eintrag mit derselben Adresse wird mit *Diese IP-Adresse ist bereits vergeben.* abgelehnt.

## Weiterführende Informationen

- [IP-Adressverwaltung](ipam.md), die Seite Networks und die IP-Adresstabelle eines Netzwerks
- [DHCP-Bereiche](dhcp-scopes.md)
- [Objekte](objects.md)
- [Kategorien und Attribute](categories-and-attributes.md)
- [Klassen](classes.md)
