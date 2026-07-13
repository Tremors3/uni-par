## `1 Differenza tra cavi straight e cavi crossover`

La differenza tra cavi **straight-through** e cavi **crossover** riguarda il modo in cui i fili all'interno del cavo Ethernet sono collegati ai pin dei connettori alle due estremità del cavo, e quindi il loro utilizzo per collegare diversi dispositivi di rete.

### Cavo straight-through

- **Definizione**: Il cavo straight-through ha lo stesso schema di cablaggio su entrambe le estremità. Ciò significa che i pin del connettore a una estremità sono collegati agli stessi pin del connettore all'altra estremità.

- **Utilizzo**: Questo tipo di cavo viene utilizzato per collegare dispositivi di tipo diverso. Ecco alcuni esempi:
    - PC o host ↔ Switch
    - PC o host ↔ Router
    - Router ↔ Switch

### Cavo crossover

- **Definizione**: Nel cavo crossover, i fili collegati ai pin 1 e 2 (TX) di una estremità sono collegati ai pin 3 e 6 (RX) dell'altra estremità e viceversa. Questo permette la trasmissione e ricezione di dati tra due dispositivi identici.

- **Utilizzo**: Il cavo crossover viene utilizzato per collegare dispositivi dello stesso tipo, come ad esempio:
    - PC ↔ PC
    - Switch ↔ Switch
    - Router ↔ Router

### Riassunto:

- **Cavo straight-through**: collega dispositivi di tipo diverso (`PC ↔ Switch, PC ↔ Router`).
- **Cavo crossover**: collega dispositivi dello stesso tipo (`PC ↔ PC, Switch ↔ Switch`).
- **Auto-MDIX**: tecnologia moderna che rende spesso superflua la distinzione tra i due cavi.

## `2. SWITCH IN LABORATORIO`

Utilizziamo uno **switch virtuale** creato con **VDE** per studiare il comportamento dello switch nell'**associazione delle porte ai MAC address in modo passivo**. È possibile anche modificare il **TTL** delle entry nella tabella di instradamento usando comandi specifici nel VDE terminal. Per abilitare il terminale VDE è necessario selezionare la relativa opzione nel momento che si istanzia uno switch virtuale su Marionet.

**Tra i comandi del terminale VDE più importanti:**

```bash
$ help                  # mostra tutti i comandi disponibili.
$ hash                  # visualizza la tabella di instradamento.
$ hash/showinfo         # mostra informazioni dettagliate sulla tabella.
$ hash/setsize          # imposta la dimensione della tabella.
$ hash/setexpire N      # modifica il tempo di vita (TTL) delle entry nella tabella.
```

L'uso di comandi e sottocomandi avviene tramite slash `/` anziché spazi.

## `3. Configurazione temporanea dell'interfaccia di rete`

Il comando **`ifconfig eth0 192.168.1.1/24`** assegna **temporaneamente** l'indirizzo IP all'interfaccia di rete eth0. Tuttavia, questa configurazione è volatile: *al riavvio del sistema, non sarà mantenuta*. Questo approccio è utile per evitare configurazioni permanenti che potrebbero causare problemi, permettendo di correggere eventuali errori semplicemente riavviando la macchina.

## `4. Configurazione permanente di un indirizzo`

Per rendere la configurazione dell'interfaccia di rete permanente, è possibile modificare il file /etc/network/interfaces. Questo file contiene le istruzioni che vengono applicate automaticamente al riavvio.

1. **Apertura del file di configurazione**:

    ```bash
    $ vim /etc/network/interfaces

2. **Includere altri file**: È possibile includere file aggiuntivi per modularizzare le impostazioni, usando la direttiva source:

    ```bash
    source <file>
    ```

3. **Attivare più interfacce di rete automaticamente**: È possibile elencare le interfacce che si desidera attivare automaticamente al boot, usando la direttiva auto:

    ```bash
    auto eth0 eth1 ...
    ```

4. **Esempio di configurazione statica**: Per configurare un'interfaccia con un indirizzo IP statico, è necessario indicare la direttiva iface e le relative impostazioni.

    Ad esempio:

    ```bash
    auto eth0

    iface eth0 inet static
    address 192.168.1.1
    ```

4. **Esempio di configurazione DHCP con IPv6**: Per configurare un'interfaccia in modo dinamico tramite DHCP (Dynamic Host Configuration Protocol) con IPv6:

    ```bash
    iface eth0 inet6 dhcp
    ```

### Convenzioni di scrittura

È buona pratica **tabulare le righe successive alla direttiva iface** per indicare che si riferiscono a quella specifica interfaccia. Questo aiuta a mantenere il file ordinato e leggibile.

## `5. Attivare o Disattivare un'Interfaccia di Rete`

### Comando ifup eth0

```bash
$ ifup eth0
```

- **Descrizione**: Il comando **ifup** avvia un'interfaccia di rete specificata nel file **/etc/network/interfaces** utilizzando la configurazione indicata.

- **Parametro**: Il nome dell'interfaccia da attivare, es. **eth0**.

