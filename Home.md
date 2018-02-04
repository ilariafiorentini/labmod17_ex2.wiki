# Modellazione di una scrivania
## Modellazione di un ripiano tipo
La scrivania è composta da componenti in legno di diverse dimensioni, per modellare i vari componenti e per creare i fori per le viti ho utilizzato lo stesso procedimento. Riporto qui sotto un esempio. 
Sono partita dalla creazione di un box le cui misure variavano a seconda del componente preso in considerazione
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/T1.JPG)
Ho aggiunto dei loop di supporto in corrispondenza degli angoli
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/T2.JPG)
Ho aggiunto altri loop per la modellazione dei buchi
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/T3.JPG)
Ho selezionato i vertici e ho applicato il comando chamfer
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/T4.JPG)
Ho estruso le facce ricavate e ho aggiunto dei loop di supporto
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/T5.JPG)
Infine ho applicato il turbosmooth
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/T6.JPG)

#Modellazione di una vite
Per quanto riguarda la modellazione della vite sono partita da un cilindro con 8 sides e 4 height segmentes 
Questo mi ha permesso di creare manualmente una spirale
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura.JPG)
Successivamente ho cancellato i loop orizzontali ed ho estruso la spirale ottenuta
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura2.JPG) 
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura3.JPG)
Ho selezionato i loop che compongono la spirale e ho assegnato loro un valore di crease pari ad 1 in modo tale che mantenessero la forma una volta applicato il turbosmooth
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura13.JPG)
Ho modellato la parte superiore e inferiore attraverso i comandi extrude e scale e attraverso l'aggiunta di loop di supporto
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura14.JPG)
Attraverso il comando bevel ho creato un secondo ottagono all'interno della faccia superiore
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura15.JPG)
Ho selezionato 4 segmenti perpendicolari e ho applicato il comando extrude al fine di creare l'incisione a croce, ho spostato i vertici al fine di rendere la forma meno cucva ed ho inserito dei loop di supporto
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura17.JPG)
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura16.JPG)
![](https://raw.githubusercontent.com/ilariafiorentini/labmod17_ex2/master/img/tutorial/Cattura18.JPG)

