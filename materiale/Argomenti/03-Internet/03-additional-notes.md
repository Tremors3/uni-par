## `1. RFC 791 e il Protocollo Internet`

RFC 791 è il documento che descrive il protocollo Internet Protocol (IP), uno dei protocolli fondamentali utilizzati per la comunicazione su Internet. **RFC** sta per "**Request For Comment**" (Richiesta per Commenti), un sistema di documentazione attraverso il quale gli sviluppatori e i ricercatori condividono le loro idee, proposte e standard tecnici. Gli RFC sono nati in ambienti universitari, dove gli sviluppatori chiedevano commenti sui propri elaborati per ottenere feedback e miglioramenti.

**Contenuto e Funzione degli RFC**

I documenti RFC contengono note organizzative e descrittive su vari aspetti di Internet, inclusi protocolli, procedure e strumenti tecnici. Nonostante il numero elevato di documenti, ognuno è redatto con l'intento di essere chiaro e comprensibile, evitando ambiguità. Questo rende gli RFC uno strumento fondamentale per chiunque desideri comprendere come funziona effettivamente il protocollo Internet e le tecnologie correlate.

**Importanza della Lettura degli RFC**

Non bisogna avere paura di leggere gli RFC; al contrario, sono essenziali per rimanere aggiornati sulle tecnologie emergenti e per approfondire la propria comprensione dei protocolli. Lavorare con gli RFC è un modo efficace per apprendere, poiché forniscono informazioni dettagliate e contestualizzate.

**Standard Internet e Loro Caratteristiche**

Gli standard Internet (RFC) sono progettati per essere leggibili e chiari. A differenza di molte specifiche industriali, come quella del Bluetooth, che possono risultare poco chiare e di difficile comprensione, gli RFC si sforzano di comunicare le informazioni in modo diretto e accessibile. È quindi consigliabile focalizzarsi sugli RFC per ottenere una comprensione più robusta delle tecnologie Internet.

**IETF: Organizzazione per gli Standard di Internet**

L’**IETF** (**Internet Engineering Task Force**) è l'organizzazione responsabile della definizione e dello sviluppo degli standard di Internet. La "I" di IETF sta per "Internet". Questa organizzazione è composta da una comunità internazionale di esperti e sviluppatori che lavorano insieme per creare e mantenere gli standard tecnici che governano il funzionamento di Internet.

## `2. Logica Stateless nei Router`
### `IMPORTANTE`

La **logica stateless** nei router si riferisce a un metodo di instradamento in cui le decisioni sui pacchetti vengono prese senza considerare lo stato precedente o il contesto di pacchetti precedenti. In altre parole, ogni pacchetto viene trattato in modo indipendente e le decisioni di inoltro vengono effettuate esclusivamente in base alle informazioni contenute nel singolo pacchetto, come l'indirizzo di destinazione, senza memorizzare o tenere traccia delle comunicazioni passate.

**Caratteristiche della Logica Stateless:**

1. **Indipendenza dei Pacchetti**: Ogni pacchetto è considerato in isolamento, e non vi è alcuna informazione sullo stato delle comunicazioni passate. Questo semplifica il processo di instradamento, poiché il router non deve gestire informazioni di stato complesse.

2. **Semplicità**: La logica stateless rende i router più semplici e più veloci, poiché non devono mantenere tabelle di stato o sessioni attive. Ogni pacchetto viene elaborato in modo indipendente.

3. **Affidabilità**: Poiché i pacchetti possono essere inviati in qualsiasi ordine e le decisioni di instradamento non si basano su stati precedenti, la logica stateless può migliorare la resilienza della rete, riducendo il rischio di errori di instradamento legati a stati non sincronizzati.

## `3. Cos'è Internet?`

**DAL PUNTO DI VISTA *`“FISICO”`***:

*"Un insieme di componenti interne (host, link, router) eterogenei, la complessità di gestire l’eterogeneità è delegata ai protocolli H2N, che devono essere “compatibili” con il protocollo IP ma possono essere progettati in modo indipendente."*

**DAL PUNTO DI VISTA *`“FUNZIONALE”`***:

*"Rete globale organizzata in tante sotto-reti tramite un sistema di indirizzamento gerarchico, l’inoltro avviene mediate packet switching e inoltro stateless dei pacchetti, per ottenere massime prestazioni dai router."*

**DAL PUNTO DI VISTA *`ORGANIZZATIVO`***:

*"Un insieme di organizzazioni e aziende (Autonomous Systems - AS), che amministrano in modo esclusivo e decentralizzato “porzioni di Internet” e collaborano per mantenere la rete globale e garantire un accesso “neutrale” agli utilizzatori."*

## `4. Autonomous Systems e Decentralizzazione Organizzativa`

Internet può essere visto come un vasto insieme di reti interconnesse, ciascuna gestita da diverse entità chiamate **Autonomous Systems (AS)**. Questi AS sono organizzazioni o aziende che controllano una rete e la gestiscono in modo autonomo. Ecco una spiegazione dettagliata per aiutarti a comprendere meglio questo concetto:

1. Cosa sono gli Autonomous Systems?

    - **Definizione**: Un Autonomous System è un insieme di indirizzi IP e reti sotto un'unica amministrazione, che utilizza un protocollo di routing comune. È identificato da un numero univoco, noto come **AS Number (ASN)**.
    
    - **Esempi**: Gli Autonomous Systems possono includere ISP (Internet Service Provider), grandi aziende, università e qualsiasi entità che possiede e gestisce una rete.

2. Decentralizzazione Organizzativa

    - **Concetto**: La decentralizzazione significa che Internet è composto da molteplici organizzazioni indipendenti. Ognuna di esse ha la propria rete e le proprie politiche di routing.
    
    - **Vantaggi**: Questo approccio consente flessibilità e resilienza. Se un AS ha problemi o decide di cambiare il modo in cui gestisce la propria rete, gli altri AS possono continuare a funzionare senza interruzioni.

