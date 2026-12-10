# Zwischen Mandanten wechseln

Der **Mandantenwechsler** ist das Menü oben links auf jeder Seite, direkt rechts neben dem Logo.
Er zeigt den Namen des Mandanten, in dem Sie arbeiten, darunter die Beschriftung *Mandant*.
Alle Objekte, Klassen und Einstellungen, die Sie sehen, gehören zu diesem Mandanten.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`js/src/modules/TenantsSelect`, `modules/Errors/components/NoTenants.js`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Die Instanz hat nur den Mandanten „Default“; ein Wechsel wurde nicht ausprobiert. Ein Bild mit mehreren Mandanten würde die Liste besser zeigen. -->

![Der geöffnete Mandantenwechsler: das Suchfeld „Search tenant“, der Mandant „Default“ mit Häkchen, der Markierung „Default“ und der Objektanzahl 256, darunter nach einer Linie der Eintrag „Tenants settings“.](../../img/user/basics/tenant-switcher.png)

## Das Menü

Klicken Sie auf den Mandantennamen, um das Menü zu öffnen.
Es enthält:

| Element | Beschreibung |
|---|---|
| **Mandanten suchen** | Filtert die Liste nach dem Mandantennamen. Passt nichts, zeigt das Menü *Keine Mandanten gefunden*. |
| Mandantenliste | Alle Mandanten, denen Ihr Benutzerkonto zugewiesen ist, nach Namen sortiert. Der aktive Mandant hat ein Häkchen. Ihr Standardmandant ist mit **Default** markiert. Die Zahl rechts ist die Anzahl der Objekte im Mandanten. |
| **Mandanteneinstellungen** | Öffnet **Einstellungen > Administration > Mandanten**. Erscheint nur mit dem Recht **Mandanten > Verwalten**. Siehe [Mandanten](../../admin/tenants.md). |

Das Menü erscheint auch, wenn Sie nur einem Mandanten zugewiesen sind; es listet dann nur diesen.

## Mandanten wechseln

1. Klicken Sie oben links auf den Mandantennamen.
2. Geben Sie bei Bedarf einen Teil des Namens in **Mandanten suchen** ein.
3. Klicken Sie auf den Mandanten, in dem Sie arbeiten möchten.

i-doit up lädt den [Finder](../finder/finder.md) des gewählten Mandanten.
Jedes Objekt gehört zu einem Mandanten, daher zeigt der Finder nun die Objekte des gewählten Mandanten.

## Standardmandant

Jeder Benutzer hat einen **Standardmandanten**, der bei der Anmeldung automatisch gewählt wird.
Ein Administrator legt ihn im Feld **Standardmandant** des Benutzers fest, siehe [Mandanten](../../admin/tenants.md#standardmandant) und [Benutzerverwaltung](../../admin/user-management.md).

## Kein Mandant zugewiesen

Ist Ihr Benutzerkonto keinem Mandanten zugewiesen, zeigt der Wechsler **Keine Mandanten**.
Menü und Seite zeigen *Kein Mandant zugewiesen* und *Ihr Benutzerkonto ist keinem Mandanten zugewiesen, daher können Sie auf keine Objekte zugreifen.*

- Mit dem Recht, Mandanten zu verwalten, sehen Sie zusätzlich *Gehen Sie zu den Einstellungen oder wenden Sie sich für weitere Unterstützung an Ihren Administrator.* und den Eintrag **Mandanteneinstellungen**.
- Ohne dieses Recht sehen Sie *Wenden Sie sich für weitere Unterstützung an Ihren Administrator.*

Ein Administrator muss Sie mindestens einem Mandanten zuweisen, bevor Sie mit Objekten arbeiten können.

## Weiterführende Informationen

- [Mandanten](../../admin/tenants.md), Mandanten anlegen und Benutzer zuweisen
- [Obere Leiste](top-bar.md)
- [Ihr Profil](profile.md)
