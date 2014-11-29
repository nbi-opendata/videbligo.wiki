Unser Demonstrator besteht aus 7 Widgets. Nach ihrer Funktionsweise lassen sie sich in zwei Kategorien teilen, außerdem gibt es ein zusätzliches Widget, in dem die Suchergebnisse angezeigt werden.

##### anklickbare Widgets #####

In diesem Fall besteht das Widget aus allen annehmbaren Werten des jeweiligen Metadatums. Durch Anklicken eines Wertes wird er zur Auswahl hinzugefügt / von der Auswahl entfernt. 

###### Geographische Granularität ######

In diesem Widget wird die Möglichkeit angeboten, die Datensätze zu filtern, die den Bezirk, die Straße oder die Hausnummer betreffen.

<u>Mögliche Werte</u>: *Berlin*, *Bezirk*, *Bezirksregion*, *Block*, *GPS-Koordinaten*, *Hausnummer*, *Ortsteil*, *Planungsraum*, *Wahlbezirk*, *Wahlkreis*, 
*Wassereinzugsgebiet*, *Keine Angabe*

Die Granularitätswerte werden mit den Kreisen repräsentiert. Je größer der Kreis, desto größer die Menge der Datensätze mit diesem Wert. Im Startzustand sind die Kreise weiß, mit der Beschriftung darunter/daneben. Der Mauszeiger über einem Wert verursacht, dass mittig im Kreis die Anzahl der Datensätze angezeigt und die Randfarbe geändert wird. Der angeklickte und somit ausgewählte Kreis bekommt eine andere Füllungsfarbe.

