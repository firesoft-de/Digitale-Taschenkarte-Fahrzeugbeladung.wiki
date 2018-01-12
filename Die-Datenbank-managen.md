Für den Betrieb der Datenbank stehen momentan folgende Hilfsmittel zur Verfügung:

### Einträge löschen

Es ist momentan nicht möglich einen Eintrag aus der Datenbank des Benutzers zu löschen. Ein Grund hierfür ist die Verbreitungsmethode. Um eine Löschung anzuweisen, müssten die Skripte deutlich umgebaut werden.

Es besteht aber die Möglichkeit Einträge vor dem Benutzer zu verbergen. Dazu wird in der Tabellenspalte "name" der Schlüssel "#X#x#X#" vor oder hinter den Namen gestellt. Der Schlüssel muss dabei mit einem Leerzeichen vom eigentlichen Namen getrennt werden.

Der Schlüssel ist in /data/DatabaseDAO.java definiert.