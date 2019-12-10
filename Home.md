# Descrizione del progetto
In questo progetto, scritto in java, troviamo un programma che usa la struttura client-server e la teoria del protocollo usato, che costituisce il programma. Esso sfrutta il protocollo **UDP** per comunicare con il server e viceversa, con il client. 
Nei prossimi Sottocapitoli ci saranno le istruzioni con immagini per usare i DatagramSocket, che abbiamo studiato e approfondito in classe, usando una classe in Java che ci permette di comunicare in rete con il protocollo **UDP**.

Esso è suddiviso in due cartelle: Client e Server.

Per facilitare l'utilizzo della chat a qualunque utente il client e il server usano una GUI (Graphical User Interface) che è un tipo di interfaccia utente che consente l'interazione uomo-macchina in modo visuale utilizzando rappresentazioni grafiche.

# Teoria
##  **Client**

Il software client in genere è di limitata complessità, limitandosi normalmente ad operare come interfaccia verso il server. In generale nel campo informatico il termine client indica una componente che accede ai servizi o alle risorse di un'altra componente, detta server. In questo contesto si può quindi parlare di client riferendosi all'hardware o al software.

La composizione della cartella Client è la seguente:
* ChatClient: è la classe principale, il main
* GUI: è la classe che tiene l'interfaccia grafica
* Manda: contiene UDPSocket e il suo metodo per inviare i pacchetti
* Ricevi: contiene UDPSocket e il suo metodo per ricevere i pacchetti

Un client utilizza un **DatagramSocket** che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole.

Il DatagramSocket viene utilizzato in due modi:

1. Per "parlare": quando l'utente desidera inviare un messaggio utilizza il pulsante "Invia". Il pulsante Invia chiama il metodo di invio del client che consente a DatagramSocket di inviare un DatagramPacket al socket specificato (indirizzo IP e porta). In altre parole, questo pulsante chiama un metodo che recupera semplicemente il messaggio scritto dall'utente nel campo di input e lo invia al server.

**udp_socket.send (user_input.getText ())**;

2. Per "ascoltare": non appena un client si connetterà ad un server, inizierà ad attendere di ricevere messaggi dal server. Una volta ricevuto uno, il messaggio verrà visualizzato nella sezione di output.

**udp_socket.recieve ();**

## **Server**

Il software server, oltre alla gestione logica del sistema, deve implementare tutte le tecniche di gestione degli accessi, allocazione e rilascio delle risorse, condivisione e sicurezza dei dati o delle risorse.

La composizione della cartella ChatServer è la seguente:

* ChatServer: contiene il metodo principale
* GUI (GraphicalUser Interface)
* ClientServer: serve per la connessione tra client e server

Il server è in grado di ascoltare nella porta UDP-Echo specifica, assegnata a 7777, grazie a DatagramSocket che è una tipologia di socket che utilizza una connessione basata sul protocollo UDP. Ciò significa che l’invio dei dati avviene mediante il trasferimento di piccoli datagrammi, senza garantire il corretto ordine d’arrivo e la correttezza dell’informazione. Il client e il server non instaurano una vera a propria connessione, ma il client comunica direttamente con il server, quando vuole.

Il server è in grado di inviare messaggi, grazie a DatagramPacket. In effetti, tali pacchetti possono memorizzare il socket di ricezione (IP e porta). Pertanto, DatagramSocket sa dove inoltrare quel pacchetto.

Inoltre DatagramPacket nomeDatagramPacket = new DatagramPacket(buffer, buffer.length) crea un pacchetto con i buffer che abbiamo precedentemente creato utilizzando il codice byte[] buffer = new byte[1024].

Per ricevere il pacchetto in arrivo dal client si utilizza server.receive(nomeDatagramPacket).

I comandi nomeDatagrampacket.getAddress() e nomeDatagrampacket.getPort() permettono di risalire all'indirizzo IP e alla porta con i quali il pacchetto è stato inviato, quindi permettono di scoprire il mittente del messaggio in arrivo.

