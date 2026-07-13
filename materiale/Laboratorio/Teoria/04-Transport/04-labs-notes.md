# Transport Layer

## `1. UDP vs TCP`

### Protocollo UDP

Quando comunichiamo tramite il protocollo UDP con un processo server, il processo client non instaura una vera e propria connessione. In termini di protocolli di rete, il comando eseguito da `client` non stabilisce alcun legame persistente. Soltanto quando vengono effettivamente inviati dati, si crea un pacchetto UDP che viene trasmesso sulla rete.

Esempio di comando:

```bash
# Monitoraggio del traffico UDP sul server
(server) $ tcpdump -nni <interface> udp and host <host_ip>

# Invio di un pacchetto UDP dal client al server
(client) $ nc -un <host_ip> <port>
```

### Three-Way Handshake (TCP)

Al contrario, quando utilizziamo il protocollo TCP, appena si esegue il comando iniziale viene instaurata una connessione. Ciò comporta lo scambio di pacchetti tra il client e il server, attraverso il processo noto come Three-Way Handshake, che avvia e conferma la connessione prima della trasmissione dei dati.

Esempio di comando:

```bash
# Monitoraggio del traffico TCP sul server
(server) $ tcpdump -nni <interface> tcp and host <host_ip>

# Instaurazione di una connessione TCP tra client e server
(client) $ nc -tn <host_ip> <port>
```

In sintesi, UDP invia dati senza stabilire una connessione, mentre TCP inizia con una fase di negoziazione (Three-Way Handshake) per garantire una connessione affidabile tra client e server.

## `2. Utilizzo delle porte nei Sistemi Operativi moderni`

Nei sistemi operativi moderni, non è possibile avviare un processo server che utilizzi una porta nel **range da 0 a 1023** senza i **permessi di amministratore**, poiché queste porte sono riservate per servizi di sistema. Facciamo una verifica usando il comando Netcat.

Esempio:

```bash
$ nc -ulp 66
>>> Permission Denied...
$ nc -ulp 1024
>>> OK!
```

Parametri utilizzati:

-    **-u** : specifica il protocollo UDP.
-    **-l** : mette Netcat in modalità di ascolto, rendendolo un server.
-    **-p** : definisce la porta su cui ascoltare.

## `3. Binding delle porte`

Le porte riservate, usate comunemente da vari servizi di sistema, sono memorizzate nel file **/etc/services**, accessibile con un editor come vim:

```
$ vim /etc/services
```

## `3. Conflitto di porte per server TCP`

Non è possibile eseguire due processi server TCP che tentino di utilizzare la stessa porta sullo stesso host. Ogni porta può essere "prenotata" da un solo processo server alla volta, e tentare di riutilizzarla genera un errore.

Esempio:

```bash
$ nc -tlp 50000
$ nc -tlp 50000
>>> Port already in use...
```

## `4. NAT, BINDING STATICO/DINAMICO, PAT, TABELLE DI TRADUZIONE`

Il Network Address Translation (NAT) è una tecnica utilizzata per mappare indirizzi IP privati a indirizzi IP pubblici, consentendo ai dispositivi all'interno di una rete privata di comunicare con l'esterno. Esistono due principali tipi di NAT: statico e dinamico.

Binding Statico: Nel NAT statico, la corrispondenza tra un indirizzo IP privato e uno pubblico è configurata manualmente e rimane fissa. Questo metodo è utile quando si desidera che un dispositivo interno, come un server web, sia sempre raggiungibile dall'esterno tramite un indirizzo IP pubblico specifico. Tuttavia, se il pool di indirizzi pubblici è limitato rispetto al numero di dispositivi interni, ciò può limitare il numero massimo di connessioni contemporanee verso Internet.

```bash
$ iptables -t nat -A POSTROUTING -o <output_iface> -j <action>
```

Binding Dinamico: Nel NAT dinamico, la corrispondenza tra indirizzi privati e pubblici viene assegnata in modo dinamico in base al traffico e alle richieste degli host interni. Quando un dispositivo interno avvia una connessione verso l'esterno, il router assegna temporaneamente un indirizzo IP pubblico disponibile. Questa mappatura è mantenuta finché la sessione è attiva e viene rimossa quando la sessione termina o dopo un periodo di inattività. Se più dispositivi interni condividono lo stesso indirizzo IP pubblico, il router deve conservare ulteriori informazioni sulla sessione, come numeri di porta, per distinguere le connessioni.

