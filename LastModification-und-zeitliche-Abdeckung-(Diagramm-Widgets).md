Die zwei diagrammartigen Widgets (die letzte Änderung eines Datensatzes und seine Gültigkeit) sind in der `index.html` folgendermaßen konfigurierbar:

````
<widget-name
    data-chart_width="<breite in px>"
    data-chart_height="<hoehe in px>"
    data-show_zoom_chart="<true/false>">
</widget-name>
````

Wobei der `widget-name`-Platzhalter entweder `lastmodification` oder `date` sein kann.

Der Parameter `data-show_zoom_chart` stellt ein, ob ein kleineres Diagramm, welches als zoom-Regler für das obere Hauptdiagramm dient, vorhanden sein soll. Defaultwert hier ist `true`.Die Parameter sind nicht casesensitive (also sowohl `true`, `True` als auch `TRUE`werden erkannt).

Die Parameter `data-chart_width` und `data-chart_height` definieren entsprechend die Breite der Diagramme (des oberen und ggf. des unteren Zoomdiagramms) und die Höhe des oberen Hauptdiagramms. Die Defaultwerte sind `500` für die Breite und `170` für die Höhe.

Darüber hinaus ist es möglich, die Diagramme ohne y-Achsen zu rendern. Die dafür nötigen booleschen Variablen sind in `variables.less` zu finden. Wenn eine auf `true` gesetzt wird, wird die y-Achse des entsprechenden Diagramms versteckt:

* `@hide-time-y-axis`: betrifft die zeitliche Abdeckung
* `@hide-lastMod-y-axis`: betrifft die letzte Änderung