# Risoluzione di uno scenario "complesso" - Routing Gerarchico

### Elencazione delle sottoreti

1. Studio delle sotto-reti in gioco: 
    
    ```
    Sottorente LAN1:
    netmask: 255.255.255.248
    network: 155.185.63.248/29
    brdcast: 155.185.63.255
    h-range: 155.185.63.249 <> 155.185.63.254
    h-total: 2 ** 3 - 2 = 6

    Sottorete LAN2:
    netmask: 255.255.224.0
    network: 155.185.0.0/19
    brdcast: 155.185.31.255
    h-range: 155.185.0.1 <> 155.185.31.254
    h-total: 2 ** 13 - 2 = 8190
    
    Sottorete LAN3:
    netmask: 255.255.192.0
    network: 155.185.64.0/18
    brdcast: 155.185.127.255
    h-range: 155.185.64.1 <> 155.185.127.254
    h-total: 2 ** 14 - 2 = 16382

    Sottoreti non utilizzate (terzo byte):
    network: 155.185.128.0/17   : intervallo successivo alla LAN3
    network: 155.185.32.0/20    : intervallo tra LAN2 e LAN3
    network: 155.185.48.0/21    : 8 gruppi
    network: 155.185.56.0/22    : 4 gruppi
    network: 155.185.60.0/23    : 2 gruppi
    network: 155.185.62.0/24    : 1 gruppi

    Sottoreti non utilizzate (quarto byte):
    network: 155.185.63.0/25    : 256 hosts (256)
    network: 155.185.63.128/26  : 126 hosts (128)
    network: 155.185.63.192/27  :  30 hosts  (32)
    network: 155.185.63.224/28  :  14 hosts  (16)
    network: 155.185.63.240/29  :   6 hosts   (8)

    Altri collegamenti:
    rext  <-->  runimore
    r1    <-->  runimore
    r2    <-->  runimore
    r1    <-->  r2
    ```

    Per identificare le sottoreti non utilizzate, ho visualizzato gli intervalli degli indirizzi IP sotto forma di **albero binario**. Questo metodo mi ha permesso di suddividere chiaramente gli spazi di indirizzi e **individuare le sottoreti libere**.

### Creazione della rete su Marionnet

1. **Avviare Marionnet**
   
   Apri Marionnet e crea un nuovo progetto per iniziare la configurazione della rete.

2. **Creare i dispositivi della rete**

    Aggiungi i seguenti dispositivi alla tua topologia:

    - **Hosts (4 in totale)**:
        - `h1` - Host 1
        - `h2` - Host 2
        - `h3` - Host 3
        - `rext` - Host esterno per simulare una macchina collegata da Internet ("finto" Internet)
    - **Routers (3 in totale)**:
        - `runimore` - Router principale connesso a "Internet", che avrà 2 interfacce di rete.
        - `r1` - Router intermedio con 3 interfacce di rete.
        - `r2` - Router intermedio con 3 interfacce di rete.
    - **Switches (3 in totale)**

3. **Collegare i dispositivi**
    Utilizza cavi adeguati per collegare i dispositivi tra di loro, basandoti sul seguente schema:

    ```
                              +---+
                              |___|   rext
                             /_____\
                                | eth0
                                |
                          ⠀⠀⠀⣀⡀⠀⢀⠀⠀⠀
                          ⠀⣀⠚⠀⠁⠈⠀⠹⣄⠀
                          ⠸⣀⡀⠀⠀⠀⠀⢀⡸⠃  INTERNET
                          ⠀⠀⠳⠴⠒⠶⠞⠁⠀⠀
                                |
                                | eth2
                            +-------+
                            |...  ° | runimore
                            +-------+
                        eth0  /   \ eth1
                            /       \
                          /           \
                        /               \ 
                eth0  /                   \  eth0
                +-------+  eth1         +-------+
            r1  |...  ° | ------------- |...  ° | r2
                +-------+          eth1 +-------+
                    | eth2                  | eth2
                    |                       |
                +-------+               +-------+
                |  ===  | s1         s3 |  ===  |   <LAN3>
                +-------+               +-------+
                  /   \                     |
                /       \   <LAN1>          | eth0
              /           \               +---+
            /               \             |___|  h3
    eth0  /                   \ eth0     /_____\
       +---+                +-------+
       |___|  h1        r3  |...  ° |
      /_____\               +-------+
                                | eth1
                                |
       +---+ eth0           +-------+
    h2 |___| -------------- |  ===  | s2   <LAN2>
      /_____\               +-------+
    ```

