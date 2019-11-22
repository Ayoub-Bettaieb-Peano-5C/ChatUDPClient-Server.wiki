Questa modifica è stata è stata implementata nel server poichè si volevano visualizzare gli ultimi 10 messaggi di un utente.
Al momento dell'inserimento dell'username, se quest'ultimo aveva inviato dei messaggi durante un suo primo accesso, gli ultimi 10 di questi verranno visualizzati in ordine cronologico fino ad un massimo di 10. 
![](https://github.com/Ayoub-Bettaieb-Peano-5C/ChatUDPClient-Server/blob/master/tempsnip.png)

Dopo aver inviato un messaggio dopo un secondo accesso con lo stesso username appariranno gli ultimi 10 messaggi come mostrato in figura.

**Realizzazione**

La classe che invia gli ultimi 10 messaggi è il Server.
Con l'implementazione di una LinkedList vengono memorizzati gli ultimi 10 messaggi da inviare al Client.
E' stata utilizzata una LinkedList poichè molto piu' comoda rispetto alle altre liste per il nostro caso.

_Dichiarazione della LinkedList:_
 
_LinkedList String ultimi10messaggi = new LinkedList String ();_

Come ultimo step abbiamo inserito qualche condizione per gestire al meglio gli ultimi 10 messaggi.

 
 