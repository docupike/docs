# Berechtigungen

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 neu geschrieben aus dem Code von `4.0.0-rc.5` (`modules/PermissionsSettings`, `AdvancedSecurityBundle/config/default/permissions.yaml`, `Permissions/Definition/Scope/*.php`, `Permissions/Acl/AclEntry.php`) und auf der Doku-Instanz geprüft (4.0.0-rc.4, 10.12.2026). Korrigiert: die Liste der Bereiche, die zwei Berechtigungsarten im Dialog, das Feld Mandant und die Aussage, Berechtigungen gehörten zum aktiven Mandanten. Die Lebenszyklus-Variante des Dialogs wurde auf der Instanz nicht geöffnet (das Optionsfeld reagierte nicht auf den automatisierten Klick); sie ist aus `NewPermissionsPopup.js` und `CreationParameterType.php` beschrieben. Deutsche Bezeichnungen aus `messages.de.json`, Screenshots mit englischer Oberfläche. -->

Berechtigungen legen fest, was ein Benutzer mit Objekten tun darf: Kategorieeinträge lesen, erstellen, bearbeiten oder löschen und Objekte erstellen, archivieren, löschen oder wiederherstellen.
[Rechte](rights-and-permissions.md) legen fest, welche Funktionen ein Benutzer verwenden darf; Berechtigungen legen fest, an welchen Objekten.
Diese Seite erklärt die Seite **Berechtigungen**, die Bereiche und wie Sie Berechtigungen vergeben und entfernen.

## Benötigtes Recht

