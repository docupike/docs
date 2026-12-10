# Benutzerdefinierte Kategorien erstellen

<!-- REVIEW (`cpm358`, 2026-12-10): neu geschrieben aus dem Code von `4.0.0-rc.5` (`js/src/pages/Settings/Category`, `js/src/modules/CmdbConfiguration`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die Beispielkategorie wurde im Kategorie-Builder aufgebaut, aber nicht gespeichert. Diese Seite und [Kategorie-Builder](category-builder.md) überschneiden sich; eine Zusammenlegung ist in den Befunden vorgeschlagen, die Navigation wurde nicht geändert. -->

Mit benutzerdefinierten Kategorien dokumentieren Sie Informationen, die die Kategorien von i-doit up nicht abdecken, zum Beispiel die Details eines Wartungsvertrags oder einen Compliance-Nachweis.
Diese Seite führt an einem Beispiel durch den ganzen Ablauf: Kategorie anlegen, Attribute hinzufügen, Klassen zuordnen und das Ergebnis an einem Objekt prüfen.
Die Oberfläche selbst ist unter [Kategorie-Builder](category-builder.md) beschrieben.

## Voraussetzungen

- Das Recht **Kategorien verwalten** (_Manage Categories_) in den Rechten **CMDB**, siehe [Rechte und Berechtigungen](rights-and-permissions.md).
- Um die Kategorie auf der Klassenseite statt im Kategorie-Builder Klassen zuzuordnen: das Recht **Klassen verwalten** (_Manage Classes_).
- Eine Lizenz, die noch **Benutzerdefinierte Kategorien** und **Benutzerdefinierte Attribute** zulässt, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).

## Kategorie planen

Klären Sie vor dem Start drei Punkte, denn der erste lässt sich später nicht mehr ändern:

