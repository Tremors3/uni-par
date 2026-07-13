# TCP

## `1. `

## `2. BUFFER, CONTROLLI DI FLUSSO E DI CONGESTIONE`

Il sistema operativo gestisce buffer di invio e ricezione per diversi motivi, molti dei quali sono legati al controllo di flusso e alla gestione della congestione:

- **Controllo di flusso**: I buffer aiutano a gestire la velocità con cui i dati vengono inviati e ricevuti, evitando che il destinatario venga sopraffatto da una quantità di dati superiore alla sua capacità di elaborazione. Se il ricevente ha un buffer limitato e non può gestire dati troppo rapidamente, il sistema operativo può usare il buffer per temporaneamente "immagazzinare" i dati fino a quando il destinatario è pronto a processarli.

- **Gestione della congestione**: I buffer sono fondamentali per affrontare la congestione della rete, in cui il traffico elevato può rallentare la trasmissione dei dati. Il buffer consente di immagazzinare temporaneamente i dati che non possono essere inviati immediatamente, riducendo il rischio di perdita di pacchetti e ritrasmissioni non necessarie, che peggiorerebbero ulteriormente la congestione.

- **Efficienza nella gestione delle risorse**: Utilizzare i buffer permette al sistema operativo di raggruppare i dati in blocchi più grandi, riducendo il numero di operazioni di lettura e scrittura e ottimizzando l'uso della CPU e della memoria.

In sintesi, i buffer permettono al sistema operativo di gestire in modo più efficace il flusso di dati, migliorando la stabilità e l'efficienza della comunicazione di rete anche in situazioni di congestione o di squilibri di velocità tra mittente e destinatario.

## `3. Gestione delle perdite e degli errori con Acknowledgment (ACK e NACK)`

In TCP, la gestione delle perdite è affidata ai pacchetti di **acknowledgment** (ACK). Quando il destinatario riceve un pacchetto correttamente, invia un acknowledgment al mittente, confermando che il pacchetto è stato ricevuto senza errori. Se invece il destinatario riceve un pacchetto corrotto, lo scarta senza inviare alcuna notifica di errore (negative acknowledgment).

Non sono previsti **negative acknowledgment** (NACK) in TCP, poiché il protocollo è stato progettato per favorire l'efficienza prestazionale. In alcuni protocolli, come il WiFi, esistono i NACK, che segnalano al mittente la ricezione di un pacchetto corrotto, facilitando la gestione degli errori in reti più suscettibili a interferenze.

## `4. Duplicazione dei pacchetti`

La duplicazione dei pacchetti in TCP può verificarsi quando un pacchetto di **acknowledgment** (ACK) viene **perso durante la trasmissione**. In questo caso, il mittente non riceve conferma della corretta ricezione del pacchetto e, presumendo che non sia arrivato, lo ritrasmette. Di conseguenza, il destinatario potrebbe ricevere più volte lo stesso pacchetto.

Per gestire queste duplicazioni, TCP utilizza numeri di sequenza per identificare ogni pacchetto univocamente, permettendo al destinatario di riconoscere i duplicati e scartarli, garantendo così una comunicazione affidabile.

## `5. Località delle Porte - La Quintuppla`

Nel modello TCP/IP, il **range di porte di TCP è completamente indipendente da quello di UDP**. I numeri di porta sono "locali" rispetto al protocollo di trasporto, nel senso che le stesse porte possono essere usate in modo indipendente da TCP e UDP senza conflitti.

Per **identificare** una singola connessione in modo **univoco**, non basta una coppia di informazioni, come il numero di porta. Viene invece usata una quintuppla che include:

*Protocollo di Trasporto* - *Porta del Mittente* - *Porta del Destinatario* - *Indirizzo IP del Mittente* - *Indirizzo IP del Destinatario*.

## `6. Client Utilizza Porte Alte`

Quando un processo server si mette in ascolto, utilizza una well-known port (nel range 0-1023), per essere facilmente individuato dai client che intendono connettersi.

Dall'altra parte, un client che si connette a un server usa una porta alta (di solito sopra 49152, in un range assegnato dinamicamente dal sistema operativo). Questo approccio offre due vantaggi principali:

1. **Accesso senza privilegi amministrativi**: usando una porta alta, il client non ha bisogno di permessi speciali per iniziare la comunicazione.

2. **Evitare conflitti**: le porte basse sono riservate per servizi noti e server, quindi l'uso delle porte alte da parte dei client riduce il rischio di interferenze con altri servizi.


## *`7. "Esistono analogie tra protocolli di livello 3 e 4 che abbiamo visto per quanto riguarda flussi di pacchetti?"`*