Sie benötigen das Recht **Berechtigungen verwalten** in der Methode **Administration** und die Lizenzmetrik **Rechteverwaltung**, siehe [Lizenzen](licenses.md#metriken-von-i-doit-up).

## Seite Berechtigungen öffnen

Öffnen Sie im Benutzermenü (oben rechts) die **Einstellungen** und gehen Sie zu **Benutzerverwaltung > Berechtigungen**.

![Die Seite Permissions mit dem Button „New permission“, den Filtern „User / Role / Group“, „Scope“, „Permission“ und „More“ und einer Tabelle mit den Spalten „Actions“, „User / Role / Group“, „Scope“, „Scope Details“, „Permission“, „Category“ und „Attribute“. Die drei Zeilen sind: admin, All Objects, All permissions; admin, Object lifecycle, Create, Archive / Delete / Restore; user, All Objects, Read.](../img/admin/permissions.png)

Die Tabelle listet jede Berechtigung mit diesen Spalten:

| Spalte | Inhalt |
|---|---|
| **Aktionen** | Papierkorbsymbol zum Löschen der Berechtigung. |
| **Benutzer / Rolle / Gruppe** | Wer die Berechtigung erhält. |
| **Bereich** | Welche Objekte die Berechtigung umfasst, siehe [Bereiche](#bereiche). |
| **Bereichsdetails** | Klasse, Objekt oder Standort des Bereichs; _n. z._, wenn der Bereich keine hat. |
| **Berechtigung** | Die erlaubten Aktionen, zum Beispiel _Lesen_, _Erstellen, Archivieren / Löschen / Wiederherstellen_ oder _Alle Berechtigungen_. |
| **Kategorie** | Die Kategorien, auf die die Berechtigung beschränkt ist; _n. z._ für alle Kategorien. |
| **Attribut** | Die Attribute, auf die die Berechtigung beschränkt ist; _n. z._ für alle Attribute. |
| **Mandant** | Der Mandant, auf den die Berechtigung beschränkt ist, siehe [Mandanten](#mandanten). |

Filtern Sie die Tabelle mit **Benutzer / Rolle / Gruppe**, **Bereich** und **Berechtigung**.
**Mehr** blendet die Filter **Bereichsdetails**, **Kategorie** und **Attribut** ein, **Weniger** blendet sie aus.

Eine neue Instanz hat drei Berechtigungen: Die Rolle **admin** hat **Alle Berechtigungen** auf **Alle Objekte** und **Erstellen, Archivieren / Löschen / Wiederherstellen** im **Objektlebenszyklus**; die Rolle **user** hat **Lesen** auf **Alle Objekte**.

## Zwei Arten von Berechtigungen

Der Dialog **Neue Berechtigung erstellen** bietet zwei Arten:

| Art | Was sie steuert | Aktionen |
|---|---|---|
| **Kategorie- und Attributseinträge** | Arbeit mit den Kategorieeinträgen von Objekten, optional beschränkt auf Kategorien und Attribute. | **Erstellen**, **Lesen**, **Bearbeiten**, **Löschen** oder **Alle Berechtigungen** |
| **Objektlebenszyklus: Erstellen, Archivieren, Wiederherstellen und Löschen** | Objekte erstellen und ihren Status ändern, optional beschränkt auf eine Klasse. | **Erstellen**, **Archivieren / Löschen / Wiederherstellen** |

Ein Benutzer braucht beides: Um einen Server anzulegen und seine Kategorien auszufüllen, benötigt er **Erstellen** im **Objektlebenszyklus** für die Klasse und **Erstellen** oder **Bearbeiten** auf Kategorieeinträge.

<!-- REVIEW (`cpm358`, 2026-12-10): Das Zusammenspiel ist aus dem Code abgeleitet (`CreationScope::createAcl` vergibt je Klasse auf die Kategorie `cmdb.general`, Kategorie-Bereiche auf Kategorieeinträge); nicht mit einem eingeschränkten Benutzer getestet, weil die Doku-Instanz nur den Benutzer admin hat. -->

## Bereiche

Bei **Kategorie- und Attributseinträge** legt der Bereich fest, welche Objekte die Berechtigung umfasst:

| Bereich | Umfasst | Bereichsdetails |
|---|---|---|
| **Alle Objekte** | Jedes Objekt. | – |
| **Objekte in Klasse** | Jedes Objekt einer Klasse, zum Beispiel _Server_. | Die Klasse (Pflichtfeld). |
| **Bestimmtes Objekt** | Ein Objekt. | Das Objekt (Pflichtfeld). |
| **Objekte am Standort** | Ein Standortobjekt und die Objekte, die sich direkt darin befinden. Mit **Unterstandorte einbeziehen** zusätzlich alle Objekte in seinen Unterstandorten. | Der Standort (Pflichtfeld). |
| **Eigene erstellte Objekte** | Die Objekte, die der Benutzer angelegt hat. | – |

Bei **Objektlebenszyklus** ist der Bereich **Objektlebenszyklus** mit einer optionalen Klasse.
Ohne Klasse gilt die Berechtigung für alle Klassen.

## Berechtigung vergeben

1. Klicken Sie auf **Neue Berechtigung**.
    Der Dialog **Neue Berechtigung erstellen** öffnet sich.
2. Wählen Sie die Art: **Kategorie- und Attributseinträge** oder **Objektlebenszyklus: Erstellen, Archivieren, Wiederherstellen und Löschen**.
3. Wählen Sie unter **Benutzer / Rolle / Gruppe** einen oder mehrere Benutzer, Rollen oder Gruppen.
    Die weiteren Felder werden erst nach dieser Auswahl aktiv.
4. Wählen Sie den **Bereich** und, falls der Bereich es verlangt, die Klasse, das Objekt oder den Standort.
5. Prüfen Sie den **Mandanten**, siehe [Mandanten](#mandanten).
6. Beschränken Sie unter **1. Berechtigung** die Berechtigung optional auf eine **Kategorie** und auf **Attribute** und wählen Sie unter **Berechtigung** die Aktionen.
7. Um im selben Schritt weitere Kombinationen zu vergeben, klicken Sie auf **Hinzufügen** (**Zusätzliche Berechtigung hinzufügen**); jeder Block wird nummeriert (**2. Berechtigung**, …).
8. Klicken Sie auf **Speichern**.

![Der Dialog „Create new permission“ mit der ausgewählten Art „Category and attribute entries“, der Rolle user unter „User / Role / Group“ und der geöffneten Liste „Scope“ mit den Einträgen „All Objects“, „Objects in class“, „Specific Object“, „Objects in location“ und „Own created objects“. Darunter stehen die Felder „Tenant“, „Category“, „Attribute“ und „Permission“, der Button „Add“ mit „Add additional permission“ und die Buttons „Save“ und „Cancel“.](../img/admin/permissions-new-permission.png)

i-doit up bestätigt mit _Berechtigungen erstellt_.
Klicken Sie in der Benachrichtigung auf **Anzeigen**, um die Tabelle auf die neuen Berechtigungen zu filtern.

Welche Aktionen angeboten werden, hängt von der Auswahl ab: Beschränken Sie eine Berechtigung auf Attribute, ist möglicherweise nicht jede Aktion verfügbar, und **Alle Berechtigungen** wird nur angeboten, wenn alle Aktionen möglich sind.

Die neue Berechtigung gilt ab der nächsten Anfrage des betroffenen Benutzers; eine neue Anmeldung ist nicht nötig.

## Berechtigung löschen

Klicken Sie in der Zeile der Berechtigung auf das Papierkorbsymbol.
Bestätigen Sie die Frage _Möchten Sie die Berechtigung {Berechtigung} für {Name} wirklich löschen?_ mit **Ja, löschen**.

## Mandanten

Objekte gehören zu einem Mandanten, und ein Benutzer sieht nur Objekte der ihm zugewiesenen Mandanten.
Zusätzlich lässt sich eine Berechtigung mit dem Feld **Mandant** auf einen Mandanten beschränken:

- Bei **Alle Objekte**, **Objekte in Klasse** und **Eigene erstellte Objekte** ist **Mandant** mit **Alle Mandanten** vorbelegt.
    Die Berechtigung gilt dann in jedem Mandanten, der dem Benutzer zugewiesen ist.
    Wählen Sie einen Mandanten, um die Berechtigung darauf zu beschränken.
- Bei **Bestimmtes Objekt** und **Objekte am Standort** ist **Mandant** auf den aktuell aktiven Mandanten gesetzt und nicht änderbar.
- Bei **Objektlebenszyklus** gibt es das Feld nicht; die Berechtigung gilt in allen Mandanten des Benutzers.

Siehe [Mandanten](tenants.md).

## Wie Berechtigungen zusammenwirken

Berechtigungen summieren sich: Jede Berechtigung, die einen Benutzer betrifft, direkt, über eine Rolle oder über eine Gruppe, trägt bei.
Ein Benutzer darf etwas mit einem Objekt tun, wenn mindestens eine Berechtigung die Aktion in einem Bereich erlaubt, der das Objekt enthält.
Es gibt keine Berechtigung, die etwas verweigert.

Auf der Detailseite eines Objekts zeigt **Berechtigungen** im Abschnitt **Tools** die Berechtigungen, die für das Objekt gelten, siehe [Objekt-Tools](../user/basics/object-tools.md).

## Weiterführende Informationen

- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Benutzerverwaltung](user-management.md)
- [Mandanten](tenants.md)
- [Objekt-Tools, Berechtigungen](../user/basics/object-tools.md)
