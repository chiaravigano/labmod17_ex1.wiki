* * Modellazione di un paio di forbici * *

1. Dopo aver inserito le tre immagini come riferimento, iniziare a modellare il paio di forbici partendo da un cilindro posizionato sull'immagine mediante la visone "top", questo cilindro deve avere 17 "lati".
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%201.png)

2. Convertire il cilindro in "editable poly" e aggiungere un "edit poly" dalla modifier list.
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%202.png)
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%203.png)

3. schiacciando su "edit poly" si apre una finestra con i nomi dei subobject e selezionare "polygon", andare a selezionare la faccia superiore e quella inferiore e infine cliccare su inset per creare una zona più in centro rispetto alla faccia principale. Successivamente cliccare su "canc" o "delete".
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%204.png)

4. Dopo aver selezionato "edges" del buco superiore e del buco inferiore cliccare su "bridge" e creare un collegamento tra i diversi vertici (superiore con quello inferiore) mediante il comando "connect". 
Eliminare successivamente gli edges obliqui. ![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%205.png)

5. Selezionare i 9 "trapezi" come in foto da "edit poly" - "edges".
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%206.png)

6. Far compiere a questi edges selezionati un movimento verso la zona di curvatura del foro dove andranno inserite le dita nella realtà (verso dx.).
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%207.png)

7. Dopo aver fatto compiere un movimento a questi edges, selezionare i "vertex" della parte inferiore del manico ma solo la parte esterna e muoverli verso la zona di raccordo tra il manico e la parte metallica (verso dx.).
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%208.png)

8. Una volta raggiunta la zona desiderata, selezionare un "edge" della faccia superiore ma uno tra quelli posizionati vicino alla zona di raccordo. Cliccare "ring" e successivamente "connect" creando così un 2 edges continui su tutta la faccia superiore (fare la stessa cosa anche nella parte inferiore).
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%209.png)

9. Si ottiene un "manico" da modificare come questo. per modificarlo e ottenere la forma desiderata, giocare con il movimento dei "vertex" nella sezione "edit poly" e anche creando loop o ring a seconda dei desideri.
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2010.png)


10. Modificando il tutto si ottiene un oggetto come quello in foto. Una volta ottenuto applicare "turbosmooth" trovandolo sempre nella barra "modifier list".
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2011.png)
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2012.png)

11. Per creare l'altro manico è necessario cliccare sull'oggetto e andando nella "modifier list" premere su "simmetry" e cliccare su "y". Nella finestra delle modifiche cliccando su "simmetry" compare una sotto - finestra chiamata "mirror" - cliccarci sopra - e nella zona lavoro muovere il riquadro arancione fino a portare l'atro manico "specchiato" nella posizione desiderata. 
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2013.png)

12. Dal manico selezionare una striscia di "polygon" (come in foto) e clonarlo premendo shift quando si muove la parte selezionata.
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2014.png)

13. Selezionando sulla parte clonata, clicco su "extrude" e continuo ad estrudere e modificare la forma della lama metallica mediante l'utilizzo dei "vertex". 
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2015.png)

14. Si ottiene la lama metallica delle forbici. Per creare l'altra lama metallica clonare quella ottenuta e ruotando il clone vado a posizionarlo in corrispondenza di quello dell'immagine, sotto a quello ottenuto in precedenza. 
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2016.png)

15. Per Unire lame metalliche tra di loro e con i manici, basta attivare gli "snap" (vertex e edges).
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2017.png)

16. Uniti, creare i "bulloni" necessari al movimento delle lame. Creo delle sfere e modifico nella zona "parametri" l'emisfero creando una semi sfera. La clono e la semi sfera clonata deve essere ruotata di 180° e diminuita di dimensione mediante il comando "scale". Per unirle anche loro alle lame uso ancora una volta gli "snap", posizionandole nella zona esatta. Una volta concluso seleziono tutto l'oggetto e clicco su "attach" per farlo diventare un oggetto unico e non formato da tante parti isolate. Con Turbosmooth attivato.
![](https://github.com/chiaravigano/labmod17_ex1/blob/master/img/tutorial/870057%2018.png)