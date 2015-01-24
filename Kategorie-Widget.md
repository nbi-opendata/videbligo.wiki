Das Kategorie-Widget kann mit 

`<category data-number_of_columns="4"></category>` auf der Seite eingebunden werden. 

Der Parameter `number_of_columns` bestimmt dabei, in wie vielen Spalten die Kategorien dargestellt werden sollen (`default: 5`).

Die Icons, die im Kategorie-Widget und auch im Result-Widget verwendet werden, sind als Icon-Fonts eingebunden, die mit https://icomoon.io/ erstellt wurden. Die Namen der Icons müssen dabei Bezeichnern der Kategorien entsprechen: 
```css
.icon-arbeit
.icon-bildung
.icon-demographie
.icon-erholung
.icon-geo
.icon-gesundheit
.icon-jugend
.icon-kultur
.icon-protokolle
.icon-sicherheit
.icon-sozial
.icon-tourismus
.icon-verentsorgung
.icon-verkehr
.icon-verwaltung
.icon-wahl
.icon-wirtschaft
.icon-wohnen
.icon-sonstiges

.icon-oeffentlich

.icon-transport_und_verkehr
.icon-umwelt_und_klima
.icon-verbraucherschutz

/* Die Pfeil-Icons werden vom Result-Widget verwendet um zu signalisieren, ob eine Detailseite eingeblendet ist */
.icon-cross:before
.icon-arrow-down:before
.icon-arrow-up:before
```