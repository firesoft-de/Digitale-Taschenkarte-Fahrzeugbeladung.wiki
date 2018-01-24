Das Managmentskript bildet eine Schnittstelle zum automatisierten Einspielen von Daten auf den Server.

## Ein- und Ausgaben des Skriptes

### Verfügbare Parameter

Parameter | Datentyp | Erläuterung
------------ | ------------- | -------------
user | string | Benutzername
pass | string | Benutzerpasswort in gehashter Form (bspw. SHA256 oder SHA512)
command | string | Der zu verwendente Datenbankbefehl
group | string | Die Gruppe/n welche nachfolgend bearbeitet werden sollen
table | string | Die Tabelle welche bearbeitet werden soll
data | string | Die Daten als JSON codiert
newversion | int | Version die auf den Server geschrieben werden soll
overrideversion | int | Wenn 1 mitgegeben wird, wird die Serverversion immer überschrieben

### Befehle

Parameter | Erläuterung
------------ | -------------
insert | Äquivalent zu SQL Befehl INSERT
delete | Momentan nicht implementiert
update | Äquivalent zu SQL Befehl UPDATE
version | Setzt die Datenbankversion

### Meldungen

Durch das Skript werden verschiedene Ausgaben erzeugt.

#### Meldungen

Parameter | Erläuterung
------------ | -------------
CONFIRM_WORK_DONE | Arbeit erfolgreich beendet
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
ERROR_NO_DATA | Es konnten keine Daten gefunden werden
ERROR_NO_COMMAND | Es konnte kein Befehl gefunden werden
ERROR_NO_TABLE | Es konnte keine Tabelle gefunden werden
ERROR_UNKNOWN_COMMAND | Dem eingegebenen Befehl konnte kein gültiger Befehlssatz zugeordnet werden
ERROR_INVALID_TABLE| Der eingegebenen Tabelle konnte keine gültige Tabelle zugeordnet werden
ERROR_NO_VERSION | Es konnte keine passende Version gefunden

### Einschränkungen

Nicht detektiert werden SQL, Format und Codierungs-Fehler.

## Verwendung
