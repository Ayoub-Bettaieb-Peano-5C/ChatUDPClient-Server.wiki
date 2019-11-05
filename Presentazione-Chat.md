Gli obiettivi di questa esercitazione sono la creazione di una Chat tra diversi Client con l'utilizzo di un Server.
Ho preso spunto da ciò che è stato caricato dal professore su GitHub e ho apportato le modifiche richieste.

Inizialmente ci sono due progetti: ServerUDPEcho e ChatUDPClient.
* Il Server ha due classi : ServerUDPEcho.java e UDPEcho.java;
* Il Client ha tre classi : ChatUDPClient.java, ReceiveFromServerAndPrint.java e SendUserInputToServer.java;

Nel ServerUDPEcho creo il Thread e lo inizializzo. 

Il server deve rimanere sempre in ascolto per ricevere i messaggi dal Client e quindi si deve eseguire un ciclo infinito (es. for(;;) ).


