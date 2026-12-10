# Klassen und Kollektionen verwalten

<!-- REVIEW (`cpm358`, 2026-12-10): neu geschrieben aus dem Code von `4.0.0-rc.5` (`js/src/modules/CmdbConfiguration`, `routes/settings/cmdb.yaml`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Gegenüber der vorigen Fassung korrigiert: Die Klassenliste hat die Gruppen „In collection“ und „Without collection“ (nicht drei Gruppen), die Listeneinträge zeigen keine Kollektions-Tags, die Texte der Löschdialoge, und das Symbol einer Klasse lässt sich nur bei benutzerdefinierten Klassen ändern. Dialoge wurden geöffnet und mit Cancel oder Close geschlossen; nichts wurde gespeichert oder gelöscht, daher stammen die Erfolgsmeldungen aus den Übersetzungsschlüsseln. -->

Der Abschnitt **CMDB-Konfiguration** der Einstellungen legt die Struktur Ihrer CMDB fest: **Kollektionen** gruppieren Klassen, **Klassen** sind die Objekttypen, und **Kategorien** enthalten die Attribute.
Diese Seite beschreibt die drei Listenseiten und die alltäglichen Aufgaben darauf: Kollektionen anlegen und umbenennen, Klassen Kollektionen zuordnen, Kollektionen, Klassen und benutzerdefinierte Kategorien löschen.
Wie Sie Klassen und Kategorien anlegen, steht unter [Benutzerdefinierte Klassen erstellen](custom-classes.md) und [Benutzerdefinierte Kategorien erstellen](custom-categories.md).
Die Konzepte erklären [Klassen](../user/basics/classes.md) und [Kollektionen](../user/basics/collections.md).

## Rechte

Jede Listenseite benötigt ein eigenes Recht in den Rechten **CMDB**, siehe [Rechte und Berechtigungen](rights-and-permissions.md):

| Seite | Recht |
|---|---|
| **Kollektionen** | **Kollektionen verwalten** (_Manage Collections_) |
| **Klassen** | **Klassen verwalten** (_Manage Classes_) |
| **Kategorien** und der [Kategorie-Builder](category-builder.md) | **Kategorien verwalten** (_Manage Categories_) |

Die Rechte vergeben Sie unter **Einstellungen > Benutzerverwaltung > Rechte**.

## Gemeinsamer Aufbau

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen**.
Die Gruppe **CMDB-Konfiguration** in der linken Navigation enthält **Kollektionen**, **Klassen**, **Kategorien** und **Beziehungen**.
Beziehungen beschreibt [Beziehungen](../user/basics/relations.md).

Jede der drei Seiten ist gleich aufgebaut:

- Eine Liste mit einem Button zum Anlegen (**Neue Kollektion +**, **Neue Klasse +**, **Neue Kategorie +**) und einem Suchfeld (_Suche in 13 Kollektionen_ usw.).
    Die Suche filtert die Liste nach dem Namen.
- Die Zahl rechts neben jedem Listeneintrag zählt seinen Inhalt: Klassen bei einer Kollektion, Kategorien bei einer Klasse, Attribute bei einer Kategorie.
- Fährt der Mauszeiger über einen Listeneintrag, erscheint ein Papierkorbsymbol, wenn sich der Eintrag löschen lässt.
- Ein ausgewählter Eintrag zeigt rechts seine Details.

## Kollektionen

Navigieren Sie zu **Einstellungen > CMDB-Konfiguration > Kollektionen**.
Die Liste hat die Überschrift **Kollektionen (n)**.
Schalten Sie **Nur leere anzeigen** ein, um nur Kollektionen ohne Klassen zu sehen.

![Die Seite Collections in den Einstellungen. Die Liste zeigt 13 Kollektionen mit der Anzahl ihrer Klassen, zum Beispiel Hardware mit 26; der Mauszeiger steht auf Hardware, die ein Papierkorbsymbol zeigt. Rechts zeigen die Details von Hardware den Button Delete, das Pflichtfeld Title mit dem Wert „Hardware“ und die Liste „Containing classes (26)“ mit dem Button Add class.](../img/admin/cmdb-collections.png)

Die Details einer Kollektion enthalten:

| Element | Beschreibung |
|---|---|
| **Löschen** | Löscht die Kollektion, siehe unten. |
| **Titel** | Pflichtfeld. Bewegen Sie den Mauszeiger darüber und klicken Sie auf das Bearbeiten-Symbol, um die Kollektion umzubenennen, dann auf **Bestätigen**. |
| **Enthält Klassen (n)** | Die Klassen der Kollektion in alphabetischer Reihenfolge. **Klasse hinzufügen +** fügt Klassen hinzu. |

### Kollektion anlegen

1. Klicken Sie auf **Neue Kollektion +**.
2. Geben Sie im Dialog **Neue Kollektion erstellen** den **Name** ein.
3. Klicken Sie auf **Speichern**.

Die neue Kollektion ist leer.
Fügen Sie ihr Klassen hinzu, wie im nächsten Abschnitt beschrieben.

### Klassen einer Kollektion hinzufügen

1. Wählen Sie die Kollektion aus und klicken Sie auf **Klasse hinzufügen +**.
2. Suchen Sie im Dialog **Klasse hinzufügen** nach Klassen und haken Sie sie an.
    Angehakte Klassen stehen unter **Hinzugefügte Klassen**, die übrigen unter **Nicht hinzugefügte Klassen**.
3. Klicken Sie auf **Bestätigen**.

![Der Dialog „Add class“ mit einem Suchfeld und der Liste „Added classes (26)“. Die Klassen der Kollektion Hardware sind angehakt, jede mit ihrem Symbol, zum Beispiel Appliance, Blade server, Client, Printer, Router und Server. Unten stehen die Buttons Confirm und Cancel.](../img/admin/cmdb-collection-add-class.png)

Um eine Klasse aus der Kollektion zu entfernen, bewegen Sie den Mauszeiger in **Enthält Klassen** über die Klasse und klicken auf das runde **×**.
Die Klasse selbst wird nicht gelöscht.
Eine Klasse kann mehreren Kollektionen angehören; ihre Kollektionen können Sie auch an der Klasse ändern, siehe [Klassendetails](custom-classes.md#klassendetails).

### Kollektion löschen

1. Bewegen Sie den Mauszeiger in der Liste über die Kollektion und klicken Sie auf das Papierkorbsymbol, oder wählen Sie sie aus und klicken Sie auf **Löschen**.
2. Der Dialog **Kollektion löschen** fragt _Möchten Sie diese Kollektion wirklich löschen?_.
3. Klicken Sie auf **Löschen**.

Das Löschen einer Kollektion löscht ihre Klassen nicht.
Klassen, die keiner anderen Kollektion angehören, wandern in die Gruppe **Ohne Kollektion** der Klassenliste und sind für Benutzer verborgen.

<!-- REVIEW (`cpm358`, 2026-12-10): „für Benutzer verborgen“ folgt dem Bannertext des Klassendialogs („Classes without any collections remain hidden in the system“); die Auswirkung des Löschens einer Kollektion auf Objekte und den Finder wurde nicht geprüft (dafür müsste gelöscht werden). -->

## Klassen

Navigieren Sie zu **Einstellungen > CMDB-Konfiguration > Klassen**.
Die Liste hat zwei Gruppen:

- **In Kollektion (n)**: Klassen, die mindestens einer Kollektion angehören.
- **Ohne Kollektion (n)**: Klassen, die keiner Kollektion angehören. Benutzer können sie nicht verwenden.

Jede Klasse zeigt ihr Symbol und die Anzahl ihrer Kategorien.

![Das Ende der Klassenliste. Nach den Klassen in Kollektionen, von System account bis Workplace, folgt die Gruppe „Without collection (3)“ mit den Klassen Power source, Process und Supplier.](../img/admin/cmdb-classes-without-collection.png)

Wählen Sie eine Klasse aus, um ihre Details zu sehen.
Die Felder, die Tabellenspalten und die Kategorien einer Klasse beschreibt [Benutzerdefinierte Klassen erstellen](custom-classes.md#klassendetails).

### Klasse löschen

Eine Klasse lässt sich nur löschen, wenn kein Objekt sie verwendet.

1. Bewegen Sie den Mauszeiger in der Liste über die Klasse und klicken Sie auf das Papierkorbsymbol, oder wählen Sie die Klasse aus und klicken Sie auf **Löschen**.
2. i-doit up zählt die Objekte der Klasse:
    - Verwenden Objekte sie, erklärt der Dialog **Klasse kann nicht gelöscht werden**: _Klasse kann nicht gelöscht werden, da sie von … Objekten verwendet wird. Um diese Klasse zu löschen, überprüfen Sie die Verwendung in den Klasseneinstellungen und ändern Sie die Klasse aller zugehörigen Objekte oder löschen Sie sie._ Klicken Sie auf **Schließen**.
    - Andernfalls fragt der Dialog **Klasse löschen** _Möchten Sie diese Klasse wirklich entfernen?_. Klicken Sie auf **Löschen**.

![Der Dialog „Can't delete class“ vor der Klasse Server: „Class can't be deleted because it is used by 1 objects. To delete this class, check the usage in class settings and change class of all related objects or delete them.“ Der einzige Button ist Close.](../img/admin/cmdb-class-delete-blocked.png)

Der Reiter **Statistiken** der Klasse zeigt, in welchen Mandanten die Objekte liegen, siehe [Statistik](custom-classes.md#statistik).

<!-- REVIEW (`cpm358`, 2026-12-10): Das Papierkorbsymbol erscheint bei jeder Klasse, auch bei den mitgelieferten (`ClassificationsGroupList.js` übergibt `onDelete` für alle Einträge). Ob das Löschen einer unbenutzten Standardklasse gewollt ist, ist eine Produktfrage (Martin). -->

### Kategorie aus einer Klasse entfernen

Wählen Sie die Klasse aus, bewegen Sie den Mauszeiger in **Enthält Kategorien** über die Kategorie und klicken Sie auf das runde **×**.
Die Kategorie wird aus dieser Klasse entfernt, die Kategorie selbst wird nicht gelöscht.
**Allgemein** lässt sich nicht entfernen.
Siehe [Kategorien zuordnen oder entfernen](custom-classes.md#kategorien-zuordnen-oder-entfernen).

### Symbol einer Klasse ändern

Das Feld **Symbol** erscheint nur bei benutzerdefinierten Klassen.
Wählen Sie die Klasse aus, bewegen Sie den Mauszeiger über das Symbolfeld, klicken Sie auf das Bearbeiten-Symbol, wählen Sie ein Symbol aus der Liste und klicken Sie auf **Bestätigen**.
Die Benachrichtigung _Symbol für Klasse … wurde geändert._ bestätigt die Änderung.

## Kategorien

Navigieren Sie zu **Einstellungen > CMDB-Konfiguration > Kategorien**.
Die Liste hat zwei Gruppen:

- **Klassen zugewiesen (n)**: Kategorien, die mindestens einer Klasse zugeordnet sind.
- **Noch nicht Klassen zugewiesen (n)**: Kategorien, die keiner Klasse zugeordnet sind und daher an keinem Objekt erscheinen.

![Die Seite Categories. Die Liste „Assigned to classes (56)“ zeigt die Kategorien mit der Anzahl ihrer Attribute; Contract mit 23 Attributen ist ausgewählt. Die Details zeigen den Button „Edit category“, die Reiter Details und Statistics, den Category type „Single value“, die Constant „cmdb.contract“ und die Liste „Attributes (23)“ mit Contract type, Contract status, Contract ID und weiteren.](../img/admin/cmdb-categories.png)

Die Details einer Kategorie enthalten:

| Element | Beschreibung |
|---|---|
| **Kategorie bearbeiten** | Öffnet den [Kategorie-Builder](category-builder.md). |
| **Titel** | Nur bei benutzerdefinierten Kategorien. Benennen Sie die Kategorie hier oder im Kategorie-Builder um. |
| **Kategorietyp** | **Einzelwert** oder **Mehrwert**, nur lesbar. |
| **Konstante** | Der technische Bezeichner der Kategorie, zum Beispiel `cmdb.contract`. Er wird in der API und bei Importen verwendet. |
| **Attribute (n)** | Die Attribute in der eingestellten Reihenfolge. Sind Attribute ausgeblendet, teilt sich die Liste in **Sichtbare Attribute** und **Verborgene Attribute**. |

Der Reiter **Statistiken** zeigt wie bei Klassen die **Nutzungsdetails**: die Anzahl der Objekte je Mandant, die die Kategorie verwenden.

### Benutzerdefinierte Kategorie löschen

Nur benutzerdefinierte Kategorien zeigen ein Papierkorbsymbol; die Kategorien, die i-doit up mitbringt, lassen sich nicht löschen.

1. Bewegen Sie den Mauszeiger über die benutzerdefinierte Kategorie und klicken Sie auf das Papierkorbsymbol.
2. Der Dialog **Kategorie löschen** zeigt, wie viele Objekte die Kategorie verwenden.
    Verwenden Objekte sie, wird nur **Abbrechen** angeboten.
    Andernfalls klicken Sie auf **Löschen**.

Siehe [Benutzerdefinierte Kategorien erstellen](custom-categories.md#benutzerdefinierte-kategorie-entfernen).

## Siehe auch

- [Benutzerdefinierte Klassen erstellen](custom-classes.md)
- [Benutzerdefinierte Kategorien erstellen](custom-categories.md)
- [Kategorie-Builder](category-builder.md)
- [Klassen](../user/basics/classes.md)
- [Kollektionen](../user/basics/collections.md)
- [Kategorien und Attribute](../user/basics/categories-and-attributes.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
