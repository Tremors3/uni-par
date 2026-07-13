# Note Principali

## Circuit Switching e Packet Switching - Differenze Fondamentali

### Multiplexing come Condivisione di Risorse

Il multiplexing è un concetto fondamentale nella gestione delle risorse di comunicazione, permettendo di ottimizzare l'uso della capacità disponibile. In sostanza, consente a più flussi di dati di condividere le stesse risorse fisiche, migliorando l'efficienza e riducendo i costi. Questo principio si applica in diversi ambiti, dalle telecomunicazioni alla rete Internet.

### Circuit Switching

Il **circuit switching** è un paradigma di comunicazione orientato alla connessione. In questo modello, prima che i dati vengano trasmessi, viene stabilita una connessione dedicata tra il mittente e il destinatario. Questa connessione rimane attiva durante l'intera comunicazione e riserva le risorse necessarie, garantendo una trasmissione costante e di alta qualità. Tuttavia, ci sono alcuni svantaggi: poiché le risorse vengono riservate all'inizio della comunicazione, possono rimanere inutilizzate se il flusso di dati è intermittente. Inoltre, la quantità di risorse occupate è fissa, indipendentemente dal volume di dati realmente trasmessi.

### Packet Switching

D'altra parte, il **packet switching** rappresenta un approccio più flessibile e dinamico. In questo modello, i dati vengono suddivisi in pacchetti, ognuno dei quali può viaggiare attraverso la rete in modo indipendente. Ciò significa che non è necessario stabilire una connessione dedicata prima della trasmissione. I pacchetti provenienti da diverse sorgenti possono "mescolarsi" sullo stesso link, occupando tutta la banda disponibile. Questo tipo di multiplexing è noto come **multiplexing statistico**, poiché le risorse vengono utilizzate in base alle necessità effettive piuttosto che sulla base di una prenotazione anticipata.

### Differenze Fondamentali

| Caratteristica               | Circuit Switching                       | Packet Switching                          |
|------------------------------|----------------------------------------|------------------------------------------|
| **Stabilire una connessione**| Richiede l'apertura di una connessione dedicata prima della trasmissione. | Non richiede una connessione permanente; i pacchetti possono viaggiare indipendentemente. |
| **Riservazione delle risorse**| Riserva risorse fisse per l'intera durata della comunicazione. | Utilizza risorse in modo dinamico, a seconda delle esigenze del momento. |
| **Efficienza**               | Può risultare inefficiente se le risorse rimangono inutilizzate durante periodi di inattività. | Ottimizza l'uso della banda disponibile, consentendo a più utenti di condividere le stesse risorse in modo efficace. |
| **Qualità del servizio**      | Tende a garantire una qualità del servizio costante. | La qualità del servizio può variare a seconda del carico della rete e della congestione. |

In conclusione, mentre il circuit switching è adatto per applicazioni che richiedono una connessione stabile e continua, come le telefonate tradizionali, il packet switching è la scelta ideale per la trasmissione di dati su Internet, dove la flessibilità e l'efficienza nell'uso delle risorse sono fondamentali.

<!-- ###### FINE ###### -->

## Problema della congestione

Il problema della congestione si verifica quando il traffico di rete supera la capacità dei dispositivi (come router e switch) di gestirlo, causando un rallentamento delle prestazioni e perdite di dati. Le cause principali della congestione includono:

1. **Saturazione dei Buffer**: Quando i buffer di un dispositivo si riempiono, i pacchetti in eccesso vengono scartati, portando a ritardi e necessità di ritrasmissioni.

2. **Aumento del Traffico**: Un numero elevato di utenti o un picco nel traffico può sovraccaricare la rete, superando la capacità di elaborazione dei dispositivi.

3. **Protocollo di Controllo del Traffico Inadeguato**: L'assenza di meccanismi efficaci per gestire il flusso di dati può portare a congestione.

Le conseguenze della congestione includono ritardi nella trasmissione dei dati, perdita di pacchetti e una generale degradazione della qualità del servizio. Per affrontare questo problema, si possono implementare tecniche di gestione del traffico, come il controllo della congestione e l’ottimizzazione dei percorsi di rete.

Durante la progettazione di una rete, è fondamentale stimare il carico previsto e selezionare un router in grado di gestire tale carico. Questo approccio permette di risparmiare denaro, scegliendo un router sufficientemente economico per le esigenze della rete.

<!-- ###### FINE ###### -->

## Problema delle Collisioni

