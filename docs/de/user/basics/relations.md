# Beziehungen

<!-- REVIEW (`cpm358`, 2026-12-10): geschrieben aus dem Code von `v4.0.0-rc.5` (`RelationBundle`, `js/src/modules/Relations`, `l10n/static/messages.*.json`) und der Kern-Doku `docs/framework/relations.md` sowie ADR-0012 im selben Tag; geprüft auf der Doku-Instanz (4.0.0-rc.4, gleicher Relations-Code wie rc.5, 10.12.2026). Faktenblatt mit Quellen: `fakten-up/relations.md`. -->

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

| Beziehungstyp | Attribut der Regel |
|---|---|
| Software assignment | Software (Installierte Software) |
| Operating system assignment | Betriebssystem (Installiertes Betriebssystem) |
| Location | Standort (Standort) |
| Contact assignment | Name (Kontakte) |
| Contract assignment | Name (Verträge) |
| Person group membership | Name (Personengruppen) |
| IP network assignment | Netzwerk (IP-Netzwerk) |
| Employer | Firma (Mitarbeiter) |
| Supernet | Supernetz (Netzwerkdefinition) |
| Purchased from | Gekauft bei (Buchhaltung) |
| Invoice approval | Genehmigt von (Rechnungen) |
| Warranty contact | Herstellerkontakt (Garantie) |

Die Attribute werden wie in der Tabelle **Beziehungsregeln** als _Attribut (Kategorie)_ angezeigt.
Alle vordefinierten Typen haben die Richtung **Normal**, keine der Regeln ist umgekehrt.

Die Titel der Beziehungstypen werden so gespeichert, wie sie angelegt wurden, und nicht übersetzt.
Auch in der deutschen Oberfläche erscheinen die vordefinierten Typen deshalb mit englischem Titel.

<!-- REVIEW (`cpm358`, 2026-12-10): deutsche Attribut- und Kategoriebezeichnungen aus `BasicCategoriesBundle/Resources/translations/messages.de.json`; in der deutschen Oberfläche nicht gesehen (die Sprache des Admin-Kontos auf der Doku-Instanz bleibt Englisch, weil nur lesend gearbeitet wird). Englische Typ-Titel in der deutschen Oberfläche auf der Instanz bestätigt (10.12.2026). -->

## Beziehungen eines Objekts ansehen

1. Öffnen Sie das Objekt.
2. Klappen Sie in der Seitenleiste der [Objektdetailseite](object-details.md) **Werkzeuge** auf und wählen Sie **Beziehungen**.

Die Tabelle listet alle Beziehungen, in denen das Objekt Quelle oder Ziel ist:

![Die Seite Relations eines Servers, geöffnet über Tools > Relations in der Seitenleiste. Über der Tabelle die Filter Type, Target, Direction und Origin und der Button „New relation“. Die Tabelle listet drei Systembeziehungen der Typen Location, Operating system assignment und Contact assignment, jeweils mit der Richtung „Depends on“, der Herkunft System und dem Attribut, aus dem sie entstanden ist; die Löschen-Buttons sind gesperrt.](../../img/user/basics/relations-object.png)

| Spalte | Inhalt |
|---|---|
| **Typ** | Der Beziehungstyp. |
| **Ziel** | Das Objekt auf der anderen Seite der Beziehung. Mit dem Knopf daneben öffnen Sie das Objekt in einem neuen Browser-Tab. |
| **Richtung** | Wie die Beziehung aus Sicht des geöffneten Objekts aussieht (siehe unten). |
| **Herkunft** | **System** oder **Manuell**. |
| **Attribut** | Bei Systembeziehungen: Attribut und Kategorie, aus denen die Beziehung stammt. Mit dem Knopf daneben öffnen Sie den Kategorieeintrag in einem neuen Browser-Tab. |

Die Spalte **Richtung** zeigt einen der folgenden Werte:

- **Hängt ab von**: Das geöffnete Objekt ist die Quelle der Beziehung.
- **Wird benötigt von**: Das geöffnete Objekt ist das Ziel der Beziehung.
- **Verknüpft mit**: Der Beziehungstyp hat die Richtung **Verknüpft mit**, die Beziehung hat also keine Richtung.