Sì, esistono alcune analogie tra i flussi di pacchetti nei protocolli di livello 3 (ad esempio **ICMP**) e quelli di livello 4 (come **TCP**):

### Identificazione del Flusso:

- Nel caso di **ICMP Echo** (usato spesso per il comando ping), ogni pacchetto include un **identificatore (id)** e un **numero di sequenza (icmp_seq)** per **distinguere ogni pacchetto all'interno di una stessa comunicazione**. Questi campi permettono al destinatario di riconoscere e rispondere correttamente a ciascun pacchetto, facilitando il tracciamento del flusso di dati.

- In **TCP**, ogni pacchetto ha numeri di sequenza e di acknowledgment, che permettono di identificare, tracciare e confermare ciascun pacchetto inviato. Questa numerazione serve anche a garantire l'ordine dei pacchetti e a rilevare eventuali duplicati.

### Sequenzialità e Stato della Connessione:

- ICMP è un **protocollo stateless**: ogni pacchetto è indipendente dagli altri e non mantiene uno stato di connessione persistente tra mittente e destinatario.

- TCP, al contrario, è **stateful** e gestisce una connessione con un processo di handshaking, mantenendo lo stato di ciascun pacchetto inviato e ricevuto per garantire l'affidabilità della connessione.

Queste somiglianze e differenze evidenziano come entrambi i protocolli gestiscono i flussi di pacchetti in modo ordinato, ma TCP lo fa in modo più complesso per garantire affidabilità e controllo, mentre ICMP si limita a inviare e ricevere pacchetti senza ulteriore gestione o stato.

## `8. CAMPI DELL'HEADER TCP`

SOURCE PORT (16 bit)

```
Descrizione:
Indica il numero di porta del mittente. Ogni applicazione o processo su una macchina può essere identificato attraverso una porta logica.

Dettaglio:
Questo campo è utilizzato per distinguere quale applicazione o processo ha inviato il segmento TCP.
```

DESTINATION PORT (16 bit)

```
Descrizione:
Indica il numero di porta del destinatario, ovvero il processo o servizio che deve ricevere i dati sul dispositivo di destinazione.

Esempio:
Una connessione HTTP utilizza solitamente la porta 80 come destinazione.
```

SEQUENCE NUMBER (32 bit)

```
Descrizione:
Numero di sequenza del segmento, che rappresenta la posizione del primo byte nel flusso di byte che si sta trasmettendo. Questo è fondamentale per la ricostruzione dei dati e per garantire l'affidabilità del protocollo TCP.

Funzionamento:
Se un flusso è segmentato, il numero di sequenza è incrementato in base al numero di byte trasmessi.

Il numero iniziale è scelto casualmente all'inizio della connessione per motivi di sicurezza e per evitare conflitti tra connessioni contemporanee.
```

ACKNOWLEDGMENT NUMBER (32 bit)

```
Descrizione:
Numero di acknowledgment (ACK), utilizzato per confermare la ricezione di byte nel flusso. Indica il numero di sequenza che il mittente si aspetta di ricevere come prossimo byte.
```

HLEN (4 bit)

```
Descrizione:
Lunghezza dell'header TCP espressa in multipli di 4 byte (32 bit). Il valore minimo è 20 byte, ma può essere più grande se sono presenti opzioni.

Nota Importante:
Se non vi sono opzioni, il valore di HLEN è 20 byte.
```

RESERVED (4 bit)

```
Descrizione:
Campo riservato per usi futuri. Deve essere impostato a zero e ignorato dai ricevitori.
```

CODE BIT (6 bit)

```
Descrizione:
Una collezione di bit utilizzati come una bitmask. Ogni bit ha un significato specifico e viene utilizzato per gestire la connessione TCP.
Significato dei bit principali:
- SYN: Apertura di una connessione (sincronizzazione iniziale).
- FIN: Chiusura affidabile della connessione.
- RST: Reset della connessione, chiusura non affidabile.
- ACK: Conferma che il pacchetto è un acknowledgment.
- URG: Se impostato a 1, indica che il campo Urgent Pointer contiene un valore valido per indicare dati urgenti.
- PSH: Indica che i dati devono essere consegnati subito al livello applicativo, senza attendere buffering.

Dettaglio sulle opzioni meno comuni:
- URG (Urgent): Dati considerati urgenti dal livello applicativo (ad esempio, segnali speciali come ^C o ^Z). L'Urgent Pointer indica il termine dei dati urgenti.
- PSH (Push): Quando attivato, indica che i dati devono essere inviati immediatamente all'applicazione ricevente senza passare per il buffering.
```