![Raeumliche Granularitaet](http://lb.bombenlabor.de/open-data-berlin/granularity_widget/spacial.png?1)

###### Temporale Granularität ######

Ähnlich dem vorherigen Widget, erlaubt auch dieses dem Benutzer, die Datensätze nach ihrer zeitlichen Granularität zu filtern. Manche Datensätze sind nach ihrer Veröffentlichung ein Jahr gültig, manche aber betreffen nur einen Monat.

<u>Mögliche Werte</u>: *5 Jahre*, *Jahr*, *Quartal*, *Monat*, *Tag*, *Stunde*, *Minute*, *Keine Angabe*

![Zeitliche Granularitaet](http://lb.bombenlabor.de/open-data-berlin/granularity_widget/temporal.png)

![Zeitliche Granularitaet Hover](http://lb.bombenlabor.de/open-data-berlin/granularity_widget/temporal_hover.png?20141122-2104)

###### Karte ######

Das Karten-Widget ist die interaktive Karte, die es dem Benutzer erlaubt, die Datensätze aus den Berliner Bezirken zu wählen.

Die Intensitäten der Farben einzelner Bezirke repräsentieren die Anzahl der dazugehörigen Datensätze. Je mehr Datensätze zu dem Bezirk, desto mehr gesättigt seine Farbe.

Im Startzustand ist die Karte nicht beschriftet. Wenn sich der Mauszeiger über einem Bezirk befindet, wird sein Name sowie die Anzahl der Datensätze mittig angezeigt und zusätzlich ändert sich die Randfarbe. Der geklickte (ausgewählte) Bezirk bekommt eine andere Randfarbe, der Name und die Anzahl bleiben ebenfalls sichtbar.

![Karte](http://lb.bombenlabor.de/open-data-berlin/map_widget/map.png)
![Karte hover](http://lb.bombenlabor.de/open-data-berlin/map_widget/map_li_hover.png)
![Karte selected](http://lb.bombenlabor.de/open-data-berlin/map_widget/map_li.png)

###### Kategorien ######

Das vierte anklickbare Widget ist ein Gitter bestehend aus Piktogrammen einzelner Kategorien. Es erlaubt, dass nur die Datensätze angezeigt werden, die zu den ausgewählten Kategorien gehören.

<u>Liste der Kategorien</u>: *Arbeitsmarkt*, *Bildung*, *Demographie*, *Geographie und Stadtplanung*, *Gesundheit*, *Jugend*, *Kunst und Kultur*, *Öffentliche Sicherheit*, *Öffentliche Verwaltung*, *Haushalt und Steuern*, *Protokolle und Beschlüsse*, *Sonstiges*, *Sozialleistungen*, *Sport und Erholung*, *Tourismus*, *Transport und Verkehr*, *Umwelt und Klima*, *Ver- und Entsorgung*, *Verbraucherschutz*, *Verkehr*, *Wahlen*, *Wirtschaft*, *Wohnen und Immobilien*

Im Startzustand sind nur die Piktogramme und die Anzahl der dazugehörigen Datensätze sichtbar. Sobald sich der Mauszeiger über einer Kategorie befindet, wird an entsprechender Stelle der Name der Kategorie angezeigt. Zusätzlich wird die Hintergrundfarbe des Gitterfeldes geändert. Ebenfalls haben die bereits ausgewählten Kategorien eine andere Hintergrundfarbe.

Da das Gitter 4x6 groß ist und es nur 22 Kategorien gibt, dienen die zwei letzten (unten rechts) Felder als Platzhalter für den Namen der Kategorie.

![Kategorie](http://lb.bombenlabor.de/open-data-berlin/category_widget/cat.png)
![Kategorie hover&select](http://lb.bombenlabor.de/open-data-berlin/category_widget/cat_hover.png)

##### diagrammartige Widgets #####

Hier besteht das Widget aus einem Diagramm (der Zeitachse), auf dem man mit zwei Schiebern den Bereich auswählen kann.

![Range](http://lb.bombenlabor.de/open-data-berlin/range_widget/range.png)


###### Letzte Änderung ######

In diesem Widget wird die Möglichkeit angeboten, die Datensätze nach dem letzten Aktualisierungsdatum zu filtern.

###### Gültigkeit ######

In den Datensätzen kann auch die Zeitperiode angegeben werden. Manchmal als ein Datum, manchmal als *vom-bis*-Intervall. Mithilfen von diesem Widget, werden alle Datensätze angezeigt, deren Gültigkeit innerhalb der gesetzten Grenzen liegt.

##### Ergebnis-Widget ######

Das ist das einzige Widget, das keine Aufgabe hat, auf die Datensätze Filter zu setzen, sondern die gefilterten Datensätze anzuzeigen. In der Standardansicht, ohne gesetzten Filter, werden im EW alle Datensätze angezeigt, nach der letzten Änderung sortiert.

Eine Zeile des Ergebnis-Widgets repräsentiert einen Datensatz. Sie besteht aus dem Piktogramm der Kategorie des Datensatzes, dem Titel und dem letzten Änderungsdatum.

Ein Klick auf die Zeile blendet die weitere Fläche ein, wo der Datensatz ausführlicher beschrieben ist und mehr Metadaten gefunden werden können.

![Ergebnisliste](http://lb.bombenlabor.de/open-data-berlin/result_widget/result.png)

### Funktionsweise ###

Die aktuellen Auswahlen der Widgets werden zum Filtern verwendet. Die Liste der gefilterten Datensätze wird im Ergebnis-Widget angezeigt.

Innerhalb der anklickbaren Widgets werden die ausgewählten Werte als Vereinigung betrachtet (z.B. Suche nach Daten aus Steglitz, Spandau oder Charlottenburg), wobei von den Ergebnismengen der einzelnen Widgets wird der Schnitt erzeugt und als Gesamtergebnis angezeigt (z.B. Daten aus Steglitz oder Spandau, die jeweils die Straße oder die Hausnummer betreffen).

Nach der Änderung innerhalb eines Filter-Widgets werden alle anderen aktualisiert und die aktuell (anhand der ausgewählten Filterparameter) annehmbaren Werte, bzw. Wertebereiche entsprechend angepasst.