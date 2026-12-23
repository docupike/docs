# JDisc-Objekte und Widget

Die Objekte, die ein Sync schreibt, sind gewöhnliche i-doit-up-Objekte, die als aus JDisc stammend markiert sind.
Diese Seite beschreibt das Tag und das Widget dieser Objekte, die Klassen und Kategorien, die das Add-on anlegt, und die Sammlung **JDisc**.

## Objekte aus JDisc

Jedes Objekt, das der Sync anlegt oder aktualisiert, erhält das Tag **JDisc**, sodass Sie JDisc-Objekte in i-doit up finden und filtern können.
Das gilt auch für die Objekte **Application** und **Person** der Informationsbereiche und für die Betriebssystem-, Netz- und VLAN-Objekte, die der Sync schreibt.
Ihre eigenen Tags bleiben erhalten.

### Neu beginnen

Um neu zu beginnen, filtern Sie die Objekte in i-doit up nach dem Tag **JDisc** und löschen sie dort.
Bevor Sie nach Tag löschen, beachten Sie:

-   Objekte, die bereits vorher existierten und die der Sync abgeglichen und aktualisiert hat, tragen das Tag ebenfalls.
    Prüfen Sie die Liste und lassen Sie die Objekte aus, die Sie behalten möchten.
-   Das Tag markiert auch die Objekte **Application** und **Person** der Informationsbereiche sowie die Betriebssystem-, Netz- und VLAN-Objekte.
-   Klassen, Kategorien und Profile, die das Add-on angelegt hat, bleiben erhalten.
    Der nächste Sync legt die Objekte erneut an.

## Das JDisc-Widget

