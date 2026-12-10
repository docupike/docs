# Suite+ Bridge

<!-- REVIEW (`cpm358`, 2026-12-10): geprüft auf der Doku-Instanz mit dem suite plus Add-on, verbunden mit einer Suite+-Instanz: Menüeintrag, Einstellungsseite, Recht, Kategorien, das Widget mit und ohne Suite+-Pendant und die Übertragung eines Objekts von i-doit up nach Suite+ (10.12.2026, ein neues Asset mit dem Namen des Objekts). Dort weiterhin nicht prüfbar: der Sprung mit In Suite+ öffnen, Single Sign-on, die Richtung Suite+ → i-doit up, das Löschen, die Sprache eingebetteter Daten und die Suite+-Seite. -->

Die **Suite+ Bridge** hält Objekte in i-doit up und Assets in **Suite+** (dem separaten GRC-Produkt von i-doit GmbH) synchron.
Sobald die Bridge für Ihren Mandanten eingerichtet ist, erscheinen Objekte, die Sie in i-doit up anlegen, als Assets in Suite+, und Assets, die Sie in Suite+ anlegen, erscheinen als i-doit-up-Objekte.
So müssen Sie dieselben Einträge nicht an zwei Stellen pflegen.

Diese Seite beschreibt die i-doit-up-Seite der Bridge: die *Suite+*-Einstellungsoberfläche, den Sprung zum Suite+-Objekt, das Single-Sign-On-Verhalten und den Datenfluss in beide Richtungen.