# Procedura di configurazione

### Configurazione della Connessione LAN: **rext ↔ runimore**

1. Configurazione dell'host `rext`:

    ```bash
    (rext) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 1.1.1.1
      netmask 255.255.2555.255
      ## To Router runimore
      post-up route add -host 155.185.255.252 dev eth0
      ## To Unimore
      post-up route add -host 155.185.0.0/16 gw 155.185.255.252
    
    """
    ```
    
    **Attiviamo la configurazione**

    ```bash
    (rext) $ ifup eth0
    ```

2. Configurazione del router `runimore`:

    ```bash
    (runimore) $ vim /etc/network/interfaces
    """...

    auto eth2
    
    iface eth2 inet static
        address 155.185.255.252
        netmask 255.255.255.255
        ## Rejected example
        post-up route add -net 155.185.128.0/17 reject
        ## To Remote Host
        post-up route add -host 1.1.1.1 dev eth2
        
    """
    ```

    Configurazione aggiuntiva del router `runimore` con il reject della rete `155.185.128.0/27`.

    **Attiviamo la configurazione**

    ```bash
    (runimore) $ ifup eth2
    ```

### Configurazione della Connessione LAN: **runimore ↔ r1**

1. Configurazione del router `runimore`:

    ```bash
    (runimore) $ vim /etc/network/interfaces
    """...

    auto eth0

    iface eth0 inet static
        address 155.185.255.254
        netmask 255.255.255.255
        ## To Router r1
        post-up route add -host 155.185.255.249 dev eth0
        ## LAN2 and LAN1
        #post-up route add -net 155.185.0.0/19 gw 155.185.255.249
        #post-up route add -net 155.185.63.248/29 gw 155.185.255.249
        ## Aggregated
        post-up route add -net 155.185.0.0/18 gw 155.185.255.249

    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (runimore) $ ifup eth0
    ```

2. Configurazione del router `r1`:

    ```bash
    (r1) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
        address 155.185.255.249
        netmask 255.255.255.255
        gateway 155.185.255.254
        ## To Router runimore
        post-up route add -host 155.185.255.254 dev eth0

    """
    ```

    Si noti che ho configurato il gateway predefinito, permettendo quindi la connessione a Internet.

    **Attiviamo la configurazione**

    ```bash
    (r1) $ ifup eth0
    ```

### Configurazione della Connessione LAN: **runimore ↔ r2**

1. Configurazione del router `runimore`:

    ```bash
    (runimore) $ vim /etc/network/interfaces
    """...

    auto eth1

    iface eth1 inet static
        address 155.185.255.253
        netmask 255.255.255.255
        ## To Router r2
        post-up route add -host 155.185.255.251 dev eth1
        ## LAN3
        #post-up route add -net 155.185.64.0/18 gw 155.185.255.251

    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (runimore) $ ifup eth1
    ```

2. Configurazione del router `r2`:

    ```bash
    (r2) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
        address 155.185.255.251
        netmask 255.255.255.255
        gateway 155.185.255.253
        ## To Router runimore
        post-up route add -host 155.185.255.253 dev eth0

    """
    ```

    Si noti che ho configurato il gateway predefinito, permettendo quindi la connessione a Internet.

    **Attiviamo la configurazione**

    ```bash
    (r2) $ ifup eth0
    ```

### Configurazione della Connessione LAN: **r1 ↔ r2**

1. Configurazione del router `r1`:

    ```bash
    (r1) $ vim /etc/network/interfaces
    """...

    auto eth1
    
    iface eth1 inet static
        address 155.185.255.248
        netmask 255.255.255.255
        ## To Router r2
        post-up route add -host 155.185.255.250 dev eth1
        ## LAN3
        post-up route add -net 155.185.64.0/18 gw 155.185.255.250

    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (r1) $ ifup eth1
    ```

2. Configurazione del router `r2`:

    ```bash
    (r2) $ vim /etc/network/interfaces
    """...

    auto eth1
    
    iface eth1 inet static
        address 155.185.255.250
        netmask 255.255.255.255
        ## To Router r1
        post-up route add -host 155.185.255.248 dev eth1
        ## LAN2 and LAN1
        #post-up route add -net 155.185.0.0/19 gw 155.185.255.248
        #post-up route add -net 155.185.63.248/29 gw 155.185.255.248
        ## Aggregated
        post-up route add -net 155.185.0.0/18 gw 155.185.255.248

    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (r2) $ ifup eth1
    ```