Öffnen Sie auf der Objektseite **Widgets** und klappen Sie **JDisc** auf, siehe [Objektdetailseite](../../user/basics/object-details.md#widget-bereich).
Das Widget zeigt:

-   **Von JDisc verwaltet** oder **Nicht mit JDisc verknüpft** im Kopf, auch solange das Widget zugeklappt ist.
    Das Info-Symbol nennt die JDisc-Geräte-ID und weist darauf hin, dass der nächste Sync die Daten überschreibt, die er für dieses Objekt schreibt.
-   **Letzte Synchronisierung**: wann der letzte Sync dieses Geräts endete.
    Vor dem ersten Sync steht dort **Noch nicht synchronisiert**.
-   **Ergebnis**: **Erfolgreich**, **Nicht synchronisiert**, wenn das Gerät übersprungen wurde, oder **Fehlgeschlagen**, und was mit dem Objekt geschehen ist: **Angelegt**, **Aktualisiert** oder **Unverändert**.
    Das Info-Symbol nennt den Grund oder die Details.
-   **Bridge**: die Bridge, die das Gerät erreicht, mit ihrem Status.
-   **OS-Support**: der Support-Status des Betriebssystems, sobald ein Sync mit der Kategorie Betriebssystem gelaufen ist und JDisc End-of-Life-Daten hat.

![Das Widget "JDisc" des Objekts "SW-DIST-01" mit dem Badge "Von JDisc verwaltet", den Symbolen zum Öffnen des Geräts in JDisc und des Sync-Protokolls, der Schaltfläche "Jetzt synchronisieren", der letzten Synchronisierung, dem Ergebnis "Erfolgreich" und "Unverändert" und der Bridge mit dem Status "Online".](../../img/admin/jdisc/jdisc-widget-linked.png)

Das Widget hat diese Aktionen:

-   **In JDisc öffnen** öffnet das Gerät im JDisc-Webclient in einem neuen Tab.
    Dafür müssen Sie in JDisc angemeldet sein, und die Bridge, die das Objekt synchronisiert hat, muss online sein.
-   **Synchronisierungsprotokoll öffnen** öffnet das Sync-Protokoll des letzten Syncs.
    Dafür ist das Recht **JDisc-Einstellungen verwalten** nötig.
-   **Jetzt synchronisieren** synchronisiert dieses eine Gerät mit den gewählten Profilen.
-   **Weitere Synchronisierungsoptionen**, dann **Erfassen und synchronisieren**, lässt JDisc das Gerät zuerst erneut scannen und synchronisiert es dann.
    Der JDisc-Benutzer der Bridge braucht dafür die JDisc-Berechtigungen **DiscoverSingleDevice** und **ControlDiscovery**, siehe [Was der JDisc-Benutzer braucht](bridge.md#was-der-jdisc-benutzer-braucht).

**Jetzt synchronisieren** und **Erfassen und synchronisieren** erfordern die Rechte **JDisc-Synchronisierungen für Objekte starten** und **JDisc-Synchronisierungen starten**.
Ein Dialog fragt zuerst nach dem Sync-Profil und dem Matching-Profil.
Ordnet das Matching-Profil das JDisc-Gerät einem anderen Objekt zu oder würde es ein neues anlegen, wird das Gerät übersprungen.
Bei einem Objekt, das noch nie synchronisiert wurde, sucht das Widget im JDisc jeder Online-Bridge über Titel, Computernamen, MAC-Adresse und IP-Adresse; findet es mehrere Geräte, wählen Sie das richtige.
Der letzte Sync und sein Ergebnis stammen aus dem neuesten Sync-Protokoll der Bridge, daher zählen Syncs aus einem Zeitplan, mit **Synchronisierung starten** oder aus dem Widget gleichermaßen.

Objekte, die nicht mit JDisc verknüpft sind, zeigen im Widget ein Badge, dass sie nicht mit JDisc verknüpft sind, und den Hinweis, dass das Objekt in JDisc nicht gefunden wurde.
Ohne Online-Bridge sind **Jetzt synchronisieren** und **Weitere Synchronisierungsoptionen** an diesen Objekten nicht verfügbar.

Ein Objekt aus JDisc können Sie weiterhin bearbeiten.
Der nächste Sync ersetzt die Daten, die JDisc schreibt; alles andere bleibt so, wie Sie es gesetzt haben.

## Klassen und Kategorien

i-doit up hat keine Klassen für Tablets, Cloud-Ressourcen, Container sowie Kubernetes-Namespaces und -Workloads.
Das Add-on legt sie an, zusammen mit Kategorien für die Daten, die JDisc über sie und über Benutzer dokumentiert, ohne dass Sie etwas tun müssen:

-   Bei der Einrichtung des Add-ons, bevor es die Vorgabeprofile anlegt.
-   Zu Beginn jedes Syncs, falls eine fehlt.
    Das Sync-Protokoll nennt die Klassen und Kategorien, die angelegt wurden.

| Klasse | Bereich | JDisc-Gerätetypen |
| --- | --- | --- |
| Tablet | Mobile devices | Tablets |
| Cloud virtual machine | Cloud | Virtuelle Cloud-Maschinen, Instanzen von Amazon EC2 und Google Cloud, Clients von Amazon WorkSpaces |
| Cloud service | Cloud | Cloud-Dienste wie Funktionen, Gateways, Load Balancer, Datenbanken und Redis-Caches |
| Cloud storage | Cloud | Cloud-Speicherdienste und Amazon-S3-Buckets |
| Cloud Kubernetes service | Cloud | Verwaltete Kubernetes-Dienste |
| Container | Containerization | Cloud-Container-Instanzen |
| Kubernetes service | Containerization | Kubernetes-Dienste |
| Kubernetes namespace | Containerization | Kubernetes-Namespaces |
| Kubernetes workload | Containerization | Kubernetes-Workloads |

Existiert in i-doit up bereits eine Klasse mit demselben Namen, wird sie verwendet.

Benutzer werden zu Objekten der eingebauten Klasse **Person**, die das Add-on nie anlegt.
Das Add-on legt die Kategorien **Directory account** und **Used devices** an, weist sie aber nicht der Klasse **Person** zu.
**CMDB-Struktur prüfen** im Sync-Profil schlägt das vor, oder Sie weisen sie in den Klasseneinstellungen von i-doit up zu.

Welche Kategorien eine Klasse hat, bestimmen Sie.
Das Add-on ändert die Kategorien einer vorhandenen Klasse nie, weder bei der Einrichtung noch zu Beginn eines Syncs.
Nur Klassen, die das Add-on anlegt, erhalten seine Kategorien zugewiesen.
Die Standard-Geräteklassen von i-doit up, etwa Virtual machine, Server, Switch und Printer, werden nie angelegt oder geändert.

Klassen und Kategorien anzulegen, erfordert kein eigenes Recht.
Wenn sich etwas nicht anlegen lässt, nennt das Sync-Protokoll den Grund, und der Sync läuft weiter.
Klassen und Kategorien, die das Add-on angelegt hat, lassen sich nur in den CMDB-Einstellungen von i-doit up ändern oder entfernen, siehe [Benutzerdefinierte Klassen erstellen](../custom-classes.md).
Sie bleiben erhalten, wenn Sie sie nicht mehr verwenden.
Löschen Sie eine Klasse oder Kategorie, die ein Sync noch braucht, legt der nächste Sync sie wieder an.

### JDisc-Sammlung

Das Add-on pflegt in i-doit up eine Sammlung mit dem Namen **JDisc**, sodass Sie alle Klassen, die der JDisc-Sync verwendet, an einer Stelle finden, siehe [Klassen und Kollektionen verwalten](../class-collection-management.md).
Sie enthält:

-   Die Klassen, die das Add-on angelegt oder wiederverwendet hat.
-   Jede Klasse, der ein Sync-Profil Geräte zuordnet.
-   **Application**, wenn ein Profil Software synchronisiert, und **Person**, wenn ein Profil Benutzer synchronisiert.

Die Sammlung wird aktualisiert, wenn ein Sync Klassen anlegt und wenn Sie ein Sync-Profil speichern.
Das Add-on fügt nur Klassen hinzu: Klassen, die Sie entfernt haben, kommen mit der nächsten Aktualisierung zurück, wenn der Sync sie noch verwendet, und Klassen, die Sie selbst hinzugefügt haben, bleiben.

## Weiterführende Informationen

-   [JDisc-Add-on](../jdisc.md)
-   [Sync- und Matching-Profile](profiles.md)
-   [JDisc-Geräte synchronisieren](syncs.md)
-   [JDisc-Rechte](rights.md)