3. Struttura di Internet

    **Comunicazione tra AS**: Quando un pacchetto di dati deve viaggiare da un AS a un altro, utilizza **BGP** (Border Gateway Protocol) per determinare il miglior percorso. Ogni AS decide autonomamente come instradare il traffico in base alle proprie politiche e alla connettività.
    
    **Espansione**: La struttura decentralizzata di Internet consente a un numero elevato di organizzazioni (superiore a 100.000) di operare e comunicare tra loro, contribuendo così a un'ampia interconnessione e resilienza della rete globale.

Conclusione

Internet è, quindi, un **vasto ecosistema** composto da innumerevoli Autonomous Systems. Ognuno di questi AS opera in modo indipendente, ma sono tutti interconnessi attraverso protocolli standardizzati che permettono loro di comunicare e condividere informazioni di routing.

## `5. Survivability nella Rete`
### `IMPORTANTE`

La **survivability** (**sopravvivenza**) di una rete si riferisce alla capacità della rete di continuare a funzionare in modo efficace anche in caso di guasti o problemi. In particolare, significa che se esiste almeno un percorso tra due host, la comunicazione deve essere in grado di avvenire senza interruzioni, anche se alcune parti della rete non sono più operative. Ecco alcuni aspetti chiave del concetto di survivability:

1. **Percorsi Alternativi**

    La disponibilità di percorsi alternativi è fondamentale per garantire che la comunicazione tra host sia continua. Se un percorso principale fallisce, la rete deve essere in grado di instradare il traffico attraverso percorsi secondari.
    
    - *Esempi di implementazione*: Tecniche come l'inserimento di **collegamenti ridondanti** (ad esempio, *più switch o router*) possono aumentare la resilienza della rete.

2. **Ethernet e Loop**

    Ethernet, un protocollo di rete di livello 2, non è progettato per gestire i loop. Se un pacchetto di broadcast viene inviato in una rete Ethernet con un loop, il pacchetto continuerà a circolare indefinitamente, causando congestione e potenzialmente portando a un completo collasso della rete. Questo è noto come broadcast storm e rappresenta un problema critico nella progettazione delle reti Ethernet.

    **Risultato**: Le reti LAN Ethernet non devono contenere loop. L'assenza di meccanismi per gestire i loop può portare a disastri nelle comunicazioni locali.

3. **IP e la Gestione dei Loop**

    Al contrario, il protocollo Internet (IP) opera a livello 3 e ha una struttura di routing che permette di gestire i loop in modo più efficace. Utilizzando protocolli di routing come il Border Gateway Protocol (BGP) e l'Open Shortest Path First (OSPF), IP è in grado di determinare percorsi ottimali e di riconoscere i problemi di routing.
    
    **Recupero da guasti**: In caso di guasto di un collegamento o di un router, IP può ricalcolare i percorsi, garantendo così che la comunicazione tra gli host possa continuare utilizzando percorsi alternativi.

## `6. NET Neutrality`

La **neutralità della rete** è un principio fondamentale per garantire un accesso equo e imparziale a tutte le informazioni e servizi disponibili su Internet. Questo concetto si basa sull'idea che i fornitori di servizi Internet (ISP) non dovrebbero avere la possibilità di discriminare o bloccare contenuti specifici, servizi o applicazioni. Di seguito sono trattati i vari aspetti della neutralità della rete, le sue implicazioni e le sfide che affronta.

**Danno alla Natura di Internet**: La neutralità della rete è considerata essenziale per preservare la natura aperta e accessibile di Internet. Restrizioni come queste possono danneggiare il principio di apertura della rete, che è alla base della sua crescita e innovazione.

L'**Electronic Frontier Foundation (EFF)** è una delle organizzazioni che vigilano sulla neutralità della rete e sui principi di governance di Internet. L'EFF si occupa di difendere i diritti degli utenti e promuovere politiche che garantiscano un accesso equo alle informazioni. Le attività dell'EFF includono la scrittura di articoli e la sensibilizzazione su questioni relative alla politica di Internet e alla sua governance.

### **1. Le Esigenze degli Utenti Residenziali**

Gli utenti residenziali vogliono:

- **Accesso Libero e Immediato**: Desiderano poter accedere a qualsiasi contenuto, servizio o applicazione su Internet senza restrizioni imposte dai fornitori di servizi Internet (ISP).

- **Eguaglianza nel Trattamento**: Gli utenti si aspettano che tutti i servizi siano trattati in modo equo. Ad esempio, non vogliono che il loro ISP favorisca certi contenuti o servizi rispetto ad altri, poiché ciò potrebbe influenzare la loro esperienza di navigazione e accesso alle informazioni.

### **2. Le Esigenze dei Fornitori di Servizi come Netflix**

Le aziende come Netflix, d'altra parte, devono affrontare sfide diverse:

- **Costi di Connessione Elevati**: Netflix e altri fornitori di contenuti devono pagare per l'accesso alla rete Internet. Questo include i costi associati alla connessione ai vari ISP e alle infrastrutture necessarie per distribuire i loro contenuti.

- **Necessità di Affidabilità e Qualità del Servizio**: Per offrire un'esperienza di streaming di alta qualità, Netflix ha bisogno di una connessione stabile e veloce. Ciò significa che l'azienda è incentivata a negoziare accordi con ISP per garantire che i loro contenuti siano consegnati in modo rapido ed efficiente. Tuttavia, se gli ISP impongono tariffe elevate o pratiche discriminatorie, ciò potrebbe influenzare i costi di abbonamento per gli utenti finali.

- **Competizione**: Netflix compete con altri servizi di streaming e contenuti. Per rimanere competitivi, devono garantire che i loro servizi siano accessibili e di alta qualità, il che può richiedere investimenti significativi nell'infrastruttura e nelle relazioni con gli ISP.

**Conclusioni**

La questione della neutralità della rete implica un delicato equilibrio tra le esigenze degli utenti e quelle dei fornitori di servizi. Mentre gli utenti cercano un accesso libero e imparziale a Internet, i fornitori di contenuti come Netflix devono affrontare costi significativi per garantire un servizio di alta qualità. Questa interazione crea una rete complessa di interessi commerciali che devono essere gestiti per mantenere l'equità e l'accesso su Internet. Per garantire che la neutralità della rete rimanga intatta, è essenziale che le politiche e le normative proteggano sia gli utenti che i fornitori di contenuti da pratiche commerciali ingiuste.

