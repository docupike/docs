# Beziehungen

Ab i-doit up 4.0 lassen sich Objekte über **Beziehungen** miteinander verbinden.
Eine Beziehung verknüpft zwei Objekte und hat einen **Beziehungstyp**, zum Beispiel _Location_ oder _Software assignment_.
Ein Objekt ist die **Quelle** der Beziehung, das andere das **Ziel**.

Diese Seite erklärt die zwei Arten von Beziehungen, wie Sie Beziehungen an einem Objekt ansehen, anlegen und löschen und wie Administratoren Beziehungstypen und -regeln einrichten.

## System- und manuelle Beziehungen

Jede Beziehung hat eine **Herkunft**:

- **System**-Beziehungen legt i-doit up anhand einer **Beziehungsregel** an.
    Eine Regel beobachtet ein Attribut, das auf ein anderes Objekt verweist, zum Beispiel den übergeordneten Standort in der Kategorie **Standort**.
    Sobald Sie dort ein Objekt zuweisen, legt i-doit up die Beziehung an.
    Entfernen Sie die Zuweisung, wird auch die Beziehung entfernt.
- **Manuelle** Beziehungen legt ein Benutzer am Objekt an.

Eine Systembeziehung können Sie nicht direkt ändern oder löschen.
Um sie zu entfernen, ändern Sie die Daten, aus denen sie stammt, zum Beispiel die Zuweisung in der Kategorie.

Wird ein Objekt archiviert, bleiben seine Beziehungen erhalten.
Wird ein Objekt gelöscht, werden alle seine Beziehungen entfernt, System- und manuelle Beziehungen gleichermaßen.

## Vordefinierte Beziehungstypen

i-doit up bringt die folgenden Beziehungstypen mit.
Zu jedem gehört eine Beziehungsregel, die Systembeziehungen aus dem genannten Attribut anlegt.

| Beziehungstyp | Umgekehrter Titel | Attribut der Regel |
|---|---|---|
| Software assignment | Installed on | Software (Installierte Software) |
| Operating system assignment | Operating system of | Betriebssystem (Installiertes Betriebssystem) |
| Location | Location of | Standort (Standort) |
| Contact assignment | Contact for | Name (Kontakte) |
| Contract assignment | Contract for | Name (Verträge) |
| Person group membership | Group member | Name (Personengruppen) |
| IP network assignment | Network member | Netzwerk (IP-Netzwerk) |
| Employer | Employee | Firma (Mitarbeiter) |
| Supernet | Subnet | Supernetz (Netzwerkdefinition) |
| Purchased from | Supplier of | Gekauft bei (Buchhaltung) |
| Invoice approval | Invoice approver for | Genehmigt von (Rechnungen) |
| Warranty contact | Warranty contact for | Herstellerkontakt (Garantie) |

Die Attribute werden wie in der Tabelle **Beziehungsregeln** als _Attribut (Kategorie)_ angezeigt.
Alle vordefinierten Typen haben die Richtung **Gerichtet** und einen umgekehrten Titel, zum Beispiel **Installed on** für **Software assignment**.
In keiner Regel ist das referenzierte Objekt die Quelle.

Die Titel der Beziehungstypen werden so gespeichert, wie sie angelegt wurden, und nicht übersetzt.
Auch in der deutschen Oberfläche erscheinen die vordefinierten Typen deshalb mit englischem Titel.

## Beziehungen eines Objekts ansehen

1. Öffnen Sie das Objekt.
2. Klappen Sie in der Seitenleiste der [Objektdetailseite](object-details.md) **Werkzeuge** auf und wählen Sie **Beziehungen**.

Die Tabelle listet alle Beziehungen, in denen das Objekt Quelle oder Ziel ist:

![Die Seite Beziehungen des Servers srv-app-02. Über der Tabelle der Button "Neue Beziehung" und die Filter Typ, Ziel, Richtung und Herkunft. Die Tabelle listet drei manuelle Beziehungen, jede mit einem Löschen-Knopf: "Depends on" zu srv-app-03 mit der Richtung Ausgehend, "Required by" zu srv-app-04 mit der Richtung Eingehend und "Connected to" zu sw-access-02 mit der Richtung Ungerichtet.](../../img/user/basics/relations-object.png)

