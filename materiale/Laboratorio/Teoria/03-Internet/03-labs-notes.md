## `1. COME FA UN HOST A RICAVARE L'IP E LA ROUTING TABLE IN AUTOMATICO QUANDO SI CONNETTE AD UNA LAN?`

### DHCP: Dynamic Host Configuration Protocol

Il DHCP è un protocollo che permette agli host di ottenere automaticamente un indirizzo IP e altre informazioni di rete quando si collegano a una LAN. Il processo coinvolge uno scambio di pacchetti tra l'host e un server DHCP, ed è organizzato in quattro fasi principali:

1. **DHCP Discover**:
    Quando un host si collega a una rete senza conoscere le specifiche (indirizzo IP, subnet, ecc.), invia un messaggio broadcast (DHCP Discover) utilizzando l'indirizzo broadcast limitato (255.255.255.255).
    Questo messaggio contiene il MAC address dell'host e serve per trovare un server DHCP nella rete.

2. **DHCP Offer**:
    Uno o più server DHCP rispondono con un messaggio DHCP Offer, offrendo un indirizzo IP e altre informazioni di configurazione come subnet mask, gateway predefinito, e DNS.

3. **DHCP Request**:
    L'host sceglie uno dei server DHCP che ha risposto e invia un messaggio DHCP Request, confermando la richiesta dell'indirizzo IP e delle informazioni offerte.