```bash
iptables -t nat -A POSTROUTING -o <output_iface> -j MASQUERADE
```

Port Address Translation (PAT): Il PAT, noto anche come NAT overload, permette a più dispositivi interni di condividere un singolo indirizzo IP pubblico utilizzando numeri di porta univoci per ogni sessione. Quando due host interni (ad esempio, 192.168.0.1 e 192.168.0.2) comunicano con lo stesso servizio sullo stesso server esterno, il router modifica i numeri di porta per evitare conflitti e garantire che le risposte vengano instradate correttamente al dispositivo appropriato. Il PAT è essenziale quando gli indirizzi IP pubblici sono scarsi, poiché consente a più dispositivi di accedere a Internet contemporaneamente utilizzando un singolo indirizzo IP pubblico.

Gestione delle Tabelle di Traduzione: Il router mantiene una tabella di traduzione che registra le mappature tra indirizzi IP privati e pubblici, insieme ai numeri di porta associati. Nel caso del NAT statico, queste mappature sono configurate manualmente e rimangono costanti. Nel NAT dinamico e nel PAT, le mappature sono create e rimosse dinamicamente in base al traffico e alle sessioni attive. Questa gestione dinamica consente una maggiore flessibilità e un utilizzo più efficiente degli indirizzi IP pubblici disponibili.

## `5. MTU UTILIZZATO SU LOCALHOST`

1. Avvio dell'ascolto sul loopback
    
    Per iniziare, avviamo Netcat in modalità ascolto sulla porta 8080:

    ```bash
    $ nc -nlp 8080
    ```

2. Connessione al Localhost
    
    In un altro terminale, ci connettiamo al loopback locale (127.0.0.1) utilizzando la stessa porta:

    ```bash
    $ nc 127.0.0.1 8080
    ```

3. Generazione di pacchetti TCP di grandi dimensioni

    - **Dimensione massima pacchetto**
        
        Dato che la comunicazione avviene sull'indirizzo di loopback, possiamo inviare messaggi che generano pacchetti TCP fino alla dimensione massima supportata da IP, ovvero 64 KB. 
    
    - **Piggy Backing**
        
        Durante la comunicazione, Netcat sfrutta automaticamente il Piggybacking, combinando dati e acknowledgment nello stesso pacchetto TCP. Questo approccio consente di ottimizzare la comunicazione, evitando costi aggiuntivi legati all'invio di pacchetti separati.

## `6. TELNET`

Telnet è un protocollo storico utilizzato per connettersi a terminali remoti. Tuttavia, è considerato insicuro poiché trasmette le informazioni in chiaro senza alcuna crittografia.

Un esempio di utilizzo del campo urgent nel protocollo TCP può essere osservato in Telnet, dove questi campi servivano a segnalare comandi di controllo della comunicazione, come ^C e ^Z. Questo ci fornisce uno scenario concreto per cui il campo urgent è stato progettato. Tuttavia, nelle connessioni sicure odierne, tali campi risultano difficili da gestire e vengono raramente utilizzati.

Telnet veniva anche utilizzato per testare servizi di rete, come i web server. Ad esempio, era possibile instaurare una connessione TCP verso un server HTTP tramite Telnet e richiedere una risorsa specifica per verificarne il corretto funzionamento.

## `7. Wireshark`

Strumento utile per analizzare i protocolli di rete, in particolare quelli dal livello di trasporto in su.

Un aspetto interessante è che Wireshark introduce un livello di "intelligenza" nell'analisi dei pacchetti. Ad esempio, durante il 3-Way Handshake (3WHS), Wireshark modifica visivamente il campo Sequence Number (SEQ) scelto casualmente dal client, sostituendolo con uno 0 per semplicità di lettura. Questo non significa che il valore reale di SEQ sia 0: nella realtà, il numero di sequenza è scelto casualmente sia dal client sia dal server. Di conseguenza, una connessione analizzata con Wireshark può sembrare che utilizzi sempre gli stessi numeri di sequenza, ma in realtà non è così.

Infine, i PID sono considerati riservati e rappresentano flag-bits utilizzati come estensione del protocollo TCP. Nello specifico, i PID discussi a lezione vengono impiegati per la gestione della congestione.

