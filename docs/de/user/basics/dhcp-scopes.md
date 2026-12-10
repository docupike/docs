# DHCP-Bereiche

Die Kategorie **DHCP-Bereiche** erfasst die Adressbereiche eines Netzwerks, die per DHCP verwaltet werden: Bereiche, die ein DHCP-Server vergibt, reserviert oder nicht verwenden darf.
i-doit up nutzt die Bereiche an drei Stellen: in der Spalte **Konfiguration** der IP-Adresstabelle, bei der Wahl der nächsten freien Adresse und bei den Werten *In DHCP-Bereichen / Nicht in DHCP-Bereichen* der Auslastungsstatistik.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`Entity/Category/Network/DhcpConfiguration.php`, `DhcpStatusEnumType.php`, `Repository/IpNetworkingRepository.php`, Übersetzungen `network.dhcp-range.*`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die Musterdaten enthalten keinen DHCP-Bereich; ein Bild einer gefüllten Tabelle und der gruppierten Bereichszeilen in der IP-Adresstabelle setzt einen angelegten Bereich voraus und fehlt noch. -->

## Wo Sie die Kategorie finden

DHCP-Bereiche sind eine Kategorie der Klasse **Netzwerk**.
Sie erreichen sie auf zwei Wegen; beide zeigen dieselben Daten und bieten dieselben Aktionen:

- Auf der [Objektdetailseite](object-details.md): Kategorie **DHCP-Bereiche** unter **Alle Kategorien**.
- Auf der [Seite Netzwerke](ipam.md): Tab **DHCP-Bereiche** der Detailseite des Netzwerks (**Inventar > Netzwerke**, dann das Netzwerk wählen).

![Die Kategorie DHCP scopes des Netzwerks „Clients Arbeitsplätze (10.0.16.0/22)“: die Kategorien-Seitenleiste mit ausgewähltem Eintrag DHCP scopes, in der Mitte die leere Tabelle mit den Spalten Title, IP range und DHCP entry type, die Buttons New entry, Delete, Columns und Filters und der Hinweis „Define DHCP scopes – There are no DHCP scopes for this object defined yet. Let’s create one.“ mit dem Button New entry.](../../img/user/basics/dhcp-scopes.png)

## Rechte

Zum Anlegen, Ändern und Löschen von DHCP-Bereichen brauchen Sie die Schreibberechtigung für die Kategorie **DHCP-Bereiche** des Netzwerk-Objekts.
Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).

## Attribute

| Attribut | Beschreibung |
|---|---|
| **Titel** | Pflichtfeld. Name des Bereichs, zum Beispiel *Clients* oder *VoIP-Telefone*. |
| **IP-Bereich** | Pflichtfeld. Erste und letzte Adresse des Bereichs (**IP-Bereich von**, **IP-Bereich bis**). Beide müssen im Netzwerk liegen. |
| **DHCP-Eintragstyp** | Pflichtfeld. Die Rolle des Bereichs: **DHCP reserviert**, **DHCP-Bereich** oder **DHCP ausgeschlossen**. |

## DHCP-Bereich anlegen