!!! info
    Diese Seite beschreibt die i-doit-up-Seite einer **bereits eingerichteten** Bridge.
    Die initiale Installation von i-doit up als Teil des Suite+ Bundles erfolgt über die [Suite+-Anleitung zur i-doit-up-Einrichtung](https://suiteplus-wikijs.i-doit.com/de/integration/i-doit-up-einrichtung).

## Was die Bridge leistet

Die Bridge ist eine von i-doit GmbH betriebene Middleware, die einen i-doit-up-Mandanten mit einem Suite+-Workspace verbindet.
Mit aktiver Bridge erhalten Sie:

- **Asset- und Objekt-Synchronisierung** in beide Richtungen, getrieben durch Webhooks bei Anlage, Aktualisierung und Löschung.
- **Sprung vom i-doit-up-Objekt zum Suite+-Asset** über das Widget *In Suite+ öffnen* auf der Objektdetailseite.
- **Sprung vom Suite+-Asset zum i-doit-up-Objekt** über die Aktion *In i-doit up bearbeiten* auf der Suite+-Asset-Detailseite.
- **Eingebettete i-doit-up-Dokumentation in Suite+**: ausgewählte Attribute werden live auf der Suite+-Asset-Detailseite eingeblendet.
- **Single Sign-On** in beide Richtungen: Wer in Suite+ angemeldet ist, ist beim Sprung auch in i-doit up angemeldet und umgekehrt.
    Ihre i-doit-up-Rechte und -Berechtigungen gelten.

Welche Objekte konkret synchronisiert werden und wie das Field-Mapping aussieht, definieren die Middleware und die Suite+-Seite.
Die Liste oben beschreibt den für den Benutzer sichtbaren Vertrag.

## Wo Sie die Seite finden

Öffnen Sie das [Benutzermenü](../user/basics/user-menu.md) (Avatar oben rechts) → **Einstellungen**.
Am unteren Ende der linken Seitenleiste, unterhalb von *Administration*, finden Sie die Gruppe **Suite+** mit dem einzigen Eintrag **Einstellungen**.

Wie jede andere Einstellungsoberfläche bezieht sich auch diese Seite auf den aktiven Mandanten; siehe [Mandant wechseln](../user/basics/tenant-switcher.md).

## Erforderliches Recht

Um die Seite zu öffnen, brauchen Sie das Recht **Manage settings** des Add-ons.
Auf der Seite **Rechte** steht es in der Gruppe **Add-on-Rechte** unter **suite plus Add-on**, dem Namen der Bridge in i-doit up.
Denselben Namen zeigt die Seite [Add-on-Verwaltung](addons.md).
Siehe [Rechte und Berechtigungen](rights-and-permissions.md).

## Layout der Einstellungsseite

![Suite+-Einstellungsseite mit der Überschrift "Settings of i-doit up ↔ Suite+" und einer einzeiligen Tabelle: in der Spalte "Actions" steht ein deaktivierter Sync-Button, in der Spalte "Company" der Unternehmensname "Stadtwerke Musterstadt GmbH" neben einem grünen vertikalen Statusbalken.](../img/admin/suite-plus-settings.png)

Die Seite besteht aus einer einzigen Tabelle mit einer Zeile je Unternehmen der verbundenen Suite+-Instanz.

| Spalte | Anmerkungen |
|---|---|
| **Aktionen** | Der **Sync**-Button der Zeile, siehe *Sync* weiter unten. |
| **Unternehmen** | Der Name des Unternehmens. Ein vertikaler Farbbalken links zeigt, ob das Unternehmen mit einem Mandanten in i-doit up verknüpft ist: **grün** bedeutet verknüpft, **rot** noch nicht verknüpft. |

## Sync

Der Sync läuft im Tagesbetrieb komplett über Webhooks:

- jede **Anlage**, **Titeländerung** und **Löschung** eines Objekts in i-doit up wird an Suite+ weitergereicht,
- jedes in Suite+ angelegte oder gelöschte Asset wird an i-doit up weitergereicht,
- Anlage, Änderung und Löschung von Benutzern und Mandanten fließen in beide Richtungen (die zugehörigen Webhooks werden bei der Installation des Bridge-Add-ons registriert).

Der Button **Sync** in der Zeile eines Unternehmens verknüpft ein noch nicht verknüpftes Unternehmen (roter Balken) mit i-doit up.
Bei einem verknüpften Unternehmen (grüner Balken) ist der Button deaktiviert.

Übertragen wird ein Objekt nur, wenn es zu seiner Klasse einen passenden Asset-Typ in Suite+ gibt, zum Beispiel bei Servern, Clients, Switches, Räumen oder Klimaanlagen.
In Suite+ entsteht daraus ein Asset mit demselben Namen; als Herkunft des Assets ist i-doit up eingetragen.
Objekte, die schon vor dem Verbinden der Bridge existierten, überträgt das Verbinden allein nicht; das Widget zeigt sie als in Suite+ nicht verfügbar an (siehe unten).

Solange die Bridge verbunden ist, sollten Sie nie manuell synchronisieren müssen.
Sollte Ihr Mandant trotzdem aus dem Tritt geraten, wenden Sie sich an den i-doit-Support unter [help@i-doit.com](mailto:help@i-doit.com).

## Sprung zum Suite+-Objekt

Auf jeder [Objektdetailseite](../user/basics/object-details.md) verbindet ein Widget im rechten *Widgets*-Bereich das Objekt mit seinem Pendant in Suite+.

Existiert in Suite+ ein passendes Asset, zeigt das Widget den Button **In Suite+ öffnen**, der das Asset in einem neuen Tab öffnet.

![Das Widget „suite plus“ auf der Detailseite eines Objekts mit Suite+-Pendant: die Überschrift „suite plus“ mit dem Suite+-Logo, darunter der primäre Button „Open in Suite+“.](../img/admin/suite-plus-widget.png)

Ist noch kein Suite+-Asset zugeordnet (zum Beispiel weil das Objekt vor dem Verbinden der Bridge entstand und sein Create-Webhook nie gefeuert hat), zeigt das Widget stattdessen den Hinweis, dass das Objekt in Suite+ nicht verfügbar ist.

![Suite+-Widget auf einem Objekt ohne Suite+-Pendant, mit der Überschrift "suite plus" und der Platzhalter-Zeile "Object is not available in Suite+".](../img/admin/suite-plus-widget-unmapped.png)

Das Widget erscheint im rechten *Widgets*-Bereich der Objektdetailseite zusammen mit den anderen Widgets wie *Information* und *Verlauf*.
Sie können es wie jedes andere Widget verschieben, siehe [Objektdetailseite](../user/basics/object-details.md):

![Rechter Widgets-Bereich einer Klimaanlage mit Suite+-Pendant: unter der Überschrift „Widgets (5)“ folgen die Widgets Flows, Documents mit „No documents assigned to this object.“ und „Manage in DMS“, suite plus mit dem Button „Open in Suite+“, History mit der letzten Änderung und Information mit Name und Klasse.](../img/admin/suite-plus-widget-pane.png)

Die Gegenrichtung (Sprung vom Suite+-Asset zum i-doit-up-Objekt) bietet die Suite+-Seite über den Button *In i-doit up bearbeiten*; siehe die [Suite+-Dokumentation zur i-doit up Bridge](https://suiteplus-wikijs.i-doit.com/de/integration/i-doit-up-bridge).

## Was in welche Richtung fließt

| Richtung | Was fließt | Auslöser |
|---|---|---|
| **i-doit up → Suite+** | Objekt angelegt, Titel geändert, Objekt gelöscht. | i-doit-up-Webhooks. |
| **Suite+ → i-doit up** | Asset mit bekanntem Asset-Type angelegt → passendes Objekt in der entsprechenden Klasse. | Suite+-Asset-Events. |
| **Suite+-Löschung → i-doit up** | Eine Asset-Löschung kaskadiert nach i-doit up: das zugehörige Objekt wird entfernt und das Paar aus der Asset-ID-Map ausgetragen. | Suite+-Webhook. |
| **Mandanten-Lebenszyklus** | Anlage, Umbenennung oder Löschung eines Mandanten auf einer Seite wird auf der anderen gespiegelt (eine Löschung deaktiviert den Suite+-Mandanten). | Mandanten-Webhooks, registriert bei der Add-on-Installation. |

## Single Sign-On

Bei aktiver Bridge tauschen i-doit up und Suite+ Sitzungen automatisch aus:

- Wenn Sie i-doit up öffnen, während Sie in Suite+ angemeldet sind, werden Sie als der zugehörige i-doit-up-Benutzer angemeldet; Ihre i-doit-up-Rechte und -Berechtigungen gelten.
- Wenn Sie über das Widget [In Suite+ öffnen](#sprung-zum-suite-objekt) ein Suite+-Asset aufrufen, werden Sie in Suite+ als der zugehörige Benutzer angemeldet.

Konkret läuft das so: ein Klick auf *In Suite+ öffnen* öffnet einen neuen Tab im passenden Suite+-Workspace und übergibt ihm ein kurzlebiges, von der Bridge-Middleware ausgestelltes föderiertes JWT.

<!-- REVIEW (`cpm358`, 2026-12-10): das Subdomain-Muster der Suite+-Workspaces aus dem Satz oben entfernt, weil es einen internen Hostnamen nannte; das Muster für Kunden muss vom Suite+-Team kommen. -->

Suite+ tauscht das JWT gegen eine Sitzung und leitet auf die Asset-Detailseite weiter.
Einen zweiten Login-Bildschirm sehen Sie bei einem erfolgreichen Sprung nicht.

Existiert der i-doit-up-Benutzer auf der Suite+-Seite noch nicht, scheitert der Sprung: Suite+ liefert einen Authentication Error statt das Asset zu öffnen.
Der user-create-Webhook (registriert bei Installation der Bridge) hält Suite+ für neue Benutzer in step; betroffen sind also nur Benutzer, die bereits vor dem Verbinden der Bridge existierten.

## Sprache folgt dem Benutzer

Wenn ein Suite+-Benutzer eingebettete i-doit-up-Daten auf einer Suite+-Asset-Detailseite ansieht, wird der i-doit-up-Inhalt in der Suite+-Sprache des Benutzers gerendert.
Die Bridge übergibt bei jedem Datenabruf das Locale (zum Beispiel `_locale=de` oder `_locale=en`); unter [Profil](../user/basics/profile.md) finden Sie, wo die i-doit-up-Spracheinstellung lebt.

## Kategorien der Bridge

Die Bridge bringt eigene Kategorien für Daten aus Suite+ mit.
Sie stehen in den Einstellungen unter **CMDB-Konfiguration → Kategorien** in der Gruppe **Suite+**, zum Beispiel **Komponenten**, **Dienstleistungen**, **Suite-Software** und **Hardwaredetails**.
Weitere Kategorien enthalten Lieferantendetails, Details zu Stellenbeschreibungen, Informationsdetails, Details zu Organisationseinheiten und AKV-Details.

## Wenn der Suite+-Eintrag fehlt

Die Gruppe *Suite+* in der Seitenleiste kommt vom Bridge-Add-on.
Sie ist sichtbar, wenn das Add-on auf der Seite [Add-on-Verwaltung](addons.md) aktiviert ist und Sie das Recht **Manage settings** haben.
Die zugrunde liegende Verbindung (Endpunkt-URL, Credentials) wird *nicht* von dieser Seite aus konfiguriert.

## Siehe auch

- [Add-on-Verwaltung](addons.md): die Bridge wird als Add-on ausgeliefert.
- [Mandanten](tenants.md): jeder Mandant hat seine eigene Bridge.
- [Benachrichtigungen](../user/basics/notifications.md): hier erscheinen Bridge-Toasts.
- [Rechte und Berechtigungen](rights-and-permissions.md): regeln, wer die Suite+-Einstellungsseite öffnen darf.
- [Objektdetailseite](../user/basics/object-details.md): Host des Widgets *In Suite+ öffnen*.
- [Suite+-Anleitung zur i-doit-up-Einrichtung](https://suiteplus-wikijs.i-doit.com/de/integration/i-doit-up-einrichtung): Installation von i-doit up als Teil des Suite+ Bundles.
- [Suite+-Dokumentation zur i-doit up Bridge](https://suiteplus-wikijs.i-doit.com/de/integration/i-doit-up-bridge): die Suite+-Seite derselben Integration.
