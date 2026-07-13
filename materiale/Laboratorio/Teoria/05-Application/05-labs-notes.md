# Application Layer

## `1. DHCP: Protocollo di Configurazione Dinamica degli Host`

Il **DHCP (Dynamic Host Configuration Protocol)** è un protocollo applicativo che permette agli host di ottenere automaticamente i parametri necessari per comunicare in una rete. È un protocollo basato su UDP che funziona anche quando l'indirizzo IP non è ancora configurato.

### Caratteristiche principali

- **Protocollo Applicativo**: si basa su UDP e opera senza configurazione iniziale di un indirizzo IP.

- **Architettura Client-Server**: un server DHCP risponde alle richieste di configurazione inviate da un client DHCP attraverso la rete.

- **Scalabilità**: il DHCP supporta configurazioni di rete complesse e risolve problemi di protocolli precedenti come RARP e BOOTP.

- **Interoperabilità tra reti**: un server DHCP può gestire informazioni per più reti locali separate, semplificando la configurazione in ambienti distribuiti.

### Funzionamento

1. **Configurazione iniziale**:
   - Gli host connessi alla rete non conoscono nulla delle impostazioni di rete.   
   - Il server DHCP fornisce agli host tutte le informazioni necessarie (indirizzo IP, gateway, DNS, ecc.) per comunicare.
2. **UDP**:
    - La comunicazione tra client e server avviene tramite il protocollo UDP.

### Parametri configurabili

- **Indirizzo IP assegnato all'host**.
- **Subnet mask**: per definire la rete locale.
- **Gateway**: per l'accesso a reti esterne.
- **DNS**: per la risoluzione dei nomi di dominio.
- **Altri parametri**, che possono essere abilitati o disabilitati in base alle esigenze.

### Ambiti di utilizzo

- **Host**: il protocollo DHCP è progettato per configurare i dispositivi terminali della rete (PC, laptop, smartphone).

- **Router**: i router non utilizzano il DHCP per la loro configurazione, poiché sono dispositivi critici per l'infrastruttura della rete e richiedono configurazioni manuali o statiche.

### Architettura avanzata del DHCP

- **Replicazione**: per garantire affidabilità e tolleranza ai guasti, è possibile avere più server DHCP attivi nella rete.

- **Server autorizzativi e non autorizzativi**: consentono una gestione gerarchica e ridondante del protocollo.

- **Scalabilità**: con un basso overhead, il DHCP può essere esteso per supportare ambienti complessi.

## `2. Assegnazione degli Indirizzi con DHCP`

Il **protocollo DHCP** supporta due modalità principali per assegnare gli indirizzi IP agli host: **assegnazione dinamica** e **assegnazione manuale**.

1. **Assegnazione Dinamica**

- Il **server DHCP** decide automaticamente quale indirizzo IP assegnare a un client.

- L'assegnazione dinamica è temporanea e regolata da un **tempo di lease**, ovvero il periodo durante il quale l'indirizzo rimane associato al client.

- Quando il **tempo di lease scade**, l'indirizzo IP viene liberato e può essere riassegnato ad altri host.
    
    - Utile in reti con un numero di host superiore agli indirizzi IP disponibili (es.: netmask **/24** con circa **250** indirizzi).

2. **Assegnazione Manuale**

- Basata sull'indirizzo **MAC** del client.
- Il server DHCP associa un indirizzo IP statico e predefinito al client.
- Ideale per dispositivi che richiedono un IP fisso (es.: stampanti, server interni).

**Gestione delle Porte UDP**

- Il DHCP utilizza porte ben definite per la comunicazione tra client e server:
    - **Porta UDP 67**: riservata al server DHCP.
    - **Porta UDP 68**: riservata al client DHCP.
- Queste porte permettono di identificare e gestire rigorosamente il traffico del protocollo.

**Pacchetti DHCP**

- I pacchetti scambiati tra client e server sono complessi, perché includono molte informazioni necessarie per la configurazione.

- Rientrano tra i protocolli applicativi che richiedono uno scambio dettagliato di dati per garantire una configurazione completa ed efficiente.

Con il meccanismo di **tempo di lease**, il DHCP ottimizza l'uso degli indirizzi IP, rendendolo adatto a reti dinamiche e scalabili. L'utilizzo delle porte UDP 67 e 68 garantisce una comunicazione chiara e standardizzata tra client e server.

## `3. Struttura dei Pacchetti DHCP`

Il protocollo DHCP utilizza una struttura di pacchetto unificata per le comunicazioni tra client e server. Per distinguere la direzione del messaggio, esiste il campo OP (Operation Code), che assume il valore 1 per i messaggi inviati dal client al server e il valore 2 per quelli inviati dal server al client. Questo approccio consente di utilizzare la stessa struttura di pacchetto per entrambe le direzioni di comunicazione.