## `7. Gestione Ricorsiva delle Reti`
### `IMPORTANTE`

Il concetto di gestione distribuita delle reti si riferisce al modo in cui le reti comunicano e si organizzano in maniera decentralizzata, attraverso meccanismi che non dipendono da un singolo punto di controllo. Questo approccio è essenziale per il funzionamento di Internet, dove le reti sono interconnesse e controllate da diverse entità (come nel caso degli Autonomous Systems), e ciascuna rete si occupa autonomamente di gestire il traffico al suo interno.

### **Rete ricorsiva e aggregazione delle reti**

Una rete può essere definita ricorsivamente, e l'aggregazione delle reti segue questo principio.

- **Reti connesse tra loro**: Quando due o più reti sono connesse tramite nodi (router), si può considerare l'insieme di queste reti come una "rete astratta". Questo principio di aggregazione permette di semplificare l'instradamento dei pacchetti, riducendo il numero di percorsi e creando una **struttura gerarchica**.
    
- **Aggregazione dei NetID**: Le reti che condividono NetID adiacenti possono essere aggregate sotto un unico identificativo più ampio. Ad esempio, le reti 128.1, 128.2, 128.3 possono essere aggregate sotto il NetID 128. In questo modo, i router possono instradare pacchetti verso la rete aggregata senza dover conoscere i dettagli di ciascuna sottorete contenuta.

- **Ricorsività**: Il concetto è ricorsivo perché la rete aggregata può, a sua volta, essere parte di una rete ancora più grande, creando livelli successivi di astrazione.

**Esempio**

Immagina di voler inviare un pacchetto a un dispositivo nella rete Iliad, dove tutti gli indirizzi IP iniziano con 128. Grazie all'aggregazione:

1. Il pacchetto viene instradato verso **Net 128**, senza specificare subito il dettaglio della sottorete.

2. Una volta che il pacchetto raggiunge la rete Iliad, è compito di questa gestire l'instradamento interno, usando i dettagli del NetID (ad esempio, 128.xxx).

In una **gestione distribuita**, ogni rete ha il compito di gestire in autonomia il traffico che riceve, decidendo quale sottorete o dispositivo specifico sia il destinatario del pacchetto.

## `8. INDIRIZZI IP PUBBLICI E ORGANIZZAZIONE GERARCHICA`

### 1. Introduzione agli Indirizzi IP Pubblici

Gli indirizzi IP pubblici sono utilizzati per identificare in modo univoco i dispositivi che vogliono comunicare su Internet. Poiché Internet è una rete decentralizzata globale, ogni dispositivo che si connette ad essa deve disporre di un indirizzo IP pubblico unico per evitare conflitti. Questi indirizzi sono essenziali per la navigazione e la comunicazione online.

### 2. La Gestione degli Indirizzi IP Pubblici

L'assegnazione degli indirizzi IP pubblici segue una logica gerarchica per garantirne una distribuzione efficiente e controllata. Al centro di questa gestione c'è l'**IANA** (Internet Assigned Numbers Authority), un'organizzazione che si occupa di assegnare blocchi di indirizzi IP e di garantire che questo processo sia equo e imparziale. L'IANA opera sotto l'egida di un'organizzazione più grande, l'**ICANN** (Internet Corporation for Assigned Names and Numbers). ICANN si occupa della gestione globale degli indirizzi IP e delega alle cinque organizzazioni regionali, chiamate **Regional Internet Registries** (RIRs), la distribuzione degli indirizzi IP in specifiche aree geografiche.

### 3. Gli Enti Coinvolti nell'Assegnazione degli Indirizzi IP

- **ICANN**: Organizzazione globale che supervisiona la distribuzione degli indirizzi IP e la gestione dei nomi di dominio (DNS).

- **IANA**: Sotto ICANN, gestisce lo spazio di indirizzi IP e distribuisce blocchi di indirizzi ai RIRs.

- **Regional Internet Registries (RIRs)**: Queste organizzazioni gestiscono gli indirizzi IP in specifiche aree geografiche:
    - **AfriNIC** (Africa)
    - **APNIC** (Asia/Pacific)
    - **ARIN** (Nord America)
    - **LACNIC** (America Latina)
    - **RIPE NCC** (Europa, Medio Oriente, Asia Centrale)

In particolare, **RIPE NCC** è l'organizzazione che gestisce gli indirizzi IP in Europa e in parte dell'Asia. Ogni volta che un utente richiede un indirizzo IP pubblico, non si rivolge direttamente a ICANN o RIPE, ma a un **Internet Service Provider (ISP)**, che è l'organizzazione incaricata di assegnare gli indirizzi agli utenti finali.

### 4. La Struttura Gerarchica dell'Assegnazione degli Indirizzi IP

L'assegnazione degli indirizzi IP segue una struttura gerarchica:

1. **ICANN/IANA** gestiscono i blocchi di indirizzi a livello globale e li distribuiscono ai RIRs.
2. I **RIRs** assegnano i blocchi di indirizzi a organizzazioni locali come ISP o enti governativi.
3. Gli **ISP** a loro volta assegnano gli indirizzi IP agli utenti finali (aziende, università, singoli utenti).

Le grandi università, come **Unimore**, e gli enti di ricerca italiani ricevono indirizzi IP da **GARR**, il consorzio che gestisce la rete per le istituzioni educative italiane. Questo sistema gerarchico aiuta a evitare la duplicazione degli indirizzi e garantisce che lo spazio di indirizzamento sia utilizzato in modo efficiente.

### 5. Limiti dello Spazio di Indirizzamento IPv4

Lo spazio di indirizzamento IPv4, costituito da circa 4,3 miliardi di indirizzi, è stato superato da tempo, con la rapida crescita di Internet. Questo ha portato alla necessità di una gestione più attenta degli indirizzi e alla transizione verso il protocollo IPv6, che ha uno spazio di indirizzamento praticamente illimitato.

