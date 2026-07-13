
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

### Funzionamento con Esempio

![BGP-Example](BGP.png)

Questa **propagazione interna** permette ai router di AS1 di avere una visione completa della topologia di rete e delle rotte disponibili verso le destinazioni esterne, garantendo così un percorso ottimale.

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