# Dokumente (DMS)

<!-- REVIEW (`cpm358`, 2026-12-10): neu, geschrieben aus dem DMS-Add-on 2.0.0-rc.2 (DMS-Faktenblatt von `cpm44`, Repository `synetics/dms` auf `v2.0.0-rc.2`) und geprüft auf der Doku-Instanz (i-doit up 4.0.0-rc.4 mit DMS 2.0.0-rc.2, 10.12.2026). Die Anbindung an i-doit up gibt es nur in DMS 2.0.0-rc.2, nicht im veröffentlichten DMS 1.2.1. Die Funktionen des DMS selbst (Teilen, Freigaben, Versionen, Vorlagen) beschreibt die DMS-Dokumentation; ob i-doit up darauf verlinkt, ist offen. Die deutschen Bezeichnungen im eingebetteten DMS stammen aus `apps/frontend/src/i18n/de.ts` (Faktenblatt), die Oberfläche wurde nur auf Englisch angesehen. -->

Mit dem DMS-Add-on legt i-doit up Dokumente wie Verträge, Handbücher und Zertifikate ab und ordnet sie Objekten zu.
Die Dokumente liegen im i-doit DMS, dem Dokumentenmanagementsystem, das auch Suite+ verwendet.
Diese Seite erklärt, wo Sie die Dokumente in i-doit up finden und wie Sie sie einem Objekt zuordnen.

## Voraussetzungen

- Ein Administrator hat das DMS-Add-on installiert und aktiviert, siehe [DMS-Add-on](../admin/dms.md).
- Sie haben das Recht **Access DMS**.
    Ohne dieses Recht blendet i-doit up Menüeintrag, Widget und Insel aus und zeigt _Sie haben keinen Zugriff auf DMS. Bitten Sie einen Administrator um das Recht „Access DMS“._

## Alle Dokumente: Add-ons > DMS

Öffnen Sie im Hauptmenü **Add-ons > DMS**.
Die Seite zeigt das DMS mit **Dateien & Ordner**:

![Die Seite DMS in i-doit up. Unter dem Hauptmenü rechts der Button „Manage in DMS“, darunter „Files & Folders“ mit den Buttons Upload, Link und Folder, einem Filterfeld und einer Liste mit zwei PDF-Dokumenten in den Spalten Name, AI, Modified, Type, Size, Authors, Access und Actions.](../img/user/dms-page.png)

- **Hochladen** lädt eine oder mehrere Dateien hoch.
- **Link** speichert einen Link auf eine Webseite oder ein Online-Dokument.
- **Ordner** legt einen Ordner an.

Innerhalb von i-doit up läuft das DMS ohne eigene Navigation und Kopfzeile.
**In DMS verwalten** öffnet das vollständige DMS in einem neuen Browser-Tab, zum Beispiel für Vorlagen, Freigaben oder die Verwaltung des DMS.
Sie sind dort automatisch mit Ihrem i-doit-up-Benutzer angemeldet.

<!-- REVIEW: Welche Funktionen des vollständigen DMS (Freigaben, Vorlagen, Admin-Seiten) ein i-doit-up-Benutzer nutzen kann, hängt von der DMS-Rolle ab; i-doit-up-Benutzer werden im DMS als normale Benutzer angelegt (Code `apps/i-doit-up-addon-backend/src/sso/sso.service.ts`, Schluss aus dem Code, im DMS nicht geprüft). -->

## Dokumente eines Objekts

### Insel Dokumente

Öffnen Sie ein Objekt und klicken Sie in der linken Seitenleiste auf **Inseln > Dokumente**.
Die Insel zeigt die Dokumente, die dem Objekt zugeordnet sind:

![Die Insel „Documents“ auf der Objektseite eines Servers. Über der Liste die Buttons Upload, Link, Folder und Assign documents, rechts ein Filterfeld und „2 Documents“. Die Liste zeigt zwei PDF-Dateien mit Änderungsdatum, Typ, Größe, Autor und Zugriff.](../img/user/dms-island.png)

- Dateien, Links und Ordner, die Sie hier mit **Hochladen**, **Link** oder **Ordner** anlegen, werden dem Objekt automatisch zugeordnet.
- **Dokumente zuordnen** ordnet Dokumente zu, die schon im DMS liegen.
- Das Augen-Symbol öffnet eine Vorschau, das Pfeil-Symbol öffnet das Dokument.

### Widget Documents

Das Widget **Documents** listet im Widget-Bereich jeder Objektseite die Dokumente des Objekts.
**In DMS verwalten** öffnet das vollständige DMS.
Ohne zugeordnete Dokumente zeigt das Widget _No documents assigned to this object._

![Das Widget „Documents“ im Widget-Bereich eines Objekts: zwei PDF-Dateien mit ihrer Größe und der Button „Manage in DMS“.](../img/user/dms-widget.png)

Wie Sie das Widget ein- oder ausblenden, steht unter [Objektdetails](basics/object-details.md).

<!-- REVIEW: Der Titel des Widgets und der Hinweis ohne Dokumente sind im Add-on nicht übersetzt (Bundle des Add-ons, 10.12.2026). Auf der Doku-Instanz zeigte das Widget neue Dokumente erst nach dem Neuladen der Seite. -->

## Gemeinsame Dokumente mit Suite+

Wenn Ihre Organisation auch Suite+ nutzt, kann ein Administrator das DMS beider Produkte verbinden.
Dann arbeiten beide Seiten mit denselben Dokumenten:

- Ein Dokument, das Sie in i-doit up einem Objekt zuordnen, erscheint auch am passenden Asset in Suite+, und umgekehrt.
    Objekt und Asset werden über die Referenz zugeordnet, die die [Suite+-Brücke](../admin/suite-plus.md) speichert.
- Wer ein Dokument sehen oder ändern darf, entscheidet das DMS, nicht die Rechte in i-doit up oder Suite+.

<!-- REVIEW: aus dem DMS-Faktenblatt, Abschnitt 4.4 (`docs/techops-client-registration.md:66-89`, Commits 0ba48a8, 81edfa8, 9e57f1b in `v2.0.0-rc.2`); nicht auf einer Instanz mit Suite+ getestet. Ob und wie Kunden die Verbindung beantragen, ist offen (Martin). Suite+-Teil der Dokumentation: `cpm44`. -->

## Weiterführende Informationen

- [DMS-Add-on](../admin/dms.md)
- [Welten und Inseln](worlds-and-islands.md)
- [Objektdetails](basics/object-details.md)
- [Suite+-Brücke](../admin/suite-plus.md)
