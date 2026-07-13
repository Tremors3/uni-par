Nel **passo 5** del processo di instradamento, il pacchetto potrebbe dover attraversare più reti prima di raggiungere la destinazione finale. Ogni **router** lungo il percorso svolge due compiti fondamentali:

- Usa la **tabella di routing** per determinare dove instradare il pacchetto.
- Usa il **protocollo ARP (Address Resolution Protocol)** per trovare l'indirizzo MAC del dispositivo successivo nel percorso.

Vediamo questi concetti più nel dettaglio.

## Tabelle di Routing

La **tabella di routing** è un database che ogni router mantiene per sapere come instradare i pacchetti verso le varie reti. Ogni voce nella tabella di routing contiene almeno:

- **Rete di destinazione**: L'indirizzo IP della rete che il router può raggiungere.
- **Subnet Mask**: Serve a identificare la porzione di rete di un indirizzo IP.
- **Gateway di prossimo hop**: L'indirizzo IP del dispositivo (spesso un altro router) a cui inviare il pacchetto per farlo avanzare verso la rete di destinazione.
- **Interfaccia di uscita**: L'interfaccia fisica del router da cui inviare il pacchetto (ad esempio, una porta Ethernet).

#### Esempio di funzionamento:

- Un router riceve un pacchetto e guarda l'indirizzo IP di destinazione (Livello 3).

- Confronta l'indirizzo IP con le reti elencate nella sua tabella di routing.

    - Se trova una corrispondenza esatta, instrada il pacchetto attraverso l'interfaccia e verso il **prossimo hop**.

    - Se non c'è una corrispondenza esatta, usa la **route predefinita** (chiamata anche "default gateway"), che indica il percorso da seguire per tutte le destinazioni non esplicitamente specificate.

## Protocollo ARP (Address Resolution Protocol)

Il protocollo ARP serve per tradurre un **indirizzo IP** (Livello 3) in un **indirizzo MAC** (Livello 2) su una **rete locale** (LAN). Quando un router ha determinato il prossimo hop (il router successivo o il dispositivo finale), deve trovare l'indirizzo MAC di quel dispositivo per poter inviare il pacchetto a livello di rete fisica.

#### Come funziona ARP:

1. **Richiesta ARP (ARP Request)**: Se il router non conosce l'indirizzo MAC associato all'IP del prossimo hop, invia una **richiesta ARP** in broadcast sulla rete locale. La richiesta contiene l'indirizzo IP del dispositivo di destinazione e chiede: "Chi ha questo IP?".

2. **Risposta ARP (ARP Reply)**: Il dispositivo con quell'indirizzo IP risponde con una **risposta ARP**, inviando il proprio indirizzo MAC. Questa risposta è inviata direttamente al router che ha fatto la richiesta.

3. **Memorizzazione nella cache ARP**: Il router memorizza l'indirizzo IP e il corrispondente indirizzo MAC nella sua **cache ARP**. Questo evita di dover rifare una richiesta ARP ogni volta che si invia un pacchetto a quel dispositivo.

#### Esempio pratico:

- Il router A riceve un pacchetto e, dalla tabella di routing, scopre che deve inviarlo al **router B**.
- Il router A conosce l'indirizzo IP del router B (prossimo hop), ma non il suo indirizzo MAC.
- Il router A invia una **richiesta ARP** in broadcast sulla rete locale: "Chi ha l'IP del router B?".
- Il router B risponde con il proprio indirizzo MAC.
- Il router A memorizza questo indirizzo MAC e invia il pacchetto al router B a livello di rete locale.

## Cambiamento degli indirizzi MAC

Ad ogni salto (hop) tra router, l'indirizzo MAC del livello 2 cambia. Il nuovo router ripeterà il processo ARP se necessario per trovare l'indirizzo MAC del prossimo hop. Quindi, mentre l'indirizzo IP di destinazione rimane invariato, l'indirizzo MAC viene aggiornato a ogni passaggio tra router fino a raggiungere la destinazione finale.