WINDOW SIZE (16 bit)

```
Descrizione:
Dimensione della finestra di ricezione. Indica quanti byte il destinatario è disposto ad accettare prima di dover inviare un acknowledgment. È essenziale per il controllo di flusso in TCP.
```

CHECKSUM (16 bit)

```
Descrizione:
Campo utilizzato per verificare l'integrità dei dati nel segmento TCP. Il checksum è calcolato sull'intero segmento e su un pseudo-header, che include gli indirizzi IP sorgente e destinazione, il protocollo e la lunghezza del segmento.
```

URGENT POINTER (16 bit)

```
Descrizione:
Indica la posizione del termine dei dati urgenti nel flusso. È utilizzato solo se il bit URG è impostato a 1. Permette la trasmissione "out-of-band" di dati prioritari (come segnali di interruzione).

Dettaglio:
I dati urgenti iniziano dall'inizio del segmento e finiscono nella posizione indicata da questo campo. Se il valore è 0, non ci sono dati urgenti.
```

TCP OPTIONS (variabile)

```
Descrizione:
Campo opzionale utilizzato per negoziare parametri specifici della connessione, come la dimensione massima del segmento (MSS). La lunghezza è variabile e, se necessario, viene aggiunto zero padding per garantire che l'header abbia una lunghezza multipla di 32 bit.

Nota:
Anche in IP esisteva un campo simile per aggiungere opzioni extra.
```

ZERO PADDING (variabile)

```
Descrizione:
Campo aggiunto per garantire che l'header TCP abbia una lunghezza multipla di 32 bit. Questo è essenziale per rispettare gli allineamenti richiesti dalla struttura dati.
```

## `9. MSS - Maximum Segment Size`

Le **TCP OPTIONS** consentono di negoziare il valore del **Maximum Segment Size (MSS)** durante l'instaurazione di una connessione. L'obiettivo principale è ottimizzare la trasmissione dei dati rispettando i seguenti principi:

1. **Evitare frammentazioni**:
    - Minimizzare la frammentazione a livello di rete (IP) durante l'attraversamento dello stack.

2. **Ottimizzare l'utilizzo della banda**:
    - Garantire che i segmenti TCP si adattino ai buffer dei dispositivi coinvolti nella comunicazione.

**Scenari problematici del MSS:**

**MSS troppo piccolo**: Comporta un overhead eccessivo, dato che una maggiore porzione di ogni pacchetto è occupata dagli header (TCP/IP), riducendo l'efficienza.

**MSS troppo grande:** Aumenta il rischio di frammentazione nei livelli sottostanti (IP o Ethernet). Se un segmento frammentato subisce una perdita anche di un solo frammento, l'intero segmento originale deve essere ritrasmesso (il livello TCP lavora a livello del segmento, non dei singoli frammenti).

**Valore predefinito di MSS:** Il valore di default MSS è 536 byte, calcolato come: 576 byte (default MTU per IPv4) - 20 byte (header IP) - 20 byte (header TCP).

**Valore massimo di MSS:** Quando trasmettiamo su una rete con protocollo IPv4 e livello di collegamento Ethernet, la dimensione massima cosnigliata di un segmento TCP può essere calcolata considerando:

- Dimensione massima di un **pacchetto Ethernet** (MTU): 1500 byte.
- **Header Ethernet**: 20 byte.
- **Header IPv4**: 20 byte (senza opzioni).
- **Header TCP**: 20 byte (senza opzioni).

**Dimensione massima del segmento TCP** = 1500 - 20 (header Ethernet) - 20 (header IPv4) = 1460 byte.

**Dimensione massima dei dati trasportabili dal segmento TCP** = 1500 - 20 (header Ethernet) - 20 (header IPv4) - 20 (header TCP) = 1440 byte.

> **MSS**: Dimensione massima del segmento, client e server non si invieranno mai segmenti di dimensione maggiore del MSS. Di solito viene scelto in base alla dimensione dei pripri MTU. Non è proprio uguale all'MTU la dimensione del segmento, sarà nu po' più piccolo. Quando si parla di MTU naturlamente sitamo parlando di Path MTU che identifica l'MTU del percorso dal mittente al destinatario. L'opzione MSS è sempre presente nell'HandShake ma è un'opzione che possiamo inviare anche successivamente all'apertura, in modo da rinegoziare l'MSS nel caso in cui il Path MTU cambia nel tempo. In questo modo evitiamo di fare frammentazione. Questo naturalmente non è vero se la frammentazione avviene nei router (per ipv4, per ipv6 questo non può avvenire), anche se è fortemente specificato che sono gli end-point della comunicazione a dover applicare la frammentazione, nel caso debba venir fatta.