4. **DHCP Acknowledge**:
    Il server DHCP conferma l'assegnazione con un messaggio DHCP Ack, che include:
    - Indirizzo IP (obbligatorio)
    - Subnet mask (obbligatorio)
    - Gateway predefinito
    - Tempo di lease (validità dell'IP)
    - DNS server
    - Altre informazioni opzionali come time server o rotte statiche.

### Altri aspetti del DHCP:

- **Lease Time**:
    - L'indirizzo IP viene assegnato per un periodo di tempo limitato, chiamato "lease time". L'host deve rinnovare il lease prima della scadenza.
- **Riservazione di IP**:
    - Un server DHCP può riservare un IP specifico per un determinato host, identificato dal MAC address. Questo assicura che lo stesso host riceva sempre lo stesso IP.
- **Scelta del subnet**:
    - Se la rete ha più subnet, il DHCP server può decidere in quale subnet assegnare l'IP all'host.

In sintesi, quando un host si collega a una rete LAN, non conoscendo ancora i dettagli della rete, utilizza il protocollo DHCP per ottenere automaticamente un indirizzo IP e configurare le tabelle di routing, senza bisogno di configurazione manuale.

## `2. INDIRIZZI DI LOOPBACK`

Gli **indirizzi di loopback** appartengono alla **classe A** e fanno parte di un intervallo specifico riservato: 127.0.0.1 - 127.255.255.255. Questi indirizzi sono speciali e non vengono mai instradati sulla rete esterna, ma vengono utilizzati internamente dal sistema operativo per simulare una comunicazione all'interno della stessa macchina (host locale).

### Caratteristiche principali degli indirizzi di loopback:

- **Classe A**: Gli indirizzi che iniziano con **127** appartengono alla classe A, riservata per il loopback. Viene solitamente utilizzato l'indirizzo **127.0.0.1**, ma tecnicamente tutto il range da **127.0.0.1** a **127.255.255.255** è riservato a questa funzione.

- **Scopo del loopback**: L'indirizzo di loopback viene utilizzato per permettere a un sistema di inviare pacchetti a sé stesso. Questo è molto utile per **testare** il funzionamento della rete o dei servizi in esecuzione senza coinvolgere una rete fisica esterna.

### Funzionamento:

- **Indipendenza dalla scheda di rete (NIC)**: L'indirizzo di loopback è completamente indipendente dalla scheda di rete fisica (NIC, Network Interface Card). Anche se la scheda di rete non funziona o è disconnessa, il loopback continuerà a operare. Questo è importante per la comunicazione locale tra servizi, come mostrato nell'esempio.
    
    - **Esempio**: Se un'applicazione A invia dati a un'applicazione B tramite l'indirizzo **127.0.0.1**, la comunicazione tra A e B continuerà a funzionare anche se la rete esterna non è disponibile o la scheda di rete ha problemi.

- **Robustezza**: L'indirizzo **127.0.0.1** (localhost) è sempre attivo per impostazione predefinita su tutti i principali sistemi operativi, come **Windows**, **Linux**, e **macOS**. A meno che non ci sia un errore di sistema o una configurazione manuale errata, l'indirizzo localhost sarà sempre disponibile per le comunicazioni interne.

### Utilizzi tipici:

1. **Test di rete**: È possibile eseguire comandi come `ping 127.0.0.1` per verificare che lo stack di rete del sistema sia funzionante.

2. **Comunicazione tra servizi locali**: Spesso usato per far comunicare tra loro diversi servizi o applicazioni eseguiti sulla stessa macchina senza dipendere dalla rete fisica.

3. **Sviluppo e debugging**: Durante lo sviluppo di applicazioni client-server, i programmatori possono configurare i servizi per comunicare su `localhost` (127.0.0.1), testando l'applicazione localmente prima di implementarla su una rete reale.

In sintesi, gli indirizzi di loopback forniscono un meccanismo sicuro e affidabile per la comunicazione interna a un host, senza il bisogno di una rete fisica e indipendentemente dallo stato della scheda di rete.

## `3. TABELLA DI ROUTING`

La **tabella di routing** è una struttura dati che viene utilizzata dai router e dagli host per determinare il percorso che i pacchetti di dati devono seguire all'interno di una rete per raggiungere la loro destinazione.

### Cos'è la tabella di routing?

La tabella di routing contiene una serie di regole, chiamate rotte, che specificano quale interfaccia di rete (o gateway) deve essere utilizzata per instradare i pacchetti verso un certo indirizzo di destinazione. Ogni riga della tabella rappresenta una rotta specifica e viene analizzata per decidere dove inviare un pacchetto in base all'indirizzo IP di destinazione.

### A chi serve?

La tabella di routing serve a:

- **Router**: I router utilizzano la tabella di routing per instradare i pacchetti tra diverse reti (LAN, WAN, ecc.).

- **Host**: Anche gli host (come i computer) mantengono una tabella di routing per instradare correttamente i pacchetti attraverso la propria rete locale o verso una rete remota.

### A cosa serve?

L'obiettivo principale della tabella di routing è garantire che i pacchetti di dati vengano instradati correttamente attraverso la rete verso la destinazione finale. Aiuta a evitare che i pacchetti si perdano o vengano indirizzati nella direzione sbagliata. La tabella di routing stabilisce:

- **Percorsi statici**: Configurati manualmente dall'amministratore di rete.

- **Percorsi dinamici**: Appresi automaticamente tramite protocolli di routing dinamico come OSPF o RIP.

### Contenuto tipico di una tabella di routing:

1. **Destinazione**: L'indirizzo IP di destinazione.
2. **Gateway**: L'indirizzo IP del router di passaggio per raggiungere la destinazione.
3. **Genmask**: La subnet mask utilizzata per confrontare gli indirizzi di rete.
4. **Interfaccia**: L'interfaccia di rete tramite cui i pacchetti verranno inviati (ad esempio, eth0, eth1).
5. **Flag**: Alcuni indicatori che mostrano lo stato della rotta (ad esempio, U per una rotta attiva).

### Esempio di comando per visualizzare la tabella di routing:

Il comando `route -n` permette di visualizzare la tabella di routing sul proprio sistema. Il flag `-n` indica che la tabella viene visualizzata utilizzando gli indirizzi IP numerici anziché risolvere i nomi host, velocizzando così l'output.

Ecco un esempio di output del comando route `-n:`

```bash
$ route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         192.168.1.254   0.0.0.0         UG    100    0        0 eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     100    0        0 eth0
192.168.2.0     192.168.1.254   255.255.255.0   UG    100    0        0 eth0
```

Spiegazione dell'output:

- **Destination**: `0.0.0.0` indica il default gateway, ovvero la rotta predefinita per pacchetti verso reti non specificate.
- **Gateway**: `192.168.1.254` è l'indirizzo IP del gateway (router) che instrada i pacchetti.
- **Genmask**: `255.255.255.0` è la subnet mask per le reti.
- **Flags**: `U` indica che la rotta è attiva, `G` che passa attraverso un gateway.
- **Iface**: `eth0` è l'interfaccia di rete tramite cui i pacchetti vengono instradati.

### Utilità:

Per configurare e visualizzare la tabella di routing, gli amministratori di rete utilizzano il comando `route` o comandi simili (`ip route`) per assicurarsi che i pacchetti siano instradati correttamente attraverso le reti.

## `4. DUE ERRORI DA SAPER DISTINGUERE TRA LORO`

Riassunto dei due tentativi e differenze tra gli errori

### Primo tentativo: ping su 192.168.1.2 (TIMEOUT ARP)
- **Scenario**: La rete 192.168.1.0/24 è conosciuta e presente nella tabella di routing.
    - **Passaggi**:
        1. Controllo della Tabella di Routing: conferma che la rete di destinazione è raggiungibile.
        2. Controllo della ARP Table: verifica se l'indirizzo MAC di 192.168.1.2 è già conosciuto.
        3. Invio di una ARP Request: richiesta per ottenere l'indirizzo MAC di 192.168.1.2.
    - **Errore**: Non viene ricevuta alcuna risposta ARP perché l'host 192.168.1.2 non è presente sulla rete. Risultato: **Timeout ARP**.

### Secondo tentativo: ping su 192.168.2.1 (HOST UNREACHABLE)
  - **Scenario**: La rete 192.168.2.0/24 non è conosciuta nella tabella di routing.
      - **Passaggi**:
          1. Controllo della Tabella di Routing: non esiste alcuna regola che indichi come raggiungere la rete 192.168.2.0/24.
          2. Non viene inoltrato alcun pacchetto, né viene inviata una ARP Request, perché la rete non è presente nella tabella di routing e non si sa su quale interfaccia inoltrare il traffico.
      - **Errore**: L'host risponde con **Host Unreachable**, poiché non c'è nessuna regola per gestire questo traffico.

### Differenze tra gli errori:

- Nel primo caso, l'errore è relativo all'assenza di una risposta ARP, dovuta al fatto che l'host non è presente sulla rete.

- Nel secondo caso, l'errore è Host Unreachable, poiché la rete di destinazione non è conosciuta nella tabella di routing, quindi non viene nemmeno inviato un pacchetto.

## `5. DIRETTIVE PRINCIPALI`

Oltre a **post-up**, esistono altre 4 direttive principali per la configurazione delle interfacce di rete:

- **pre-up**: eseguita prima dell'attivazione dell'interfaccia.
- **post-up**: eseguita dopo l'attivazione dell'interfaccia.
- **pre-down**: eseguita prima della disattivazione dell'interfaccia.
- **post-down**: eseguita dopo la disattivazione dell'interfaccia.

Se una direttiva fallisce, le successive non vengono eseguite. Per questo motivo, i comandi con dipendenze devono essere inseriti nell'ordine corretto.

## `6. IFCONFIG vs IP`
### `IMPORTANTE`

### Comando ifconfig

Il comando **ifconfig** crea automaticamente un'entry nella tabella di routing per la rete locale (H2N) dell'host e assegna una **netmask** basata sulla classe dell'indirizzo IP, se non viene specificata.

**Esempio 1**: Classe C

```bash
$ ifconfig eth0 192.168.1.1
$ route -n
>> 192.168.1.0    0.0.0.0    255.255.255.0
```

L'indirizzo IP **192.168.1.1** è di classe C, quindi la netmask assegnata è **/24**.

**Esempio 2**: Classe A

```bash
$ ifconfig eth0 10.0.0.1
$ route -n
>> 10.0.0.0     0.0.0.0     255.0.0.0
```

L'indirizzo IP **10.0.0.1** è di classe A, quindi la netmask assegnata è **/8**.

### Comando ip

Con il comando ip, se non viene specificata una netmask, viene assegnata di default una **/32** (un indirizzo isolato). Inoltre, **non** viene creata automaticamente una regola per la rete locale (H2N) nella tabella di routing.

Esempio:

```bash
$ ip addr add 10.0.0.1 dev eth0
$ ip route
>> 10.0.0.1/32 dev eth0
```

In questo caso, l'indirizzo **10.0.0.1** ha una netmask **/32**, indicando che nessun altro indirizzo IP è associabile nella rete locale.

> In sintesi, se non specifichiamo una netmask, **ifconfig** assegna una netmask basata sulla classe dell'indirizzo e crea automaticamente la regola associata nella tabella di routing, mentre **ip** assegna una /32 e non fa nient'altro.

> **Raccomandazione**: quando inseriamo l'indirizzo ip di una rete / host specifichiamo sempre anche la netmask.

## `7. QUANDO USARE IL GATEWAY DI DEFAULT`
### `IMPORTANTE`

L'uso del gateway di default è **sconsigliato** in reti **piccole** e **isolate**, tipiche di contesti industriali senza accesso a Internet. Il gateway di default si imposta quando è presente un router che fornisce accesso a Internet. In reti chiuse, non connesse all'esterno, non è necessario configurare un gateway di default.

## `8. REGOLA DEL LONGEST PREFIX`
### `IMPORTANTE`

> La regola del **Longest-Prefix** si applica durante l'instradamento dei pacchetti e stabilisce che, in caso di conflitto tra più regole di routing, viene scelta quella con il **netid** (network ID) più lungo, ossia la più specifica. Anche se esistono regole che bloccano intere sottoreti, una regola più dettagliata per un singolo indirizzo all'interno di quella sottorete avrà la precedenza.

**Esempio**

Consideriamo una rete con questi due scenari:

- La rete `1.1.1.192/26` è indicata come non raggiungibile. Questo significa che tutti gli indirizzi **tra 1.1.1.192 e 1.1.1.255** (intervallo /26, che copre 64 indirizzi) non possono essere raggiunti.

- Tuttavia, abbiamo un router con l'indirizzo IP `1.1.1.254/32` assegnato alla sua interfaccia eth1.

Ora, sembrerebbe esserci un **conflitto**, poiché l'indirizzo `1.1.1.254` appartiene alla rete `1.1.1.192/26`, che è indicata come non raggiungibile.

Tuttavia, la regola per l'indirizzo 1.1.1.254/32 è **più specifica** rispetto alla regola per la rete 1.1.1.192/26, perché la netmask `/32` è più lunga di `/26`. In base alla **regola del Longest-Prefix**, verrà seguita la regola più specifica, e quindi il router potrà utilizzare 1.1.1.254 senza problemi.

**Confronto tra le due regole:**

- **Regola generale**: `1.1.1.192/26` → non raggiungibile (netmask: 255.255.255.192)
- **Regola specifica**: `1.1.1.254/32` → utilizzata (netmask: 255.255.255.255)

> Poiché la seconda regola riguarda un singolo indirizzo e ha una netmask più precisa, è quella che verrà applicata, permettendo al router di funzionare correttamente nonostante la regola più generale che blocca l'intera sottorete.

# ICMP

## `9. GUARDA PROTOCOLLO ICMP`

Guarda protocollo ICMP sulle slides e nella cartella protocolli.

## `10. COMANDO ARPING - AL POSTO DI PING`

Il comando `arping` funziona in modo simile a `ping`, ma usa il protocollo ARP anziché ICMP. Mentre `ping` (**livello 3**) verifica la raggiungibilità di un host inviando messaggi ICMP Echo Request, `arping` (**livello 2**) invia messaggi ARP per risolvere l'indirizzo MAC dell'host, confermando così la sua esistenza nella rete.

Questo strumento è particolarmente utile in contesti dove un host potrebbe avere disabilitato le risposte ICMP, ma può rispondere a richieste ARP. Tuttavia, anche le risposte ARP possono essere disabilitate, per cui l’efficacia del comando può variare a seconda della configurazione di rete.

### Comanmdo `tcpdump` per il filtraggio ICMP

```bash
$ sudo tcpdump -qni <interface> icmp
```

- `-q`: Minimizza le informazioni mostrate, limitandosi a dettagli essenziali.
- `-n`: Disabilita la risoluzione dei nomi per IP e porte, visualizzando i dati in modo più rapido e conciso.
- `-i <interface>`: Specifica l’interfaccia di rete su cui ascoltare.
- `icmp`: Filtra solo i pacchetti ICMP.

Questo comando è utile per monitorare solo il traffico ICMP, riducendo le informazioni in output a quelle strettamente necessarie per l'analisi di eventuali risposte Echo o altre tipologie di pacchetti ICMP tra host.

## `11. CONFIGURARE L'ACCETTAZIONE DEGLI ICMP DIRECT`

In sistemi Debian (come quelli utilizzati in Marionnet), le impostazioni di default non accettano ICMP Redirect per motivi di sicurezza, anche se alcuni tipi di secure_redirect possono essere abilitati, limitando parzialmente la possibilità di attacchi di rete.

Disabilitare i Secure Redirects: Per evitare l’accettazione degli ICMP Redirect, si può modificare il file di configurazione del kernel:

- Aprire il file con `$ vim /etc/sysctl.conf`.
- Disabilitare temporaneamente i secure_redirect usando:

    ```bash
    $ sysctl net.ipv4.conf.all.secure_redirects=0
    ```

Questa operazione disabilita la gestione dei redirect "sicuri", rendendo il sistema meno vulnerabile a eventuali attacchi di reindirizzamento malevolo. I redirect "non sicuri" sono già disabilitati di default; quindi disabilitando anche quelli "sicuri" li avremo disabilitati tutti.

# VLAN 802.11Q

## Scompartimentazione

Le VLAN (Virtual Local Area Network) sono protocolli e strumenti che migliorano la sicurezza delle reti, pur non essendo indispensabili per il loro funzionamento. Una rete può operare correttamente anche senza VLAN, ma queste ultime sono utilizzate per **separare i domini di broadcast Ethernet**. Limitando l'estensione dei broadcast, le VLAN *riducono il traffico di rete* e *migliorano la sicurezza*, poiché isolano i dispositivi in segmenti distinti, evitando che le informazioni siano facilmente accessibili a tutta la rete.

In altre parole, è possibile verificare il corretto funzionamento di una VLAN osservando se *la comunicazione con un dispositivo isolato diventa impossibile*, indicando così che i domini di broadcast sono stati separati correttamente.

*"So che funziona se non riesco più a comunicare con qualcuno."*

## Qualche Dritta

- Una configurazione ibrida è spesso preferibile rispetto a una configurazione esclusivamente trunk, perché riduce in parte il rischio di sovraccarico o congestione del traffico (hovering).

- Tuttavia, i collegamenti ibridi tendono a essere più soggetti a errori ("error-prone") e non tutti i dispositivi supportano le VLAN. In questi casi, è necessario utilizzare link di accesso.

- Per dispositivi (host) che si trovano sulla stessa rete, non si utilizzano mai collegamenti VLAN trunk.