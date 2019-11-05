Gli obiettivi di questa esercitazione sono la creazione di una Chat tra diversi Client con l'utilizzo di un Server.
Ho preso spunto da ciò che è stato caricato dal professore su GitHub e ho apportato le modifiche richieste.

Inizialmente ci sono due progetti: ServerUDPEcho e ChatUDPClient.
* Il Server ha due classi : ServerUDPEcho.java e UDPEcho.java;
* Il Client ha tre classi : ChatUDPClient.java, ReceiveFromServerAndPrint.java e SendUserInputToServer.java;

## **Prima però fissiamo alcuni concetti generali sul Socket UDP**

1. **_InetAddress_**: Rappresenta un indirizzo IP e/o un nome di dominio che risolve in modo trasparente utilizzando un servizio DNS;

2. **_DatagramSocket_**: Rappresenta il socket che impiega il protocollo UDP;

3. **_DatagramPacket_**: Rappresenta un datagram UDP ricevuto o da trasmettere: oltre ai dati comprende l'indirizzo IP mittente o di destinazione e il numero di porta UDP mittente o destinazione;

4. **_SocketException_**: Errore di comunicazione;

5. **_ProtocolException_**: Errore del protocollo di trasporto utilizzato(UDP o TCP);

6. **_SocketTimeoutException_**: Attesa superore al timeout impostato per un'operazione di lettura o di connessione;

7. **_UnknownHostException_**: Errore di risoluzione del nome di un server in un indirizzo IP mediante il servizio DNS;

8. **_DatagramSocket()_**: E' un costruttore che crea un socket per un numero di porta UDP arbitrario;

9. **_DatagramSocket(int port)_**: E' un costruttore che crea un socket per un numero specifico di porta UDP;



10. **_void receive(DatagramPacket)_**: Attende e riceve un _datagram UDP_; in caso di timeout solleva la relativa eccezione;

11. **_void send(DatagramPacket)_**: Trasmette un _datagram UDP_;

12. **_close()_**: Chiude il socket;

***

I datagram UDP sono rappresentati da oggetti di istanza della classe _DatagramPacket()_.

I metodi fondamentali della classe sono:

* **DatagramPacket(byte[] buffer, int length)**: E' un costruttore che crea un datagram fornendo il contenuto e la dimensione espressa in byte;

* **DatagramPacket(byte[] buffer, int length, InetAddress address, int port)**: E' un costruttore che crea un datagram fornendo il contenuto e la dimensione espressa in byte, così come l'indirizzo IP e il numero di porta UDP;

* **void setAddress(InetAddress address)**: Imposta l'indirizzo IP associato al datagram;

* **InetAddress getAddress()**: Restituisce l'indirizzo IP associato al datagram;

* **void setData(byte[] buffer)**: Imposta i dati del datagram;

* **byte[] getData()**: Restituisce i dati del datagram;

* **void setLength(int length)**: Imposta la dimensione in byte dei dati del datagram;

* **int getLength()**: Restituisce la dimensione in byte dei dati del datagram;

* **void setPort(int port)**: Imposta numero di porta UDP associato al datagram;

* **int getPort()**: Restituisce il numero di porta UDP associato al datagram;

* **static InetAddress getByAddress(byte[]address)**: Restituisce un oggetto istanza della classe InetAddress a partire dalla rappresentazione binaria dell'indirizzo IP;

* **static InetAddress getByName(String host)**: Restituisce un oggetto istanza della classe InetAddress a partire da un URL, o dalla rappresentazione testuale di un indirizzo IP;

* **byte[] getAddress()**: Restituisce la rappresentazione binaria dell'indirizzo IP rappresentato dall'oggetto;

* **String getHostName()**: Restituisce l'URL corrispondente all'indirizzo IP rappresentato dall'oggetto;

* **String getHostAddress()**: Restituisce la rappresentazione testuale dell'indirizzo IP rappresentato dall'oggetto;


NOTA: _Non tutti questi metodi verranno utilizzati nell'esercitazione ChatUDPClientServer._