Nel passato, molte organizzazioni (soprattutto americane) hanno ottenuto grandi blocchi di indirizzi IPv4, specialmente nelle classi A e B. Gli indirizzi di classe A, in particolare, sono riservati a poche organizzazioni molto grandi, come i governi o le multinazionali, e assegnarli oggi sarebbe estremamente difficile. Ad esempio, Unimore dispone di un blocco di indirizzi di classe B, ottenuto negli anni '90, ma oggi sarebbe quasi impossibile per una nuova università ottenere un blocco simile.

## `9. ROUTERS - CONGESTIONI`

Dopo che i dati sono stati ricevuti dal livello fisico e passati al livello di collegamento dati (Data Link Layer), al livello 3 (Livello di Rete) i pacchetti arrivano in una **coda di ingresso** (queue).

### Perché le code di ingresso sono importanti?

La coda di ingresso serve a immagazzinare temporaneamente i pacchetti in attesa che il router possa processarli e inoltrarli verso la destinazione. Tuttavia, se i pacchetti arrivano più velocemente di quanto il router possa processarli, la coda si riempie.

- **Cosa succede se la coda si riempie**? Se la coda raggiunge la sua capacità massima, il router è costretto a **scartare** i nuovi pacchetti che arrivano, causando una perdita di dati. Questo si traduce in ritrasmissioni, aumentando il traffico di rete e peggiorando le prestazioni.

- **Latenza e congestione della coda**: Anche se la coda non si riempie completamente, i pacchetti che vi restano per troppo tempo causano **aumento della latenza**, ritardando il tempo di arrivo dei pacchetti alla destinazione finale. Per evitare questo, la **logica di routing** del router deve essere abbastanza veloce da svuotare la coda prima che si riempia.

### Perché si creano code in uscita?

Una coda di uscita si riempie quando il router tenta di inviare pacchetti a una velocità che supera quella di trasmissione dell'interfaccia di destinazione. Ad esempio, se il router ha ricevuto molti pacchetti da diverse fonti e deve inviarli attraverso una **porta più lenta**, i pacchetti si accumulano nella coda.

- **Esempio pratico**: Se il router deve inviare i pacchetti a un host che ha un'interfaccia di rete lenta, potrebbe non essere in grado di processare i pacchetti in arrivo con la stessa velocità con cui il router li invia. Questo costringe il router a cachare i pacchetti in una coda di uscita in attesa di poterli inviare.

### FIFO e Meccanismi di Prioritizzazione

Le code, sia di ingresso che di uscita, vengono gestite principalmente tramite una logica FIFO (First In, First Out), dove i pacchetti vengono elaborati nell'ordine in cui arrivano. Tuttavia, esistono situazioni in cui un **meccanismo di prioritizzazione** può essere utile.

- **Prioritizzazione dei pacchetti**: alcuni pacchetti possono avere una priorità più alta rispetto ad altri (ad esempio, i pacchetti VoIP, che richiedono una bassa latenza). In questi casi, la logica del router può dare precedenza a questi pacchetti rispetto agli altri nella coda.

