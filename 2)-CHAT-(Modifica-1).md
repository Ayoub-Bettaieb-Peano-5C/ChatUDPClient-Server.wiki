Ora inizia l'esercitazione vera e propria.

Come preannunciato nell'ultima pagina abbiamo introdotto la chat.

I progetti che sono stati utilizzati per eseguire le modifiche sono state fornite dal professore su GitHub e abbiamo fatto un semplice fork per poterli usare. Dopo aver capito come funziona il codice, abbiamo apportato tre modifiche al codice descrivendole su tre Wiki differenti.

In questa Wiki verrà descritta la prima modifica.

**"Modificare Client per richiedere all'utente un "user name" affinchè possa essere inviato al server insieme ai messaggi"**

In questa modifica, molto semplicemente, bisognava richiedere all'utente, nel momento in cui volesse avviare una chat, l'username.

Le modifiche che sono state presentate nel codice sono le seguenti:

Lato Client : L'inserimento di un IF che serviva come controllo dell'username; semplicemente si inserisce la condizione per la quale si verifica se l'username è esistente o meno, se è vero allora avviene la comunicazione e si apre la chat, altrimenti la comunicazione fallisce. Nella console output, nel caso di utente accettato, l'username dovrà apparire prima del messaggio in questo modo:

 


