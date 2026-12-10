# Objekt erstellen

Mit **Neues Objekt** legen Sie Objekte in Ihrer CMDB an.
Ein Dialog erstellt ein einzelnes Objekt oder bis zu 100 Objekte derselben Klasse auf einmal, auf Wunsch automatisch nummeriert.
Diese Seite erklärt die Felder des Dialogs, die Nummerierung und was nach dem Speichern passiert.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/ObjectCreation`: `CreateButton.js`, `CreateObjectDialog.js`, `ObjectsCreationStrategies.js`, `AffixOptions.js`, `constants/validation.js`, `objectCreation.sagas.js`; `library/permissions.js` `checkCanCreate`) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Der Dialog wurde nur geöffnet und mit Cancel geschlossen; das Speichern wurde auf der Instanz nicht getestet. -->

## Voraussetzungen

Sie brauchen die Berechtigung, Objekte der Klasse anzulegen: eine Berechtigung mit dem Geltungsbereich **Objektlebenszyklus** und der Operation **Erstellen**, für die Klasse oder für alle Klassen.
Siehe [Berechtigungen](../../admin/permissions.md).

- Fehlt diese Berechtigung für alle Klassen, öffnet i-doit up den Dialog nicht und zeigt _Eingeschränkte Berechtigungen_ mit dem Text _Sie können das Objekt aufgrund eingeschränkter Berechtigungen nicht erstellen_.
- Dürfen Sie Objekte einer Klasse anlegen, aber nicht lesen, warnt i-doit up: _Sie haben keine Leseberechtigung für die ausgewählte Klasse. Daher können Sie Ihre erstellten Objekte nicht sehen._.

Das Anlegen von Objekten ist nicht durch die Lizenz beschränkt.

## Dialog öffnen

- Klicken Sie im [Finder](../finder/finder.md) über der Objekttabelle auf **Neues Objekt** oder drücken Sie <kbd>n</kbd>.
- Unter [Standorte](locations.md#objekte-zu-einem-standort-hinzufugen) hat auch der Dialog **Objekte hinzufügen** den Button **Neues Objekt**.

Ist im Finder eine Klasse gewählt, ist sie im Dialog vorausgewählt.
Ist die Kollektion **Favoriten** gewählt und haben Sie noch keine Lieblingsklasse, zeigt i-doit up _Sie müssen mindestens eine Klasse favorisieren, um neue Objekte zu erstellen._

## Felder

![Der Dialog „Create new object“ mit dem Namen SRV-RZ02, der Klasse Server, der Anzahl 3 mit dem Hinweis „Max. 100 objects can be created at once“, dem Feld „Prefix/suffix of object names“ mit dem Wert Suffix, den Feldern „Starting number“ (1) und „Fixed digits“ (1), der Vorschau mit SRV-RZ021, SRV-RZ022 und SRV-RZ023 und den Buttons Save und Cancel.](../../img/user/basics/create-object-dialog.png)

| Feld | Pflicht | Beschreibung |
|---|---|---|
| **Name** | ja | Der Name des neuen Objekts, höchstens 250 Zeichen (Platzhalter _Geben Sie einen Objektnamen ein_). |
| **Klasse** | ja | Die Klasse des neuen Objekts (Platzhalter _Wählen Sie eine Objektklasse aus_). Tippen Sie, um die Liste zu filtern. |
| **Anzahl der Objekte** | ja | Wie viele Objekte Sie anlegen, 1 bis 100 (Hinweis _Maximal 100 Objekte können gleichzeitig erstellt werden_). Vorgabe: 1. |
| **Präfix/Suffix von Objektnamen** | ja | Erscheint, wenn Sie mehr als ein Objekt anlegen. **Keine**, **Präfix** oder **Suffix**, siehe unten. |
| **Startnummer** | ja | Erscheint bei **Präfix** oder **Suffix**. Die Nummer des ersten Objekts. Vorgabe: 1. |
| **Feste Ziffern** | ja | Erscheint bei **Präfix** oder **Suffix**. Die Mindestzahl der Stellen, 1 bis 5; kürzere Nummern werden mit führenden Nullen aufgefüllt. Vorgabe: 1. |

**Speichern** legt die Objekte an; **Abbrechen** oder **×** schließt den Dialog, ohne etwas anzulegen.

### Namen nummerieren

Wenn Sie mehrere Objekte anlegen, wählen Sie, wie ihre Namen gebildet werden.
Die **Vorschau** zeigt die ersten Namen, bevor Sie speichern.

| Einstellung | Name | Starting number | Fixed digits | Ergebnis |
|---|---|---|---|---|
| **Keine** | `SRV-RZ02` | – | – | `SRV-RZ02`, `SRV-RZ02`, `SRV-RZ02` |
| **Suffix** | `SRV-RZ02-` | 1 | 2 | `SRV-RZ02-01`, `SRV-RZ02-02`, `SRV-RZ02-03` |
| **Präfix** | `-Floor` | 1 | 1 | `1-Floor`, `2-Floor`, `3-Floor` |

Mit **Keine** erhalten alle Objekte genau denselben Namen.
Die Nummer wird ohne Trennzeichen angehängt oder vorangestellt; nehmen Sie das Trennzeichen selbst in den Namen auf, zum Beispiel `SRV-RZ02-`.

## Objekte anlegen

1. Klicken Sie auf **Neues Objekt**.
2. Geben Sie den **Name** ein und wählen Sie die **Klasse**.
3. Um mehrere Objekte anzulegen, geben Sie die **Anzahl der Objekte** ein und wählen Sie **Präfix** oder **Suffix** mit **Startnummer** und **Feste Ziffern**.
4. Prüfen Sie die **Vorschau**.
5. Klicken Sie auf **Speichern**.

Während i-doit up die Objekte anlegt, zeigt der Dialog den Fortschritt, zum Beispiel _Wir erstellen Ihre Objekte... bitte warten (2/3)_.

## Nach dem Speichern

Eine Benachrichtigung bestätigt das Ergebnis:

- Ein Objekt: _Neues Objekt wurde erstellt._ mit den Buttons **Filter** und **Öffnen**.
- Mehrere Objekte: _Neue Objekte wurden erstellt._ mit der Zahl der Objekte und dem Button **Filter**.

| Button | Was er tut |
|---|---|
| **Filter** | Filtert den Finder so, dass er nur die eben angelegten Objekte zeigt (Filter _Kürzlich_). |
| **Öffnen** | Öffnet das neue Objekt auf seiner [Detailseite](object-details.md). |

Weitere Attribute füllen Sie auf der Detailseite jedes Objekts aus.

## Vorhandenes Objekt duplizieren

Um eine Kopie eines Objekts mit seinen Werten anzulegen, öffnen Sie das Objekt und wählen Sie im Menü **Bearbeiten** den Eintrag **Duplizieren**, siehe [Objektdetailseite](object-details.md#aktionen-im-menu-edit).
Sie können immer nur ein Objekt auf einmal duplizieren.

## Weiterführende Informationen

- [Objektdetailseite](object-details.md)
- [Klassen](classes.md)
- [Standorte](locations.md)
- [Massenaktionen](../finder/bulk-actions.md)
- [Berechtigungen](../../admin/permissions.md)
