I problemi di congestione e collisioni nelle reti sono conseguenze della scelta di utilizzare il **packet switching** come metodo di trasferimento dei dati. In questo modello, i dati vengono suddivisi in piccoli pacchetti indipendenti, che possono sovraccaricare i buffer dei dispositivi o entrare in conflitto durante la trasmissione, portando rispettivamente a congestione e collisioni.

## Problema della congestione

Il problema della congestione si verifica quando il traffico di rete supera la capacità dei dispositivi (come router e switch) di gestirlo, causando un rallentamento delle prestazioni e perdite di dati. Le cause principali della congestione includono:

1. **Saturazione dei Buffer**: Quando i buffer di un dispositivo si riempiono, i pacchetti in eccesso vengono scartati, portando a ritardi e necessità di ritrasmissioni.

2. **Aumento del Traffico**: Un numero elevato di utenti o un picco nel traffico può sovraccaricare la rete, superando la capacità di elaborazione dei dispositivi.

3. **Protocollo di Controllo del Traffico Inadeguato**: L'assenza di meccanismi efficaci per gestire il flusso di dati può portare a congestione.

Le conseguenze della congestione includono ritardi nella trasmissione dei dati, perdita di pacchetti e una generale degradazione della qualità del servizio. Per affrontare questo problema, si possono implementare tecniche di gestione del traffico, come il controllo della congestione e l’ottimizzazione dei percorsi di rete.

Durante la progettazione di una rete, è fondamentale stimare il carico previsto e selezionare un router in grado di gestire tale carico. Questo approccio permette di risparmiare denaro, scegliendo un router sufficientemente economico per le esigenze della rete.

## Problema delle Collisioni

Il problema delle collisioni si verifica nelle reti in cui più dispositivi tentano di trasmettere dati contemporaneamente sullo stesso canale di comunicazione. Quando due o più pacchetti vengono inviati simultaneamente, i dati si sovrappongono, causando una **collisione**. Questo porta a:

1. **Perdita di Dati**: I pacchetti coinvolti nella collisione vengono danneggiati e devono essere ritrasmessi.
2. **Ritardi: I dispositivi** devono aspettare un intervallo di tempo casuale prima di ritrasmettere, introducendo latenza nella rete.
3. **Efficacia Ridotta**: L’aumento delle collisioni riduce l'efficienza complessiva della rete, poiché una parte significativa del tempo di trasmissione è spesa nella gestione delle collisioni piuttosto che nella trasmissione di dati utili.

Per mitigare il problema delle collisioni, vengono utilizzati protocolli come **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** in reti Ethernet, che permettono ai dispositivi di "ascoltare" il canale prima di trasmettere per ridurre il rischio di collisioni.

## Differenza tra problemi di affidabilità e problemi di trasmissione

Congestione e collisioni sono problemi legati all'affidabilità della rete, poiché influenzano l'efficienza con cui i dati vengono gestiti e instradati. Tuttavia, non sono problemi di trasmissione fisica. I problemi di trasmissione riguardano fattori come interferenze elettriche, elettromagnetiche e guasti nei cavi, che impediscono il corretto trasferimento del segnale lungo il mezzo fisico.