Un altro campo importante è l'XID (Transaction ID), che identifica in modo univoco una transazione DHCP. Questo identificatore consente di distinguere le richieste e le risposte correlate tra i vari client e server in una rete.

Oltre ai campi base come OP e XID, i pacchetti DHCP includono ulteriori campi per comunicare informazioni specifiche tra client e server. Molte di queste informazioni sono incluse nel campo OPTIONS, un'area dedicata alla trasmissione di parametri aggiuntivi. In questa sezione è possibile specificare dati come regole di routing, indirizzi IP secondari e altre configurazioni. Ogni opzione nel campo OPTIONS è identificata da un numero intero che indica il tipo di informazione trasmessa.

Le opzioni DHCP sono estremamente flessibili e permettono di codificare molteplici informazioni, adattandosi a esigenze diverse. Sebbene i dettagli tecnici relativi alla codifica di questi dati non siano fondamentali in questo contesto, è importante sapere che il campo OPTIONS gioca un ruolo centrale nell'estendibilità e nella personalizzazione del protocollo DHCP.

## `4. Tipi di Pacchetti nel Protocollo DHCP`

Nel protocollo DHCP, i pacchetti si distinguono per il valore del **campo OP**, che indica la direzione del messaggio. I messaggi possono essere inviati dal client al server (OP = 1) o dal server al client (OP = 2). Ogni tipo di pacchetto ha uno scopo specifico nel processo di configurazione della rete.

Quando un client invia un messaggio al server (OP = 1), può trasmettere diverse tipologie di pacchetti. Il primo messaggio inviato è solitamente il **DHCPDISCOVER**, un messaggio di ricerca trasmesso in modalità broadcast per individuare un server DHCP disponibile nella rete. Una volta individuato un server, il client può inviare un **DHCPREQUEST** per richiedere l'assegnazione di un indirizzo IP o per confermare l'utilizzo di un indirizzo precedentemente assegnato; questa richiesta può essere unicast se il server è già noto. Se il client ritiene che l'indirizzo offerto dal server non sia idoneo, invia un **DHCPDECLINE**, rifiutando la proposta. Inoltre, il client può decidere di liberare l'indirizzo IP assegnatogli prima della scadenza del lease time, inviando un **DHCPRELEASE**, che consente al server di rendere disponibile l'indirizzo per altri dispositivi. Infine, un client può inviare un DHCPINFORM per richiedere informazioni aggiuntive, come regole di routing o configurazioni avanzate, oltre al solo indirizzo IP.

Quando è il server a rispondere al client (OP = 2), può inviare un **DHCPOFFER**, proponendo un indirizzo IP al client come risposta a una richiesta di tipo **DHCPDISCOVER**. Se il client accetta questa offerta, il server conclude il processo inviando un DHCPACK, che conferma l'assegnazione dell'indirizzo e fornisce ulteriori parametri di configurazione. Al contrario, se il server non può accettare la richiesta del client, invia un **DHCPNACK**, notificando il rifiuto e, in molti casi, indicando che il client deve ripetere il processo di configurazione.

Questa interazione tra client e server, basata su un preciso scambio di pacchetti, garantisce un processo dinamico ed efficiente per la configurazione automatica delle reti.

## `5. Rete Ibrida e DHCP`

Il protocollo DHCP è progettato per funzionare anche in reti ibride, dove coesistono host configurati dinamicamente tramite DHCP e host configurati manualmente con indirizzi IP statici. In tali contesti, alcuni dispositivi possono comunicare con la rete senza istanziare un client DHCP.

Per garantire che un host non utilizzi un indirizzo IP statico già assegnato da un server DHCP, è possibile effettuare un controllo tramite una richiesta ARP (Address Resolution Protocol). Il server invia un **ARP Request** in broadcast sulla rete locale per verificare se l'indirizzo IP in questione è già in uso. Se nessun dispositivo risponde, l'indirizzo viene considerato libero e può essere utilizzato o assegnato.

## `6. Server e Client DHCP su Reti Diverse`

Quando un server DHCP e i suoi client si trovano su reti locali differenti, il controllo degli indirizzi IP già assegnati diventa più complesso. In questo caso, il server DHCP non può utilizzare richieste ARP, poiché queste operano solo all'interno della rete locale e non attraversano i router. Di conseguenza, il controllo deve essere eseguito direttamente dal client DHCP.

Il client, prima di utilizzare l'indirizzo IP assegnatogli, può verificare che l'indirizzo non sia già in uso nella rete a cui è connesso. Questo approccio garantisce una gestione sicura e coerente degli indirizzi IP, anche in ambienti distribuiti con reti interconnesse.