## `10. PIGGYBACKING`

**Piggybacking** è una tecnica di ottimizzazione utilizzata dal protocollo TCP per migliorare la gestione degli **Acknowledgment (ACK)**, riducendo il numero di pacchetti trasmessi e migliorando l'efficienza complessiva.

**Principio di funzionamento:**

Invece di inviare un pacchetto separato solo per confermare la ricezione di un segmento (**ACK**), TCP consente di combinare i dati da trasmettere con il messaggio di acknowledgment. Questo approccio viene sfruttato in scenari bidirezionali, in cui un host deve:

1. **Confermare la ricezione di dati ricevuti da un altro host**.
2. **Trasmettere dati al mittente originale**.

In questo modo, un solo pacchetto TCP trasporta contemporaneamente:

- **Dati del flusso corrente**.
- **ACK per i dati ricevuti dall'altro host**.

Il termine "piggybacking" deriva dall'idea di "portare a cavallo": i dati e l'ACK "viaggiano insieme" nello stesso pacchetto.

**Gestione degli ACK nel TCP**

Normalmente, **TCP non invia un ACK immediatamente** dopo aver ricevuto un pacchetto.

L'**invio viene ritardato** brevemente (di solito pochi millisecondi) per verificare se ci sono dati da trasmettere contemporaneamente, permettendo così di utilizzare piggybacking.

In caso di assenza di dati da inviare, l'ACK viene comunque spedito come pacchetto separato al termine del ritardo.

## `10. Apertura e Gestione delle Connessioni TCP`

TCP è un protocollo orientato alla connessione e garantisce affidabilità sia nell'apertura che nella chiusura delle connessioni. Per questo motivo, il client continua a tentare di connettersi fino a quando la connessione non viene stabilita correttamente.

### Numeri di Sequenza

I numeri di sequenza (Sequence Number) non partono da zero. Ogni connessione stabilisce un **numero di sequenza iniziale casuale**, che viene scelto autonomamente da ciascun host. Questo comportamento è importante per garantire la sicurezza e l'unicità delle connessioni.

L’apertura della connessione avviene tramite il **Three-Way Handshake (3WHS)**, un meccanismo a tre fasi che permette a client e server di sincronizzare i numeri di sequenza e confermare l’apertura della connessione:

1. **Primo passaggio:**
    - Il client invia un pacchetto TCP con il flag **SYN** attivo e comunica il proprio **CLIENT_SEQUENCE_NUMBER**, scelto casualmente. Questo numero rappresenta il punto di partenza per la numerazione di tutti i pacchetti che il client invierà al server durante la connessione.

2. **Secondo passaggio:**
    - Il server risponde con un pacchetto in cui:
        - Il flag **SYN** è attivo per indicare l’intenzione di stabilire la connessione.
        - Il flag **ACK** è attivo e il campo **ACKNOWLEDGMENT_NUMBER** è impostato a `CLIENT_SEQUENCE_NUMBER + 1`, confermando così la ricezione del messaggio del client.
        - Il server include il proprio **SERVER_SEQUENCE_NUMBER**, scelto casualmente, che rappresenta l’inizio della numerazione dei pacchetti inviati dal server al client.

3. **Terzo passaggio:**
    - Il client risponde con un pacchetto contenente:
        - Il flag **ACK** per confermare la ricezione del numero di sequenza del server.
        - A questo punto, la connessione è stabilita, e il client e il server possono iniziare a scambiarsi dati.

Quando il flag **SYN** è attivo in un messaggio, il valore del **Sequence Number** viene interpretato come il primo numero di sequenza valido per la connessione.

### Acknowledgment Number

Il campo **ACKNOWLEDGMENT_NUMBER** non rappresenta il numero di sequenza dell’ultimo pacchetto ricevuto, ma indica il numero di sequenza **del prossimo pacchetto atteso**. In questo modo, il destinatario segnala al mittente che tutti i pacchetti fino al numero precedente sono stati ricevuti correttamente.

### SYN e Piggybacking

Nel terzo messaggio del 3WHS, il client può opzionalmente inviare dati insieme all’ACK, utilizzando una tecnica chiamata **piggybacking**. Questa ottimizzazione consente di ridurre il numero di pacchetti inviati, combinando dati e conferme in un unico segmento. Tuttavia, il piggybacking viene utilizzato solo se il client ha già dati pronti da inviare immediatamente dopo l'apertura della connessione.