- **Errore comune**: Se il comando restituisce l'errore ***"ifup: unknown interface eth1"***, non significa che l'interfaccia non sia installata nel sistema, ma che **non è stata configurata** nel file /etc/network/interfaces.

### Comando ifdown eth0

```bash
$ ifdown eth0
```

- Descrizione: Il comando **ifdown** disattiva l'interfaccia di rete **eth0**, basandosi sulla configurazione presente nel file **/etc/network/interfaces**.

- **Errore comune**: Se il comando restituisce l'errore ***"ifdown: unknown interface eth1"***, non significa che l'interfaccia non sia installata nel sistema, ma che **non è stata configurata** nel file /etc/network/interfaces.

### Nota importante sulla Configurazione Runtime

Se viene richiesta una configurazione a runtime, non si fa riferimento ai file di configurazione permanenti. In questo caso, è necessario eseguire comandi come:

- `ifconfig eth0`
- `ip addr show eth0`

Questi comandi mostrano la configurazione attuale dell'interfaccia di rete direttamente nel runtime del sistema operativo.

## `6. Differenza tra Interfaccia Attiva e Configurata`
### **`IMPORTANTE`**

- **Interfaccia attiva**: L'interfaccia è "up" e può essere utilizzata dal sistema per ascoltare e inviare pacchetti, ma non ha necessariamente un indirizzo IP configurato.

- **Interfaccia configurata**: Ha una configurazione IP assegnata e può partecipare alla comunicazione di rete.

### Comando tcpdump su Interfaccia non Configurata

Quando provi a eseguire `tcpdump -eni eth0` su una macchina con l'interfaccia non configurata, ad esempio m3, il comando si lamenta che l'interfaccia non è attiva. Per attivare l'interfaccia:

```bash
$ ifconfig eth0 up
```

Questo comando attiva l'interfaccia di rete anche se non ha un indirizzo IP configurato. Ora puoi mettere l'interfaccia in ascolto con il comando tcpdump, che **non richiede necessariamente una configurazione IP**:

```bash
$ tcpdump -eni eth0
```

Adesso il comando funziona correttamente.

### Sintesi

In sintesi il comando `tcpdump` richiede che l'interfaccia di rete sia ***Attiva***, e **NON** richiede che sia ***Configurata*** (assegnato indirizzo IP).


## `7. RICHIESTA PING (ICMP) UNICASST ma MANDATA IN BROADCAST DALLO SWITCH`
### **`IMPORTANTE`**

### Controllo della comunicazione tra m1 e m2

Quando pingo m2 da m1, e i due host non hanno mai comunicato prima, il **primo pacchetto** che vedremo sarà una **richiesta ARP in broadcast** inviata da m1 per ottenere il MAC address di m2.

Con il comando` $ ip neigh`, possiamo ispezionare la tabella ARP di m1, che contiene un'entry per m2. Se lo stato della entry è `STALE`, significa che la **regola è ancora Attiva** (Non è ancora scaduta). Questo significa che l'host m1 non avrà bisogno di utilizzare il protocollo ARP, perchè il MAC di m2 già lo possiede.

### Comportamento del pacchetto ICMP Unicast e Broadcast

Osserviamo che l'unico pacchetto ICMP visualizzato da m3 è una richiesta **UNICAST** di **PING** (ICMP echo request) inviata da m1 a m2. La vediamo perché, nonostante fosse destinata a m2 in unicast, lo switch ha deciso di inoltrarla in broadcast. Questo accade perché:

- Il **TTL** della **Tabella di Instradamento** dello Switch è inferiore rispetto al **TTL** della **Tabella ARP di m1**. In altre parole il record della tabella di Instradamento dello switch è già scaduto, mentre quello della ARP Table di m1 ancora no.

**Poiché lo switch non ha un'entry valida, ha inoltrato il pacchetto come se fosse una trasmissione broadcast.**

### Controllo della Tabella di Instradamento dello Switch

Possiamo verificare la configurazione e la tabella di instradamento dello switch usando il seguente comando:

```bash
$ hash/showinfo
```

Questo comando permette di vedere lo stato attuale delle entry nella tabella dello switch, inclusi TTL e informazioni sui MAC address associati alle varie porte.

## `8. Gestione di più terminali su una sola macchina (con tmux)`

### **`IMPORTANTE`**

### **1. Mandare i processi in background**

- **Comando**: Usare & alla fine di un comando per mandare il processo in background.

- **Svantaggio**: L'output del processo può essere difficile da gestire, poiché continuerà a comparire nel terminale principale.

### **2. Utilizzare un terminal multiplexer come tmux**

- **Vantaggio**: Permette di aprire più terminali (split finestra) in una sola sessione, senza dover gestire processi in background. Consente di mantenere i terminali aperti anche se si perde la connessione.

### Modi di interazione con tmux

- **Modalità comando**: Attivata con **`CTRL + b`**, consente di eseguire azioni di gestione della sessione come creare nuovi split, cambiare tab e ridimensionare finestre.

