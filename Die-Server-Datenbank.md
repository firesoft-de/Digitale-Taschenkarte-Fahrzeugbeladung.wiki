Die serverseitige Datenbank basiert auf einer SQL Datenbank.
Sie besteht im Kern aus drei Tabellen. Jeweils eine um die Ausrüstungsgegenstände (equipment), die Gerätefächer (trays) und die Positionsbilder (positionimage) zu verwalten.


## Grundsätzliches

Jede Datenbank enthält min. eine Spalte "version". In dieser wird die Version des Eintrages hinterlegt. Der Vorteil an dieser Methode ist, dass durch die Serverskripte immer nur die Einträge an den Client ausgeliefert werden die dieser auch benötigt. Es kann also Traffic auf Server und Client Seite gespart werden.

Die leeren Datenbanken sind im .sql Format im Ordner server/tools in diesem Repo gespeichert. Sie können per Import schnell geladen werden.


## Die Equipment-Tabelle

Die Tabelle besteht aus folgenden Spalten
* id -  Die eindeutige Kennung des Gegenstandes.
* categoryID - In diesem Feld wird die ID des Gerätefachs hinterlegt, welchem der Gegenstand unterstellt ist.
* positionID - Die PositionsID enthält eine Kennung welche zur Identifikation des Markierungsbereiches in der Detailansicht verwendet wird. Die zugehörigen Einträge sind im Trayeintrag hinterlegt.
* name - Der Name des Gegenstandes
* setName - Der Name des Ausstattungssatzes (Eintrag optional)
* description - Eine Beschreibung zum Gegenstand (Eintrag optional)
* position - Eine Beschreibung zur Position des Gegenstandes in Textform
* notes - Anmerkungen zum Gegenstandes bspw. Benutzungshinweise, Vorsichtsmaßnahmen etc. (Eintrag optional)
* keywords - Stichwörter welche in der Appinternen Suche verwendet werden.
* version - Diese Spalte kennzeichnet zu welcher Datenbankversion der Eintrag gehört


## Die Tray-Tabelle

* id - Die eindeutige Kennung des Gerätefachs
* name - Der Name des Gerätefachs
* description - Eine Beschreibung zum Gegenstand
* descriptionTwo - **Dieser Eintrag wird momentan nicht verwendet!**
* positions - Die verfügbaren Markierungspositionen 
* version - Diese Spalte kennzeichnet zu welcher Datenbankversion der Eintrag gehört

Die Markierungspositionen werden nach folgendem Muster angelegt:
`0:27-269-188-415`

* 0 - stellt dabei die ID des Markierungsfeldes dar
* 27 - ist der Abstand zwischen linkem Bildrand und der linken Seite des Markierungsrechteck in Pixel
* 269 - ist der Abstand zwischen oberen Bildrand und der linken Seite des Markierungsrechteck in Pixel
* 188 - ist der Abstand zwischen linkem Bildrand und der rechten Seite des Markierungsrechteck in Pixel
* 415 - ist der Abstand zwischen oberen Bildrand und der unteren Seite des  Markierungsrechteck in Pixel

Genauere Informationen zur Erstellung der Positionen gibt es hier: 

[[Anleitung: Die Markierungspositionen erstellen|Anleitung:-Die-Markierungspositionen-erstellen]]


## Die PositionImage-Tabelle

In dieser Tabelle werden Pfadangaben zu den Positionsbildern hinterlegt. Momentan ist vorgesehen die Bilder als .jpg zu hinterlegen. **Es muss zu jedem Element der Tray Tabelle ein passendes Element in der PositionImage Tabelle existieren!** Ein Bild muss aber nicht zwangsläufig hinterlegt werden (siehe Artikel [Die Datenbank managen](https://github.com/firesoft-de/Digitale-Taschenkarte-Fahrzeugbeladung/wiki/Die-Datenbank-managen#eintr%C3%A4ge-ohne-position-und-trays-ohne-positionsbild-definieren))

* id - ist zum einen die Kennung des Eintrags und zum anderen der Dateiname des Bildes
* path - Der Ordnerpfad an dem das Bild hinterlegt ist
* categoryID - Die ID des zugehörigen Gerätefaches
* version - Diese Spalte kennzeichnet zu welcher Datenbankversion der Eintrag gehört

## Die Group-Tabelle

In dieser Tabelle werden die verfügbaren Gruppen gespeichert. Da der Tabellenname group durch MySQL reserveriert ist, wird stattdessen als Tabellenname "groupx" verwendet. 

Im Vergleich zu den anderen Tabellen ist die Gruppentabelle sehr simpel aufgebaut.

* id - enthält die eindeutige Kennung der Gruppe
* name - enthält den Namen der Gruppe. Wird durch den Client bei der Kommunikation mit dem Server verwendet.
* version - Diese Spalte kennzeichnet zu welcher Datenbankversion der Eintrag gehört 