## Einführung ##

### Beschreibung ###

Unser Demonstrator ist eine interaktive, visuelle Suchmaske der auf dem Portal daten.berlin.de verfügbaren Datensätze.

Er besteht aus mehreren Widgets, die es erlauben, die Datensätze nach ihren Metadaten zu filtern.

Ein einzelnes Widget ist mit jeweils einem Metadatum verknüpft und visualisiert seine möglichen Werte, bzw. Wertebereiche.

### Benutzung ###

Die Widgets lassen sich nach ihrer Funktionsweise in 2 Kategorien teilen:

#### anklickbare Widgets ####

*	In diesem Fall besteht das Widget aus allen annehmbaren Werten des jeweiligen Metadatums. Durch Anklicken eines Wertes wird er zur Auswahl hinzugefügt / von der Auswahl entfernt. 

#### diagrammartige Widgets ####

*	Hier besteht das Widget aus einem Diagramm (z.B. der Zeitachse), auf dem man mit zwei Schiebern den Bereich auswählen kann.

### Funktionsweise ###

Die aktuelle Auswahlen der Widgets werden zum Filtern verwendet.
Innerhalb der anklickbaren Widgets werden die ausgewählten Werte als Vereinigung betrachtet (z.B. Suche nach Daten aus Steglitz, Spandau oder Charlottenburg), wobei von den Ergebnismengen der einzelnen Widgets wird der Schnitt erzeugt und als Gesamtergebnis angezeigt (z.B. Daten aus Steglitz oder Spandau, die jeweils die Straße oder die Hausnummer betreffen).

Nach der Änderung innerhalb eines Widegts werden alle anderen aktualisiert und die aktuell (anhand der ausgewählten Filterparameter) annehmbaren Werte, bzw. Wertebereiche entsprechend angepasst.

## Widgets ##

Unser Demonstrator besteht aus 6 Widgets.