### Configurazione della Rete **LAN3**:

1. Configurazione del router `r2`:

    ```bash
    (r2) $ vim /etc/network/interfaces
    """...

    auto eth2
    
    iface eth2 inet static
        address 155.185.127.254
        netmask 255.255.192.0

    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (r2) $ ifup eth2
    ```

2. Configurazione dell'host `h3`:

    ```bash
    (h3) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
        address 155.185.127.245
        netmask 255.255.192.0
        gateway 155.185.127.254
        ## LAN2 and LAN1
        #post-up route add -net 155.185.0.0/19 gw 155.185.127.254
        #post-up route add -net 155.185.63.248/29 gw 155.185.127.254
        ## Aggregated
        post-up route add -net 155.185.0.0/18 gw 155.185.127.254

    """
    ```

    Ho specificato il gateway di default per consentire all'host di comunicare su internet.

    **Attiviamo la configurazione**

    ```bash
    (h3) $ ifup eth0
    ```

### Configurazione della Rete **LAN1**:

1. Configurazione del router `r1`:

    ```bash
    (r1) $ vim /etc/network/interfaces
    """...

    auto eth2
    
    iface eth2 inet static
        address 155.185.63.254
        netmask 255.255.255.248
        ## LAN2
        post-up route add -net 155.185.0.0/19 gw 155.185.63.253

    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (r1) $ ifup eth2
    ```

2. Configurazione del router `r3`:

    ```bash
    (r3) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
        address 155.185.63.253
        netmask 255.255.255.248
        gateway 155.185.63.254
        ## LAN3
        post-up route add -net 155.185.64.0/18 gw 155.185.63.254
        
    """
    ```

    Si noti che ho configurato il gateway predefinito, permettendo quindi la connessione a Internet.

    **Attiviamo la configurazione**

    ```bash
    (r3) $ ifup eth0
    ```

3. Configurazione dell'host `h1`:

    ```bash
    (h1) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
        address 155.185.63.252
        netmask 255.255.255.248
        gateway 155.185.63.254
        ## To LAN3
        post-up route add -net 155.185.64.0/18 gw 155.185.63.254
        ## To LAN2
        post-up route add -net 155.185.0.0/19 gw 155.185.63.253

    """
    ```

    Ho specificato il gateway di default per consentire all'host di comunicare su internet.

    **Attiviamo la configurazione**

    ```bash
    (h1) $ ifup eth0
    ```

### Configurazione della Rete **LAN2**:

1. Configurazione del router `r3`:

    ```bash
    (r3) $ vim /etc/network/interfaces
    """...

    auto eth1
    
    iface eth1 inet static
        address 155.185.31.254
        netmask 255.255.224.0
    
    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (r3) $ ifup eth1
    ```

2. Configurazione dell'host `h2`:

    ```bash
    (h2) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
        address 155.185.6.1
        netmask 255.255.224.0
        gateway 155.185.31.254
        ## LAN1 and LAN3
        #post-up route add -net 155.185.63.248/29 gw 155.185.31.254
        #post-up route add -net 155.185.64.0/18 gw 155.185.31.254
        ## Aggregated
        post-up route add -net 155.185.0.0/17 gw 155.185.31.254

    """
    ```

    Ho specificato il gateway di default per consentire all'host di comunicare su internet.

    **Attiviamo la configurazione**

    ```bash
    (h2) $ ifup eth0
    ```

### Attivazione dei Routers

1. Abilitare il routing sugli host router (`router1` e `router2`):

    ```bash
    (runimore/r1/r2/r3) $ sysctl -w net.ipv4.ip_forward=1
    ```

2. Rendere permanente la configurazione "scommentando" la seguente riga:

    ```bash
    (runimore/r1/r2/r3) $ vim /etc/sysctl.conf
    """
    net.ipv4.ip_forward=1
    """
    ```

# Configurazioni Globali

### rext

```bash
"""...

auto eth0

iface eth0 inet static
    address 1.1.1.1
    netmask 255.255.2555.255
    ## To Router runimore
    post-up route add -host 155.185.255.252 dev eth0
    ## To Unimore
    post-up route add -host 155.185.0.0/16 gw 155.185.255.252

"""
```