Il problema delle collisioni si verifica nelle reti in cui più dispositivi tentano di trasmettere dati contemporaneamente sullo stesso canale di comunicazione. Quando due o più pacchetti vengono inviati simultaneamente, i dati si sovrappongono, causando una **collisione**. Questo porta a:

1. **Perdita di Dati**: I pacchetti coinvolti nella collisione vengono danneggiati e devono essere ritrasmessi.
2. **Ritardi: I dispositivi** devono aspettare un intervallo di tempo casuale prima di ritrasmettere, introducendo latenza nella rete.
3. **Efficacia Ridotta**: L’aumento delle collisioni riduce l'efficienza complessiva della rete, poiché una parte significativa del tempo di trasmissione è spesa nella gestione delle collisioni piuttosto che nella trasmissione di dati utili.

Per mitigare il problema delle collisioni, vengono utilizzati protocolli come **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** in reti Ethernet, che permettono ai dispositivi di "ascoltare" il canale prima di trasmettere per ridurre il rischio di collisioni.

<!-- ###### FINE ###### -->

## Differenza tra problemi di affidabilità e problemi di trasmissione

Congestione e collisioni sono problemi legati all'affidabilità della rete, poiché influenzano l'efficienza con cui i dati vengono gestiti e instradati. Tuttavia, non sono problemi di trasmissione fisica. I problemi di trasmissione riguardano fattori come interferenze elettriche, elettromagnetiche e guasti nei cavi, che impediscono il corretto trasferimento del segnale lungo il mezzo fisico.

<!-- ###### FINE ###### -->

## **Gestione delle Ritrasmissioni: Livello 4 vs. Livello 3**

Nella rete, quando un pacchetto viene perso o danneggiato, è necessario un meccanismo di **ritrasmissione** per garantire che i dati arrivino correttamente. Ci sono due principali approcci per gestire la ritrasmissione, ognuno con vantaggi e svantaggi.

1. **Ritrasmissione Gestita a Livello di Trasporto (TCP - Livello 4)**
    
    A |---------|---------|---------|---------| B

    **Descrizione**: Nel modello TCP/IP, il livello di trasporto (TCP) si occupa di garantire l'affidabilità della connessione, monitorando l'arrivo dei pacchetti e ritrasmettendo quelli persi o corrotti. In questo caso, solo i due **estremi** della connessione (A e B) gestiscono le ritrasmissioni.

    **Vantaggi**:
    - **Maggiore Flessibilità**: Se un pacchetto si perde lungo il percorso, la ritrasmissione può sfruttare rotte alternative, evitando la parte di rete problematica. Questo è particolarmente utile in reti complesse e distribuite.
    
    - **Affidabilità End-to-End**: Gli algoritmi di ritrasmissione TCP possono adattarsi alle condizioni della rete lungo l’intero percorso, garantendo la consegna dei dati.

    **Svantaggi**:
    - **Maggiore Lentezza**: Poiché la ritrasmissione avviene tra gli estremi A e B, i tempi di attesa possono essere più lunghi. Questo è dovuto al fatto che la perdita del pacchetto deve essere rilevata, e la richiesta di ritrasmissione deve attraversare l'intera rete.

2. **Ritrasmissione Gestita a Livello di Rete (Livello 3)**

    A |---------|---------T---------|---------| B

    **Descrizione**: In questo approccio, la ritrasmissione avviene a livello di rete (livello 3). Ogni dispositivo intermedio (come il nodo T) che rileva un errore o una perdita di pacchetto può occuparsi di gestire la ritrasmissione senza dover aspettare che i nodi A o B intervengano.

    **Vantaggi**:
    - **Maggiore Velocità**: La ritrasmissione avviene più rapidamente perché il dispositivo intermedio più vicino al punto di errore (come la Radio Tower T) può rilevare e correggere il problema immediatamente. Questo riduce i tempi di latenza rispetto alla ritrasmissione a livello di trasporto.

    **Svantaggi**:
    - **Costi Aggiuntivi**: I dispositivi intermedi devono essere più sofisticati e costosi, in quanto devono essere in grado di gestire le ritrasmissioni autonomamente.

    - **Maggiore Complessità**: Questo approccio può rendere la rete più complessa da gestire e configurare, poiché più nodi devono essere coinvolti nel processo di ritrasmissione.

**Quando è Necessaria la Ritrasmissione?**

La necessità di gestire la ritrasmissione dipende dall'affidabilità del livello fisico. Se il **livello fisico** è particolarmente inaffidabile (ad esempio, connessioni radio o cavi di bassa qualità), è cruciale gestire l'affidabilità il prima possibile, quindi potrebbe essere preferibile usare la ritrasmissione al livello 3. In ambienti più affidabili, il livello 4 (TCP) può essere sufficiente.

