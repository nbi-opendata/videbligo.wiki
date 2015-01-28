Die zwei diagrammartige Widgets (die letzte Änderung eines Datensatzes und seine Gültigkeit) sind in der `index.html` folgendermaßen konfigurierbar:

````
<widget-name
    data-chart_width="<breite in px>"
    data-chart_height="<hoehe in px>"
    data-show_zoom_chart="<true/false>">
</widget-name>
````

wobei der `widget-name`-Platzhalter entweder `lastmodification` oder `date` sein kann.

Der Parameter `data-show_zoom_chart` stellt ein, ob ein kleinerer Diagramm, der als zoom-Regler für den oberen Hauptdiagramm dient, vorhanden sein soll. Defaultwert hier ist `true`. Dabei wird zwischen Groß- und Kleinschreibung nicht unterschieden (also sowohl `true`, `True` als auch `TRUE` wirken genauso).

Die Parameter `data-chart_width` und `data-chart_height` definieren entsprechend die Breite der Diagramme (des oberen und ggf. des kleineren, zoom Diagramms) und die Höhe des oberen Diagramms. Die Defaultwerte sind `500` für die Breite und `170` für die Höhe.