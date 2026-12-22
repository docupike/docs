# Time-Travel-Add-on

Das Time-Travel-Add-on speichert die Änderungen an Ihren Objekten und stellt frühere Versionen wieder her.
Sie sehen ein Objekt so, wie es zu einem früheren Zeitpunkt war, setzen eine Kategorie auf eine frühere Version zurück und holen gelöschte Objekte zurück.
Diese Seite beschreibt, welche Rechte das Add-on verwendet, wo Sie es finden und wie Sie Daten wiederherstellen.

## Rechte

Das Add-on bringt zwei eigene Rechte mit:

-   **View history**: zeigt den Menüpunkt **Time Travel** und das Widget **Time travel** an Objekten.
-   **Restore history**: erlaubt das Wiederherstellen von Versionen und gelöschten Objekten.

Prüfen Sie nach der Installation des Add-ons, ob die Administratorrolle diese Rechte hat.
Um sie der Administratorrolle oder anderen Benutzern, Rollen oder Gruppen zu geben, gehen Sie so vor:

1.  Öffnen Sie **Settings > User management > Rights**.
2.  Öffnen Sie im Abschnitt **Add-on rights** den Eintrag **i-doit up Add-on Time Travel**.
3.  Klicken Sie auf **New right**.
4.  Wählen Sie unter **User / Role / Group** einen Benutzer, eine Rolle oder eine Gruppe.
5.  Wählen Sie **View history**, **Restore history** oder beide.
6.  Klicken Sie auf **Save**.

![Der Dialog "Create new right" des Time-Travel-Add-ons mit den Optionen "All available Rights (Including future updates)", "View history" und "Restore history".](../img/admin/time_travel/rights_new_right_dialog.png)

Benutzer ohne das Recht **View history** sehen das Add-on nicht.
Um die Restore history zu exportieren oder Daten wiederherzustellen, brauchen Benutzer zusätzlich die Rechte **Export** und **Revert** von i-doit up.
Sie vergeben sie unter **Settings > User management > Rights** im Abschnitt **i-doit up**, Eintrag **History**.
Ohne diese Rechte sind die Schaltflächen für den Export ausgeblendet, und eine Wiederherstellung endet mit der Meldung **Restore failed**.
Mehr zu Rechten finden Sie unter [Rechte und Berechtigungen](rights-and-permissions.md).

## Time Travel öffnen

Öffnen Sie in der oberen Leiste das Menü **Add-ons** und klicken Sie auf **Time Travel**.

![Das Menü "Add-ons" in der oberen Leiste mit dem Eintrag "Time Travel".](../img/admin/time_travel/addons_menu.png)

Das Menü links enthält diese Seiten:

-   **Overview**: eine kurze Einführung.
-   **Timeline**: alle Änderungen in einem gewählten Zeitraum.
-   **Restore object & category**: die Historie eines einzelnen Objekts und die gelöschten Objekte.
-   **Restore complete system**: setzt alle Objekte auf einen gewählten Zeitpunkt zurück.
-   **Restore change-set**: stellt die Änderungen eines Change-Sets wieder her.
-   **Restore history**: eine Liste aller Wiederherstellungen, als CSV oder JSON exportierbar.

## Timeline

Die Seite **Timeline** listet jede Änderung, zum Beispiel **Object created**, **Object deleted** oder ein geändertes Feld.
Sie filtern die Liste nach **Period**, **From** und **To**, **Author**, **Activity** und **Source**.

![Die Seite "Timeline" mit den Zählern "Changes", "Touched objects" und "Deleted objects" und der Liste der Änderungen.](../img/admin/time_travel/timeline.png)

Klicken Sie auf einen Eintrag, um die Details zu sehen.
**Only changes** zeigt die geänderten Attribute, **All attributes** zeigt alle Attribute der Kategorie.
Mit **Compare with** vergleichen Sie die Version mit der vorherigen oder der aktuellen Version.

## Ein Objekt oder eine Kategorie wiederherstellen

1.  Öffnen Sie **Restore object & category** und klicken Sie auf **Select an object**.
2.  Suchen Sie das Objekt und wählen Sie es aus.
    Time Travel zeigt die Versionen des Objekts, die neueste zuerst.
3.  Klicken Sie auf eine Version.
    Die Tabelle zeigt die Werte der gewählten Version neben den aktuellen Werten.
    Unter **Select category** schränken Sie die Ansicht auf eine Kategorie ein.
4.  Klicken Sie auf **Restore this version**.

![Die Historie eines Objekts mit der Liste der Versionen links und den geänderten Attributen der gewählten Version rechts.](../img/admin/time_travel/object_history.png)

Um das Objekt zu einem genauen Zeitpunkt zu sehen, öffnen Sie **More** und setzen **State as of**.
Time Travel zeigt dann den Stand zu diesem Zeitpunkt, und Sie stellen ihn mit **Restore to this point in time** wieder her.

Der Dialog **Restore version?** zeigt, wie viele Attribute sich ändern.
Wählen Sie **I understand that this version will be restored.** und klicken Sie auf **Restore version**.

![Der Dialog "Restore version?" mit dem Datum der Version, der Zahl der geänderten Attribute und dem Bestätigungskästchen.](../img/admin/time_travel/restore_version_dialog.png)

Die Wiederherstellung wird als neue Änderung gespeichert.
Die Meldung nach der Wiederherstellung bietet **Undo** an.
Die Wiederherstellung erscheint auf der Seite **Restore history**.

## Ein gelöschtes Objekt wiederherstellen

1.  Öffnen Sie **Restore object & category** und klicken Sie auf **Select a deleted object**.
    Die Liste zeigt die gelöschten Objekte mit Datum und dem Benutzer, der sie gelöscht hat.
2.  Klicken Sie auf **Show info**, um die Attribute zu sehen, die das Objekt vor dem Löschen hatte.
3.  Klicken Sie auf **Restore**.
4.  Wählen Sie **I understand that this object will be restored.** und klicken Sie auf **Restore object**.

![Die Liste der gelöschten Objekte mit den Schaltflächen "Show info" und "Restore".](../img/admin/time_travel/deleted_objects.png)

Time Travel legt das Objekt mit derselben ID und den Daten neu an, die es direkt vor dem Löschen hatte.

## Widget Time travel

Auf der Seite eines Objekts zeigt das Widget **Time travel**, wann und von wem das Objekt zuletzt geändert wurde und wie viele Versionen es gibt.
**See all versions** öffnet die Historie des Objekts in einem Dialog.

![Die Seite eines Objekts mit dem Widget "Time travel" in der Widget-Leiste rechts.](../img/admin/time_travel/object_widget.png)

## Weiterführende Informationen

-   [Add-on-Verwaltung](addons.md)
-   [Rechte und Berechtigungen](rights-and-permissions.md)
