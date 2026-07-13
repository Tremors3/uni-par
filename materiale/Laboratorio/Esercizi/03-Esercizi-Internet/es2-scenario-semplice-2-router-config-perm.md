# Risoluzione di uno scenario di rete con due host-router e tre reti

### Creazione della rete su Marionnet

1. Avviare Marionnet.
   
2. Creare 4 host:
   - `m1`
   - `m2`
   - `router1` (avrà 2 interfacce di rete)
   - `router2` (avrà 2 interfacce di rete)
  
3. Creare 3 switch.

4. Collegare i dispositivi utilizzando cavi "dritti" nel seguente modo:

    ```
           LAN1                 LAN3                 LAN2
    m1 ---- s1 ---- router1 ---- s3 ---- router2 ---- s2 ---- m2
                  eth0   eth1          erh1   eth0
    ```

### Configurazione della prima rete LAN (192.168.1.0/24) (LAN1)

1. Assegnare un indirizzo IP statico permanente e configuriamo la tabella di routing permanente all'host `m1`:

    ```bash
    (m1) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 192.168.1.1
      netmask 255.255.255.0
      ## Network
      #post-up route add -net 192.168.2.0 netmask 255.255.255.0 gw 192.168.1.254
      #post-up route add -net 192.168.3.0 netmask 255.255.255.0 gw 192.168.1.254
      ## Aggregated
      post-up route add -net 192.168.2.0/23 gw 192.168.1.254
      ## Host
      post-up route add -host 192.168.2.1 gw 192.168.1.254
    
    """
    ```
    
    **Attiviamo la configurazione**

    ```bash
    (m1) $ ifup eth0
    ```

2. Configurare l'interfaccia del primo router per la prima LAN:

    ```bash
    (router1) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 192.168.1.254
      netmask 255.255.255.0
    
    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (router1) $ ifup eth0
    ```

### Configurazione della seconda rete LAN (192.168.2.0/24) (LAN2)

1. Assegnare un indirizzo IP statico permanente e configuriamo la tabella di routing permanente all'host `m2`:

    ```bash
    (m2) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 192.168.2.1
      netmask 255.255.255.0
      ## Network
      #post-up route add -net 192.168.1.0 netmask 255.255.255.0 gw 192.168.2.254
      #post-up route add -net 192.168.3.0 netmask 255.255.255.0 gw 192.168.2.254
      ## Aggregated
      post-up route add -net 192.168.0.0/22 gw 192.168.2.254
      ## Host
      post-up route add -host 192.168.1.1 gw 192.168.2.254

    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (m2) $ ifup eth0
    ```

3. Configurare l'interfaccia del secondo router per la seconda LAN:

    ```bash
    (router2) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 192.168.2.254
      netmask 255.255.255.0
    
    """
    ```
    
    **Attiviamo la configurazione**

    ```bash
    (router2) $ ifup eth0
    ```

### Configurazione della terza rete LAN (192.168.3.0/24) (LAN3)

1. Configuriamo la seconda interfaccia di `router1` in questo modo:

    ```bash
    (router1) $ vim /etc/network/interfaces
    """...

    auto eth0 eth1
    
    iface eth0 inet static
      address 192.168.1.254
      netmask 255.255.255.0
    
    iface eth1 inet static
      address 192.168.3.254
      netmask 255.255.255.0
      ## Network
      post-up route add -net 192.168.2.0 netmask 255.255.255.0 gw 192.168.3.253
      ## Host
      post-up route add -host 192.168.2.1 gw 192.168.3.253
    
    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (router1) $ ifup eth1
    ```

2. Configuriamo la seconda interfaccia di `router2` in questo modo:

    ```bash
    (router2) $ vim /etc/network/interfaces
    """...

    auto eth0 eth1
    
    iface eth0 inet static
      address 192.168.1.254
      netmask 255.255.255.0
    
    iface eth1 inet static
      address 192.168.3.253
      netmask 255.255.255.0
      ## Network
      post-up route add -net 192.168.1.0 netmask 255.255.255.0 gw 192.168.3.254
      ## Host
      post-up route add -host 192.168.1.1 gw 192.168.3.254
    
    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (router2) $ ifup eth1
    ```