1. **Einwertig oder mehrwertig:** Hat ein Objekt genau einen Satz dieser Werte (**Einzelwert**) oder eine Liste von Einträgen (**Mehrwert**)?
    Ein Wartungsvertrag je Server ist einwertig, mehrere Ansprechpartner je Vertrag sind mehrwertig.
    Siehe [Einwertige vs. mehrwertige Kategorien](../user/basics/categories-and-attributes.md#einwertige-vs-mehrwertige-kategorien).
2. **Attribute und ihre Typen:** Welche Felder füllen Benutzer aus, und welcher [Attributtyp](category-builder.md#attributtypen) passt zu jedem Feld?
3. **Klassen:** An welchen [Klassen](../user/basics/classes.md) soll die Kategorie erscheinen?

## Kategorie anlegen

Das Beispiel legt die Kategorie _Maintenance contract_ mit Vertragsnummer, Vertragsbeginn und jährlichen Kosten an.

1. Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und navigieren Sie zu **CMDB-Konfiguration > Kategorien**.
2. Klicken Sie auf **Neue Kategorie +**.
    Der Kategorie-Builder öffnet sich mit der Überschrift **Kategorie erstellen**.
3. Geben Sie den **Name** ein, zum Beispiel _Maintenance contract_.
4. Lassen Sie **Typ** auf **Einzelwert**, oder wählen Sie **Mehrwert**.
    Der Typ ist gesperrt, sobald das erste Attribut existiert.
5. Wählen Sie unter **Klassen** die Klassen aus, deren Objekte die Kategorie zeigen sollen, zum Beispiel _Server_.
6. Klicken Sie unter **Attribut zur Kategorie hinzufügen** auf den Button eines Attributtyps, zum Beispiel **Kurzer Text**.
7. Geben Sie rechts den **Attributtitel** ein, zum Beispiel _Contract number_.
    Setzen Sie bei Bedarf Validierungen, zum Beispiel **Als erforderlich markieren. Feld darf nicht leer sein.**, siehe [Attributvalidierung](attribute-validation.md).
8. Wiederholen Sie die Schritte 6 und 7 für die weiteren Attribute, zum Beispiel **Datum** für _Contract start_ und **Währung** für _Yearly costs_.
9. Ziehen Sie die Attribute in die Reihenfolge, in der Benutzer sie sehen sollen.
10. Klicken Sie auf **Speichern**.

![Der Kategorie-Builder beim Anlegen der Kategorie „Maintenance contract“. Der mittlere Bereich enthält ein Date-Attribut, ein Number-Attribut und ein Short-text-Attribut mit dem Titel „Contract number“; das Short-text-Attribut ist ausgewählt, rechts stehen seine Attribute Settings mit den Validierungen.](../img/admin/category-builder-attribute.png)

Die Benachrichtigung **Kategorie erstellt** bestätigt das Speichern.

## Ergebnis prüfen

1. Wählen Sie in **Einstellungen > CMDB-Konfiguration > Kategorien** die neue Kategorie aus.
    Sie steht unter **Klassen zugewiesen**, wenn Sie Klassen gewählt haben, sonst unter **Noch nicht Klassen zugewiesen**.
    Die Zahl neben dem Namen ist die Anzahl der Attribute.
2. Öffnen Sie ein Objekt einer der zugeordneten Klassen.
    Die Kategorie erscheint unter den Kategorien des Objekts, siehe [Objektdetailseite](../user/basics/object-details.md).

## Kategorie später ändern

Wählen Sie die Kategorie in **Einstellungen > CMDB-Konfiguration > Kategorien** aus und klicken Sie auf **Kategorie bearbeiten**.
Sie können sie umbenennen, Attribute hinzufügen, umsortieren, ausblenden oder entfernen und die Klassen ändern, siehe [Kategorie-Builder](category-builder.md).
Der Typ bleibt, sobald die Kategorie Attribute hat.

Wie Sie die Kategorie von der Klassenseite aus zuordnen, steht unter [Benutzerdefinierte Klassen erstellen](custom-classes.md#kategorien-zuordnen-oder-entfernen).

## Benutzerdefinierte Kategorie entfernen

Eine benutzerdefinierte Kategorie lässt sich nur löschen, wenn kein Objekt sie verwendet.

1. Bewegen Sie in **Einstellungen > CMDB-Konfiguration > Kategorien** den Mauszeiger über die Kategorie und klicken Sie auf das Papierkorbsymbol, oder wählen Sie die Kategorie zuerst aus.
2. Der Dialog **Kategorie löschen** zeigt, wie viele Objekte die Kategorie verwenden (_Die Kategorie, die Sie löschen möchten, wird in … Objekten verwendet._):
    - Verwenden Objekte sie, ergänzt der Dialog _Sie können die Kategorie nur löschen, wenn sie in keinen Objekten verwendet wird._ und bietet nur **Abbrechen** an.
    - Andernfalls fragt er _Möchten Sie diese Kategorie wirklich entfernen?_. Klicken Sie auf **Löschen**.

Kategorien, die i-doit up mitbringt, zeigen kein Papierkorbsymbol.
Siehe [Klassen und Kollektionen verwalten](class-collection-management.md#kategorien).

<!-- REVIEW (`cpm358`, 2026-12-10): Der Löschdialog für Kategorien verwendet `DeleteClassificationPopup.js` (über `DeleteCategoryPopup.js`); die Texte stammen aus dieser Komponente und den Übersetzungsschlüsseln `modules.settings.cmdb-configuration.categories.*`. Der Dialog wurde nicht geöffnet, weil die einzige benutzerdefinierte Kategorie der Instanz die interne Kategorie `relation.object` ist. -->

## Siehe auch

- [Kategorie-Builder](category-builder.md)
- [Attributvalidierung](attribute-validation.md)
- [Kategorien und Attribute](../user/basics/categories-and-attributes.md)
- [Klassen und Kollektionen verwalten](class-collection-management.md)
