# Risoluzione di uno scenario di rete con un singolo host-router

### Creazione della rete su Marionnet

1. Avviare Marionnet.
   
2. Creare 3 host:
   - `m1`
   - `m2`
   - `router` (quest'ultimo avrà 2 interfacce di rete)
  
3. Creare 2 switch.

4. Collegare i dispositivi utilizzando cavi "dritti" nel seguente modo:

    m1 ---- s1 ---- router ---- s2 ---- m2

### Configurazione della prima rete LAN (192.168.1.0/24)

1. Assegnare un indirizzo IP statico temporaneo all'host `m1`:

    ```bash
    (m1) $ ifconfig eth0 192.168.1.1/24 
    ```

2. Configurare la tabella di routing temporanea per l'host `m1`:

    Aggiungiamo la rete di destinazione, host specifico di destinazione; tutto questo in modo temporaneo:

    ```bash
    (m1) $ route add -net 192.168.2.0/24 gw 192.168.1.254
    (m1) $ route add -host 192.168.2.1 gw 192.168.1.254
    ```

3. Configurare l'interfaccia del router per la prima LAN:

    ```bash
    (router) $ ifconfig eth0 192.168.1.254/24
    ```

### Configurazione della seconda rete LAN (192.168.2.0/24)

1. Assegnare un indirizzo IP statico temporaneo all'host `m2`:

    ```bash
    (m2) $ ifconfig eth0 192.168.2.1/24 
    ```

2. Configurare la tabella di routing temporanea per l'host `m2`:

    Aggiungiamo la rete di destinazione, host specifico di destinazione; tutto questo in modo temporaneo:

    ```bash
    (m2) $ route add -net 192.168.1.0/24 gw 192.168.2.254
    (m2) $ route add -host 192.168.1.1 gw 192.168.2.254
    ```

3. Configurare l'interfaccia del router per la seconda LAN:

    ```bash
    (router) $ ifconfig eth1 192.168.2.254/24
    ```

### Configurazione del router

1. Abilitare il routing sull'host router:

    ```bash
    (router) $ sysctl net.ipv4.ip_forward=1
    ```

Con questa configurazione, m1 e m2 sono in grado di comunicare tra loro tramite il router.

### ------------------------
### Difficoltà riscontrate

1. `Non bisogna impostare il gateway di default`

    Il gateway di default deve essere quello che ci consente di navigare su internet. E' fortemente sconsigliato mettere come gateway di default un router qualsiasi. E' buona prassi compilare le Routing Tables degli Hosts e dei Routers in modo che possiedano tutte le regole di cui hanno bisogno e nessuna di queste deve essere sostituita dalla specifica del gateway di default. Ripeto, è prassi impostare il gateway di default soltanto se abbiamo un router che ci da l'accesso ad Internet; altrimenti si lascia il campo vuoto.

    Quindi **`non`** effettuiamo:
    ```bash
    (m1) $ route add default gw 192.168.1.254
    (m2) $ route add default gw 192.168.2.254
    ```