**Conclusione**: La scelta tra ritrasmissione al livello 3 o al livello 4 dipende dal bilanciamento tra velocità e costi. In ambienti meno affidabili, la gestione delle ritrasmissioni a livello 3 può essere più efficiente, mentre nelle reti più stabili, la ritrasmissione end-to-end a livello 4 potrebbe bastare, anche se più lenta.

<!-- ###### FINE ###### -->

## Metadati e Efficienza nella Trasmissione dei Dati

**Impatto degli Header**: Ogni pacchetto di dati contiene diversi header (metadati) che includono informazioni necessarie per la trasmissione, come indirizzi IP, numeri di porta e sequenze. Maggiore è la dimensione delgli headers, minore è lo spazio disponibile per i dati utili.

**Velocità di Trasferimento**: La velocità della connessione Internet è spesso riferita all'intero pacchetto, non solo ai dati utili. Di conseguenza, la velocità effettiva dei dati trasmessi è inferiore a causa della necessità di inviare anche gli header. Questo implica che una parte significativa della larghezza di banda può essere spesa per il trasferimento di metadati piuttosto che di dati reali.

**Stack TCP/IP vs. ISO/OSI**: Lo stack TCP/IP ha un numero inferiore di livelli rispetto allo stack ISO/OSI. Questo significa che incapsula meno header durante il processo di trasmissione di un pacchetto, rendendo l’invio di dati più efficiente. Anche se il modello TCP/IP potrebbe sembrare meno elegante a livello concettuale, in pratica risulta più veloce e snello nella trasmissione dei dati.

L'efficienza nella trasmissione dei dati è influenzata almeno in minima parte dalla dimensione degli header. **Meno header significano più spazio per i dati utili e una maggiore velocità di trasferimento effettiva**. Lo stack TCP/IP, pur essendo meno complesso, risulta più efficiente rispetto allo stack ISO/OSI grazie alla sua struttura semplificata.

<!-- ###### FINE ###### -->

## Velocità Nominale

La velocità nominale è la **velocità massima teorica** alla quale una rete o un dispositivo può trasferire dati (**in assenza di condivisione di risorse**, multiplexing), misurata solitamente in **bit per secondo** (bps). Tuttavia, questa velocità non tiene conto di fattori come la congestione, le interferenze o il sovraccarico del protocollo, quindi la velocità effettiva percepita può essere inferiore.

<br />
<br />

# Note Secondarie

## Switch di livello intermedio

Esistono switch che operano principalmente a livello 2 (H2N) ma comprendono anche alcune funzionalità di livello 3 (IP). Questi switch rappresentano un compromesso tra funzionalità e costi. Gli switch standard tendono a costare meno dei router, ma non sono in grado di leggere il livello 3.

<!-- ###### FINE ###### -->

## Unificazione dei Livelli nel TCP/IP

Nello stack ISO/OSI, i livelli "Data Link" e "Physical" sono concepiti come indipendenti, permettendo di scegliere liberamente una struttura per il livello 2 e di trasmetterla su qualsiasi tipo di mezzo. Tuttavia, in pratica, la struttura dei dati è fortemente influenzata dal mezzo di trasmissione utilizzato.

Nello stack TCP/IP, questi due livelli vengono unificati per semplificare la gestione della trasmissione dei dati, riconoscendo che la scelta della struttura a livello di link è spesso determinata dal tipo di supporto fisico utilizzato.

<!-- ###### FINE ###### -->

## Livello applicativo (TCP/IP)

Nel stack TCP/IP, la gestione della sessione, precedentemente trattata nei livelli di "Sessione" e "Presentazione", è ora integrata nel livello di "Applicazione". E' compito del programmatore occuparsi della gestione della sessione e della presentazione all'interno del livello di applicazione nello stack TCP/IP.

<!-- ###### FINE ###### -->

## Come un Protocollo Diventa uno Standard (ISO/OSI vs TCP/IP)

- **Standard de iure**: Standard definito attraverso leggi ufficiali.
- **Standard de facto**: Un protocollo già in uso che prevale sugli altri e viene comunemente adottato (ad esempio, utilizzato nel 90% dei casi), diventando così uno standard.

**TCP/IP** ha prevalso su **ISO/OSI** ed è attualmente lo stack di protocolli più utilizzato. È poco probabile incontrare applicazioni basate su ISO/OSI. Pertanto, ci concentreremo principalmente sullo stack TCP/IP, facendo riferimento allo schema ISO/OSI per chiarezza, poiché TCP/IP è diventato lo standard di fatto.