- **Neutralità della rete**: è importante che la prioritizzazione rispetti il principio della **Net Neutrality**, ovvero che le priorità siano assegnate per motivi **tecnici** (come migliorare l'efficienza della rete) e non per favorire un particolare utente o servizio.

## `10. ROUTERS - NATTING`
### `IMPORTANTE`

[RFC-3022](https://www.rfc-editor.org/rfc/rfc3022)

**DOMANDA DA ESAME**: *"Come trasferisce i pacchetti un router normale?"*

**RISPOSTA**: Un router standard, che non implementa funzionalità di NAT (Network Address Translation), instrada i pacchetti senza modificarne gli indirizzi IP. In altre parole, gli indirizzi IP contenuti nei pacchetti in transito rimangono invariati.

**DOMANDA DA ESAME**: *"Come fa un router con funzionalità di NAT a ritradurre un indirizzo IP pubblico in uno degli indirizzi IP privati?"*

**RISPOSTA**: Un router con NAT traduce l'indirizzo IP pubblico in un indirizzo privato utilizzando informazioni aggiuntive dal livello 4 del modello OSI (tipicamente il numero di porta). Questo permette al router di distinguere a quale host privato inoltrare il traffico ricevuto per l'indirizzo pubblico.

**DOMANDA DA ESAME**: *"Se sono un host in una rete privata con un router che utilizza NAT, un host esterno, come un server di Google, può trovarmi autonomamente?"*

**RISPOSTA**: No, un host esterno non può raggiungere direttamente un host all'interno di una rete privata. Il NAT impedisce che gli indirizzi IP privati siano visibili all'esterno, e pertanto il server esterno non può localizzare o raggiungere l'host privato senza una comunicazione iniziale da parte dell'host stesso.

## `11. RETE LOCALE vs RETE PRIVATA`
### `IMPORTANTE`

### RETE LOCALE

Una **rete locale** (o LAN) è una rete che connette dispositivi all'interno di un'area geografica limitata, come una stanza, un edificio o un campus. Nei laboratori, l'abbiamo osservata con il modello **H2N (Host-to-Network)**, dove gli host sono collegati tramite cavi Ethernet o switch. Non utilizza NAT per le comunicazioni interne.
Caratteristiche:

- Gli host in una rete locale possono comunicare tra loro direttamente, senza la necessità di tradurre o modificare gli indirizzi IP.

- La **comunicazione avviene a livello locale**, tramite switch o router che inoltrano i pacchetti all'interno della rete.

- Gli indirizzi IP utilizzati sono spesso **indirizzi IP privati** (come 192.168.x.x o 10.x.x.x), ma non necessariamente, a seconda della configurazione.

### RETE PRIVATA

Una rete privata è una rete che utilizza indirizzi IP privati (es. 192.168.x.x, 10.x.x.x) e utilizza il NAT (Network Address Translation) per comunicare con l'esterno, come su Internet. Tuttavia, al suo interno può essere composta da più sottoreti (LAN o segmenti locali) che possono comunicare direttamente tra loro senza NAT.

Caratteristiche:

- Una rete privata è **isolata** da Internet e utilizza indirizzi IP che non possono essere usati pubblicamente. Può includere più sottoreti o LAN (come nel tuo esempio).

- Per poter comunicare con Internet, la rete privata deve utilizzare un meccanismo di traduzione degli indirizzi, come il **NAT** (Network Address Translation), per mappare gli indirizzi IP privati su uno o più indirizzi IP pubblici.

- Solitamente, **router o firewall** nella rete eseguono il NAT per consentire agli host privati di accedere a Internet, mantenendo la sicurezza e l'isolamento della rete.

## `12. HEADER DATAGRAM IP - QUELLI SU CUI HO PRESO APPUNTI`
### `IMPORTANTE`

### VERS

Quando si utilizza un protocollo che gestisce un **numero di versione**, tale numero è fondamentale perché condiziona l'interpretazione di tutti i dati successivi nel pacchetto. Ogni versione di un protocollo può apportare modifiche al formato o alla semantica dei campi, quindi è necessario sapere quale versione è in uso per interpretare correttamente i dati.

Nel caso di IPv4, il numero di versione occupa quattro bit nel campo apposito dell'header del pacchetto. Questo campo è sufficiente, poiché non si prevedeva un gran numero di versioni successive al momento della progettazione di IPv4.

### HLEN

Il campo **HLEN (Header Length)** nell'header IP indica la lunghezza dell'header IP in termini di blocchi di 4 byte. Il valore di **HLEN** è un numero tra **0** e **15** e per determinare la dimensione effettiva dell'header bisogna prendere il valore presente in HLEN e moltiplicarlo per 4 byte. Tipicamente, l'header IP ha una lunghezza standard di **20 byte** (ossia **HLEN = 5**, perché 5 * 4 byte = 20 byte).

Per calcolare la quantità di dati che possono essere contenuti nel pacchetto di livello 4 (tipicamente TCP o UDP) all'interno di un pacchetto IP, bisogna considerare il valore dell'MTU (Maximum Transmission Unit), che è la dimensione massima che un frame di rete può avere, inclusi gli header di livello 2 e 3. Solitamente, l'MTU è di **1500 byte** per le reti Ethernet.

La dimensione effettiva del **payload** di livello 4 si calcola sottraendo dagli **MTU** la dimensione dell'header IP (20 byte) e l'header di livello 2, ovvero l'header Ethernet, che è lungo **14 byte**. Quindi:

$$ Dati livello 4=MTU−header IP−header Ethernet=1500−20−14=1466 byte $$

Quindi, lo spazio disponibile per il pacchetto di livello 4 (come TCP o UDP) è **1466 byte**.

```python
             20 bytes
!----------[ HEADER IP ]  14 bytes
|-----------------------[ HEADER Ethernet ]
               |
               | MTU (1500 bytes)
```

Questo significa che un pacchetto di livello 4 (come un segmento TCP o un datagramma UDP) può essere al massimo di **1466 byte** all'interno di un pacchetto IP che viaggia su Ethernet con un MTU di 1500 byte.

### TOS (Type Of Service)

#### Utilizzo originario:

In origine, il TOS veniva utilizzato per comunicare ai router il livello di priorità di un pacchetto, con l'obiettivo di migliorare le prestazioni attraverso la gestione differenziata del traffico. Ad esempio, un pacchetto potrebbe indicare che richiede: **Bassa latenza** per applicazioni in tempo reale; **Alto throughput** per trasferimenti di dati massivi. Questo approccio presentava alcuni limiti: Tutti i pacchetti potevano teoricamente **richiedere le massime performance**, portando a una mancanza di ottimizzazione reale; Le differenze nelle esigenze dei pacchetti non venivano gestite in modo efficace. Di conseguenza, questo impiego del TOS è stato **"pensionato"**.

#### Utilizzo attuale:

Oggi, il campo TOS è stato adattato per includere nuove funzionalità legate alla gestione del traffico, in particolare la segnalazione della congestione e la classificazione dei pacchetti. Questo cambio di approccio ha portato all'introduzione di due concetti principali:

1. **DSCP (Differentiated Services Code Point)**:
    - Il **DSCP** è una suddivisione del campo TOS utilizzata per identificare classi di servizio specifiche. Questo permette una gestione del traffico più flessibile rispetto al vecchio schema di prioritizzazione.
    - L'interpretazione dei valori del DSCP è cambiata rispetto al TOS originale: non ci sono più "bit" specifici legati a requisiti particolari come latenza o throughput.
    - Il **DSCP** viene spesso utilizzato **all'interno di una stessa organizzazione** per implementare politiche di Quality of Service (QoS). Tuttavia, se il traffico attraversa più organizzazioni, i router potrebbero ignorarlo, poiché mancherebbe un **fattore di fiducia** tra i dispositivi coinvolti.

2. **ECN (Explicit Congestion Notification)**:
    - **ECN** è un meccanismo introdotto per consentire ai router di segnalare in anticipo la congestione, senza dover scartare pacchetti (fenomeno noto come "packet dropping").
    - In pratica, quando un router rileva che i suoi buffer si stanno saturando, può avvisare i router adiacenti tramite l'ECN, permettendo ai dispositivi finali di adattare la velocità di trasmissione dei dati.
    - Questa comunicazione avviene prima che la congestione diventi grave, evitando la perdita di pacchetti e migliorando l'efficienza nella gestione del traffico.
    - L'ECN richiede il supporto da entrambe le parti della connessione (mittente e destinatario) oltre che dai router lungo il percorso.

### TTL (Time To Live)

Il campo **Time to Live (TTL)** è uno degli elementi fondamentali nell'header di un pacchetto IP e ha un ruolo cruciale nel controllo del tempo di vita del pacchetto all'interno della rete. **TTL** non rappresenta un vero "tempo", bensì il **numero di router (hop)** che un pacchetto può attraversare prima di essere eliminato. Quando un host, ad esempio **H1**, invia un pacchetto, imposta un valore iniziale di TTL (di default su Linux è 64). Questo valore viene inserito nell'header IP del pacchetto. Ogni volta che il pacchetto passa attraverso un **router**, quest'ultimo decrementa di 1 il valore del TTL. **Se il TTL arriva a 0**, il router scarta il pacchetto (lo "droppa"); Se il TTL ha ancora un valore maggiore di 0, il pacchetto viene inoltrato al prossimo hop.

#### Scopo del TTL

Il TTL è fondamentale per prevenire loop infiniti in caso di errori di instradamento o cicli nella topologia di rete. Se un pacchetto dovesse rimanere intrappolato in un ciclo (ad esempio, rimbalzando all'interno di una serie di router senza una via di uscita), il valore del TTL si riduce a zero dopo un certo numero di hop, e il pacchetto viene eliminato. In questo modo, i cicli vengono rilevati e i pacchetti problematici non rimangono a intasare la rete.

#### Problema del checksum:

Ogni volta che un router modifica il valore del TTL, deve anche aggiornare il checksum nell'header IP per riflettere questa modifica. Il checksum è una forma di controllo dell'integrità dei dati, calcolato sull'header del pacchetto. Poiché il campo TTL cambia ad ogni hop, il checksum deve essere ricalcolato, il che introduce un overhead nel processamento dei pacchetti. Questo meccanismo è stato considerato uno dei limiti del design di IPv4.

#### Notifica di pacchetto scaduto:

Quando un pacchetto viene scartato a causa del TTL esaurito, il router che lo elimina invia un messaggio di errore ICMP (Internet Control Message Protocol) al mittente, informandolo che il pacchetto non è riuscito a raggiungere la sua destinazione. Questo meccanismo permette al mittente di sapere che il pacchetto è stato "droppato" e che la connessione ha fallito.

## `13. FRAMMENTAZIONE`
### `IMPORTANTE`
...

## `14. I TRE LIVELLI DEL ROUTING`
### `IMPORTANTE`

Il routing è il processo di determinazione del percorso migliore per inoltrare i pacchetti attraverso la rete, modellata come un grafo di nodi e collegamenti. Cambiando il livello di dettaglio, i nodi e i collegamenti possono rappresentare diversi elementi:

1. **Nodi come Autonomous Systems (AS)**: In questo livello, il routing è detto Intra-AS e si concentra sui collegamenti tra Autonomous Systems attraverso Internet Exchange Points (IEX). Non si lavora direttamente con gli indirizzi IP, ma con identificativi univoci degli AS. Il protocollo BGP (Border Gateway Protocol) è usato per il routing tra AS, gestendo i percorsi attraverso numeri univoci AS.

2. **Nodi come reti**: A questo livello, il routing considera ogni rete come un’entità separata e i collegamenti sono dati dai router o gateway che connettono le reti.

3. **Nodi come host**: Questo livello opera sul singolo host e sul suo routing verso destinazioni specifiche.

**Struttura a Due Livelli di Internet**: Internet è strutturata su due livelli principali:

- **AS (*livello superiore*)**: Gestisce il routing tra AS con BGP.

- **Reti (*livello inferiore*)**: Comprende il routing infra-AS, che usa blocchi di indirizzi IP per inoltrare pacchetti all'interno di reti.

Questa organizzazione consente di ottimizzare il routing su scala globale, dal singolo host fino ai grandi domini AS.

## `15. Dijkstra e Bellman-Ford`
### `IMPORTANTE`

Gli algoritmi di Dijkstra e Bellman-Ford, utilizzati nel routing, si classificano diversamente in termini di centralizzazione:

1. **Algoritmo di Dijkstra**: È considerato un algoritmo centralizzato. Richiede che il router conosca l'intera topologia della rete (informazioni su tutti i collegamenti e costi) per calcolare i percorsi più brevi. È utilizzato nei protocolli di routing basati su link-state, come OSPF (Open Shortest Path First), dove ogni router costruisce una mappa completa della rete prima di determinare il percorso ottimale.

2. **Algoritmo di Bellman-Ford**: È considerato un algoritmo decentralizzato. Ogni nodo mantiene informazioni solo sui suoi vicini diretti e comunica periodicamente aggiornamenti di distanza, facendo sì che i calcoli siano distribuiti. Questo algoritmo è utilizzato nei protocolli di routing a distanza, come RIP (Routing Information Protocol), dove ogni router costruisce gradualmente una visione della rete basata sulle informazioni ricevute dagli altri router vicini.

In sintesi:

- Dijkstra: Centralizzato.
- Bellman-Ford: Decentralizzato.

## `16. ALGORITMI DI ROUTING GLOBALE E LOCALE`

**Algoritmi di routing globali (centralizzati)**: In questi algoritmi, ogni nodo della rete possiede una visione completa e aggiornata della topologia dell'intera rete, inclusi tutti i collegamenti e i relativi costi. Questa conoscenza globale consente a ciascun nodo di calcolare autonomamente il percorso ottimale verso qualsiasi destinazione. Un esempio tipico è l'algoritmo di Dijkstra, utilizzato nei protocolli di routing "a stato del collegamento" (**Link State**), come **OSPF** (Open Shortest Path First).

**Algoritmi di routing locali (distribuiti)**: In questi algoritmi, ogni nodo ha una conoscenza limitata alla propria posizione nella rete e comunica direttamente solo con i nodi adiacenti. I nodi scambiano informazioni sui costi dei collegamenti con i loro vicini e aggiornano iterativamente le proprie tabelle di routing in base alle informazioni ricevute. Un esempio è l'algoritmo a vettore di distanza (**Distance Vector**), come quello utilizzato nel protocollo **RIP** (Routing Information Protocol).

**Differenze principali**:

1. Conoscenza della rete:
    - *Algoritmi globali*: Ogni nodo ha una visione completa della topologia della rete.
    - *Algoritmi locali*: Ogni nodo conosce solo le informazioni relative ai nodi vicini.

2.  Comunicazione:
    - *Algoritmi globali*: Richiedono la diffusione di informazioni di LinkState a tutti i nodi della rete.
    - *Algoritmi locali*: Scambiano informazioni solo tra nodi adiacenti.

3.  Calcolo dei percorsi:
    - *Algoritmi globali*: Ogni nodo calcola autonomamente il percorso ottimale utilizzando l'intera topologia.
    - *Algoritmi locali*: I percorsi ottimali emergono attraverso l'interazione iterativa tra i nodi.

È importante notare che, sebbene gli algoritmi globali offrano una visione completa della rete, possono essere più complessi e richiedere maggiore larghezza di banda per la diffusione delle informazioni. Gli algoritmi locali, pur avendo una visione limitata, possono essere più scalabili e adattarsi meglio a reti di grandi dimensioni o in continua evoluzione.

## `17. Routing Information Protocol (RIP)`
### `IMPORTANTE`

Il **Routing Information Protocol** (RIP) è un IGP (Interior Gateway Protocol, o Intra-AS), basato sull'algoritmo **Distance Vector** (definito nella RFC 1058), comunemente usato nelle reti interne. RIP consente ai router di adattarsi dinamicamente ai cambiamenti di connessione, scambiando informazioni sulle reti raggiungibili e la loro distanza. Utilizza l'algoritmo Bellman-Ford, introdotto per la prima volta nel 1969 come algoritmo di routing iniziale dell'ARPANET.

Tipicamente RIP utilizza **UDP** a *livello di trasporto*. La nota porta UDP per il traffico RIP è la **520**.

### Caratteristiche principali di RIP:

- **Metrica di costo**: RIP utilizza il numero di hop come metrica per determinare il percorso ottimale. Si assume che tutti i link abbiano un costo unitario, quindi il percorso con il minor numero di hop è considerato il migliore.

- **Limite massimo di hop**: Il costo massimo di un percorso è fissato a 16 hop, il che implica che una destinazione con un costo di 16 è considerata irraggiungibile. Questo limita il diametro massimo di una rete gestita da RIP.

### Funzionamento di RIP:

- **Scambio di informazioni**: I router adiacenti si scambiano vettori di distanza ogni 30 secondi tramite messaggi di RIP advertisement. Ogni messaggio può contenere informazioni su un massimo di 25 sottoreti di destinazione all'interno dell'AS, con le relative distanze in hop. Un router può anche richiedere informazioni ai router vicini utilizzando messaggi di RIP request.

- **Gestione dei guasti**: Se un router non riceve aggiornamenti da un vicino entro 180 secondi, considera quel vicino irraggiungibile. Di conseguenza, invalida i percorsi che passano per quel router, impostando il flag "Unreachable". Successivamente, invia nuovi RIP advertisement agli altri router vicini, che a loro volta aggiornano le proprie tabelle e propagano le informazioni sul guasto. Questo meccanismo consente una rapida propagazione delle informazioni sui guasti dei link nella rete.

### Vantaggi e svantaggi di RIP:

- **Vantaggi**: RIP è semplice da implementare e funziona bene in reti di piccole dimensioni, stabili e con bassa latenza. Ogni router comunica ai vicini il percorso migliore misurato in numero di hop, facilitando la gestione del routing.

- **Svantaggi**: In presenza di instabilità nella rete, RIP può soffrire di problemi come il "count-to-infinity", dove i router continuano ad incrementare il conteggio degli hop senza mai convergere su una soluzione stabile. Per mitigare questo problema, RIP utilizza un valore di infinito relativamente basso (16), il che limita la sua applicabilità a reti di grandi dimensioni. Inoltre, la mancanza di protezione intrinseca dai loop di routing può portare a inefficienze e instabilità.

In sintesi, RIP è un protocollo di routing semplice e adatto a reti di piccole dimensioni, ma presenta limitazioni significative in termini di scalabilità e gestione delle instabilità, rendendolo meno adatto per reti più estese o dinamiche.

## `18. Open Short Path First (OSPF)`
### `IMPORTANTE`

**OSPF** è un protocollo di routing IGP (Interior Gateway Protocol) basato su algoritmo **link-state**, definito nella [RFC 1131]. È un protocollo *open* (pubblicamente disponibile), utilizzato principalmente nelle reti di medie e grandi dimensioni grazie alla sua efficienza nella gestione dinamica della rete e alla capacità di supportare topologie complesse.

### Caratteristiche principali:

- **Link-State Protocol Globale**: OSPF è un algoritmo globale di tipo link-state. Ogni router ha una visione completa della topologia della rete, condividendo con tutti gli altri router del dominio le informazioni sui link e i loro costi.

- **Algoritmo di Dijkstra**: OSPF utilizza l'algoritmo di Dijkstra per calcolare l'albero dei cammini di costo minimo verso ogni destinazione. I risultati sono memorizzati in un database chiamato Link State Database (LSDB), aggiornato tramite una procedura di flooding per mantenere la coerenza tra i router.

- **Broadcast e Aggiornamenti Periodici**: Gli aggiornamenti vengono inviati in broadcast (o multicast per ottimizzare) ogni 30 minuti, anche se non ci sono cambiamenti nella topologia.

- **Supporto per Sicurezza**: I messaggi OSPF possono essere autenticati con algoritmi di crittografia per prevenire accessi non autorizzati e garantire la sicurezza.

- **Percorsi Multipli**: OSPF supporta percorsi multipli con lo stesso costo, permettendo l’instradamento del traffico su più vie per bilanciare il carico, a differenza di RIP che supporta un solo percorso.

- **Supporto Unicast e Multicast**: OSPF supporta sia l'instradamento unicast che multicast (MOSPF), utilizzando lo stesso database per entrambi.

### Gerarchia del sistema autonomo in OSPF:

OSPF organizza i router di grandi reti in aree, suddividendo il carico di routing:

- **Backbone (Area 0)**: È la zona centrale, collegata a tutte le altre aree. I router qui presenti, chiamati Backbone Router, gestiscono le comunicazioni tra le diverse aree.

- **Internal Router**: Sono i router che operano all’interno di una singola area, scambiando informazioni solo con altri router della stessa area.

- **Area Border Router (ABR)**: Collegano una specifica area con il backbone e comunicano i percorsi delle diverse aree ai router interni senza fornire i dettagli completi, ma solo i prefissi. Questi router devono gestire più protocolli di routing per interfaccia, poiché ogni area ha il proprio set di informazioni.

- **Border Router**: Router situati ai confini dell’AS, che comunicano con altri sistemi autonomi.

### Vantaggi rispetto a RIP:

- **Adatto a Reti Grandi e Dinamiche**: OSPF è più scalabile rispetto a RIP, rendendolo ideale per reti con numerosi router e frequenti cambiamenti di topologia.

- **Minimizzazione del Rischio di Loop**: A differenza degli algoritmi di tipo Distance Vector, OSPF riduce il rischio di loop di instradamento grazie alla visione globale della rete e all'uso dell’algoritmo di Dijkstra.

- **Gerarchia per Ottimizzare il Carico**: Suddividere la rete in aree permette a ogni router di mantenere informazioni solo sui router della propria area, riducendo la complessità di calcolo e il consumo di risorse.

### Limitazioni di OSPF:

- **Costo del Flooding**: Il broadcasting delle informazioni di link-state è costoso in termini di risorse di rete, sebbene mitigato tramite l’uso del multicast.

- **Crescita Quadratica del Costo di Calcolo**: Il costo computazionale di OSPF aumenta quadraticamente con il numero di router. Per questo motivo, suddividere grandi reti in aree è fondamentale.

### Utilizzo Tipico:

OSPF è comunemente utilizzato per reti aziendali medio-grandi o backbone ISP. Invece, per reti piccole o con poche variazioni, si tende a preferire RIP, che è più semplice da configurare.

## `19. Border Gateway Protocol (BGP)`
### `IMPORTANTE`

Il **Border Gateway Protocol** (BGP) è un protocollo di routing essenziale per Internet, progettato per lo scambio di informazioni di raggiungibilità tra Sistemi Autonomi (AS, Autonomous Systems). Grazie a BGP, i diversi AS possono comunicare tra loro, permettendo ai pacchetti di essere instradati lungo percorsi ottimali attraverso più reti. BGP si basa su sessioni di comunicazione TCP (porta 179) tra router chiamati peer, che mantengono attive sessioni per inviare e ricevere aggiornamenti sullo stato delle reti.

### Caratteristiche generali di BGP

BGP è unico tra i protocolli di routing per alcune caratteristiche distintive:

- **Algoritmo Path Vector**: BGP utilizza un algoritmo Path Vector, che include l’intero percorso AS (AS-PATH) attraversato per raggiungere una destinazione. Questo aiuta a prevenire loop di routing.

- **Flessibilità e politiche di routing**: BGP permette una gestione avanzata delle politiche di routing, consentendo agli amministratori di rete di decidere quali percorsi preferire in base a criteri specifici (*non solo tecnici, anche econimici*).

- **Routing intra-AS e inter-AS**: A seconda dell'ambito, BGP si divide in due varianti: **External BGP** (E-BGP) e **Internal BGP** (I-BGP).

### Sessioni E-BGP e I-BGP

BGP distingue tra sessioni esterne (E-BGP) e interne (I-BGP) per facilitare l’organizzazione e la propagazione delle informazioni di routing.

- **E-BGP (External BGP)**: Viene utilizzato per connettere router appartenenti a AS diversi. Le sessioni E-BGP permettono lo scambio di informazioni tra Sistemi Autonomi, rendendo noti i percorsi di raggiungibilità tra AS adiacenti.

- **I-BGP (Internal BGP)**: È utilizzato per propagare informazioni di routing all'interno di un singolo AS. Con I-BGP, ogni router di un AS riceve le informazioni di raggiungibilità dai router esterni e le condivide con altri router dello stesso AS. Ciò garantisce che tutte le informazioni apprese tramite E-BGP siano note anche all’interno dell’AS. È importante ricordare che ogni router all'interno di un AS è completamente connesso a tutti gli altri router dello stesso AS, formando una rete di tipo mesh (o a maglia).

### Funzionamento

La propagazione delle informazioni attraverso le sessioni I-BGP garantisce che tutti i router di AS1 abbiano accesso alle informazioni di raggiungibilità ottenute tramite E-BGP. Allo stesso modo, AS2 e AS3 possono utilizzare sessioni I-BGP interne per distribuire le informazioni tra i propri router.

### Attributi dei percorsi in BGP

BGP utilizza diversi attributi per determinare il percorso ottimale e implementare politiche di routing flessibili. Tra i più importanti:

- **AS-PATH**: L’elenco degli AS attraversati per raggiungere una destinazione. Percorsi con un AS-PATH più breve sono generalmente preferiti poiché indicano un minor numero di passaggi intermedi.

- **NEXT-HOP**: Specifica l'indirizzo IP del router successivo da contattare per raggiungere la destinazione. Questo attributo è critico per la determinazione del percorso.

- **Local Preference**: Un valore utilizzato all'interno di un AS per indicare preferenze sui percorsi. Percorsi con un valore di Local Preference più alto vengono preferiti.

- **Multi-Exit Discriminator (MED)**: Indica una preferenza relativa per i percorsi tra AS adiacenti, permettendo di scegliere un percorso specifico tra più punti di ingresso/uscita tra gli stessi AS.

### Politiche di Routing

BGP permette di definire politiche avanzate per il controllo dei percorsi di routing, influenzando quali percorsi preferire o scartare in base a vari criteri:

1. **Preferenze basate su AS-PATH**: Si possono preferire percorsi con un numero minore di AS intermedi, riducendo la latenza.

2. **Filtraggio delle rotte**: BGP consente di filtrare specifici prefissi di rete, permettendo agli amministratori di decidere quali annunci accettare o rifiutare.

3. **Utilizzo di Local Preference e MED**: Questi attributi consentono di controllare le preferenze di routing all'interno di un AS e tra AS adiacenti, rispettivamente.

### Conclusione

BGP è un protocollo sofisticato e vitale per la gestione del routing tra Sistemi Autonomi. Grazie a E-BGP e I-BGP, BGP offre sia connettività globale tra AS, sia coerenza interna all'interno di un singolo AS. La flessibilità delle politiche di routing e l’utilizzo di attributi come AS-PATH e NEXT-HOP permettono agli amministratori di rete di ottimizzare i percorsi di rete in modo dinamico, rispondendo rapidamente ai cambiamenti della topologia di rete.