### runimore

```bash
"""...

auto eth0 eth1 eth2

iface eth0 inet static
    address 155.185.255.254
    netmask 255.255.255.255
    ## To Router r1
    post-up route add -host 155.185.255.249 dev eth0
    ## LAN2 and LAN1
    #post-up route add -net 155.185.0.0/19 gw 155.185.255.249
    #post-up route add -net 155.185.63.248/29 gw 155.185.255.249
    ## Aggregated
    post-up route add -net 155.185.0.0/18 gw 155.185.255.249

iface eth1 inet static
    address 155.185.255.253
    netmask 255.255.255.255
    ## To Router r2
    post-up route add -host 155.185.255.251 dev eth1
    ## LAN3
    #post-up route add -net 155.185.64.0/18 gw 155.185.255.251

iface eth2 inet static
    address 155.185.255.252
    netmask 255.255.255.255
    ## Rejected example
    route add -net 155.185.128.0/17 reject
    ## To Remote Host
    post-up route add -host 1.1.1.1 dev eth2

"""
```

### r1

```bash
"""...

auto eth0 eth1 eth2

iface eth0 inet static
    address 155.185.255.249
    netmask 255.255.255.255
    gateway 155.185.255.254
    ## To Router runimore
    post-up route add -host 155.185.255.254 dev eth0

iface eth1 inet static
    address 155.185.255.248
    netmask 255.255.255.255
    ## To Router r2
    post-up route add -host 155.185.255.250 dev eth1
    ## LAN3
    post-up route add -net 155.185.64.0/18 gw 155.185.255.250

iface eth2 inet static
    address 155.185.63.254
    netmask 255.255.255.248
    ## LAN2
    post-up route add -net 155.185.0.0/19 gw 155.185.63.253

"""
```

### r2

```bash
"""...

auto eth0 eth1 eth2

iface eth0 inet static
    address 155.185.255.251
    netmask 255.255.255.255
    gateway 155.185.255.253
    ## To Router runimore
    post-up route add -host 155.185.255.253 dev eth0

iface eth1 inet static
    address 155.185.255.250
    netmask 255.255.255.255
    ## To Router r1
    post-up route add -host 155.185.255.248 dev eth1
    ## LAN2 and LAN1
    #post-up route add -net 155.185.0.0/19 gw 155.185.255.248
    #post-up route add -net 155.185.63.248/29 gw 155.185.255.248
    ## Aggregated
    post-up route add -net 155.185.0.0/18 gw 155.185.255.248

iface eth2 inet static
    address 155.185.127.254
    netmask 255.255.192.0

"""
```

### r3

```bash
"""...

auto eth0 eth1

iface eth0 inet static
    address 155.185.63.253
    netmask 255.255.255.248
    gateway 155.185.63.254
    ## LAN3
    post-up route add -net 155.185.64.0/18 gw 155.185.63.254

iface eth1 inet static
    address 155.185.31.254
    netmask 255.255.224.0
    
"""
```

### h1

```bash
"""...

auto eth0

iface eth0 inet static
    address 155.185.63.252
    netmask 255.255.255.248
    gateway 155.185.63.254
    ## To LAN3
    post-up route add -net 155.185.64.0/18 gw 155.185.63.254
    ## To LAN2
    post-up route add -net 155.185.0.0/19 gw 155.185.63.253

"""
```

### h2

```bash
"""...

auto eth0

iface eth0 inet static
    address 155.185.6.1
    netmask 255.255.224.0
    gateway 155.185.31.254
    ## LAN1 and LAN3
    #post-up route add -net 155.185.63.248/29 gw 155.185.31.254
    #post-up route add -net 155.185.64.0/18 gw 155.185.31.254
    ## Aggregated
    post-up route add -net 155.185.0.0/17 gw 155.185.31.254

"""
```

### h3

```bash
"""...

auto eth0

iface eth0 inet static
    address 155.185.127.245
    netmask 255.255.192.0
    gateway 155.185.127.254
    ## LAN2 and LAN1
    #post-up route add -net 155.185.0.0/19 gw 155.185.127.254
    #post-up route add -net 155.185.63.248/29 gw 155.185.127.254
    ## Aggregated
    post-up route add -net 155.185.0.0/18 gw 155.185.127.254

"""
```