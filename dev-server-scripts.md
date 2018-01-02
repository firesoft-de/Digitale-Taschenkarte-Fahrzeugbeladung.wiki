## Die Serverskripte

Die Serverlogik basiert auf zwei PHP-Skripten. Eins zum Auslesen der aktuellen Datenbankversion auf dem Server und eines zum Ausgeben des Datenbankinhalts.



### Das Versionsskript

Das Skript ließt eine Textdatei mit der aktuellen Versionsnummer aus. Theoretisch ist es auch möglich das Skript wegzulassen und aus der App direkt auf die Datei zuzugreifen. Hier ist die Vorliebe des Serveradminsgefragt.

### Das Datenbankskript

Dieses Skript ist etwas aufwendiger gestaltet. Es erwartet zwei Paramter als Eingabe. Dies sind die Datenbankversion des Aufrufers (**dbVersion**) und die Tabelle welche abgefragt wird (**db_table**). Als Antwort liefer das Skript die Datenbankeinträge welche zwischen der Anwenderversion und der Serverversion liegen. 

Beispielsweise besitzt der Anwender die Datenbankversion 3 und der Server die Version 6. Vom Server erhält der Anwender nun eine Antwort mit allen Einträgen, welche die Versionsnummern 4, 5 und 6 tragen.

Die Antwort ist als JSON kodiert. Als Rootnode wird "OUTPUT" verwendet. Die Einträge sind dann als Array in diesem Knoten eingebunden.

Die für die Datenbankabfrage erforderlichen Logindaten werden in einer seperaten Datei gespeichert. Auch hier ist die Vorliebe des Serveradmins gefragt.

## Beispiel Datenbankantwort

![](https://github.com/firesoft-de/Digitale-Taschenkarte-Fahrzeugbeladung/blob/dev/doc/screens/JSON%20Ausgabe%20Server.PNG)