Mit den Filtern **Typ**, **Ziel**, **Richtung** und **Herkunft** über der Tabelle schränken Sie die Liste ein.
Jeder Filter nimmt mehrere Werte an.
Mit **Löschen** neben den Filtern entfernen Sie alle Filter.

Hat das Objekt keine Beziehungen, zeigt die Seite _Keine Beziehungen für dieses Objekt._
Passt keine Beziehung zu den Filtern, zeigt sie _Keine Beziehungen entsprechen den gewählten Filtern._

## Beziehung anlegen

1. Öffnen Sie wie oben beschrieben die Seite **Beziehungen** des Objekts.
2. Klicken Sie auf **Neue Beziehung**.

    ![Der Dialog „New relation“ mit den Pflichtfeldern Type, Direction (vorbelegt mit „Depends on“) und Target sowie den Buttons Save und Cancel.](../../img/user/basics/relations-new.png)

3. Wählen Sie den **Typ**.
4. Wählen Sie die **Richtung**:
    - **Hängt ab von** macht das aktuelle Objekt zur Quelle.
    - **Wird benötigt von** macht das aktuelle Objekt zum Ziel.

    Hat der Beziehungstyp die Richtung **Verknüpft mit**, wird das Feld **Richtung** nicht angezeigt.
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
| **Beziehungen lesen** | Die Seite **Beziehungen** eines Objekts ansehen und Beziehungen lesen, auch über die API. |
| **Beziehungen verwalten** | **Einstellungen > CMDB-Konfiguration > Beziehungen** öffnen und Beziehungstypen und Beziehungsregeln anlegen, ändern und löschen, auch über die API. |

Beide Rechte gehören auf der Rechte-Seite zur Gruppe **Beziehungen**.
Die Administrator-Rolle hat sie von Anfang an.
Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: welches Recht bzw. welche Objekt-Berechtigung das Anlegen und Löschen manueller Beziehungen erfordert und ob Beziehungen zu Objekten angezeigt werden, die der Benutzer nicht lesen darf. ID2-6286 bat um diese Entscheidung („Please decide which right should gate this“). „Beziehungen lesen“ für das Ansehen folgt aus der Rechtedefinition (`RelationBundle/config/default/rights.yaml`). -->

## Beziehungstypen und -regeln einrichten

Administratoren verwalten Beziehungstypen und -regeln unter **Einstellungen > CMDB-Konfiguration > Beziehungen**.
Die Seite erfordert das Recht **Beziehungen verwalten**.

![Die Seite Settings > CMDB Configuration > Relations mit den Abschnitten „Relation types“ (Spalten Title und Direction, Button „New type“) und „Relation rules“ (Spalten Attribute, Type und Reversed, Button „New rule“), jeweils mit den 12 vordefinierten Einträgen.](../../img/user/basics/relations-settings.png)

Jede Zeile hat einen Bearbeiten- und einen Löschen-Knopf.
Das Löschen bestätigen Sie mit **Ja, löschen**.

### Beziehungstypen

Die Tabelle **Beziehungstypen** listet alle Typen mit **Titel** und **Richtung**.

Um einen Typ anzulegen, klicken Sie auf **Neuer Typ**, geben einen **Titel** ein, wählen eine **Richtung** und speichern.
Um einen Typ zu ändern, klicken Sie auf seinen Bearbeiten-Knopf.

Die **Richtung** eines Typs kann **Normal**, **Umgekehrt**, **Bidirektional** oder **Verknüpft mit** sein:

| Richtung | Wirkung |
|---|---|
| **Normal** | Vorgabe. Beziehungen zeigen **Hängt ab von** oder **Wird benötigt von**. |
| **Verknüpft mit** | Beziehungen dieses Typs haben keine Richtung. Sie zeigen **Verknüpft mit**, und beim Anlegen einer Beziehung wird das Feld **Richtung** nicht angeboten. |