Das Netzwerk braucht zuerst eine gespeicherte [Netzwerkdefinition](ip-networking.md#netzwerkdefinition).

1. Öffnen Sie das Netzwerk und gehen Sie zu **DHCP-Bereiche**.
2. Klicken Sie auf **Neuer Eintrag**.
3. Geben Sie einen **Titel** ein.
4. Klicken Sie auf den Button neben **IP-Bereich**.
    Der Dialog **IP-Bereich auswählen** öffnet sich (*IP-Bereich eingeben oder auswählen.*).
5. Geben Sie die Adressen in **IP-Bereich von** und **IP-Bereich bis** ein oder wählen Sie sie in der Adressliste:
    - **Liste** zeigt die Adressen des Netzwerks mit ihrer **Konfiguration** und den zugeordneten **Objekte**.
    - **Karte** zeigt das Netzwerk als Karte von Segmenten; mit **Vorheriges Segment** und **Nächstes Segment** bewegen Sie sich durch größere Netze.
    - **Auswahl zurücksetzen** entfernt den gewählten Bereich.

    Beide Ansichten umfassen das ganze Netz, numerisch sortiert, von der Netzwerkadresse bis zur Broadcast-Adresse.
    Diese beiden Adressen sind als solche markiert und können nicht Teil eines Bereichs sein.
6. Klicken Sie im Dialog **IP-Bereich auswählen** auf **Speichern**.
7. Wählen Sie den **DHCP-Eintragstyp**.
8. Klicken Sie auf **Speichern**.

![Der Dialog „New entry“ für einen DHCP-Bereich mit dem Feld Title, der geöffneten Liste „DHCP entry type“ mit den Einträgen DHCP reserved, DHCP scope und DHCP excluded und den Buttons Save und Cancel.](../../img/user/basics/dhcp-scopes-new-entry.png)

![Der Dialog „Select IP range“ mit den Tabs List und Map, den Feldern „IP range from“ und „IP range to“, dem Button „Clear selection“ und einer Liste der Adressen des Netzwerks mit den Spalten IP address, Configuration und Objects; die Adressen 10.0.16.10 und 10.0.16.11 sind PC-GF-001 und NB-MOBIL-001 statisch zugeordnet. Unter der Liste „Nothing is selected“, unten Save und Cancel.](../../img/user/basics/dhcp-scopes-range.png)

### Prüfungen

i-doit up prüft den Bereich beim Speichern und markiert das Feld:

| Meldung | Ursache |
|---|---|
| *Startadresse sollte vor der Endadresse liegen* | **IP-Bereich von** ist größer als **IP-Bereich bis**. |
| *IP-Adresse liegt nicht im Netzwerk …* | Eine Adresse liegt außerhalb des Netzwerks. |
| *Netzwerkadresse kann nicht ausgewählt werden.* / *Broadcast-Adresse kann nicht ausgewählt werden.* | Der Bereich beginnt oder endet auf der Netzwerk- oder Broadcast-Adresse. |
| *Es gibt Kollisionen des DHCP-Bereichs mit anderen DHCP-Bereichen dieses Netzwerks* | Der Bereich überschneidet sich mit einem anderen Bereich desselben Netzwerks. |

Schlägt das Speichern fehl, zeigt der Dialog *Eintrag konnte nicht gespeichert werden. Bitte überprüfen Sie die hervorgehobenen Felder.*

## Bereich bearbeiten oder löschen

- **Bearbeiten:** Öffnen Sie den Eintrag aus der Tabelle und ändern Sie seine Attribute.
- **Löschen:** Markieren Sie die Zeilen über ihre Kontrollkästchen, klicken Sie auf **Löschen** und bestätigen Sie.

## Auswirkungen auf das Netzwerk

- **IP-Adresstabelle:** Adressen innerhalb eines Bereichs zeigen in der Spalte **Konfiguration** den DHCP-Eintragstyp des Bereichs, siehe [IP-Adressverwaltung](ipam.md#die-tabelle-ip-addresses).
- **IP-Netzwerk:** Das nur lesbare Attribut **Konfiguration** einer Adresse an einem Gerät zeigt denselben DHCP-Eintragstyp, siehe [IP-Vernetzung](ip-networking.md#attribute).
- **Nächste freie Adresse:** **Nächste freie IP-Adresse auswählen** überspringt jede Adresse, die in einem DHCP-Bereich des Netzwerks liegt.
- **Auslastungsstatistik:** Die Bereiche **Nutzungsdetails** und **Details zur IP-Adressnutzung** teilen die Adressen in **Gesamt**, **In DHCP-Bereichen** und **Nicht in DHCP-Bereichen** auf.

## Weiterführende Informationen

- [IP-Adressverwaltung](ipam.md)
- [IP-Vernetzung](ip-networking.md)
- [Objektdetailseite](object-details.md)
- [Kategorien und Attribute](categories-and-attributes.md)
