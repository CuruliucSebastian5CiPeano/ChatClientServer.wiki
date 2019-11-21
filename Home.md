# Descrizione del progetto
In questo progetto, scritto in java, troviamo un programma che usa la struttura client-server e la teoria del protocollo usato, che costituisce il programma. Esso sfrutta il protocollo **UDP** per comunicare con il server e viceversa, con il client. 
Nei prossimi Sottocapitoli ci saranno le istruzioni con immagini per usare i DatagramSocket, che abbiamo studiato e approfondito in classe, usando una classe in Java che ci permette di comunicare in rete con il protocollo **UDP**.

Esso è suddiviso in due cartelle: Client e Server.

Per facilitare l'utilizzo della chat a qualunque utente il client e il server usano una GUI (Graphical User Interface) che è un tipo di interfaccia utente che consente l'interazione uomo-macchina in modo visuale utilizzando rappresentazioni grafiche.

# Teoria
##  **Client**

Il software client in genere è di limitata complessità, limitandosi normalmente ad operare come interfaccia verso il server. In generale nel campo informatico il termine client indica una componente che accede ai servizi o alle risorse di un'altra componente, detta server. In questo contesto si può quindi parlare di client riferendosi all'hardware o al software.

La composizione della cartella Client è la seguente:
-ChatClient: è la classe principale, il main
-GUI: è la classe che tiene l'interfaccia grafica

## **Server**

Il software server, oltre alla gestione logica del sistema, deve implementare tutte le tecniche di gestione degli accessi, allocazione e rilascio delle risorse, condivisione e sicurezza dei dati o delle risorse.