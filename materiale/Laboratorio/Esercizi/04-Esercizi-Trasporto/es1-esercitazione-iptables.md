# Esercitazione semplice iptables

## Progettazione

- Progettazione Fisica

    ```
    LAN1: 192.168.1.0/24
    LAN2: 192.168.1.0/24
    
          +---+                       +---+ 
      H1  |___|                       |___|  H2
         /_____\                     /_____\
            | eth0: 192.168.1.1/24      | eth0: 192.168.1.1/24
            |                           |
            |                           |
        +-------+                   +-------+
    S1  |  ===  | LAN1         LAN2 |  ===  | S2
        +-------+                   +-------+
            |                           |
            |                           |
            | eth0: 192.168.1.254/24    | eth0: 192.168.1.254/24
        +-------+                   +-------+
    R1  |...  ° |                   |...  ° | R2
        +-------+                   +-------+
            | eth1: 2.2.2.2/24          | eth1: 2.2.2.2/24
            |            S3             |
            |         +-------+         |
            +---------|  ===  |---------+
                      +-------+
                          |
                          |
                          | eth0: 3.3.3.3/24
                        +---+ 
                        |___|  Ext
                       /_____\
    ```

- Progettazione Logica

    ```
    CONFIGURAZIONE NAT

        POSTROUTING
            SNAT (LAN1): 192.168.1.0/24 THROUGH R1 ETH1 (1.1.1.1)
            SNAT (LAN2): 192.168.1.0/24 THROUGH R2 ETH1 (2.2.2.2)

        PREROUTING
            DNAT       : ROUTER 2.2.2.2           TO 192.168.1.1
            DNAT & PAT : ROUTER 1.1.1.2 PORT 2222 TO 192.168.1.1 PORT 5000
    ```

## Configurazione dei dispositivi prima di applicare regole di NAT

### Configurazione Host `h1`

```bash
(h1) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.1.1/24
  gateway 192.168.1.254
"""
(h1) $ ifup eth0
```

### Configurazione Host `h2`

```bash
(h1) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.1.1/24
  gateway 192.168.1.254
"""
(h1) $ ifup eth0
```

### Configurazione Host `ext`

```bash
(ext) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 3.3.3.3/32
  post-up route add -host 1.1.1.1 dev eth0
  post-up route add -host 2.2.2.2 dev eth0
"""
(ext) $ ifup eth0
```

### Configurazione Router `r1`

```bash
(r1) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(r1) $ sysctl -p
```

```bash
(r1) $ vim /etc/network/interfaces
"""
auto eth0 eth1

iface eth0 inet static
  address 192.168.1.254/24

iface eth1 inet static
  address 1.1.1.1/32
  post-up route add -host 2.2.2.2 dev eth1
  post-up route add -host 3.3.3.3 dev eth1
"""
(r1) $ ifup -a
```

### Configurazione Router `r2`

```bash
(r2) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(r2) $ sysctl -p
```

```bash
(r2) $ vim /etc/network/interfaces
"""
auto eth0 eth1

iface eth0 inet static
  address 192.168.1.254/24

iface eth1 inet static
  address 2.2.2.2/32
  post-up route add -host 1.1.1.1 dev eth1
  post-up route add -host 3.3.3.3 dev eth1
"""
(r2) $ ifup -a
```

# Configurazione dei routers applicando le regole di NAT





## `Esercizio 1a (SNAT)`

> Configurare la rete iniziale per permettere la comunicazione fra i nodi, considerando che S3 simula la rete Internet e i gateway R1 ed R2 devono applicare Source Natting sul traffico in uscita dalle rispettive reti.

- **CONFIGURAZIONE**

    ### Configurazione Regole di SNAT per Router `r1`

    ```bash
    (r1) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.1.0/24 -j SNAT --to-source 1.1.1.1
    ```

    In alternativa alla precedente regola, possiamo utilizzare la seguente: specifichiamo `MASQUERADE` per abilitare il recupero dinamico dell'indirizzo dell'interfaccia `eth1` del router `r1`:

    ```bash
    (r1) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.1.0/24 -j MASQUERADE
    ```

    ### Configurazione Regole di SNAT per Router `r2`

    ```bash
    (r2) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.1.0/24 -j SNAT --to-source 2.2.2.2
    ```

    In alternativa alla precedente regola, possiamo utilizzare la seguente: specifichiamo `MASQUERADE` per abilitare il recupero dinamico dell'indirizzo dell'interfaccia `eth1` del router `r2`:

    ```bash
    (r2) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.1.0/24 -j MASQUERADE
    ```

