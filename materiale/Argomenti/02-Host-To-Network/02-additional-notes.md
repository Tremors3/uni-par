## `1. Indipendenza tra Tipo di Collegamento e Modalità di Trasmissione`

L'indipendenza tra il **tipo di collegamento del mezzo fisico** e la **modalità di trasmissione** si basa sul fatto che, anche se una rete è progettata per supportare un certo tipo di trasmissione (ad esempio, broadcast), la comunicazione tra due dispositivi può avvenire secondo una modalità diversa (come unicast).

### Indipendenza del mezzo fisico

In una rete broadcast (come una LAN), tutti i dispositivi sono collegati allo stesso mezzo fisico condiviso, e ogni pacchetto è visibile a tutti gli host. Tuttavia, questo non significa che tutti i pacchetti siano destinati a ogni dispositivo. Gli host utilizzano l'indirizzo **MAC** (Media Access Control) per determinare se un pacchetto è destinato a loro, ignorando quelli non indirizzati a loro.

Quindi, **anche in un ambiente broadcast**, è possibile stabilire una comunicazione unicast, perché ogni dispositivo ascolta solo i pacchetti con il proprio indirizzo MAC.

**LAN**: Rete Broadcast.
**Ethernet**: Protocollo Unicast/Multicast/Anycast/Broadcast.

### Errore comune

- Dire che "Ethernet è un protocollo broadcast" è **sbagliato**, perché Ethernet supporta unicast, broadcast e multicast:
    - "**Ethernet è un protocollo broadcast**" <> **`FALSISSIMO`**

- In realtà, Ethernet **funziona su reti broadcast**, ma non è limitato solo a questa modalità di trasmissione:
    - "**Ethernet è un protocollo che funziona anche su reti broadcast**" <> **`VERO`**

<!-- ###### FINE ###### -->

## `2. Scheda NIC semi-indipendente dal sistema principale`