## `8. Tipologie di Analisi dei Firewall`

### Analisi Stateless

Nell'analisi stateless, ogni pacchetto viene analizzato in modo indipendente dagli altri. Non viene mantenuto alcun contesto o stato relativo alle connessioni.

- **Esempio**: Una regola **stateless** potrebbe bloccare i pacchetti provenienti da un determinato indirizzo IP senza considerare se appartengono a una connessione specifica o meno.

### Analisi Stateful

Nell'analisi **stateful**, il firewall tiene traccia dello stato delle connessioni e analizza i pacchetti nel contesto di una comunicazione esistente. Questo approccio permette una gestione più intelligente del traffico, adattandosi alle caratteristiche del protocollo utilizzato.

- **Stateful con TCP**
    - Il firewall verifica se il pacchetto appartiene a una connessione aperta e autorizzata.
    - **Esempio**: Un pacchetto in arrivo da un server sarà consentito solo se fa parte di una connessione aperta in precedenza (ad esempio, da una richiesta in uscita). Se invece il pacchetto arriva dopo che la connessione è stata chiusa, il firewall lo bloccherà.

- **Stateful con UDP**
    Nonostante l'UDP sia un protocollo privo di stato (connectionless), il firewall è in grado di "simulare" uno stato.
    - **Esempio**: Il firewall considera i pacchetti UDP come appartenenti alla stessa "connessione" se vengono inviati e ricevuti entro un determinato intervallo di tempo. Questo approccio permette di gestire flussi UDP (ad esempio, streaming o DNS) come se fossero parte di una comunicazione continua.

## `9. Configurazione Firewall Asimmetrica`

La configurazione del traffico di rete è quasi sempre **asimmetrica**, ovvero vengono adottati approcci differenti per il traffico in ingresso e in uscita. Ad esempio, è comune implementare una regola **DENY ALL** per bloccare tutto il traffico in entrata, mentre per il traffico in uscita si potrebbe optare per una regola **ALLOW ALL**, consentendo tutte le comunicazioni. Questo riflette l'adozione di paradigmi diversi in base alla direzione del traffico.

## `10. Screening Router e Bastion Routing`

### Screening Router

Il **screening router** è un dispositivo progettato per eseguire un'analisi rapida dei pacchetti di rete, spesso con un controllo meno approfondito.

- Utilizza principalmente analisi **stateless** o, in alcuni casi, analisi **stateful** molto leggere.

- La sua funzione principale è applicare regole semplici per filtrare pacchetti sospetti o indesiderati senza impattare eccessivamente sulle prestazioni della rete.

### Bastion Routing

Quando è necessario eseguire un'analisi più approfondita, i pacchetti vengono reindirizzati al componente di **bastion routing**.

- Questo sistema applica regole di **analisi stateful** più complesse e computazionalmente onerose.

- **Funzionamento:**
    
    - Solo determinati pacchetti, ritenuti potenzialmente critici o sospetti, vengono inoltrati al bastion router per un'ispezione dettagliata.
    
    - Questo approccio riduce il carico complessivo, poiché solo una frazione dei pacchetti richiede analisi approfondite.

**Caratteristiche del modello**

- **Efficienza**: La maggior parte del traffico viene gestita rapidamente dallo screening router, riducendo la latenza.

- **Sicurezza**: I pacchetti che richiedono maggiore attenzione sono analizzati in modo completo dal bastion router, migliorando il livello di protezione della rete.

- **Scalabilità**: Permette una gestione ottimizzata delle risorse computazionali, bilanciando velocità e sicurezza.

## `11. Caso d'uso: tcpdump e firewall con regola "DENY ALL"`

Quando su un host la **policy di input** è impostata su "**DENY ALL**", non sarà possibile eseguire un **ping** verso tale host, poiché le richieste ICMP in ingresso saranno bloccate dal firewall della destinazione. Tuttavia, utilizzando **tcpdump** è possibile visualizzare i pacchetti in arrivo prima che vengano applicate le regole del firewall.

### Dettagli del comportamento

1. tcpdump e livello di cattura:
    - **tcpdump** cattura i pacchetti al livello della scheda di rete, prima che questi vengano elaborati dal kernel o sottoposti a regole di routing e firewalling.
    - Per questo motivo, anche i pacchetti destinati a essere bloccati sono visibili durante la cattura.

