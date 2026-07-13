# Risoluzione di uno scenario di rete con due host-router e tre reti

### Studio delle sottoreti

1. Determiniamo l'indirizzo di rete delle reti `LAN2` e `LAN3`:
    
    ```
    LAN1 - 10.7.0.0
    netmask 255.255.192.0

    LAN2 - 10.7.?.?
    netmask 255.255.128.0

    LAN3 - 10.7.?.?
    netmask 255.255.192.0
    ```

    **Studio**

    ```
    LAN1
    netmask: 255.255. b11 000000 .0 | 255.255.192.0 | 18
    network: 10.7.    b00 000000 .0 | 10.7.0.0
    h-range: 10.7.0.1 <> 10.7.63.254
    brdcast: 10.7.63.255

    LAN2
    netmask: 255.255. b1 0000000 .0 | 255.255.128.0 | 17
    network: 10.7.    b1 0000000 .0 | 10.7.128.0
    h-range: 10.7.128.1 <> 10.7.255.254
    brdcast: 10.7.255.255

    LAN3
    netmask: 255.255. b11 000000 .0 | 255.255.192.0 | 18
    network: 10.7.    b01 000000 .0 | 10.7.64.0
    h-range: 10.7.64.1 <> 10.7.127.254
    brdcast: 10.7.127.255
    ```

    **Resoconto**

    ```
    LAN1 --> 10.7.0.0/18 (Range: 10.7.0.1 <> 10.7.63.254, Broadcast: 10.7.63.255)
    LAN2 --> 10.7.128.0/17 (Range: 10.7.128.1 <> 10.7.255.254, Broadcast: 10.7.255.255)
    LAN3 --> 10.7.64.0/18 (Range: 10.7.64.1 <> 10.7.127.254, Broadcast: 10.7.127.255)
    ```

### Creazione della rete su Marionnet

1. Avviare Marionnet.
   
2. Creare 4 host:
   - `m1`
   - `m2`
   - `m3`
   - `router1` (avrà 2 interfacce di rete)
   - `router2` (avrà 2 interfacce di rete)
  
3. Creare 3 switch.

4. Collegare i dispositivi utilizzando cavi "dritti" nel seguente modo:

    ```
           LAN1                 LAN2                 LAN3
    m1 ---- s1 ---- router1 ---- s2 ---- router2 ---- s3 ---- m3
                  eth0   eth1    |     eth1   eth0
                                 |
                                 m2
    ```

### Configurazione della prima rete LAN (10.7.0.0/18) (LAN1)

1. Assegnare un indirizzo IP statico permanente e configuriamo la tabella di routing permanente all'host `m1`:

    ```bash
    (m1) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 10.7.0.1
      netmask 255.255.192.0
      ## Network
      #post-up route add -net 10.7.128.0 netmask 255.255.128.0 gw 10.7.63.254
      #post-up route add -net 10.7.64.0 netmask 255.255.192.0 gw 10.7.63.254
      ## Aggregated
      post-up route add -net 10.7.0.0/16 gw 10.7.63.254
      ## Host
      post-up route add -host 10.7.128.1 gw 10.7.63.254
      post-up route add -host 10.7.64.1 gw 10.7.63.254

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
      address 10.7.63.254
      netmask 255.255.192.0
    
    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (router1) $ ifup eth0
    ```

### Configurazione della terza rete LAN (10.7.64.0/18) (LAN3)

1. Assegnare un indirizzo IP statico permanente e configuriamo la tabella di routing permanente all'host `m3`:

    ```bash
    (m3) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 10.7.64.1
      netmask 255.255.192.0
      ## Network
      #post-up route add -net 10.7.0.0 netmask 255.255.192.0 gw 10.7.127.254
      #post-up route add -net 10.7.128.0 netmask 255.255.128.0 gw 10.7.127.254
      ## Aggregated
      post-up route add -net 10.7.0.0/16 gw 10.7.127.254
      ## Host
      post-up route add -host 10.7.0.1 gw 10.7.127.254
      post-up route add -host 10.7.128.1 gw 10.7.127.254

    """
    ```
    
    **Attiviamo la configurazione**

    ```bash
    (m3) $ ifup eth0
    ```

2. Configurare l'interfaccia del secondo router per la terza LAN:

    ```bash
    (router2) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 10.7.127.254
      netmask 255.255.192.0
    
    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (router2) $ ifup eth0
    ```

### Configurazione della seconda rete LAN (10.7.128.0/17) (LAN2)

1. Assegnare un indirizzo IP statico permanente e configuriamo la tabella di routing permanente all'host `m2`:

    ```bash
    (m2) $ vim /etc/network/interfaces
    """...

    auto eth0
    
    iface eth0 inet static
      address 10.7.128.1
      netmask 255.255.128.0
      ## Network
      post-up route add -net 10.7.0.0 netmask 255.255.192.0 gw 10.7.255.254
      post-up route add -net 10.7.64.0 netmask 255.255.128.0 gw 10.7.255.253
      ## Host
      post-up route add -host 10.7.0.1 gw 10.7.255.254
      post-up route add -host 10.7.64.1 gw 10.7.255.253

    """
    ```
    
    Notare come nel caso specifico dell'host `m2` a seconda della rete di destinazione dobbiamo inserire un indirizzo di gateway diverso.

    **Attiviamo la configurazione**

    ```bash
    (m2) $ ifup eth0
    ```

2. Configuriamo la seconda interfaccia di `router1` in questo modo:

    ```bash
    (router1) $ vim /etc/network/interfaces
    """...

    auto eth0 eth1
    
    iface eth0 inet static
      address 10.7.63.254
      netmask 255.255.192.0
    
    iface eth1 inet static
      address 10.7.255.254
      netmask 255.255.128.0
      ## Network
      post-up route add -net 10.7.64.0 netmask 255.255.192.0 gw 10.7.255.253
      ## Host
      post-up route add -host 10.7.64.1 gw 10.7.255.253
    
    """
    ```

    **Attiviamo la configurazione**

    ```bash
    (router1) $ ifup eth1
    ```

3. Configuriamo la seconda interfaccia di `router2` in questo modo:

    ```bash
    (router2) $ vim /etc/network/interfaces
    """...

    auto eth0 eth1
    
    iface eth0 inet static
      address 10.7.127.254
      netmask 255.255.192.0
    
    iface eth1 inet static
      address 10.7.255.253
      netmask 255.255.128.0
      ## Network
      post-up route add -net 10.7.0.0 netmask 255.255.192.0 gw 10.7.255.254
      ## Host
      post-up route add -host 10.7.0.1 gw 10.7.255.254
    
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

Con questa configurazione, m1, m2 e m3 sono in grado di comunicare tra loro tramite i due host-router.

### Note

Per le tabelle di routing degli host `m1`, `m2`, `m3`, e dei router `router1`, `router2` potremmo semplificare la configurazione evitando di aggiungere rotte per gli host specifici (`post-up route add -host`) dato che il routing tra le sottoreti è gestito dai router.