| Spalte | Inhalt |
|---|---|
| **Typ** | Der Beziehungstyp. Bei eingehenden Beziehungen der umgekehrte Titel des Typs, falls er einen hat. |
| **Ziel** | Das Objekt auf der anderen Seite der Beziehung. Mit dem Knopf daneben öffnen Sie das Objekt in einem neuen Browser-Tab. |
| **Richtung** | Wie die Beziehung aus Sicht des geöffneten Objekts aussieht (siehe unten). |
| **Herkunft** | **System** oder **Manuell**. |
| **Attribut** | Bei Systembeziehungen: Attribut und Kategorie, aus denen die Beziehung stammt. Mit dem Knopf daneben öffnen Sie den Kategorieeintrag in einem neuen Browser-Tab. |

Die Spalte **Richtung** zeigt einen der folgenden Werte:

- **Ausgehend**: Das geöffnete Objekt ist die Quelle der Beziehung.
- **Eingehend**: Das geöffnete Objekt ist das Ziel der Beziehung.
- **Ungerichtet**: Der Beziehungstyp hat die Richtung **Ungerichtet**, die Beziehung hat also keine Richtung.

Mit den Filtern **Typ**, **Ziel**, **Richtung** und **Herkunft** über der Tabelle schränken Sie die Liste ein.
Jeder Filter nimmt mehrere Werte an.
Mit **Löschen** neben den Filtern entfernen Sie alle Filter.

Hat das Objekt keine Beziehungen, zeigt die Seite _Keine Beziehungen für dieses Objekt._
Passt keine Beziehung zu den Filtern, zeigt sie _Keine Beziehungen entsprechen den gewählten Filtern._

Dürfen Sie das Zielobjekt nicht lesen, zeigt die Spalte **Ziel** statt des Titels ein Verbotssymbol und **Keine Berechtigung**.
Ein Knopf zum Öffnen des Objekts fehlt dann.
Typ, Richtung und Herkunft der Beziehung bleiben sichtbar.

## Beziehung anlegen

1. Öffnen Sie wie oben beschrieben die Seite **Beziehungen** des Objekts.
2. Klicken Sie auf **Neue Beziehung**.

    ![Der Dialog "Neue Beziehung" mit den Pflichtfeldern Typ (gesetzt auf "Depends on"), Richtung (vorbelegt mit "Depends on" und einem Pfeil nach rechts) und Ziel mit dem Knopf für den Objektbrowser daneben sowie den Buttons Speichern und Abbrechen.](../../img/user/basics/relations-new.png)

3. Wählen Sie den **Typ**.
4. Wählen Sie die **Richtung**:
    - Die Option mit dem Titel des Typs (Pfeil nach rechts) macht das aktuelle Objekt zur Quelle.
    - Die Option mit dem umgekehrten Titel des Typs (Pfeil nach links) macht das aktuelle Objekt zum Ziel.

    Bevor Sie einen Typ wählen, zeigt das Feld **Ausgehend**.
    Hat der Beziehungstyp die Richtung **Ungerichtet**, wird das Feld **Richtung** nicht angezeigt.
5. Wählen Sie unter **Ziel** das andere Objekt.
    Tippen Sie einen Teil des Namens ein und wählen Sie das Objekt aus den Vorschlägen, oder öffnen Sie mit dem Knopf neben dem Feld den **Objektbrowser**.
    Markieren Sie dort das Objekt und klicken Sie auf **Weiter**.
6. Klicken Sie auf **Speichern**.
    Der Knopf ist verfügbar, sobald **Typ** und **Ziel** ausgefüllt sind.

Die neue Beziehung erscheint mit der Herkunft **Manuell**, an diesem Objekt und am Zielobjekt.

Manuelle Beziehungen lassen sich auf der Seite **Beziehungen** nicht bearbeiten.
Um eine zu ändern, löschen Sie sie und legen sie neu an.

## Beziehung löschen

