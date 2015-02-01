Das Zeitliche Granularitäts Widget kann mit folgendem Tag eingebunden werden

`<timegranularity></timegranularity>`

Für dieses Widget gibt es folgende 4 optionalen Attribute:

* orientation (default: 'vertical')
* quantile (default: 4)
* init-state (default: '')
* with-line (default: 'true')

### orientation Attribut

Mögliche Werte für das Attribut Orientation sind 'horizontal' und 'vertical'. 'vertical' ist die Standard Einstellung.  
Dieses Attribut steuert die Ausrichtung der Granularität.

Beispiel:   
`<timegranularity orientation="vertical"></timegranularity>`

### quantile Attribut

Das Quantile Attribut steuert die Abstufung und Größe der Kreise einer Granularität. 4 Ist die Standard Einstellung, d.h. es kann maximal vier verschieden Große Kreise um die Granularitäten geben. Die Quantile können von 1 bis 10 gehen.  
Die Größe der Kreise berechnet sich wie folgt:  

```
percentage = (Menge der Elemente der Granularität/ Anzahl aller Elemente)*100;
var size = Math.ceil(percentage/(100/quantile));
```

Beispiel:   
`<timegranularity quantile="6"></timegranularity>`

### init-state Attribut

Das init-state Attribut steuert, ob alle Granularitäten initial angewählt werden sollen.
Standardmäßig sind diese nicht ausgewählt. Mit dem Wert 'allSelected' können initial alle Granularitäten ausgewählt werden.


Beispiel:   
`<timegranularity init-state="allSelected"></timegranularity>`

### with-line Attribut

Das with-line Attribut steuert, ob eine Verbindungslinie gezogen wird oder nicht.
Standardmäßig ist dieses Attribut 'true'. Mit dem Wert 'false' kann die Linie entfernt werden.


Beispiel:   
`<timegranularity with-line="false"></timegranularity>`
