Auf dieser Wikiseite können die Informationen zu der Architektur von [videbligo](http://nbi-opendata.github.io/videbligo) gefunden werden.        
        
        


**Bestandteile:** 1-n Widgets, 1 Core-Objekt

Unsere Systemarchitektur besteht hauptsächlich aus mehreren _Widget-Objekten_ sowie einem _Core-Objekt_, welches die Widget-Objekte in einer Liste verwaltet.
Das Core-Objekt wird durch ein Singleton – Pattern realisiert.
                    

**Initialisierung:**  

Bei der Initialiserung des _Core-Objekts_ werden die Datensätze aus dem JSON-Format geladen und zur Verfügung gestellt.
Die _Widget-Objekte_ melden sich bei der Initialisierung bei dem _Core-Objekt_ an und werden dann in der WidgetListe verwaltet.        

Desweiteren sollen alle Widgets aktualisiert werden, sobald sich eines verändert. Diese wird realisiert durch eine change()-Methode, der Methode notify() - welches jedes Widget implementiert und eines changeEvents.
Zudem wissen die Widgets zu jedem Moment, welche Datensätze sie gerade haben. 
            

**Eigenschaften des Core-Objekts:**    

init.json() - liefert eine Liste mit allen Datensätzen   
WidgetList[] - arrayListe, welche die einzelnen Widget-Objekte verwaltet       
current[] - eine Liste, welche die aktuellen Datensätze beinhaltet     
register() - eine Methode, mit der die Widget-Objekte sich beim Core-Objekt anmelden können     
getter() - eine getter, mit welchem man sich die einzelnen Widget-Objekte holen kann      
change() - diese Methode verändert die current[] - Liste (aktualisiert sie)     

**Eigenschaften der Widget-Objekte:**          

currentData - eine Liste, welche die aktuellen Datensätze beinhaltet    
init() - Konstruktor für das Widget-Objekt        
notify() - Methode, durch welches dieses Objekt aufgerufen wird, falls sich etwas verändert      
clickListender() - Methode, durch welches das Objekt zum Demonstrator hinzugefügt wird      

