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