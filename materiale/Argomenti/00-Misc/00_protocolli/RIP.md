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