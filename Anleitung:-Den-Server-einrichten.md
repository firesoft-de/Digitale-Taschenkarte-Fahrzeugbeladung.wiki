## Was wird für den Server benötigt?

* Eine MySQL-Datenbank
* Eine PHP Installation
* Ein FTP Zugang

Diese drei Anforderungen werden durch nahezu jedes Webhosting Paket abgedeckt. Preislich sind diese schon für wenige Euro pro Monat erhältlich. Es ist aber auch möglich den Server in einer bestehenden Webseite zu betreiben. _In diesem Fall wird aber keine Garantie dafür gegeben, dass es nicht zu Komplikationen mit dem Webseitpaket oder dem CMS kommt!_

Anmerkung: Die Reihenfolge in welcher die nachfolgenden Schritte durchgeführt werden, ist grundsätzlich egal.

## Die Dateien hochladen

Zum Hochladen der Dateien wird ein FTP Programm benötigt. Empfehlenswert ist das OpenSource [FileZilla](https://filezilla-project.org/), jedes andere funktioniert aber genau so gut. Nach dem Verbinden sollte am Besten ein eigenes Unterverzeichnis für die Serverdateien angelegt werden. Natürlich können auch alle Dateien in das root-Verzeichnis gelegt werden, dann ist aber eine Nutzung des Webhostingpakets für eine Webseite aber nicht mehr möglich.

In das erstelle Verzeichnis werden nun alle Dateien aus dem [Serververzeichnis im Repo](https://github.com/firesoft-de/Digitale-Taschenkarte-Fahrzeugbeladung/tree/master/server) hochgeladen.

## Anpassen der Zugangsdaten

Zuallererst muss im Unterordner /config die .htaccess und die .htpasswd Datei angepasst werden. Diese verhindern den Zugriff unbefugter auf die im selben Ordner hinterlegt Datei mit den Zugangsdaten zur Datenbank.

Für die .htaccess Datei benötigten wird den vollständigen Pfad zur .htpasswd Datei. Diesen erhalten wir in dem wir die Datei path.php aufrufen. Der angezeigte Pfad wird an Stelle des Platzhalters `/erstepfadebene/zweitepfadebene/drittepfadebene` eingetragen. 

In der .htpasswd Datei muss nun ein Benutzer und ein Passwort vergeben werden. Diese sollten zufällig gewählt werden, da auf diese Verzeichnis sowieso niemand zugreifen soll und will. Änderungen können auch per FTP gemacht werden. Von daher: Mindestens 20 Zeichen sollten es für Nutzer und Passwort jeweils sein. Diese werden nach dem Schema `Nutzer:Gehashtes Passwort` eingetragen. Da wir nicht auf das Verzeichnis zugreifen wollen, reicht für das Passwort auch ein nicht gehashter String.

In der Datei access.txt werden nun die Zugangsdaten zur Datenbank eingetragen. Diese sind Server, Host, Datenbankbenutzer und Nutzerpasswort. Der Hoster des Webpakets teilt euch diese Daten mit. Die Daten werden in der genannten Reihenfolge, jeweils in einer eigenen Zeile in der access-Datei hinterlegt.

## Die Datenbank einrichten

Die Datenbank lässt sich am Einfachsten via phpmyadmin einrichten. Dabei handelt es sich um ein Webfrontend, welches ebenfalls durch die meisten Hoster bereitgestellt wird. Wie ihr dieses öffnet, erfahrt ihr von eurem Anbieter.

In der Datenbank werden drei Tabellen benötigt. Diese heißen "equipment", "positionimage" und "tray". 


* HTTPS-Verbindung!
* SQL Tabellen mit Konstruktionsstrings
* Skripte einfügen
* HTACCESS
* Passwörter in config/access.txt