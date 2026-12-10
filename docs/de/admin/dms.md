# DMS-Add-on

<!-- REVIEW (`cpm358`, 2026-12-10): neu, aus dem DMS-Add-on 2.0.0-rc.2 (DMS-Faktenblatt von `cpm44`, Abschnitt 4) und der Doku-Instanz (i-doit up 4.0.0-rc.4, DMS 2.0.0-rc.2, 10.12.2026). Die Lizenzierung des DMS-Add-ons im Shop ist offen (Martin). Das registrierte Manifest meldet die Version 0.1.0, obwohl das Add-on 2.0.0-rc.2 ist. -->

Das DMS-Add-on verbindet i-doit up mit dem i-doit DMS.
Es bringt die Seite **Add-ons > DMS**, die Insel **Dokumente** und das Widget **Documents** für alle Objektklassen mit.
Wie Benutzer mit Dokumenten arbeiten, steht unter [Dokumente (DMS)](../user/dms.md).

## Add-on aktivieren

Das DMS-Add-on steht auf der Seite **Add-on-Verwaltung** als **DMS Add-on** von i-doit.
Aktivieren Sie es dort, siehe [Add-on-Verwaltung](addons.md).

## Recht Access DMS

Das Add-on bringt ein Recht mit: **Access DMS** im Rechtebereich des Add-ons.
Benutzer ohne dieses Recht sehen weder den Menüeintrag noch die Insel oder das Widget.

Beim Registrieren oder Aktivieren des Add-ons erhält die Administratorrolle **Access DMS** automatisch.
Vergeben Sie das Recht an alle weiteren Benutzer, Gruppen oder Rollen, die mit Dokumenten arbeiten, siehe [Rechte und Berechtigungen](rights-and-permissions.md).

!!! note "Registrierung über die Konsole"
    Wird das Add-on mit dem Konsolenbefehl `docu:addons:register` registriert, erhält die Administratorrolle das Recht nicht automatisch.
    Vergeben Sie es dann von Hand.

## Benutzer im DMS

i-doit up meldet seine Benutzer automatisch im DMS an.
Beim ersten Besuch legt das DMS ein Konto mit der E-Mail-Adresse des i-doit-up-Benutzers an.
Diese Konten sind normale DMS-Benutzer; Administratorrechte in i-doit up machen einen Benutzer nicht zum Administrator im DMS.

Den Zugriff auf Dokumente und Ordner verwalten Sie im DMS mit **Zugriff verwalten**, siehe die DMS-Dokumentation.

<!-- REVIEW (`cpm358`, 2026-12-10): „normale DMS-Benutzer“ ist ein Schluss aus dem Code (`IsSuperAdmin` wird in `sso.service.ts` nicht gesetzt), im DMS nicht geprüft. -->

## Selbst betriebene Instanzen

<!-- REVIEW (`cpm358`, 2026-12-10): Das Folgende stammt aus der TechOps-Dokumentation des DMS (`docs/techops-client-registration.md` in `v2.0.0-rc.2`). Ob Kunden mit selbst betriebener Instanz das DMS selbst betreiben und welche Befehle sie bekommen, ist offen (Martin). -->

Das Add-on läuft als eigener Dienst neben dem DMS.
Es braucht ein Dienst-Token des DMS:

1. Legen Sie das Token im DMS mit `node dist/create-service-token --name i-doit-up-addon --if-missing` an.
2. Übergeben Sie es dem Add-on mit `node dist/set-service-token` (das Token wird von der Standardeingabe gelesen).

Um Dokumente zwischen Suite+ und i-doit up zu teilen, verbinden Sie die beiden Instanzen im DMS mit `node dist/link-instances.js --suite-plus-instance-id … --idoit-up-instance-id …`.
Die Verbindung wirkt nach etwa 60 Sekunden.

## Weiterführende Informationen

- [Dokumente (DMS)](../user/dms.md)
- [Add-on-Verwaltung](addons.md)
- [Rechte und Berechtigungen](rights-and-permissions.md)
- [Suite+-Brücke](suite-plus.md)