Questo meccanismo rende il DHCP versatile, adattabile sia a configurazioni locali semplici che a scenari complessi con più sottoreti.

## `7. Transaction ID (TID) e Comunicazione Statefull nel DHCP`

Il **Transaction ID (TID)** è un elemento chiave del protocollo DHCP che consente di mantenere una comunicazione statefull tra client e server, nonostante l'utilizzo del protocollo UDP, che è stateless per natura. Nel contesto del DHCP, la comunicazione statefull implica che il client e il server tengono traccia dello stato della loro interazione, come la sequenza di richieste e risposte.

Nel dettaglio, il TID è un identificatore univoco generato dal client all'inizio di una transazione (ad esempio, durante l'invio di un pacchetto DHCPDISCOVER). Questo valore viene utilizzato per abbinare le risposte del server alle richieste del client, garantendo che i messaggi appartengano alla stessa sessione di comunicazione. Poiché UDP non fornisce un meccanismo per tracciare lo stato delle connessioni, il TID colma questa lacuna a livello applicativo.

### Problematica della Race Condition nella Fase di Offer

Un'importante sfida di sicurezza nel DHCP è la possibilità di una race condition durante la fase di offerta. Questo problema emerge quando più server DHCP (benigni o maligni) rispondono simultaneamente a un messaggio DHCPDISCOVER inviato da un client. Il client non ha modo di distinguere l'origine delle risposte, accettando semplicemente la prima offerta ricevuta.

Fortunatamente, nella maggior parte dei casi, i server DHCP legittimi hanno un vantaggio naturale:

1. **Configurazione e Posizione Ottimale**: I server DHCP benigni sono solitamente collocati fisicamente in aree della rete che riducono la latenza.

2. **Connessioni Via Cavo**: I server legittimi spesso utilizzano connessioni cablate, più rapide rispetto a quelle wireless o remote, permettendo loro di inviare risposte prima dei server maligni.

Grazie a queste caratteristiche, la race condition è mitigata in ambienti ben configurati. Tuttavia, il rischio non è eliminato del tutto, e in contesti sensibili è importante implementare ulteriori misure di sicurezza, come l'uso di VLAN e filtri di sicurezza.

### Sintesi del Ruolo del TID

Il Transaction ID non solo abilita la comunicazione statefull, ma è anche un elemento chiave per garantire l'affidabilità delle interazioni tra client e server. In un ambiente in cui il client è ignaro della rete a cui si sta connettendo, il TID assicura che la comunicazione sia tracciabile e coerente, nonostante le limitazioni intrinseche del protocollo UDP.

## `8. Gestione del DHCP in Reti Complesse`

In reti più articolate, dove la gestione del DHCP può diventare complicata, esistono diversi strumenti e approcci che facilitano l'implementazione e il funzionamento dei server DHCP.

### ICS-KEA e DNSMASQ

Uno degli strumenti utilizzati per configurare DHCP in contesti più avanzati è ICS-KEA, una soluzione di livello enterprise per configurare server DHCP scalabili e personalizzabili. Tuttavia, per reti più semplici, uno strumento comune e versatile è DNSMASQ, che consente di configurare server DNS e server DHCP in modo leggero e pratico. DNSMASQ è particolarmente adatto a reti locali o ambienti con requisiti di configurazione limitati, offrendo un’implementazione semplice e immediata.

### DHCP Relay Agent

In scenari con reti locali differenti, il DHCP Relay Agent è una componente fondamentale. Il suo ruolo principale è inoltrare le richieste DHCP (come i messaggi di discovery) tra il client e un server DHCP che non si trova nella stessa rete locale del client. Questo meccanismo consente a un unico server DHCP di gestire host appartenenti a più reti locali, eliminando la necessità di installare un server DHCP per ogni rete.

Un Relay Agent è installato in un host presente nella rete locale remota o direttamente in un router con funzioni di relay. Quando un client DHCP invia una richiesta in broadcast (ad esempio, un DHCPDISCOVER), il Relay Agent intercetta il messaggio, lo inoltra al server DHCP appropriato e garantisce che la risposta torni al client nella rete remota. Questo approccio centralizzato offre vantaggi significativi, tra cui:

- Riduzione della complessità e del numero di server DHCP da gestire.
- Maggiore efficienza e controllo centralizzato della configurazione di rete.

Il Relay Agent rende possibile un'architettura di rete più semplice e gestibile, evitando sistemi decentralizzati che richiedono un server DHCP per ogni segmento di rete. In molti casi, i router moderni offrono già funzionalità di DHCP Relay Agent, rendendo il processo ancora più trasparente.

Questo modello di gestione è particolarmente utile in ambienti aziendali, dove la scalabilità e la centralizzazione sono priorità.