1. Öffnen Sie die Seite **Beziehungen** des Objekts.
2. Klicken Sie in der Zeile der Beziehung auf den Löschen-Knopf.
3. Bestätigen Sie **Beziehung löschen?** mit **Ja, löschen**.

Nur manuelle Beziehungen lassen sich löschen.
Bei Systembeziehungen ist der Löschen-Knopf deaktiviert und zeigt den Hinweis **Vom System verwaltet**.

## Rechte

| Recht | Was es erlaubt |
|---|---|
| **Beziehungen verwalten** | **Einstellungen > CMDB-Konfiguration > Beziehungen** öffnen und Beziehungstypen und Beziehungsregeln anlegen, ändern und löschen, auch über die API. |

Das Recht gehört auf der Rechte-Seite zur Gruppe **Beziehungen**.
Die Administrator-Rolle hat es von Anfang an.
Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).

Benutzer ohne **Beziehungen verwalten** sehen die Seite **Beziehungen** eines Objekts weiterhin.
Der Button **Neue Beziehung** und die Löschen-Knöpfe werden ihnen nicht angezeigt.

Der Zugriff auf die Beziehungseinträge von Objekten wird über Berechtigungen gesteuert.
Wählen Sie dazu im Dialog **Neue Berechtigung erstellen** im Feld **Kategorie** die Kategorie **Beziehungen**.
Siehe [Berechtigungen](../../admin/permissions.md).

## Objekte nach Beziehungen filtern

Im [Finder](../finder/finder.md) filtern Sie Objekte nach ihren Beziehungen.
Wählen Sie im Dialog **Filter setzen** die Kategorie **Beziehungen** und eines der Attribute **Richtung**, **Herkunft**, **Ziel** oder **Typ**.

## Beziehungstypen und -regeln einrichten

Administratoren verwalten Beziehungstypen und -regeln unter **Einstellungen > CMDB-Konfiguration > Beziehungen**.
Die Seite erfordert das Recht **Beziehungen verwalten**.

![Die Seite Einstellungen > CMDB-Konfiguration > Beziehungen mit den Abschnitten "Beziehungstypen" (Spalten Titel und Richtung, Button "Neuer Typ") und "Beziehungsregeln" (Spalten Attribut, Typ und Referenziertes Objekt ist Quelle, Button "Neue Regel"). Die Typentabelle listet die 12 vordefinierten Typen mit der Richtung Gerichtet sowie die eigenen Typen "Depends on" (Gerichtet) und "Connected to" (Ungerichtet); die Regeltabelle listet die 12 vordefinierten Regeln mit dem Wert Nein.](../../img/user/basics/relations-settings.png)

Jede Zeile hat einen Bearbeiten- und einen Löschen-Knopf.
Das Löschen bestätigen Sie mit **Ja, löschen**.

### Beziehungstypen

Die Tabelle **Beziehungstypen** listet alle Typen mit **Titel** und **Richtung**.

Um einen Typ anzulegen, klicken Sie auf **Neuer Typ**, geben einen **Titel** und optional einen **Umgekehrten Titel** ein, wählen eine **Richtung** und speichern.
Um einen Typ zu ändern, klicken Sie auf seinen Bearbeiten-Knopf.

Der **Umgekehrte Titel** benennt die Beziehung aus Sicht des Zielobjekts, zum Beispiel **Installed on** für **Software assignment**.
Eingehende Beziehungen zeigen den umgekehrten Titel.
Die Tabelle **Beziehungstypen** zeigt den umgekehrten Titel nicht, nur der Dialog des Typs.

Die **Richtung** eines Typs kann **Gerichtet** oder **Ungerichtet** sein:

| Richtung | Wirkung |
|---|---|
| **Gerichtet** | Vorgabe. Beziehungen zeigen **Ausgehend** oder **Eingehend**. |
| **Ungerichtet** | Beziehungen dieses Typs haben keine Richtung. Sie zeigen **Ungerichtet**, und beim Anlegen einer Beziehung wird das Feld **Richtung** nicht angeboten. |

