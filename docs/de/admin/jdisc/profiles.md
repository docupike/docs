# JDisc-Sync- und Matching-Profile

Jeder JDisc-Sync verwendet zwei Profile: ein Sync-Profil und ein Matching-Profil.
Diese Seite beschreibt die Vorgabeprofile, wie Sie Sync-Profile und Matching-Profile bearbeiten und wie Sie Sync-Profile exportieren und importieren.
Wie Sie damit einen Sync starten, beschreibt [JDisc-Geräte synchronisieren](syncs.md).

## Wo Sie die Profile finden

Die JDisc-Einstellungen sind Teil der Einstellungen von i-doit up.
Öffnen Sie das Benutzermenü, wählen Sie **Einstellungen** und suchen Sie die Gruppe **JDisc** unten in der linken Seitenleiste:

-   **Sync Profile** legt fest, welche JDisc-Geräte in welche Klasse von i-doit up synchronisiert werden.
    Dafür ist das Recht **Manage sync profiles** nötig.
-   **Matching Profile** legt fest, wie ein JDisc-Gerät als Objekt erkannt wird, das in i-doit up bereits existiert.
    Dafür ist das Recht **Manage matching profiles** nötig.

Sie sehen nur die Bereiche, für die Sie das Recht haben.
Die Schaltflächen **Synchronisierungsprofile** und **Matching-Profile** auf einer Bridge-Seite öffnen dieselben Bereiche in einem neuen Tab.

## Vorgabeprofile

Wenn das Add-on registriert wird, legt es zwei Profile an, damit der erste Sync ohne weitere Einrichtung funktioniert: **Preset Sync Profile** und **Preset Matching Profile**.
Beide sind in ihren Listen als **Vorgabe** markiert.
Es sind gewöhnliche Profile: Sie bearbeiten, duplizieren oder löschen sie wie jedes andere.
Wenn eine Liste kein Profil mehr enthält, zeigt sie **Vorgabeprofil anlegen**, das das Profil erneut anlegt.

Im **Preset Sync Profile** ist jede Einstellung eingeschaltet:

-   Jeder verfügbare Informationsbereich, mit den vorgeschlagenen Zuordnungen dieser Bereiche.
-   Jede Kategorie.
-   Jeder Benutzertyp auf dem Tab **Benutzer**.
-   Der Softwarefilter **Limit für Softwareobjekte** mit 100.

Was ein Update des Add-ons mitbringt, etwa neue Kategorien oder neue vorgeschlagene Zuordnungen, wird dem **Preset Sync Profile** einmal hinzugefügt.
Eine Kategorie, die Sie danach ausschalten, oder ein Bereich, den Sie danach abwählen, bleibt aus.

Das **Preset Matching Profile** vergleicht die Seriennummer, die MAC-Adressen und den Objekttitel mit Klasse, in dieser Reihenfolge, wobei die IP-Adressen zwischen Kandidaten entscheiden.

Software und Benutzer erzeugen viele Objekte, prüfen Sie also vor dem ersten Sync die Schätzung oder wählen Sie diese Bereiche im Profil ab.

### Welches Profil vorausgewählt ist

Der Dialog zum Starten eines Syncs, die Matching-Vorschau und **Jetzt synchronisieren** im Objekt-Widget wählen das Profil vor, das Sie zuletzt in diesem Browser gewählt haben.
Wurde es gelöscht oder haben Sie nie eines gewählt, ist das Vorgabeprofil vorausgewählt, und gibt es keines, das erste Profil.
Geplante Syncs behalten die Profile, mit denen sie gespeichert wurden.

## Sync-Profile

Ein Sync-Profil legt fest, welche JDisc-Geräte synchronisiert werden und in welcher Klasse von i-doit up jedes von ihnen landet.
Sie können mehrere haben, zum Beispiel eines für alle Geräte und eines nur für Server.
Der Bereich **Sync Profile** listet Ihre Sync-Profile.
Klicken Sie auf **Neues Profil**, um eines anzulegen, auf den Stift, um eines zu bearbeiten, oder auf das Kopiersymbol, um eines zu duplizieren.

