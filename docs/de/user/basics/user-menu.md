# Benutzermenü

Das **Benutzermenü** öffnet sich, wenn Sie in der [oberen Leiste](top-bar.md) ganz rechts auf den runden Avatar klicken.
Es führt zu den Einstellungen, zum Feedback-Formular und zur Abmeldung.

<!-- REVIEW (`cpm358`, 2026-12-10): für i-doit up 4.0 überarbeitet aus dem Code von `4.0.0-rc.5` (`js/src/modules/User/containers/UserMenu.js`, `modules/Whitelabel/useBranding.ts`, `components/Avatar`) und der Doku-Instanz (4.0.0-rc.4, 10.12.2026). Entfernt: die Aussage, die Farbe des Avatars werde je Konto erzeugt (der Avatar hat immer die Markenfarbe), und dass es Logout nirgends sonst gebe (für die mobile Ansicht nicht geprüft). -->

![Das geöffnete Benutzermenü unter dem Avatar mit den Einträgen Give feedback (Stern-Symbol), Settings (Zahnrad-Symbol) und, durch eine Linie getrennt, Logout.](../../img/user/basics/user-menu.png)

## Der Avatar

Der Avatar zeigt den ersten Buchstaben des Namens Ihres Benutzerkontos als Großbuchstaben, zum Beispiel **A** für *admin*.
Seine Farbe ist für alle Benutzer gleich.

## Einträge

| Eintrag | Funktion |
|---|---|
| **Feedback geben** | Öffnet die Feedback-Umfrage von i-doit up in einem neuen Browser-Tab. Mit dem [Whitelabeling](../../admin/whitelabeling.md) kann ein Administrator den Eintrag umbenennen, auf eine andere Adresse lenken oder ausblenden. |
| **Einstellungen** | Öffnet die Übersicht der **Einstellungen** (`/settings/`). |
| **Add-ons** | Öffnet den alten Add-on-Bereich. Erscheint nur, wenn dieser Bereich auf dem Server eingeschaltet ist (`DOCU_LEGACY_ADDONS_ENABLED`); in einer Standardinstallation fehlt der Eintrag. Add-ons verwalten Sie unter **Einstellungen > Administration > Add-on-Verwaltung**, siehe [Add-on-Verwaltung](../../admin/addons.md). |
| **Abmelden** | Beendet Ihre Sitzung. Die Anmeldeseite zeigt dann *Sie haben sich erfolgreich abgemeldet. Bis bald!* |

## Der Bereich Settings

**Einstellungen** öffnet eine Seite mit einer Seitenleiste.
Welche Einträge Sie sehen, hängt von Ihren Rechten ab; ein Benutzer ohne administrative Rechte sieht nur **Übersicht** und **Profil**.

| Gruppe | Einträge | Dokumentation |
|---|---|---|
| — | **Übersicht** | |
| **Einstellungen** | **Profil** | [Ihr Profil](profile.md) |
| **CMDB-Konfiguration** | **Kollektionen**, **Klassen**, **Kategorien**, **Beziehungen** | [Klassen und Kollektionen verwalten](../../admin/class-collection-management.md), [Benutzerdefinierte Kategorien erstellen](../../admin/custom-categories.md), [Beziehungen](relations.md) |
| **Benutzerverwaltung** | **Benutzer**, **Benutzergruppen**, **Rollen**, **Rechte**, **Berechtigungen** | [Benutzerverwaltung](../../admin/user-management.md), [Rechte und Berechtigungen](../../admin/rights-and-permissions.md), [Berechtigungen](../../admin/permissions.md) |
| **Administration** | **Exportieren**, **Mandanten**, **Zwei-Faktor-Authentifizierung**, **Whitelabeling**, **Add-on-Verwaltung**, **Lizenzen** | [Daten exportieren](../../admin/export-data.md), [Mandanten](../../admin/tenants.md), [Zwei-Faktor-Authentifizierung](../../admin/two-factor-authentication.md), [Whitelabeling](../../admin/whitelabeling.md), [Add-on-Verwaltung](../../admin/addons.md), [Lizenzen](../../admin/licenses.md) |

<!-- REVIEW (`cpm358`, 2026-12-10): Die Seitenleiste wurde für den Benutzer admin auf der Doku-Instanz abgelesen. Dass ein Benutzer ohne administrative Rechte nur Overview und Profile sieht, folgt aus den Routenrechten im Code (die Profil-Route hat kein Recht, die übrigen Einstellungsrouten haben eines); mit einem zweiten Benutzer nicht geprüft, weil das Anlegen ein Schreibvorgang wäre. -->

## Menü bedienen

- Klicken Sie auf den Avatar oder setzen Sie den Fokus darauf und drücken Sie **Enter** oder die Leertaste, um das Menü zu öffnen und zu schließen.
- Das Menü schließt sich, wenn Sie einen Eintrag wählen, außerhalb klicken oder **Esc** drücken.

## Weiterführende Informationen

- [Obere Leiste](top-bar.md)
- [Ihr Profil](profile.md)
- [Whitelabeling](../../admin/whitelabeling.md)