## Protocollo UDP

lo User Datagram Protocol, abbreviato UDP, è un protocollo che consente l’invio senza connessione di datagrammi nelle reti basate su IP. Per raggiungere i servizi desiderati sugli host di destinazione, il protocollo ricorre alle porte elencate come uno dei componenti principali nell’intestazione UDP. Come molti altri protocolli di rete, UDP rientra nella famiglia di protocolli Internet, sebbene questo vada classificato nel livello di trasporto e quindi come istanza intermediaria tra il livello di rete e quello di applicazione. Con lo User Datagram Protocol un’applicazione può inviare delle informazioni molto velocemente, in quanto non occorre creare una connessione con il destinatario né attendere una risposta. Tuttavia, non vi sono garanzie che i pacchetti arrivino interi e nella stessa sequenza in cui sono stati inviati. Inoltre, questo protocollo è esposto a manipolazioni o accessi di terzi. I pacchetti difettosi sono riconoscibili da una checksum (somma di controllo).
![](https://github.com/CuruliucSebastian5CiPeano/ChatClientServer/blob/master/User-Datagram-Protocol-3.png?raw=true)

##  GUI (Graphical User Interface)

Quando si dota un programma di una GUI cambia completamente il ciclo di vita del programma.

Swing è un framework per Java, appartenente alle Java Foundation Classes (JFC) e orientato allo sviluppo di interfacce grafiche. Parte delle classi del framework Swing sono implementazioni di widget (oggetti grafici) come caselle di testo, pulsanti, pannelli e tabelle.

La libreria Swing viene utilizzata come libreria ufficiale per la realizzazione di interfacce grafiche in Java. È un'estensione del precedente Abstract Window Toolkit. La differenza principale tra i due è che i componenti Swing sono scritti completamente in codice Java.

![](https://github.com/CuruliucSebastian5CiPeano/ChatClientServer/blob/master/HeidiSQL_logon2%20(1).gif?raw=true)

## Socket

Un socket è un oggetto software che permette l'invio e la ricezione di dati, tra host remoti (tramite una rete) o tra processi locali (Inter-Process Communication). Più precisamente, il concetto di socket si basa sul modello Input/Output su file di Unix, quindi sulle operazioni di open, read, write e close; l'utilizzo, infatti, avviene secondo le stesse modalità, aggiungendo i parametri utili alla comunicazione, quali indirizzi, numeri di porta e protocolli.

Socket locali e remoti in comunicazione formano una coppia (pair), composta da indirizzo e porta di client e server; tra di loro c'è una connessione logica. Solitamente i sistemi operativi forniscono delle API per permettere alle applicazioni di controllare e utilizzare i socket di rete. Inoltre,la funzione dei socket è quella di indirizzamento dei processi.
![](https://github.com/CuruliucSebastian5CiPeano/ChatClientServer/blob/master/ClientServerSocket.jpg?raw=true)

# Descrizione del procedimento

L'obiettivo del Primo Step(1) del progetto era quello di modificare in modo opportuno l'esercitazione eseguita in precedenza,ovvero "ServerEcho" e renderla una chat dall'aspetto di base molto semplice ma con determinate caratteristiche fondamentali per l'adeguato funzionamento,il Client doveva quindi essere in grado di connettersi al Server e rimanere in ascolto,con la possibilità di poter ricevere messaggi da qualche altro utente in qualsiasi momento. 

Il **Server** doveva quindi essere in grado di inoltrare un messaggio ricevuto da un utente(Client) a tutti gli utenti connessi alla Chat **Client**.

Infine per poter verificare l'efficienza del lavoro eseguito,mi sono preoccupato di creare 5 coppie di Server-Client e verificarne la comunicazione tra loro attraverso l'invio e la ricezione di messaggi mediante la chat.