Der Editor zeigt jeweils einen Bereich, den Sie über die Tabs oben wählen:

-   **Allgemein**: der Name, der eindeutig sein muss, und eine optionale Beschreibung.
-   **Informationsbereiche**: die Informationsbereiche, je eine Karte.
-   **Gerätezuordnung**: in welche Klasse von i-doit up jeder JDisc-Gerätetyp synchronisiert wird.
-   **Kategorien**: welche Kategorien der Sync für jedes Gerät schreibt.
-   **Softwarefilter**: nur sichtbar, solange der Software-Bereich ausgewählt ist.
-   **Benutzer**: nur sichtbar, solange der Benutzer-Bereich ausgewählt ist.

Für die meisten Profile brauchen Sie nur **Allgemein** und **Informationsbereiche**: Die ausgewählten Bereiche bringen vorgeschlagene Zuordnungen mit, die in den meisten Fällen passen.
**Speichern** speichert das Profil, und Sie bleiben im Editor.

Die Gerätetypen, Anzahlen und Benutzer, die der Editor zeigt, werden alle 6 Stunden über eine Online-Bridge aus JDisc gelesen.
Bei mehreren Online-Bridges wählt **Vorschaudaten aus**, von welcher Bridge die Vorschauen lesen, und **Daten neu laden** liest sie erneut.

### Informationsbereiche

Jeder Informationsbereich ist ein fester Satz von Regeln für eine Gruppe von JDisc-Gerätetypen, zum Beispiel **Server und Clients**, **Virtualisierung**, **Netzwerkgeräte**, **Speichersysteme**, **Drucker und Peripherie**, **Mobilgeräte**, **Telefonie**, **Strom und Gebäudetechnik**, **Audio, Video und Überwachung**, **Appliances** und **Industrie- und Gebäudeautomation**.
Klicken Sie auf eine Karte, um sie auszuwählen, und erneut, um sie abzuwählen.

Einige Bereiche tun mehr, als Geräte zuzuordnen:

-   **Software und Softwarezuweisungen** synchronisiert die installierten Anwendungen als Objekte **Application** und ordnet sie den Geräten zu.
    Die Auswahl wählt auch **Server und Clients** und **Virtualisierung** aus.