- **Modalità inserimento**: Modalità predefinita per digitare comandi nel terminale. E possibile tornarci premendo `ESC` quando in modalità comando.

### Comandi principali (in modalità comando):

```bash
"          # Split orizzontale (divide la finestra in due parti orizzontali)
*          # Split verticale (divide la finestra in due parti verticali)
c          # Nuova tab (nuovo terminale)
d          # Detach (stacca la sessione ma la mantiene attiva in background)

CTRL + b + [<|>|^|v]   # Ridimensiona gli split con le frecce direzionali (dopo CTRL + b) 
```

- `[<|>|^|v]`: Muoversi tra gli split (in modalità comando).
- `[0|1|2|3|...|9]`: Cambiare tra le tab aperte (in modalità comando).

### Gestione delle sessioni tmux

- **Detach: `CTRL + b + d`**
    
    - Serve a "staccare" la sessione corrente mantenendo i processi in esecuzione. Questo è particolarmente utile per sessioni remote tramite SSH: anche se la connessione si interrompe, i processi non vengono persi. Potrai riattaccare (reconnect) alla sessione quando ti ricollegherai.

- Riattaccare alla sessione:

    ```bash
    $ tmux attach
    ```

    Questo comando permette di ricollegarsi a una sessione `tmux` già aperta e continuare a lavorare senza perdere i progressi.

### Chiusura di una tab o finestra in tmux

- Per chiudere una tab o split, basta chiudere normalmente il terminale con comandi come `exit` o `logout`.

### Utilizzo pratico di tmux nei server

**tmux** è molto utile per le connessioni a server (tramite SSH), in quanto permette di **mantenere sessioni attive anche in caso di disconnessione**. Usare tmux è considerata una best practice per evitare la perdita di lavoro durante le sessioni remote. Con la `funzione detach` di tumux viene creata una istanza di bash in locale e si lavora su quella; In questo modo quando la connessione tra server e client cade, si dispone in locale della shell e del relativo ambiente utilizzati.

## `9. Modalità promiscua della scheda di rete`
### **`IMPORTANTE`**

La **modalità promiscua** di una scheda di rete (NIC) consente alla scheda di ricevere tutto il traffico che passa attraverso la rete, anche i pacchetti non destinati direttamente al suo indirizzo MAC. Normalmente, una scheda di rete filtra i pacchetti, accettando solo quelli destinati al proprio indirizzo MAC, ma in modalità promiscua, ogni pacchetto sulla rete viene passato al sistema operativo per l'elaborazione. Questa modalità è essenziale per strumenti come `tcpdump`, che permette lo sniffing del traffico di rete per monitoraggio e debugging.

Il comando `dmesg` mostra i messaggi del kernel, permettendo di visualizzare i log relativi all'avvio del sistema e alle attività del kernel, incluse quelle legate alla scheda di rete. Utilizzando tcpdump, si può osservare che il **kernel abilita e disabilita automaticamente la modalità promiscua** della scheda di rete. Questo avviene perché tcpdump deve catturare tutti i pacchetti per l'analisi, ma la modalità promiscua viene disabilitata subito dopo la fine della sessione per evitare che la scheda di rete continui a ricevere tutto il traffico.

**In sintesi:**

- La modalità promiscua consente alla scheda NIC di ricevere tutto il traffico, indipendentemente dall'indirizzo MAC.

- Il comando `dmesg` permette di vedere i log del kernel, dove è possibile notare che il kernel abilita/disabilita la modalità promiscua in automatico durante l'uso di tcpdump per fare sniffing di rete.

## `10. CAUSE CHE POSSONO IMPEDIRE PASSAGGIO PACCHETTI ATTRAVERSO UN BRIDGE`
### **`IMPORTANTE`**

Ecco un elenco stringato di cause che possono impedire il passaggio di pacchetti
attraverso un bridge:

1. **Interfacce non attive**: Se le interfacce del bridge non sono "up" (accese), il bridge non può ricevere o inoltrare pacchetti.
    - *Soluzione*: Usa `ifconfig ethX` up per attivare le interfacce.

2. **Bridge virtuale disattivato**: Anche se le interfacce fisiche sono attive, se il bridge virtuale non è "up", non inoltrerà traffico.
    - *Soluzione*: Usa `ifconfig br0 up` per attivare il bridge.

3. **Interfacce non aggiunte al bridge**: Se non hai aggiunto le interfacce al bridge, il traffico non verrà inoltrato.
    - *Soluzione*: Usa `brctl addif br0 ethX` per aggiungere le interfacce al bridge.

4. **Routing non configurato correttamente**: Se il routing del traffico non è stato impostato correttamente, il traffico potrebbe non raggiungere le destinazioni desiderate.
    - *Soluzione*: Verifica la configurazione del bridge e delle interfacce.

5. **Interfacce configurate con indirizzo IP**: Le interfacce incluse nel bridge non dovrebbero avere indirizzi IP individuali, l'IP deve essere assegnato al bridge virtuale.
    - *Soluzione*: Assicurati che le interfacce abbiano `0.0.0.0` come indirizzo IP, e configura l'IP sul bridge.