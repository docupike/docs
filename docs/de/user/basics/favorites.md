# Favoriten

Über Favoriten erreichen Sie schnell, was Sie am häufigsten brauchen.
i-doit up kennt zwei Arten von Favoriten:

- **Lieblingsattribute**: Attribute, die Sie an einem Objekt markieren, erscheinen gemeinsam auf der Seite **Favoriten** in der Seitenleiste der [Objektdetailseite](object-details.md).
- **Lieblingsklassen**: Klassen, die Sie markieren, erscheinen in der Kollektion **Favoriten** im Finder.

Diese Seite erklärt, wie Sie beide Arten setzen und wieder entfernen.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`modules/Favorite/containers/FavoriteIcon.js`, `modules/ObjectDetails/containers/ObjectDetailsContent.js` mit dem Favoritentyp `classification-<Klassen-ID>`, `modules/ObjectsView/containers/SelectedClassificationsHeading.js`, `FavoriteBundle` mit einer Favoritenliste je Benutzer und Typ) und geprüft auf der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Auf der Instanz wurde kein Favorit gesetzt; die Dialoge wurden mit Cancel geschlossen. -->

## Wer Ihre Favoriten sieht

Favoriten sind persönlich.
i-doit up speichert sie für Ihr Benutzerkonto; andere Benutzer sehen sie nicht und sind nicht betroffen.

Sie brauchen kein besonderes Recht.
Sie können jede Klasse und jedes Attribut markieren, das Sie lesen dürfen.

## Lieblingsattribute

Lieblingsattribute gelten für eine **Klasse**, nicht für ein einzelnes Objekt.
Markieren Sie das Attribut **Seriennummer** an einem Server, zeigt die Seite **Favoriten** die Seriennummer bei jedem Server.

### Attribut markieren

1. Öffnen Sie ein Objekt und wählen Sie in der Seitenleiste eine Kategorie.
2. Zeigen Sie auf das Attribut.
    Neben dem Feld erscheint der Stern **Zu Favoriten hinzufügen**.
    In Mehrwert-Kategorien steht der Stern im Spaltenkopf.
3. Klicken Sie auf den Stern.

Um das Attribut wieder zu entfernen, klicken Sie auf den gefüllten Stern (**Aus Favoriten entfernen**).

### Mehrere Favoriten auf einmal setzen

1. Öffnen Sie ein Objekt und klicken Sie oben in der Seitenleiste auf **Favoriten**.
    Haben Sie für diese Klasse noch keine Lieblingsattribute, zeigt die Seite _Definieren Sie Ihre eigenen Favoriten_.
2. Klicken Sie auf **Favorit hinzufügen**.
    Der Dialog **Favoriten festlegen** öffnet sich.
3. Wählen Sie links eine Kategorie und haken Sie rechts die Attribute an, oder **Alle auswählen** für alle Attribute der Kategorie.
    Mit dem Suchfeld finden Sie ein Attribut.
4. Klicken Sie auf **Bestätigen**.

![Die Seite Favorites des Servers SRV-RZ01-U01, bevor ein Favorit gesetzt ist: die Überschrift Favorites mit dem Button „Add favorite“ und dem Hinweis „Define your own favorites. Keeping track of all attributes of an object is hard work. Simply choose attributes you often use and save them to this page. This will be stored for all objects in this class.“ mit dem Button „Get Started“.](../../img/user/basics/favorites-attributes-empty.png)

![Der Dialog „Set favorites“ mit einem Suchfeld, links der Liste der Kategorien mit der gewählten Kategorie Access und rechts den Attributen von Access mit Kontrollkästchen: Select All, Title, URL, Username, Password, Recovery information, Public key, Private key und Private key passphrase. Unten die Buttons Confirm und Cancel.](../../img/user/basics/favorites-set-favorites.png)

### Mit der Favoritenseite arbeiten

Die Seite **Favoriten** zeigt die Werte Ihrer Lieblingsattribute für das geöffnete Objekt, nach Kategorien gruppiert und so dargestellt wie die Kategorien selbst.
Das Menü jedes Kategorie-Blocks bietet zweimal **Nach oben verschieben** (an die erste Stelle bzw. eine Position nach oben) und zweimal **Nach unten verschieben** (eine Position nach unten bzw. an die letzte Stelle), um die Reihenfolge der Blöcke zu ändern.
Um ein Attribut zu entfernen, klicken Sie auf seinen gefüllten Stern (**Aus Favoriten entfernen**).

## Lieblingsklassen

### Klasse markieren

1. Klicken Sie im [Finder](../finder/finder.md) in der Klassenliste links auf die Klasse, zum Beispiel **Raum**.
    Die Adresse wechselt zu `/finder?class=<class-id>`, und die Überschrift über der Tabelle zeigt statt _Alle Objekte_ den Klassennamen.
2. Klicken Sie auf den umrandeten Stern neben dem Klassennamen.

Der Stern ist gefüllt, sobald die Klasse ein Favorit ist.
Klicken Sie erneut auf den gefüllten Stern, um die Klasse aus Ihren Favoriten zu entfernen.

![Der Finder mit der in der Klassenliste gewählten Klasse Room. Über der Tabelle die Überschrift Room mit dem umrandeten Stern, danach die Buttons New object und Edit.](../../img/user/basics/favorites-class-star.png)

<!-- REVIEW (`cpm358`, 2026-12-10): Die leere Kollektion Favorites sagt „Hover over a class entry in the left sidebar. A star will appear.“ (`modules.objects-view.favorites.onboarding.body3`). In 4.0.0-rc.4 erscheint beim Zeigen auf eine Klasse in der Klassenliste kein Stern (auf der Doku-Instanz geprüft); im Code von rc.5 wird der Stern (`FavoriteIcon`) nur in der Überschrift (`SelectedClassificationsHeading.js`) und auf der Objektseite verwendet. Text oder Verhalten sollten angeglichen werden, siehe Befunde. -->

### Kollektion Favorites nutzen

Öffnen Sie die Kollektionsauswahl **Alle Klassen** neben **Finder** und wählen Sie **Favoriten**.
Die Klassenliste zeigt dann nur Ihre Lieblingsklassen und die Tabelle nur deren Objekte.

![Der Finder mit der gewählten Kollektion Favorites, noch ohne Lieblingsklasse: Die Klassenliste zeigt nur All objects (0), der Tabellenbereich den Hinweis „Define your own favorites“ mit den Schritten, um eine Klasse mit einem Stern zu markieren.](../../img/user/basics/favorites-finder-collection.png)

Haben Sie noch keine Lieblingsklasse, ist die Kollektion leer, und **Neues Objekt** zeigt _Sie müssen mindestens eine Klasse favorisieren, um neue Objekte zu erstellen._

## Weiterführende Informationen

- [Objektdetailseite](object-details.md)
- [Klassen](classes.md)
- [Kollektionen](collections.md)
- [Finder](../finder/finder.md)