- **TESTING**

    ### Testing delle configurazioni di SNAT

    Controllare che le regole siano state inserite correttamente:

    ```bash
    (r1/r2) $ iptables -t nat -nvL --line-number
    ```

    Testiamo la comunicazione con il comando **nc** specificando di utilizzare TCP.

    ```
    h2 (nc client) ----> r2 (gateway, DNAT) ----> ext (nc server)
    ```

    Startiamo il processo server con il comando **nc** sull'host `ext`, sulla porta **8080**, con protocollo **TCP**:

    ```bash
    (ext) $ nc -tlp 8080
    ```

    Da prima uno e poi l'altro tra gli host `h1` e `h2` instauriamo la connessione con il comando **nc** verso il processo server **nc** su **ext** usando **TCP**:

    ```bash
    (h1/h2) $ nc -tn 3.3.3.3 8080
    ```





## `Esercizio 1b (DNAT)`

> Configurare R2 per permettere di utilizzare un servizio TCP in ascolto sulla porta 8080 di H2 utilizzando l’indirizzo IP 2.2.2.2 di R2.

- **CONFIGURAZIONE**

    ### Configurazione Regole di DNAT per Router `r2`

    ```bash
    (r2) $ iptables -t nat -A PREROUTING -i eth1 -d 2.2.2.2 -p tcp -j DNAT --to-destination 192.168.1.1
    ```

- **TESTING**

    ### Testing della configurazione di DNAT

    Controllare che le regole siano state inserite correttamente:

    ```bash
    (r2) $ iptables -t nat -nvL --line-number
    ```

    Testiamo la comunicazione con il comando **nc** specificando di utilizzare TCP.

    ```
    ext (nc client) ----> r2 (gateway, DNAT) ----> h2 (nc server)
    ```

    Startiamo il processo server con il comando **nc** sull'host `h2`, sulla porta **8080**, con protocollo **TCP**:

    ```bash
    (h2) $ nc -tlp 8080
    ```

    Dall'host `ext` instauriamo la connessione con il comando **nc** verso l'indirizzo ip del router `r2`, porta **8080** e protocollo **TCP**:

    ```bash
    (ext) $ nc -tn 2.2.2.2 8080 
    ```





## `Esercizio 1c (DNAT & PAT)`

> Configurare R1 per permettere di utilizzare un servizio TCP in ascolto sulla porta 5000 di H1 utilizzando un indirizzo aggiuntivo 1.1.1.2 disponibile su R1 e sulla porta pubblica 2222.

- **CONFIGURAZIONE**

    ### Riconfigurazione Host `ext`

    ```bash
    (ext) $ ifdown eth0
    (ext) $ vim /etc/network/interfaces
    """
    auto eth0
    iface eth0 inet static
      address 3.3.3.3/32
      post-up route add -host 1.1.1.1 dev eth0
      post-up route add -host 2.2.2.2 dev eth0
      post-up route add -host 1.1.1.2 gw 1.1.1.1  # <-- Nuova Regola Aggiunta
    """
    (ext) $ ifup eth0
    ```

    ### Configurazione Regole di DNAT per Router `r1`

    ```bash
    (r1) $ iptables -t nat -A PREROUTING -i eth1 -d 1.1.1.2 -p tcp --dport 2222 -j DNAT --to-destination 192.168.1.1:22
    ```

- **TESTING**

    ### Testing della configurazione di DNAT

    Controllare che le regole siano state inserite correttamente:

    ```bash
    (r1) $ iptables -t nat -nvL --line-number
    ```

    Testiamo la comunicazione con il comando **nc** specificando di utilizzare TCP.

    ```
    ext (nc client) ----> r2 (gateway, DNAT) ----> h2 (nc server)
    ```

    Startiamo il processo server con il comando **nc** sull'host `h1`, sulla porta **5000**, con protocollo **TCP** (era 22 ma è occupata da ssh):

    ```bash
    (h1) $ nc -tlp 5000
    ```

    Dall'host `ext` instauriamo la connessione con il comando **nc** verso l'indirizzo ip 1.1.1.2, porta **2222** e protocollo **TCP**:

    ```bash
    (ext) $ nc -tn 1.1.1.2 2222 
    ```

## `Salvataggio persistente delle configurazioni`

Dumpiamo le configurazioni correnti all'interno del file opportuno.

```bash
(r1/r2) $ iptables-save > /etc/iptables/rules.v4
```

Controlliamo che il servizio che si occupa di fare il restore delle configurazioni salvate nel file sia attivo.

```bash
(r1/r2) $ systemctl status netfilter-persistent
```

Il servizio `netfilter-persistent` (package: **iptables-persistent**) viene configurato per caricare le regole salvate nei file */etc/iptables/rules.v4* (per iptables) e */etc/iptables/rules.v6* (per ip6tables) all'avvio.









```wow
.::    .   .:::  ...    .::    .   .:::
';;,  ;;  ;;;'.;;;;;;;. ';;,  ;;  ;;;' 
 '[[, [[, [[',[[     \[[,'[[, [[, [['  
   Y$c$$$c$P $$$,     $$$  Y$c$$$c$P   
    "88"888  "888,_ _,88P   "88"888    
     "M "M"    "YMMMMMP"     "M "M"    
```