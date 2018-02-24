Das Managmentskript bildet eine API zum automatisierten Einspielen von Daten auf den Server.

## Ein- und Ausgaben des Skriptes

### Verfügbare Parameter

Parameter | Datentyp | Erläuterung
------------ | ------------- | -------------
user | string | Benutzername
pass | string | Benutzerpasswort in gehashter Form (bspw. SHA256 oder SHA512)
command | string | Der zu verwendente Datenbankbefehl
table | string | Die Tabelle welche bearbeitet werden soll
data | string | Die Daten als JSON codiert
newversion | int | Version die auf den Server geschrieben werden soll
overrideversion | int | Wenn 1 mitgegeben wird, wird die Serverversion immer überschrieben

### Befehle

Parameter | Erläuterung
------------ | -------------
insert | Einträge in die Datenbank spielen
delete | Momentan nicht implementiert
version | Setzt die Datenbankversion

### Meldungen

Falls von seiten des Skriptes alles glatt gelaufen ist, wird es für jedenen eingegebenen Eintrag eine einzeilige Rückmeldung abgegeben. Diese hat die Form `ID 0 - SUCCESS`. Für den Fall, dass ein SQL Fehler aufgetreten ist, der die Bearbeitung der restlichen Einträge nicht behindert, wird die Ausgabe so aussehen: `ID 0 - SQL_ERROR`

Es existieren noch weitere Rückmeldungen, welche nachfolgend aufgeführt sind. Zu beachten ist, dass das Skript nach der Ausgabe einer der folgenden Meldungen mit dem `die` Befehl beendet wird.

#### Meldungen

Parameter | Erläuterung
------------ | -------------
CONFIRM_WORK_DONE | Die Bearbeitung des gelieferten Datenpakets wurde abgeschlossen
CONFIRM_VERSION_UPDATE | Version erfolgreich aktualisiert
CONFIRM_VERSION_UPDATE_WITH_OVERRIDE | Version erfolgreich zwangsweise aktualisiert

#### Warnungen

Parameter | Erläuterung
------------ | -------------
WARNING_SAME_VERSION | Die eingegebene und die Serverversion stimmen überein

#### Fehler

Parameter | Erläuterung
------------ | -------------
ERROR_OUTDATED_VERSION | Die eingegebene Version ist kleiner als die Serverversion (kann mittels overrideversion umgangen werden)
ERROR_INVALID_AUTH | Fehlerhafte Logindaten
ERROR_MISSING_GROUP_PERMISSION | Fehlende Berechtigung für die gewünschten Gruppen
ERROR_MISSING_TABLE_PERMISSION | Fehlende Berechtigung für die gewünschte Tabelle
ERROR_UNKNOWN_COMMAND | Dem eingegebenen Befehl konnte kein gültiger Befehlssatz zugeordnet werden
ERROR_INVALID_TABLE| Der eingegebenen Tabelle konnte keine gültige Tabelle zugeordnet werden
ERROR_DATA_FORMAT_INVALID| Datenformat ungültig
ERROR_NO_DATA | Der Paramter data wurde nicht übergeben
ERROR_NO_COMMAND | Der Paramter command wurde nicht übergeben
ERROR_NO_TABLE | Der Paramter table wurde nicht übergeben
ERROR_NO_VERSION | Es konnte keine passende Version gefunden
ERROR_NO_USER | Der Paramter user wurde nicht übergeben
ERROR_NO_PASS | Der Paramter pass wurde nicht übergeben
ERROR_NO_GROUP | Der Paramter group wurde nicht übergeben
ERROR_TOO_MANY_ATTEMPTS | Es wurden zu viele Loginversuche mit einer fehlerhaften Nutzer-Passwort-Kombination durchgeführt. Der betreffende Nutzer wurde gesperrt.
ERROR_USER_DISABLED | Der Nutzer ist deaktiviert
SQL_ERROR| Bei der Bearbeitung des Querys in der Datenbank ist ein Fehler aufgetreten.

### environment.xml

Innerhalb des ServerManagers werden die Fehlermeldung mithilfe der environment.xml in Textmeldungen übersetzt. Dies bietet größere Flexibilität im Hinblick auf zukünftige Fehlermeldungen. 

In dieser Datei sind noch weitere mit "INTERNAL" beginnende Meldungen enthalten. Diese behandeln Fehlermeldungen innerhalb des Programms.

Außerdem wird die Reihenfolge der Tabellenspalten auf dem Server in der Datei hinterlegt.

### Einschränkungen

Nicht detektiert werden SQL, Format und Codierungs-Fehler.

## Verwendung

Zur Verwendung des Skriptes werden alle Paramter per POST übergeben. Das Skript wird dann entweder eine Fehlermeldung zurückgeben oder für jeden Eintrag eine Erfolgs- oder Fehlermeldung ausgeben.

## Sicherheit

Das Skript ist mit mehreren Sicherheitsmechanismen ausgestattet um den Zugriff von nicht authorisierten Dritten zu verhindern. Primär ist dies die Nutzer-Passwort-Kombination als Zugangsberechtigung zu nennen.

Bei Loginversuchen mit einer fehlerhaften Kombination aus Passwort und Nutzername wird zum einen ein Eintrag in das Logfile erstellt. Außerdem wird für jeden Nutzereintrag ein Zähler geführt, der die Anzahl der gescheiterten Loginversuche seit dem letzten erfolgreichen Login festhält. Wird dieser Zähler größer oder gleich 5 (Standardeinstellung, kann in DBManagment.php geändert werden) wird der angegebene Nutzeraccount automatisch deaktiviert. Er kann dann entweder von einem Administrator über den ServerManager entsperrt werden oder es kann direkt in der Datenbank der Wert für die Spalte "active" auf 1 gesetzt werden.