### Configurazione dei router

1. Abilitare il routing sugli host router (`router1` e `router2`):

    ```bash
    (router1/router2) $ sysctl -w net.ipv4.ip_forward=1
    ```

2. Rendere permanente la configurazione "scommentando" la seguente riga:

    ```bash
    (router1/router2) $ vim /etc/sysctl.conf
    """
    net.ipv4.ip_forward=1
    """
    ```

3. E' possibile ricaricare interamente le configurazioni tramite:

    ```bash
    (router1/router2) $ sysctl -p /etc/sysctl.conf
    ```

    Ma in questo caso non è necessario perchè abbiamo già attivato l'opzione tramite il comando `sysctl -w net.ipv4.ip_forward=1`.

Con questa configurazione, m1 e m2 sono in grado di comunicare tra loro tramite i due host-router.

### ------------------------
### Difficoltà riscontrate

1. `Mi è capitato di inveritre le interfacce durante la configurazione su marionet`:

    **Io pensavo di essere in questa situazione:**

    ```
                    LAN3
    ... router1 ---- s3 ---- router2 ...
      eth0   eth1          eth1   eth0    <---
    ```

    **Ma invece mi trovavo in questa situazione:**

    ```
                    LAN3
    ... router1 ---- s3 ---- router2 ...
      eth0   eth1          eth0   eth1    <---
    ```

    Per risolvere il problema mi è bastato modificare il file di configurazione di `router2` scambiando le due interfaccie, il file modificato è il seguente:

    ```bash
    (router2) $ vim /etc/network/interfaces
    """...

    auto eth0 eth1
    
    iface eth1 inet static
      address 192.168.1.254
      netmask 255.255.255.0
    
    iface eth0 inet static
      address 192.168.3.253
      netmask 255.255.255.0
      ...
    
    """
    ```

    Notare come ho semplicemente **invertito** i nomi delle interfacce `eth0` ed `eth1`.

    **Poi ho riavviato le configurazioni:**

    ```bash
    (router1) $ ifdown eth0
    (router2) $ ifdown eth1

    (router1) $ ifup eth0
    (router2) $ ifup eth1
    ```

2. `Quando ho inserito le routes che aggregavano più reti le ho sbagliate`:

    **Per esempio nella prima rete LAN**

    Considerando le routes mostrate in figura:
    
    ```
    ...
      post-up route add -net 192.168.2.0/24 gw 192.168.1.254
      post-up route add -net 192.168.3.0/24 gw 192.168.1.254
    ```

    Invece di inserire la rotta aggregata:
    
    ```
    post-up route add -net 192.168.2.0/23 gw 192.168.1.254
    ```
    Che copre giustamente le reti **192.168.2.0/24** e **192.168.3.0/24**.

    Avevo inserito **erroneamente** la rotta aggregata:

    ```
    post-up route add -net 192.168.0.0/23 gw 192.168.1.254
    ```

    Ma quest'ultima copre le sottoreti: **192.168.0.0/24** e **192.168.1.0/24**.

3. `Non bisogna impostare il gateway di default`:

    Il gateway di default deve essere quello che ci consente di navigare su internet. E' fortemente sconsigliato mettere come gateway di default un router qualsiasi. E' buona prassi compilare le Routing Tables degli Hosts e dei Routers in modo che possiedano tutte le regole di cui hanno bisogno e nessuna di queste deve essere sostituita dalla specifica del gateway di default. Ripeto, è prassi impostare il gateway di default soltanto se abbiamo un router che ci da l'accesso ad Internet; altrimenti si lascia il campo vuoto.

    Quindi **`non`** effettuiamo:
    ```bash
    (m1/m2/router1/roter2) $ route add default gw 192.168.X.X
    ```