Il **livello 2** dello stack TCP/IP (il livello **Data Link** o **Host To Network**, che gestisce la trasmissione dei dati tra dispositivi direttamente collegati, come l'uso di indirizzi **MAC**) è spesso gestito in gran parte dalla **scheda di rete** (NIC - Network Interface Card). Questo viene fatto in modo **semi-indipendente** dal sistema operativo e dalla CPU della macchina, grazie a funzionalità integrate nella scheda stessa.

La **NIC** ha un **proprio hardware** e, in molti casi, un firmware integrato che le permette di gestire compiti come l'elaborazione dei pacchetti, il controllo degli errori, e l'accesso al mezzo fisico (Ethernet, Wi-Fi) senza coinvolgere troppo la CPU principale.

Poiché la scheda di rete svolge molte delle operazioni di basso livello la **CPU principale** non deve gestire direttamente questi processi, **riducendo così il suo carico**.

### Modalità Promiscua

In **modalità promiscua**, la scheda di rete (NIC) accetta **tutti i pacchetti** che passano sulla rete, anche quelli non destinati al proprio indirizzo MAC. Questo è utile in applicazioni di monitoraggio del traffico, come gli **Intrusion Detection Systems** (IDS), che analizzano i pacchetti per rilevare eventuali attività sospette o intrusioni. In questa modalità, la NIC inoltra questi pacchetti al **sistema operativo**, permettendone l'analisi.

<!-- ###### FINE ###### -->

## `3. Scalabilità e Prestazioni di Protocolli e Topologie di Rete`

Il concetto di **scalabilità** in una rete si riferisce alla capacità di mantenere prestazioni accettabili man mano che cresce il numero di dispositivi connessi o il carico di lavoro. In altre parole, un protocollo o una topologia di rete è **scalabile** se funziona bene sia con un numero ridotto di macchine sia con un numero molto elevato, senza degradare le prestazioni in modo significativo.

### Scalabilità del protocollo Ethernet (Livello 2 - H2N) | Reti LAN:

- Ethernet è un esempio di protocollo di livello 2 molto diffuso nelle LAN (Local Area Networks).

- In una piccola LAN, con pochi dispositivi (2-100), Ethernet funziona bene e offre buone prestazioni. L'accesso al mezzo è gestito dal protocollo **CSMA/CD** (Carrier Sense Multiple Access with Collision Detection), che coordina l'uso del canale di comunicazione e previene collisioni quando più dispositivi tentano di trasmettere contemporaneamente.

- Tuttavia, quando il numero di dispositivi cresce notevolmente, **la probabilità di collisioni aumenta**, e il meccanismo CSMA/CD diventa meno efficiente, richiedendo più tempo per gestire le collisioni e ripristinare le comunicazioni. Questo limita le prestazioni complessive della rete.

**Problemi di scalabilità in Ethernet:**

- Ethernet è progettato per funzionare bene in reti locali con pochi dispositivi. Tuttavia, **oltre una certa soglia di dispositivi connessi**, la rete può diventare congestionata, e le prestazioni si deteriorano rapidamente. Quando si arriva a centinaia o migliaia di dispositivi, gestire l'accesso al mezzo (il canale condiviso) diventa complicato e inefficiente, e **l’overhead** (il carico extra dovuto alla gestione della rete stessa) inizia a pesare molto sulle prestazioni.

### Scalabilità del protocollo Internet (Livello 3 - IP) | Reti "Globali":

- A differenza di Ethernet e delle LAN, il protocollo IP (Internet Protocol) è stato progettato per essere **altamente scalabile**. Le reti basate su IP possono gestire milioni o miliardi di dispositivi sparsi in tutto il mondo, grazie a un'architettura che divide la rete in sottoreti e utilizza routing per instradare i pacchetti tra diversi segmenti di rete.

- La **scalabilità** del livello 3 deriva dalla capacità di suddividere grandi reti in segmenti più piccoli, riducendo così il carico di gestione e il traffico locale, e permettendo di mantenere prestazioni efficienti anche in reti di dimensioni globali come Internet.

**Compromessi tra prestazioni e scalabilità:**

- **Reti locali**: Ethernet è ottimo per prestazioni elevate in reti locali, ma non è progettato per scalare a un numero infinito di dispositivi. Esistono limiti pratici alla quantità di nodi che può gestire senza perdere efficienza.

- **Reti globali** (Internet): Il protocollo IP è meno efficiente su piccole reti rispetto a Ethernet, ma ha la capacità di scalare a dimensioni globali grazie alla struttura gerarchica e ai meccanismi di routing.

<!-- ###### FINE ###### -->

## `4. Perchè l'indirizzo IP non basta?`

L'indirizzo **IP** non è sufficiente da solo per identificare i dispositivi su una rete locale per due motivi principali:

- **Supporto per diversi protocolli**: Se le schede di rete (**NIC**) utilizzassero solo indirizzi IP, sarebbero legate esclusivamente al protocollo IP, impedendo il supporto ad altri protocolli di rete (come IPX o AppleTalk). Gli indirizzi **MAC**, invece, sono indipendenti dai protocolli e permettono di gestire qualsiasi tipo di traffico.

- **Mobilità e riconfigurazione**: Gli indirizzi IP cambiano quando un dispositivo si sposta tra diverse reti, ma i MAC rimangono costanti. Se i NIC utilizzassero solo IP, ogni volta che un dispositivo cambiasse rete sarebbe necessario riconfigurare la scheda con il nuovo indirizzo IP, un processo inefficiente.

Senza indirizzi **MAC**, la scheda di rete passerebbe tutti i pacchetti all'host, obbligando il sistema operativo a controllarli uno ad uno, causando inutili interruzioni e sovraccaricando il sistema, anche per pacchetti che non sono destinati al dispositivo.

<!-- ###### FINE ###### -->

## `5. Unicità degli Indirizzi MAC nelle Reti Locali`

Gli indirizzi MAC devono essere **unici all'interno della stessa rete locale** per evitare conflitti. Globalmente, però, possono esistere schede NIC con lo stesso MAC, a patto che appartengano a reti locali diverse. Il limite teorico di **2^48** indirizzi MAC è enorme, quindi non ci sono praticamente vincoli di scala per l'uso dei MAC all'interno di una singola rete.

Ogni produttore di schede di rete riceve un blocco di indirizzi **MAC** univoci da assegnare ai dispositivi che produce. La prima parte dell'indirizzo MAC (i primi 3 byte, o 24 bit) rappresenta l'**OUI** (Organizationally Unique Identifier), che identifica il produttore.

<!-- ###### FINE ###### -->

## `6. MAC Spoofing, Hardening, Randomizzazione, Flooding`

### MAC Spoofing

Il processo di cambiare manualmente l'indirizzo MAC di una scheda di rete si chiama **MAC spoofing** o "**clonazione**" del MAC. Questo permette di modificare l'indirizzo assegnato di fabbrica e far sembrare la scheda appartenente a un altro dispositivo o produttore. Sebbene utile in alcune situazioni, come la configurazione di reti o il bypass di restrizioni, è una pratica che può anche essere usata impropriamente per nascondere l'identità di un dispositivo su una rete.

### MAC Hardening

Alcuni attacchi informatici sfruttano l'**invio di pacchetti falsificati** a livello 2. In questi attacchi, l'attaccante modifica il proprio indirizzo MAC per farlo apparire come quello della vittima, in modo da ricevere i pacchetti destinati al computer di quest'ultima. Questo fenomeno è noto come **spoofing**.

Per contrastare tali attacchi, le tabelle ARP possono essere rese **persistenti**, ma questo comporta un compromesso tra sicurezza e flessibilità. Rendere statiche le tabelle ARP di più host in una rete può diventare **complesso da gestire e mantenere**. Attualmente, si cercano soluzioni più efficaci e generalizzabili per affrontare questi problemi di sicurezza senza sacrificare la flessibilità della rete.

### MAC Randomazing

Alcuni sistemi operativi moderni implementano una tecnica chiamata **randomizzazione dell'indirizzo MAC**. Ogni volta che un dispositivo si connette a una rete, il sistema operativo cambia il suo indirizzo MAC. Questa misura viene adottata per **contrastare il tracciamento**, poiché oggi esistono dispositivi e tecnologie che cercano di monitorare i nostri dispositivi, soprattutto nelle reti Wi-Fi. La randomizzazione rende più difficile per i servizi di tracciamento associare un indirizzo MAC a un dispositivo specifico nel tempo.

### MAC Flooding

L'attacco informatico noto come **MAC Flooding** consiste nell'inviare un gran numero di pacchetti con indirizzi MAC **casuali** al fine di **saturare la tabella di instradamento di uno switch**. Quando la tabella è piena, lo switch non è più in grado di associare indirizzi MAC a porte specifiche e inizia a inviare i pacchetti in broadcast a tutte le porte.

## `7. Dispatching`

Il **campo tipo** nel frame Ethernet serve a indicare quale protocollo di rete deve gestire i dati ricevuti (livello 3). Questo processo, chiamato **multiplexing**, permette di supportare diversi protocolli di rete (es. IP, ARP, IPv6). Quando un pacchetto arriva a un livello basso (livello 2), il campo tipo aiuta a fare **dispatching** senza dover analizzare il contenuto dei dati, determinando a quale protocollo superiore inoltrare il pacchetto. Questo meccanismo è presente a tutti i livelli dello stack, anche se può avere nomi diversi.

<!-- ###### FINE ###### -->

## `8. Ulteriori info sul CRC`

Il **Controllo a Ridondanza Ciclica** (**CRC**) è un metodo di verifica dell'integrità dei dati utilizzato a livello 2 dello stack TCP/IP. Viene calcolato utilizzando il **payload del pacchetto**, gli **indirizzi di destinazione e sorgente**, e il **campo tipo**, escludendo il prologo. Il CRC è più sofisticato rispetto ai tradizionali **checksum** basati su funzioni di hashing.

A livello 2, si implementano diversi algoritmi di controllo dell'integrità poiché la tipologia di corruzione dei dati può variare in base al mezzo fisico utilizzato. Ad esempio, le interferenze elettriche possono causare la corruzione di più bit all'interno di un pacchetto. Per questo motivo, si sceglie l'algoritmo più adatto in base alla probabilità statistica di errore.

L'algoritmo CRC è progettato per essere eseguito su microcontrollori embedded specializzati, il che lo rende molto veloce ed efficiente. Al contrario, i controlli di integrità ai livelli superiori vengono gestiti dalla CPU del sistema operativo, risultando meno efficienti rispetto al CRC.

<!-- ###### FINE ###### -->

## `9. ARP Request Unicast`

Le **richieste ARP** possono essere inviate come **unicast** anziché multicast. Quando un dispositivo invia una richiesta ARP unicast, significa che conosce già l'indirizzo MAC del destinatario e desidera **verificare che sia ancora valido**. Questo approccio riduce il carico di traffico sulla rete, poiché non invia la richiesta a tutti gli altri host.

Nel contesto delle reti, gli host memorizzano gli indirizzi MAC nella **ARP table** (tabella ARP). Prima che questa tabella **scada** (TTL - Time To Live), i sistemi operativi moderni inviano una richiesta ARP unicast per controllare che le corrispondenze tra indirizzi IP e MAC siano ancora corrette.

Le associazioni tra indirizzi IP e MAC possono cambiare nel tempo, quindi è importante aggiornare la cache con richieste unicast agli host vicini per garantire che le informazioni siano sempre accurate.

<!-- ###### FINE ###### -->

## `10. RARP (deprecated) vs DHCP`

RARP (Reversed ARP)

RARP è un protocollo di rete utilizzato per consentire a un dispositivo di ottenere il proprio indirizzo IP conoscendo il suo indirizzo MAC. Funziona in modo inverso rispetto all'ARP tradizionale, che risolve indirizzi IP in indirizzi MAC.

RARP è stato sviluppato per **dispositivi senza memoria permanente** (come i terminali o think-hosts) che **non possono memorizzare un indirizzo IP**. Quando un dispositivo si collega alla rete, invia una richiesta RARP, e un server RARP risponde con l'indirizzo IP associato all'indirizzo MAC del dispositivo.

**Evoluzione verso DHCP**: RARP è considerato un precursore di DHCP (Dynamic Host Configuration Protocol). Mentre RARP fornisce solo un indirizzo IP, DHCP offre un'assegnazione dinamica e configurabile di indirizzi IP, insieme ad altre informazioni di configurazione della rete, come subnet mask e gateway predefinito.

## `11. MTU o Maximum Transmission Unit`

**MTU - Maximum Transmission Unit** è un concetto fondamentale in reti Ethernet, poiché determina la dimensione massima del payload che può essere trasferito in un singolo pacchetto. In Ethernet, il **MTU standard è di 1500 byte**, il che significa che l'intero pacchetto, inclusi gli header dei livelli superiori, non deve superare questa dimensione. Se i dati da trasferire eccedono il MTU, devono essere frammentati in più pacchetti.

Il payload di un pacchetto Ethernet include sia il contenuto originale che tutti gli header, e il totale deve rimanere sotto il limite stabilito dal MTU. Questa configurazione è una questione di equilibrio: da un lato, pacchetti più grandi possono migliorare l'efficienza della rete riducendo il numero di collisioni; dall'altro, pacchetti eccessivamente grandi possono aumentare la probabilità di frammentazione, con conseguente sovraccarico dovuto agli header ripetuti.

Un comando utile per visualizzare l'MTU della rete è:

```shell
$ ip link
```

Inoltre, esiste la possibilità di impostare un MTU maggiore in reti ad alta velocità (come 1 Gbps o 10 Gbps) per ottimizzare le prestazioni. Questi pacchetti di dimensioni maggiori sono noti come **Jumbo Frames** e possono arrivare fino a **9000 byte**. I Jumbo Frames riducono il numero totale di pacchetti e quindi il carico di lavoro per il processore, migliorando l'efficienza del throughput​.

Infine, va notato che esistono **limiti di MTU minimi** per i protocolli IP: per **IPv4**, l'MTU minimo è di **576 byte**, mentre per **IPv6** è di **1280 byte​**.

## `12. Problema della Frammentazione e Reinoltro (livello 3)`

La frammentazione rappresenta una problematica significativa nelle reti quando ci sono diverse **Maximum Transmission Unit (MTU)** tra i vari segmenti di rete. Poiché l'MTU standard per Ethernet è di **1500 byte**, mentre l'MTU minimo per i pacchetti IPv4 è di **576 byte**, l'inoltro dei pacchetti attraverso reti con MTU differenti può complicare notevolmente il processo. Quando un pacchetto attraversa diverse reti, **ognuna con un proprio MTU**, può essere necessario **frammentare il pacchetto** per adattarlo alle restrizioni imposte dalle reti di destinazione​.

Questo problema è particolarmente rilevante per il **livello 3** (Internet) dello stack TCP/IP, poiché **il protocollo IP deve gestire la frammentazione** e il **ri-assemblaggio dei pacchetti**. Se un pacchetto è troppo grande per il MTU della rete successiva, esso deve essere frammentato in parti più piccole, il che può **introdurre un sovraccarico** e una **maggiore complessità** nella gestione delle informazioni. In alcuni casi, i dispositivi di rete possono decidere di inviare pacchetti non al massimo MTU consentito, ma piuttosto a un valore più basso, per minimizzare i problemi di reinoltro. Questo approccio può aiutare a prevenire situazioni in cui i pacchetti vengono **scartati a causa di dimensioni eccessive​**.

Inoltre, per migliorare l'affidabilità e l'efficienza delle comunicazioni, alcune implementazioni utilizzano tecniche come la **Path MTU Discovery** per determinare il **percorso con il MTU più basso**, **evitando così il rischio di frammentazione**.

## `13. Info aggiuntive sugli Switch`

### Primi instradamenti in Broadcast

Quando uno switch viene acceso per la prima volta, **non ha ancora informazioni sulle associazioni** tra indirizzi MAC e porte. Di conseguenza, all'inizio, lo switch instrada i pacchetti utilizzando il metodo **broadcast**, simile al funzionamento di un hub. In questo modo, invia i pacchetti a tutte le porte, senza sapere a quale dispositivo siano destinati.

Man mano che lo switch riceve pacchetti e osserva le associazioni tra indirizzi MAC e porte, costruisce la sua **tabella di indirizzamento MAC**. Una volta che questa tabella è stata popolata, lo switch può instradare i pacchetti in modo più efficiente, inviandoli solo alle porte corrette invece di effettuare un broadcast. 

### Autoapprendimento

*"Lo switch esegue il protocollo ARP"* è **`falsissimo`**. - Gli switch operano a livello 2 e non gestiscono direttamente il protocollo ARP, che è un sotto-protocollo di livello 3 (IP) implementato a livello 2.

*"Lo switch ascolta il traffico e si aggiorna di conseguenza, senza generare autonomamente traffico"* è **`vero`**. - Gli switch monitorano il traffico sulla rete e aggiornano la loro tabella di indirizzamento MAC in base alle informazioni ricevute, senza inviare richieste ARP autonomamente.

### Non Generazione di Traffico

Lo switch **non genera traffico autonomamente**, poiché ogni generazione di traffico comporta costi aggiuntivi, come l'**uso di banda** e risorse di rete, il che lo rende più efficiente nella gestione delle comunicazioni, limitando il consumo non necessario di larghezza di banda.

### Gestiscono le collisioni

Gli switch consentono un'architettura Ethernet senza collisioni poiché operano in modo da separare i domini di collisione, gestendo il traffico di rete tramite il protocollo CSMA/CD (Carrier Sense Multiple Access with Collision Detection), che previene e gestisce le collisioni dei dati durante la trasmissione.

### Accessi deducati e full duplex

Gli switch permettono un'architettura Ethernet full duplex, consentendo il traffico simultaneo in entrambe le direzioni tra i dispositivi, grazie alla loro capacità di dedicare una connessione separata a ciascuna interfaccia, eliminando così le collisioni e migliorando l'efficienza della rete.

## `14. Logica di Negoziazione`

La **logica di negoziazione**, spesso implementata tramite protocolli come **Auto-Negotiation**, permette alle interfacce di rete di stabilire automaticamente le migliori impostazioni di comunicazione, inclusa la velocità e il duplex, in base alle capacità dei dispositivi collegati. Questa funzionalità è cruciale per garantire che dispositivi diversi, come switch e schede di rete, possano comunicare in modo efficiente, riducendo il rischio di errori di trasmissione e ottimizzando le prestazioni complessive della rete.

Questa capacità di adattamento è particolarmente utile in ambienti di **rete misti**, dove **diversi dispositivi** potrebbero avere **diverse velocità** e modalità operative.

## `15. Perchè quando eseguo Ping in una nuova LAN viene eseguito ARP?`

Il comando **ping** è uno strumento di rete utilizzato per verificare la raggiungibilità di un host sulla rete. Esso invia dei pacchetti di richiesta **Echo (Echo Request)** utilizzando il protocollo **ICMP (Internet Control Message Protocol)** e attende una risposta **(Echo Reply)** dall'host destinatario.

### Perché ARP è coinvolto?

Quando l'host A (il mittente del ping) vuole comunicare con l'host B (il destinatario), deve inviare i pacchetti attraverso la rete locale. Per farlo, A ha bisogno di conoscere l'indirizzo MAC di B. Gli indirizzi MAC operano a livello 2 del modello OSI e sono utilizzati per la comunicazione all'interno di una rete locale (LAN).

### Conclusioni

Quindi il protocollo ARP **non centra nulla** con il protocollo ICMP, Ma è cruciale per la fase iniziale in cui l'host A deve risolvere l'indirizzo IP di B nel corrispondente indirizzo MAC per poter comunicare sulla rete locale.

## `16.Limiti Generali di Ethernet`

- **Distanza Massima**: Ogni topologia Ethernet ha limitazioni sulla distanza massima tra due host in un dominio di collisione. Lo standard 802.3 specifica la lunghezza massima del cavo, con l'utilizzo di approcci multi-livello (gerarchici) per collegare diversi switch. La distanza di collegamento è determinata dal tipo di mezzo trasmissivo (es. cavi LAN, circa 100 metri). Utilizzando switch, questa distanza può essere aumentata, ma il problema rimane.

- **Indirizzamento Flat e Broadcast**: L'uso di indirizzi flat e tecniche di broadcast (come ARP) limita il numero massimo di livelli in una struttura multi-livello, riducendo il numero massimo di host collegabili e il raggio d'azione geografico di una LAN. Aumentando il numero di host in una rete LAN, aumenta anche il numero di pacchetti broadcast, che occupano la rete e possono intasarla. Ciò limita il numero di host che possono essere collegati, poiché richieste broadcast ARP possono saturare la rete.

1. **Problema di Affidabilità (Single Point of Failure)**

    - **Rete a Stella**: Se si rompe un collegamento, non si disconnettono tutti gli host. Tuttavia, in architetture ad albero, alcuni collegamenti possono diventare cruciali, creando un problema di Single Point of Failure.

2. **Problema di Cambiamento Configurazioni**

    - **Configurazioni Dinamiche**: Alcuni switch devono continuamente cambiare la loro configurazione per gestire la rete in modo efficace, il che può portare a ulteriori complessità.

**Considerazioni Finali**

Ethernet è adatta per reti di piccole e medie dimensioni, ma ha limiti significativi in termini di scalabilità e affidabilità. La segmentazione della rete e l'implementazione di meccanismi di ridondanza sono cruciali per migliorare le sue performance in scenari più complessi.

## **`17. Meccanismi di Ridondanza & Spanning Tree Protocol (STP)`**

### Meccanismi di Ridondanza

- **Obiettivo della Ridondanza**: Introduce percorsi multipli per garantire la comunicazione continua tra host, anche in caso di guasti nei collegamenti.

- **Implementazione**: Utilizzo di switch ridondanti, che permettono di avere più di un percorso attivo per la comunicazione. In caso di interruzione di un collegamento, è disponibile un'altra via per la trasmissione dei dati.

- **Problema dei Cicli**: Ethernet non gestisce cicli a livello logico. Se ci sono loop nella rete, i pacchetti possono circolare all'infinito, causando congestione e malfunzionamenti.

### Spanning Tree Protocol (STP)**

- **Definizione**: STP è uno standard IEEE 802.1D progettato per identificare automaticamente e gestire link ridondanti in una rete Ethernet, evitando loop.

- **Funzionamento**:
        
    - Gli switch inviano **Bridge Protocol Data Units (BPDUs)** per comunicare informazioni sulla topologia della rete.
    
    - STP determina un **Root Switch**, che è il nodo di riferimento per la rete.
    
    - Ogni switch ha un identificativo (bridge priority); il switch con il valore più basso diventa il Root Switch.
    
    - Il protocollo disabilita le porte non necessarie per formare uno **Spanning Tree**, riducendo i percorsi a uno solo tra gli switch, minimizzando così il rischio di loop.

- **Vantaggi e Trade-off:**
    
    - **Affidabilità**: STP permette una maggiore affidabilità della rete attraverso percorsi ridondanti.
    
    - **Generazione di Traffico**: STP genera traffico aggiuntivo, il che può leggermente rallentare le prestazioni della rete.
    
    - **Utilizzo Subottimale delle Risorse**: L'uso di cavi ridondanti non aumenta la velocità della rete e può comportare costi aggiuntivi senza un incremento delle performance.

- **Prioritizzazione delle Porte**: Durante la formazione dello Spanning Tree, le porte disabilitate non vengono scelte a caso; esiste una logica di prioritizzazione per determinare quali porte mantenere attive.

- **Attivazione Necessaria**: STP deve essere abilitato solo se si prevede la possibilità di loop nella rete. Se non ci sono loop, non è necessario attivarlo.

### Conclusioni

L'implementazione di meccanismi di ridondanza e l'uso di STP sono cruciali per garantire la stabilità e l'affidabilità delle reti Ethernet, permettendo di gestire efficacemente i collegamenti ridondanti e prevenire problemi di loop. Tuttavia, ci sono trade-off da considerare in termini di traffico generato e costi associati.

## **`18. COME FORMULARE DOMANDA E PARLARE ALL'ESAME`**

### DOMANDA *"Cosè una rete LAN?"*

RETE LOCALE: *"Una rete Locale è una rete in cui tutti quanti gli host possono comunicare con lo stesso protocollo Ethernet."* <> `CORRETTO`

RETE LOCALE: *"Una rete Locale è una rete in cui tutti quanti gli host comunicano direttamente tramite switch e altri dispositivi ecc..."* <> `NON CORRETTISSIMO`

### Considerazioni per l'Interrogazione:

Quando discuti della comunicazione nella rete locale, assicurati di specificare:

- **Protocollo Utilizzato**: es. Ethernet (IEEE 802.3)

- **Tipo di Connessione**: es. ARP Request in Broadcast

- **Topologia e caratteristiche di Rete**: Rete LAN a Stella con switch/routers ecc...