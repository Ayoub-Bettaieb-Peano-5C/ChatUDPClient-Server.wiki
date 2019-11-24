In questa modifica si richiedeva l'implementazione di una classe con Interfaccia Grafica (GUIChat) che permettesse di visualizzare una chat tipo WhatsApp.
La GUI si presenta in questo modo:

![](https://github.com/Ayoub-Bettaieb-Peano-5C/ChatUDPClient-Server/blob/master/GUI.PNG)

Sono stati implementati: un Panel, un Menu, un TextField, una TextArea e un Button.

Attraverso il JMenuBar si accede alla voce Username, dopo aver cliccato si aprirà una finestra di dialogo che richiederà l'username che servirà per effettuare la comunicazione Client-Server.

![](https://github.com/Ayoub-Bettaieb-Peano-5C/ChatUDPClient-Server/blob/master/GUIusername.PNG)

L'username apparirà nell'area di chat, e quindi si potrà iniziare la comunicazione.

Vengono stampati anche gli ultimi 10 messaggi inviati/ricevuti nel client.

![](https://github.com/Ayoub-Bettaieb-Peano-5C/ChatUDPClient-Server/blob/master/Ultimi10messaggiGui.PNG)

Il bottone _**invia**_ spedisce il messaggio al **Server**, che lo riceve rimanendo in ascolto su una porta **UDP**(nel nostro caso 1077) e lo rimanda al **Client** che rimane a sua volta in ascolto con l'utilizzo di un thread(tutto ciò ci permette di visualizzare la chat). Al momento dell'invio il messaggio nel **TextField** si cancella e appare un **Alert** con l'informazione che il  messaggio è stato inviato. Sono stati aggiunti degli **ActionListner** e un **FocusListener** per la gestione dei vari componenti dei JFrame.