-   **Benutzer** synchronisiert die Benutzer, die JDisc kennt, als Personen.
-   **Cloud** und **Container** brauchen Klassen, die das Add-on anlegt, siehe [JDisc-Objekte und Widget](objects.md#klassen-und-kategorien).
-   **Verkabelung und Ports** synchronisiert die Netzwerkports der Geräte und die Kabelverbindungen zwischen ihnen.

i-doit up hat für viele kleine Geräte und Zubehörteile keine Klasse, daher erhalten mehrere von ihnen die allgemeine Klasse **Appliance**.
Ändern Sie die Klasse einer solchen Zuordnung, wenn Sie eine bessere haben, oder wählen Sie den Bereich ab, wenn Sie diese Geräte nicht in i-doit up haben möchten.

### Gerätezuordnung

Für jeden Gerätetyp eines ausgewählten Bereichs erscheint eine Zuordnung zur am besten passenden Klasse von i-doit up, zum Beispiel Server zu Server oder Printer zu Printer.
Jede Zuordnung zeigt den JDisc-Gerätetyp, seinen Informationsbereich, den Betriebssystemfilter, die Klasse von i-doit up, den Standort und die Lebenszyklusphase.

-   Zuordnungen mit **Vorgeschlagen** stammen aus den ausgewählten Informationsbereichen.
    Sie lassen sich nicht bearbeiten oder entfernen, aber **Als eigene Zuordnung duplizieren** legt darüber eine bearbeitbare Kopie an.
-   Eigene Zuordnungen sind die, die Sie hinzufügen oder duplizieren, und Sie können sie frei ändern und entfernen.
-   **Zuordnung hinzufügen** ordnet einen beliebigen JDisc-Gerätetyp zu, nicht nur die vorgeschlagenen.
-   **Auf vorgeschlagene Zuordnung zurücksetzen** ersetzt alle Zuordnungen durch die Vorschläge für die ausgewählten Bereiche.

Die Liste wird von oben nach unten geprüft, und die erste passende Zuordnung bestimmt die Klasse.
Setzen Sie Zuordnungen ohne Filter unter die gefilterten desselben Gerätetyps, zum Beispiel:

-   Desktop, Filter `^Linux.*`, zu Server.
-   Desktop, Filter `^Windows.*`, zu Client.
-   Desktop, ohne Filter, zu Client für alle übrigen Desktops.

Der Betriebssystemfilter ist ein regulärer Ausdruck, der ohne Rücksicht auf Groß- und Kleinschreibung mit dem Betriebssystemnamen verglichen wird, den JDisc meldet.
Ein leerer Filter passt zu jedem Betriebssystem.
Gerätetypen ohne Zuordnung werden nicht synchronisiert.

Die Spalte **Hinweise** markiert Zuordnungen, die Aufmerksamkeit brauchen:

-   **Ersatzklasse**: Keine Klasse von i-doit up passt, daher verwendet die Zuordnung Client.
    Prüfen Sie diese Zuordnungen.
-   **JDisc unbekannt**: Keine Bridge kennt den Gerätetyp der Zuordnung, zum Beispiel weil er bei einem JDisc-Update umbenannt wurde.
-   **Standort fehlt** oder **Lebenszyklusphase fehlt**: Der gewählte Standort oder die gewählte Lebenszyklusphase existiert in i-doit up nicht mehr.

Eine Zuordnung kann auch den **Standort** und die **Lebenszyklusphase** der Objekte setzen, die sie synchronisiert.
Beides wird gesetzt, wenn der Sync ein Objekt anlegt, und vorhandene Objekte behalten, was Sie in i-doit up gesetzt haben.
Wählen Sie **Bei jeder Synchronisierung auch bei vorhandenen Objekten überschreiben**, um den Wert auch in vorhandene Objekte zu schreiben.

JDisc führt Container und Pods als eigene Gerätetypen.
Das Add-on synchronisiert sie nicht als Objekte: Container werden zu Einträgen der Kategorie **Containers** auf ihrem Host, und Pods werden zu Einträgen der Kategorie **Pods** auf ihrem Kubernetes-Workload.
Geräte, die JDisc nicht identifizieren konnte, erhalten keine vorgeschlagene Zuordnung.
Geben Sie JDisc die Zugangsdaten für diese Geräte, damit sie nach der nächsten Discovery ihren richtigen Gerätetyp erhalten.

### CMDB-Struktur prüfen

Der Sync schreibt eine Kategorie nur in Objekte, deren Klasse sie hat.
**CMDB-Struktur prüfen** auf dem Tab **Gerätezuordnung** listet die Klassen, in die das Profil schreibt, mit den Kategorien, die ihnen fehlen, damit Sie sie zuweisen können.
Das Add-on ändert die Kategorien einer vorhandenen Klasse nie von selbst.

### Kategorien

Der Tab **Kategorien** legt fest, welche Kategorien der Sync für jedes Gerät schreibt, zum Beispiel Modell, CPU, Arbeitsspeicher, Hostadresse, Hostname, Netzwerkports und Betriebssystem.
Das Info-Symbol jeder Kategoriekarte nennt, was die Kategorie aus JDisc übernimmt.
Einige Kategorien legen eigene Objekte an:

-   **Betriebssystem** legt je Familie und Version ein Objekt der Klasse Operating system an.
-   **Netze** legt je Netz, das JDisc kennt, ein Objekt der Klasse Network an.
-   **Kubernetes** legt bei Syncs aller Geräte Objekte für die Kubernetes-Cluster, -Namespaces und -Workloads an, die JDisc kennt.
-   **Kontakte (Hauptbenutzer)** schreibt die Hauptbenutzer eines Geräts als Kontakte mit der Rolle User.
    Dafür ist der Benutzer-Bereich nötig.
-   **Benutzerkonten** schreibt die lokalen und die Systemkonten eines Geräts als Einträge auf das Gerät selbst.

Wenn die Abfrage in JDisc eingeschaltet ist, findet JDisc End-of-Life-Daten für Betriebssysteme und Anwendungen.
Der Sync schreibt die Daten und einen Support-Status (Supported, Security only, End of life oder Unknown) in **Installed OS** und **Installed software**.
Der Status wird für den Tag des Syncs berechnet.

### Softwarefilter

Wenn der Software-Bereich ausgewählt ist, begrenzen drei Filter auf dem Tab **Softwarefilter** die Anwendungen:

1.  **Whitelist** behält die passenden Namen, zum Beispiel `Microsoft *`.
    Eine leere Liste behält alle Anwendungen.
2.  **Blacklist** entfernt die passenden Namen, zum Beispiel `lib*` oder `*-dev`, um Linux-Bibliotheken und Entwicklungspakete auszulassen.
3.  **Limit für Softwareobjekte** behält nur die angegebene Anzahl der übrigen Anwendungen, die auf den meisten Geräten installierten zuerst.
    Lassen Sie das Feld für kein Limit leer, oder geben Sie 1 bis 10.000 ein.

Ausgelassene Anwendungen werden weder als Objekte **Application** angelegt noch einem Gerät zugeordnet.
Um viele Werte auf einmal hinzuzufügen, klicken Sie auf den Pfeil von **Hinzufügen**, dann auf **Mehrere hinzufügen**, und fügen Sie die Werte zeilenweise ein.

### Benutzer

Wenn der Benutzer-Bereich ausgewählt ist, legt der Tab **Benutzer** fest, welche Arten von JDisc-Benutzern der Sync als Personen schreibt, zum Beispiel Benutzer von Microsoft Entra ID, Verzeichnisbenutzer (Active Directory, LDAP) oder die Benutzer eines Cloud-Diensts wie Amazon Web Services.
Ein Badge auf jeder Karte nennt, wie viele aktivierte Benutzer dieses Typs JDisc hat.
Ein Benutzer wird über die E-Mail-Adresse, dann über den Namen als vorhandene Person erkannt.
Deaktivierte Benutzer werden nicht angelegt, und Benutzer werden nur bei einem Sync aller Geräte synchronisiert.

## Sync-Profile exportieren und importieren

Sync-Profile lassen sich in einer Datei speichern und in dasselbe oder ein anderes i-doit up einlesen, zum Beispiel um sie von einem Test- in ein Produktivsystem zu übertragen.
Dafür brauchen Sie das Recht **Manage sync profiles**.

-   **Export**: Wählen Sie die Profile in der Liste **Sync Profile** aus und klicken Sie auf **Auswahl exportieren**.
-   **Import**: Klicken Sie auf **Importieren** und wählen Sie die Datei, eine `.json`-Datei mit bis zu 1 MB.
    Bevor etwas gespeichert wird, listet der Dialog jedes Profil der Datei mit dem auf, was der Import tun wird.

Existiert ein Profil mit demselben Namen, wählen Sie **Als neue Profile importieren** oder **Vorhandene Profile ersetzen**.
Beim Ersetzen bleiben der Name des vorhandenen Profils, seine Eigenschaft als Vorgabe und seine geplanten Syncs erhalten.
Klassen werden über ihre ID oder ihren Titel wiedergefunden, Standorte und Lebenszyklusphasen über ihren Titel.
Ein importiertes Profil wird nie zur Vorgabe.
Eine Liste fasst bis zu 200 Profile.

## Matching-Profile

Ein Matching-Profil legt fest, ob ein JDisc-Gerät ein Objekt ist, das in i-doit up bereits existiert.
Ist das der Fall, wird das vorhandene Objekt aktualisiert, sonst wird ein neues Objekt angelegt.
So werden Dubletten vermieden.

Der Editor hat diese Abschnitte: **Allgemein**, **Abgleichsmerkmale**, **Gerätefamilien**, **Blacklist** und **Weitere Optionen**.

### Abgleichsmerkmale

Die eingeschalteten Merkmale werden von oben nach unten geprüft:

| Merkmal | Gut zu wissen |
| --- | --- |
| Seriennummer | Sehr zuverlässig bei physischer Hardware, bei virtuellen Maschinen oft fehlend oder instabil. |
| MAC-Adresse | Zuverlässig bei physischen Netzwerkkarten. Virtuelle, VPN-, Docker- und Hyper-V-Adapter werden ignoriert. |
| Objekttitel + Objektklasse | Der Gerätename und seine Klasse in i-doit up müssen beide übereinstimmen. Ein kurzer Name passt zu seinem vollständigen Namen, zum Beispiel `srv01` und `srv01.example.com`. |
| IP-Adresse | Ändert sich mit der Zeit und wird wiederverwendet, daher dient sie nur zur Entscheidung zwischen Kandidaten und passt nie allein. |

Das erste Merkmal, das genau ein Objekt findet, entscheidet.
Findet es mehrere Objekte, grenzen die folgenden Merkmale sie ein.
Bleiben dann noch mehrere Objekte übrig, entscheidet das Objekt, das sich das Add-on für das Gerät gemerkt hat.
Ohne einen solchen Eintrag ist das Gerät **Mehrdeutig** und wird übersprungen.
Ändern Sie die Reihenfolge mit den Pfeil-Schaltflächen oder per Ziehen, und schalten Sie Merkmale über das Kontrollkästchen ein oder aus.
Mindestens ein Merkmal muss eingeschaltet sein.

### Gerätefamilien

-   **Hardware und virtuelle Maschinen** werden über die Reihenfolge der Abgleichsmerkmale abgeglichen, dann über das Objekt, das sich das Add-on für das Gerät gemerkt hat.
-   **Cloud-Ressourcen** werden über die ID abgeglichen, die ihnen der Cloud-Anbieter gibt, solange **Cloud-Ressourcen über ihre JDisc-Ressourcen-ID erkennen** eingeschaltet ist, was der Standard ist.
-   **Kubernetes-Dienste** werden über ihre Kubernetes-UID abgeglichen, solange **Kubernetes-Dienste über ihre JDisc-Ressourcen-ID erkennen** eingeschaltet ist, was der Standard ist.

### Blacklist und weitere Optionen

Platzhalterwerte wie "To be filled by O.E.M." oder "N/A" werden immer ignoriert.
Ergänzen Sie Werte, die viele Ihrer Geräte gemeinsam haben, denn sie würden verschiedene Geräte fälschlich zusammenführen:

-   **Seriennummern-Blacklist**: bis zu 500 Seriennummern.
-   **MAC-Adressen-Blacklist**: bis zu 500 MAC-Adressen in jeder üblichen Schreibweise.

Unter **Weitere Optionen** schalten Sie **Private IP-Adressen ignorieren** ein, wenn dieselben privaten Bereiche (10.x, 172.16 bis 31.x, 192.168.x) an mehreren Standorten verwendet werden.

### Matching-Vorschau

**Vorschau** neben dem Titel des Profils zeigt, was ein Sync mit den aktuellen Einstellungen tun würde, einschließlich ungespeicherter Änderungen, ohne etwas in i-doit up zu ändern.
Wählen Sie eine Online-Bridge und ein Sync-Profil.
**Ergebnis** zeigt je Gerät, ob der Sync ein vorhandenes Objekt **Aktualisieren**, ein neues **Anlegen** oder es als **Mehrdeutig** überspringen würde.
**Erkannt über** nennt das Merkmal, das das Objekt gefunden hat, und **Nur was Aufmerksamkeit braucht** behält die Geräte, deren Klasse abweicht, und die mehrdeutigen.

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [JDisc-Geräte synchronisieren](syncs.md)
-   [JDisc-Objekte und Widget](objects.md)
-   [JDisc-Rechte](rights.md)
