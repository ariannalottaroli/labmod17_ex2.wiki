### MODELLAZIONE SEDIA STEFAN - IKEA

## Modellazione elemento fianco
# Generare un parallelepipedo di partenza e aggiungere i loop necessari per la realizzazione dei fori circolari
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/fianco01.PNG)
# Generare i fori circolari attraverso la funzione Loop Tools (selezionare le 4 facce che si creano per ciascun foro dopo l’aggiunta dei loop necessari > comando Insert e dimensionare l’offset da utilizzare > eliminare le 4 facce generate e selezionare il bordo rimasto > comando Loop Tools > Circle)
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/fianco02.PNG)
# Aggiungere i loop necessari per il proseguo della modellazione e, selezionando tutte le facce dell’elemento, trascinarle con Move+Shift > Clone to element
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/fianco03.PNG)
# Con lo stesso procedimento illustrato al punto 2, generare i fori rettangolari per creare gli elementi di collegamento tra le due gambe e inclinare leggermente la gamba posteriore
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/fianco04.PNG)
# Generare gli elementi di collegamento tra le due gambe attraverso il comando Bridge e allungare la gamba posteriore agendo sul bordo superiore con Move+Shift
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/fianco05.PNG)
# Inclinare l’elemento allungato al punto precedente e aggiungere i loop necessari per la realizzazione di fori circolari
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/fianco06.PNG)
# Generare i fori circolari con lo stesso procedimento illustrato al punto 2 e, con il comando Crease, definire quali elementi devono essere rettilinei (valore 1) e quali stondati (valore 0)
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/fianco07.PNG)
# Applicare 2 Iterations di Turbosmooth
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/fianco08.PNG)

## Modellazione elemento sottostante la seduta
# Generare un parallelepipedo di partenza e aggiungere i loop necessari per la realizzazione dei fori circolari
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/sotto%20sedia01.PNG)
# Realizzare i fori circolari come illustrato al punto 2 del tutorial per il fianco della sedia e, con il comando Crease, definire quali elementi devono essere rettilinei (valore 1) e quali stondati (valore 0)
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/sotto%20sedia02.PNG)
# Applicare 2 Iterations di Turbosmooth
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/sotto%20sedia03.PNG)

## Modellazione elemento seduta
# Generare un parallelepipedo di partenza e aggiungere i loop necessari per la modellazione
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/seduta01.PNG)
# Estrudere la parte posteriore della seduta attraverso il comando Extrude ed allargare leggermente la parte anteriore con Scale lungo l’asse orizzontale applicato sugli spigoli posti agli estremi
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/seduta02.PNG)
# Con il comando Crease, definire quali elementi devono essere rettilinei (valore 1) e quali stondati (valore 0) e applicare 2 Iterations di Turbosmooth
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/seduta03.PNG)

## Modellazione elemento schienale
# Generare un parallelepipedo di partenza e aggiungere i loop necessari per la realizzazione dei fori circolari
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/schinale01.PNG)
# Selezionando tutte le facce dell’elemento, trascinarle con Move+Shift > Clone to element e ridimensionarlo. Realizzare i fori circolari come illustrato al punto 2 del tutorial per il fianco della sedia
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/schinale02.PNG)
# Ad entrambi gli elementi aggiungere i loop necessari per il proseguo della modellazione e realizzare i fori rettangolari per creare gli elementi verticali di collegamento, come illustrato al punto 2 del tutorial per il fianco della sedia
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/schinale03.PNG)
# Generare i 3 elementi di collegamento attraverso il comando Bridge e, con il comando Crease, definire quali elementi devono essere rettilinei (valore 1) e quali stondati (valore 0)
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/schinale04.PNG)
# Applicare 2 Iterations di Turbosmooth
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/schinale05.PNG)

## Modellazione ferramenta 122620
# Generare un parallelepipedo di partenza, spostare i vertici lasciando un lato più basso e uno più alto ed aggiungere i loop necessari per il proseguo della modellazione
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/ferramenta01.PNG)
# Selezionare la faccia centrale ed estruderla verso il basso con il comando Extrude, allineando i vertici
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/ferramenta02.PNG)
# Aggiungere i loop necessari per la realizzazione del foro circolare orizzontale. Generare il foro come illustrato al punto 2 del tutorial per il fianco della sedia
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/ferramenta03.PNG)
# Aggiungere i loop necessari per la realizzazione del foro circolare verticale.  Generare il foro come illustrato al punto 2 del tutorial per il fianco della sedia ed estruderlo verso l’esterno
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/ferramenta04.PNG)
# Aggiungere i loop necessari per il proseguo della modellazione e, attraverso il comando Extrude, estrudere le facce per formare le alette. Con il comando Crease, definire quali elementi devono essere rettilinei (valore 1) e quali stondati (valore 0)
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/ferramenta05.PNG)
# Applicare 2 Iterations di Turbosmooth
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/ferramenta06.PNG)

## Modellazione ferramenta 122925
# Generare un cilindro di partenza, collegare i vertici in modo da creare una croce composta da 5 facce ed estruderle verso il basso. Con il comando Scale+Shift allargare il cilindro due volte e spostare verso il basso i vertici più esterni del cilindro
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/vite01.PNG)
# Dall’elemento generato estrudere un cilindro verso il basso e, con il comando Collapse, raggruppare tutti i vertici più in basse in un solo vertice costituente la punta della vite
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/vite02.PNG)
# Aggiungere i loop necessari per il proseguo della modellazione e collegare i vertici diagonalmente formando una spirale
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/vite03.PNG)
# Cancellare i loop orizzontali (e relativi vertici, utilizzando il comando Turn to poly) aggiunti al punto precedente
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/vite04.PNG)
# Estrudere le spirale e, con il comando Crease, definire quali elementi devono essere rettilinei (valore 1) e quali stondati (valore 0)
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/vite05.PNG)
# Applicare 2 Iterations di Turbosmooth
![](https://raw.githubusercontent.com/ariannalottaroli/labmod17_ex2/master/img/tutorial/vite06.PNG)