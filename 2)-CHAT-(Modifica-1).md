Ora inizia l'esercitazione vera e propria.

Come preannunciato nell'ultima pagina abbiamo introdotto la chat.

I progetti che sono stati utilizzati per eseguire le modifiche sono state fornite dal professore su GitHub e abbiamo fatto un semplice fork per poterli usare. Dopo aver capito come funziona il codice, abbiamo apportato tre modifiche al codice descrivendole su tre Wiki differenti.

In questa Wiki verrà descritta la prima modifica.

**"Modificare Client per richiedere all'utente un "user name" affinchè possa essere inviato al server insieme ai messaggi"**

In questa modifica, molto semplicemente, bisognava richiedere all'utente, nel momento in cui volesse avviare una chat, l'username.

Le modifiche che sono state presentate nel codice sono le seguenti:

Lato Client : Abbiamo modificato la classe che contiene il thread _SendUserInput_ affinchè si potesse richiedere all'utente un username; Semplicemente dopo aver dichiarato una variabile **username** di tipo **String**, si stampa la richiesta e dopodichè si legge ciò che l'utente ha inserito. Se è corretto si procede con l'inizio della chat.

![](https://github.com/Ayoub-Bettaieb-Peano-5C/ChatUDPClient-Server/blob/master/Username.PNG)
 


_Nota bene: L'implementazione di un username sarà modificata con l'aggiunta della GUI, per cui avrà piu' condizioni;_