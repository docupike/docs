# Beziehungen

<!-- REVIEW (`cpm358`, 2026-12-09): draft from code v4.0.0-rc.5; QA FAILED (ID2-6284..6286), so this page is pending QA and may change. The Relations code of rc.4 and rc.5 is identical (fixes landed between rc.3 and rc.4). Screenshots von der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Fact sheet with sources: `fakten-up/relations.md`. -->

Ab i-doit up 4.0 lassen sich Objekte über **Beziehungen** miteinander verbinden.
Eine Beziehung verknüpft zwei Objekte und hat einen **Beziehungstyp**, zum Beispiel _Location_ oder _Software assignment_.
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

Wird ein Objekt gelöscht, werden alle seine Beziehungen entfernt, System- und manuelle Beziehungen gleichermaßen.

<!-- REVIEW: archiving an object keeps its relations according to the QA notes of ID2-6285; not verified on an instance. -->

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

<!-- REVIEW: German attribute and category labels taken from `BasicCategoriesBundle/Resources/translations/messages.de.json` (keys resolved on the rc.4 test instance); not seen in the German UI. English type titles in the German UI follow from the code (no language key since commit `35c4aed5bf`), not seen on screen. The phase-1 note mentioned 14 types; code and the test instance have 12. -->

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
6. Klicken Sie auf **Speichern**.

Die neue Beziehung erscheint mit der Herkunft **Manuell**, an diesem Objekt und am Zielobjekt.

<!-- REVIEW: the "Ziel" field is an object browser (`RelationTargetBrowser`, `cmdb.general.id`); exact interaction not checked in a browser. -->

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
| **Beziehungen lesen** | Vorhanden, wird in dieser Version aber nirgends geprüft. |

Beide Rechte gehören auf der Rechte-Seite zur Gruppe **Beziehungen**.
Die Administrator-Rolle hat sie von Anfang an.
Siehe [Rechte und Berechtigungen](../../admin/rights-and-permissions.md).

<!-- REVIEW: in v4.0.0-rc.5 creating and deleting manual relations (UI and `POST`/`DELETE /api/v2/relation`) checks no right and no object permission, and the Relations page is shown to every user. "Read relations" (`docu/relation/read`) is not evaluated. ID2-6286 asked for a decision on this and is closed; confirm with development before publishing. -->

## Beziehungstypen und -regeln einrichten

Administratoren verwalten Beziehungstypen und -regeln unter **Einstellungen > CMDB-Konfiguration > Beziehungen**.
Die Seite erfordert das Recht **Beziehungen verwalten**.

![Die Seite Settings > CMDB Configuration > Relations mit den Abschnitten „Relation types“ (Spalten Title und Direction, Button „New type“) und „Relation rules“ (Spalten Attribute, Type und Reversed, Button „New rule“), jeweils mit den 12 vordefinierten Einträgen.](../../img/user/basics/relations-settings.png)

<!-- REVIEW: Menüpfad und Seite auf der Doku-Instanz geprüft (4.0.0-rc.4, gleicher Relations-Code wie rc.5, 10.12.2026), nur in der englischen Oberfläche. -->

### Beziehungstypen

Die Tabelle **Beziehungstypen** listet alle Typen mit **Titel** und **Richtung**.

Um einen Typ anzulegen, klicken Sie auf **Neuer Typ**, geben einen **Titel** ein, wählen eine **Richtung** und speichern.
Um einen Typ zu ändern, klicken Sie auf seinen Bearbeiten-Knopf.

Die **Richtung** eines Typs kann einen der folgenden Werte haben:

| Richtung | Wirkung |
|---|---|
| **Normal** | Vorgabe. Beziehungen zeigen **Hängt ab von** oder **Wird benötigt von**. |
| **Umgekehrt** | Wird mit dem Typ gespeichert. |
| **Bidirektional** | Wird mit dem Typ gespeichert. |
| **Verknüpft mit** | Beziehungen dieses Typs haben keine Richtung. Sie zeigen **Verknüpft mit**, und beim Anlegen einer Beziehung wird das Feld **Richtung** nicht angeboten. |

<!-- REVIEW: in v4.0.0-rc.5 only "Related to" (value 3) changes the behavior (`relationFlow.ts`, `CreateRelationModal.tsx`); "Reverse" and "Bidirectional" are stored but not evaluated anywhere. Clarify with development what they are meant to do. -->

Ein Beziehungstyp, den noch eine Beziehungsregel oder eine Beziehung verwendet, lässt sich nicht löschen.
Der Dialog **Beziehungstyp kann nicht gelöscht werden** zeigt dann, wie viele Regeln und manuelle Beziehungen den Typ verwenden und in welchen Mandanten es Objekte mit Beziehungen dieses Typs gibt.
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
Das Ändern von Beziehungstypen und -regeln erfordert das Recht **Beziehungen verwalten**.
Systembeziehungen lassen sich auch über die API nicht ändern oder löschen.

## Weiterführende Informationen

- [Objektdetails](object-details.md)
- [Objekt-Werkzeuge](object-tools.md)
- [Kategorien und Attribute](categories-and-attributes.md)
- [Rechte und Berechtigungen](../../admin/rights-and-permissions.md)
- [API](../../dev/api.md)