```
    client                                                         server
      |                                                               |
      |           connection_request(SYN=1, seq=client_isn)           |
      |-------------------------------------------------------------->|
      |                                                               |
      |                                                               |
      |  connection_granted(SYN=1, seq=server_isn, ack=client_isn+1)  |
      |<--------------------------------------------------------------|
      |                                                               |
      |                                                               |
      | connection_granted(SYN=0, seq=client_isn+1, ack=server_isn+1) |
      |-------------------------------------------------------------->|
      |                                                               |
      V                                                               V
    time                                                            time  
```

## `11. Chiusura Affidabile e Inaffidabile di TCP`

TCP offre due modalità di chiusura della connessione: una affidabile e una inaffidabile. Di seguito vengono descritte entrambe.

### Chiusura Affidabile di TCP

La chiusura affidabile segue una procedura più complessa rispetto all'apertura, sebbene possa sembrare simile a prima vista. Questo meccanismo garantisce il rilascio ordinato delle risorse coinvolte nella connessione.

La chiusura avviene in **quattro passaggi** e richiede il disaccoppiamento tra i messaggi di acknowledgment e di chiusura definitiva. Questo è necessario perché il ricevente della richiesta di chiusura deve completare operazioni di rilascio delle risorse a livello applicativo (ad esempio chiudere un file descriptor) prima di inviare il segnale definitivo di chiusura.

#### Ecco come funziona:

1. Primo passaggio:
    - Un host invia un pacchetto TCP con il flag **FIN** attivo per indicare la richiesta di chiusura della connessione.

2. Secondo passaggio:
    - Il ricevente risponde con un pacchetto in cui il flag **ACK** è attivo, confermando la ricezione della richiesta di chiusura.

3. Terzo passaggio:
    - Dopo aver completato il rilascio delle risorse a livello applicativo, il ricevente invia un pacchetto con il flag **FIN** per indicare che anche lui è pronto a chiudere la connessione.

4. Quarto passaggio:
    - Il mittente finale conferma la ricezione del pacchetto di chiusura con un **ACK**, completando così il processo di chiusura affidabile.

Questa procedura può richiedere tempi diversi a seconda delle risorse che l’applicazione deve liberare. Dopo la chiusura, il campo **TIME_WAIT** assicura che nessun segmento ritardato venga interpretato erroneamente da una nuova connessione.

### Chiusura Inaffidabile di TCP

La chiusura inaffidabile utilizza un approccio più semplice e veloce:

- L'host che desidera interrompere immediatamente la connessione invia un pacchetto TCP con il bit **RST** (Reset) attivo.

- Questo pacchetto termina la connessione senza passare attraverso un processo formale di chiusura.

Tuttavia, la chiusura inaffidabile presenta un limite:

- Se il pacchetto con il bit **RST** va **perduto**, la connessione non viene chiusa correttamente.

- Nonostante ciò, questa modalità viene usata in situazioni in cui non è possibile attendere una chiusura affidabile, ad esempio per errori di sistema o situazioni di emergenza.

## `12. Stimare il Timeout di TCP`

### Falso Positivo e Timeout

Il calcolo del timeout in TCP deve essere accurato per evitare falsi positivi:

- Un **falso positivo** si verifica quando il mittente crede che un pacchetto sia andato perso, ma in realtà non ha atteso abbastanza per riceverlo.

- Questo errore accade se il timeout viene impostato troppo basso rispetto ai reali tempi di trasmissione.

### Protocollo RTT (Round-Trip Time)

Il **Round-Trip Time (RTT)** è un parametro fondamentale per stimare correttamente il timeout. Tuttavia, ci sono alcune limitazioni:

- Il client non può conoscere il tempo esatto richiesto per la trasmissione dei dati, poiché il RTT varia a seconda delle condizioni della rete.

- L'RTT rappresenta un **lower bound** (limite inferiore): il valore reale potrebbe essere maggiore a causa di congestioni o ritardi nella rete.

### Media Pesata per Calcolare l'RTT

Per calcolare il timeout, i tempi di trasmissione più recenti sono più rilevanti, poiché riflettono meglio lo stato attuale della rete. Una semplice media aritmetica non è adatta, perché:

- Darebbe uguale peso a misurazioni più vecchie, non più rappresentative della situazione attuale.

TCP utilizza invece una **media pesata**:

- I tempi più recenti hanno un peso maggiore, mentre i valori più vecchi contribuiscono in misura minore al calcolo.

- Questo approccio consente di adattare rapidamente il valore del timeout ai cambiamenti della rete.