<!-- REVIEW (`cpm358`, 2026-12-10): Sollverhalten offen: was die Richtungen „Umgekehrt“ und „Bidirektional“ für Beziehungen des Typs bewirken (`RelationDirectionType.php`; ADR-0012 nennt die Richtung nur „default metadata“ eines Typs). In die Tabelle aufnehmen, sobald die Entwicklung sie beschrieben hat. -->

Ein Beziehungstyp, den noch eine Beziehungsregel oder eine Beziehung verwendet, lässt sich nicht löschen.
Der Dialog **Beziehungstyp kann nicht gelöscht werden** zeigt dann, wie viele Regeln und manuelle Beziehungen den Typ verwenden und in welchen Mandanten es Objekte mit Beziehungen dieses Typs gibt.
Mit dem Knopf in der Zeile eines Mandanten öffnen Sie diese Objekte im Finder, gefiltert nach dem Kriterium _Beziehungstyp: &lt;Titel&gt;_.

![Der Dialog „Can't delete relation type“ für einen vordefinierten Typ. Er lautet „This relation type is still used by 1 relation rule.“ und „To delete it, assign a different relation type there or delete those entries.“ Darunter eine Tabelle mit den Spalten Action, Tenant und Number of objects mit dem Mandanten Default und 3 Objekten sowie der Button Close.](../../img/user/basics/relations-type-in-use.png)

Weisen Sie diesen Regeln einen anderen Typ zu oder löschen Sie sie und die manuellen Beziehungen, und löschen Sie dann den Typ.
Systembeziehungen verschwinden zusammen mit ihrer Regel.

### Beziehungsregeln

Die Tabelle **Beziehungsregeln** listet alle Regeln mit **Attribut**, **Typ** und **Umgekehrt**.

Um eine Regel anzulegen, klicken Sie auf **Neue Regel** und füllen die folgenden Felder aus:

- **Attribut**: das Attribut, das auf ein anderes Objekt verweist.
    Nur Attribute, die auf Objekte zeigen, stehen zur Auswahl.
- **Typ**: der Beziehungstyp der Beziehungen, die die Regel anlegt.
- **Umgekehrt**: **Nein** macht das Objekt mit dem Attribut zur Quelle der Beziehung.
    **Ja** macht es zum Ziel.

Wenn Sie eine neue Regel speichern, wendet i-doit up sie auch auf die vorhandenen Daten an.
Ändern Sie den Typ einer Regel, erhalten alle Beziehungen, die die Regel angelegt hat, den neuen Typ.
Löschen Sie eine Regel, werden alle Beziehungen entfernt, die sie angelegt hat.

**Attribut** und **Umgekehrt** lassen sich nach dem Anlegen der Regel nicht mehr ändern.
Um sie zu ändern, löschen Sie die Regel und legen eine neue an.

## API

Beziehungen, Beziehungstypen und Beziehungsregeln stehen in der REST-API unter `/api/v2/relation`, `/api/v2/relation-type` und `/api/v2/relation-rule` zur Verfügung.
Zusätzlich liefert `GET /api/v2/relation/by-object/{object}` die Beziehungen eines Objekts, und `GET /api/v2/relation/deep/{object}` folgt Beziehungen über mehrere Objekte hinweg (Standardtiefe 5).

Über die API kann eine Beziehung zusätzlich eigene Attribute tragen, und `PUT /api/v2/relation/{id}` ändert Typ und Attribute einer manuellen Beziehung.
Die Objektsuche akzeptiert das Filterfeld `relation.object.type` mit der ID eines Beziehungstyps.

Das Ändern von Beziehungstypen und -regeln erfordert das Recht **Beziehungen verwalten**.
Systembeziehungen lassen sich auch über die API nicht ändern oder löschen.
Ein unbekannter Beziehungstyp wird abgelehnt.

## Weiterführende Informationen

- [Objektdetails](object-details.md)
- [Objekt-Werkzeuge](object-tools.md)
- [Kategorien und Attribute](categories-and-attributes.md)
- [Rechte und Berechtigungen](../../admin/rights-and-permissions.md)
- [API](../../dev/api.md)