Ein Beziehungstyp, den noch eine Beziehungsregel oder eine Beziehung verwendet, lässt sich nicht löschen.
Der Dialog **Beziehungstyp kann nicht gelöscht werden** zeigt dann, wie viele Regeln und manuelle Beziehungen den Typ verwenden und in welchen Mandanten es Objekte mit Beziehungen dieses Typs gibt.
Mit dem Knopf in der Zeile eines Mandanten öffnen Sie diese Objekte im Finder, gefiltert nach dem Kriterium _Beziehungstyp: &lt;Titel&gt;_.

![Der Dialog „Can't delete relation type“ für einen vordefinierten Typ. Er lautet „This relation type is still used by 1 relation rule.“ und „To delete it, assign a different relation type there or delete those entries.“ Darunter eine Tabelle mit den Spalten Action, Tenant und Number of objects mit dem Mandanten Default und 3 Objekten sowie der Button Close.](../../img/user/basics/relations-type-in-use.png)

Weisen Sie diesen Regeln einen anderen Typ zu oder löschen Sie sie und die manuellen Beziehungen, und löschen Sie dann den Typ.
Systembeziehungen verschwinden zusammen mit ihrer Regel.

### Beziehungsregeln

Die Tabelle **Beziehungsregeln** listet alle Regeln mit **Attribut**, **Typ** und **Referenziertes Objekt ist Quelle**.

Um eine Regel anzulegen, klicken Sie auf **Neue Regel** und füllen die folgenden Felder aus:

- **Attribut**: das Attribut, das auf ein anderes Objekt verweist.
    Nur Attribute, die auf Objekte zeigen, stehen zur Auswahl.
- **Typ**: der Beziehungstyp der Beziehungen, die die Regel anlegt.
- **Referenziertes Objekt ist Quelle**: **Nein** macht das Objekt mit dem Attribut zur Quelle der Beziehung.
    **Ja** macht das referenzierte Objekt zur Quelle.

Wenn Sie eine neue Regel speichern, wendet i-doit up sie auch auf die vorhandenen Daten an.
Ändern Sie den Typ einer Regel, erhalten alle Beziehungen, die die Regel angelegt hat, den neuen Typ.
Löschen Sie eine Regel, werden alle Beziehungen entfernt, die sie angelegt hat.

**Attribut** und **Referenziertes Objekt ist Quelle** lassen sich nach dem Anlegen der Regel nicht mehr ändern.
Um sie zu ändern, löschen Sie die Regel und legen eine neue an.

## API

Beziehungen, Beziehungstypen und Beziehungsregeln stehen in der REST-API unter `/api/v2/relation`, `/api/v2/relation-type` und `/api/v2/relation-rule` zur Verfügung.
Zusätzlich liefert `GET /api/v2/relation/by-object/{object}` die Beziehungen eines Objekts, und `GET /api/v2/relation/deep/{object}` folgt Beziehungen über mehrere Objekte hinweg (Standardtiefe 5).

Über die API kann eine Beziehung zusätzlich eigene Attribute tragen, und `PUT /api/v2/relation/{id}` ändert Typ und Attribute einer manuellen Beziehung.
`GET /api/v2/relation/by-object/{object}` akzeptiert `offset` und `limit` (Standard und Maximum 10000) und liefert die Gesamtzahl der Beziehungen des Objekts.
Die Objektsuche akzeptiert die Filterfelder `relation.object.type` (ID des Beziehungstyps), `relation.object.target` (Objekt-ID), `relation.object.direction` (`outbound`, `inbound` oder `related`) und `relation.object.origin` (`system` oder `manual`).

Die Liste aller Beziehungen über `GET /api/v2/relation` sowie das Ändern von Beziehungstypen und -regeln erfordern das Recht **Beziehungen verwalten**.
Systembeziehungen lassen sich auch über die API nicht ändern oder löschen.
Ein unbekannter Beziehungstyp wird abgelehnt.

## Weiterführende Informationen

- [Objektdetails](object-details.md)
- [Objekt-Werkzeuge](object-tools.md)
- [Kategorien und Attribute](categories-and-attributes.md)
- [Rechte und Berechtigungen](../../admin/rights-and-permissions.md)
- [API](../../dev/api.md)