2. Monitoraggio dei pacchetti droppati con iptables:
    - Nel firewall basato su **iptables**, ogni regola ha un contatore che tiene traccia del numero di pacchetti bloccati o accettati.
    
    - Il comando `iptables -L` consente di visualizzare queste statistiche, inclusi i contatori relativi ai pacchetti **droppati** dalla catena di input.

**Esempio pratico**

1. L'host **h2** tenta di eseguire un **ping** verso **h1**.
2. Su **h1** è configurata una regola di firewalling che blocca tutto il traffico in ingresso (policy **DENY ALL** sulla catena di input).
3. Utilizzando **tcpdump** su **h1**, possiamo comunque vedere le richieste ICMP in arrivo (ad esempio, `tcpdump -i eth0 icmp`).
4. Con il comando `watch iptables -L`, è possibile monitorare l'incremento progressivo del contatore dei pacchetti droppati dalla regola di firewall. Il comando riesegue continuamente `iptables -L`, mostrando in tempo reale come il numero di pacchetti bloccati aumenta con ogni tentativo di ping.

## `12. DENY ALL su LOCALHOST`

Se impostiamo una regola di firewall con **DENY ALL** sia per il traffico in **INPUT** che in **OUTPUT**, l'host non potrà comunicare neanche con se stesso. Ad esempio, il comando `ping 127.0.0.1` fallirà, poiché il traffico verso l'interfaccia di loopback (**localhost**) sarà bloccato.

Per risolvere questo problema, possiamo aggiungere regole specifiche per l'interfaccia **lo** (loopback):

```bash
iptables -A INPUT -i lo -s 127.0.0.0/8 -j ACCEPT
iptables -A OUTPUT -o lo -s 127.0.0.0/8 -j ACCEPT
```

- Queste regole consentono il traffico in ingresso e in uscita attraverso l'interfaccia loopback.

- Con il comando `iptables -L`, possiamo verificare che siano state aggiunte correttamente.

- Utilizzando il comando `watch iptables -L` insieme a `ping 127.0.0.1`, vedremo che il traffico su **localhost** è ora permesso, e la comunicazione funziona correttamente.

## `13. Problema del timeout di Netcat sulla porta 80`

Durante un'esercitazione, si è verificato un problema con il comando Netcat:

- La porta 80 risultava ancora occupata dopo che il professore aveva terminato un processo Netcat con **Ctrl+C**.

- Questo accade perché, anche dopo l'interruzione manuale, il processo Netcat rimane in attesa durante la **procedura di chiusura della connessione** (stato **TIME_WAIT**).

### Dettagli

- Il comando `ss -at` ha mostrato che la porta 80 era ancora associata al processo interrotto.

- Il timeout per liberare la porta, in alcuni casi, può sembrare non scadere mai, lasciando la connessione bloccata.

### Implicazioni

Questa situazione è un esempio pratico di come i protocolli come **TCP** gestiscono la chiusura delle connessioni, seguendo le fasi previste (es. **TIME_WAIT**) per garantire una chiusura ordinata. Tuttavia, in casi simili, può essere necessario un intervento manuale per terminare il processo bloccato o attendere il timeout naturale del sistema.

## `14. Opzione RELATED`

L'opzione **RELATED** in iptables consente di gestire pacchetti che non appartengono direttamente a una connessione esistente, ma che sono correlati ad essa, anche se provengono da protocolli diversi.

### Esempio di regola con opzione RELATED

```bash
iptables -A INPUT -p icmp -m state --state RELATED -j ACCEPT
```

-  Questa regola accetta tutti i pacchetti **ICMP** che risultano correlati a connessioni precedenti.

-  È particolarmente utile per garantire il corretto funzionamento di protocolli che si basano su **ICMP** (ad esempio, il calcolo di percorsi ottimali tra router).

### Importanza della regola

- Protocolli di routing, sia centralizzati che distribuiti, spesso dipendono da messaggi ICMP, come **Destination Unreachable** o **Time Exceeded**, per calcolare i percorsi minimi.

- Senza una regola come quella sopra, questi messaggi ICMP verrebbero bloccati, interrompendo il funzionamento dei meccanismi di routing.

