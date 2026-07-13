# Esperimento di instaurazione VLAN tra due Sottoreti con Dominio Ethernet condiviso

## Progettazione

- Progettazione Fisica

    ```
    LAN1: 192.168.1.0/24      +---+ 
    LAN2: 192.168.2.0/24      |___| router
                             /_____\
                           eth0 | 192.168.1.254
                                | 192.168.2.254
                                |
       +---+                +-------+                +---+ 
    h1 |___| -------------- |  ===  | -------------- |___| h2
      /_____\ eth0          +-------+          eth0 /_____\
       192.168.1.1             s1              192.168.2.1
    ```

- Progettazione Logica

    ```
    CNFIGURAZIONE VLAN

        VLAN1 (VID 10): 192.168.1.0/24
            H1     <----> eth0    <----> port 1 (access-link)
            ROUTER <----> eth0.10 <----> port 3 (trunk) 
        
        VLAN2 (VID 20): 192.168.2.0/24
            H2     <----> eth0    <----> port 2 (access-link)
            ROUTER <----> eth0.20 <----> port 3 (trunk)
    ```

## Configurazione

### Configurazione Host `h1`

```bash
(h1) $ ifdown -a
(h1) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.1.1/24
  post-up route add -net 192.168.2.0/24 gw 192.168.1.254
"""
(h1) $ ifup -a
```

### Configurazione Host `h2`

```bash
(h2) $ ifdown -a
(h2) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address: 192.168.2.1/24
  post-up route add -net 192.168.1.0/24 gw 192.168.2.254
"""
(h2) $ ifup -a
```

### Configurazione Host `router` 

- Configurazione **persistente** del router:

    ```bash
    (router) $ vim /etc/sysctl.conf 
    """
    net.ipv4.ip_forward=1
    """
    (router) $ sysctl -p
    ```

    ```bash
    (router) $ ifdown -a
    (router) $ vim /etc/network/interfaces
    """
    auto eth0.10 eth0.20

    iface eth0.10 inet static
        address 192.168.1.254/24
        
    iface eth0.20 inet static 
        address 192.168.2.254/24
    """
    (router) $ ifup -a
    ```

- Configurazione **non persistente** (temporanea) del router; da utilizzare al posto di quella permanente nel caso si voglia creare una configurazione temporanea:

    ```bash
    # Creazione della prima VLAN
    (router) $  ip link add link eth0 vlan10 type vlan id 10
    # Creazione della seconda VLAN
    (router) $  ip link add link eth0 vlan20 type vlan id 20
    ```

    ```bash
    # Attivazione dell'interfaccia fisica
    (router) $ ip link set dev eth0 up
    # Attivazione delle interfaccie virtuali
    (router) $ ip link set dev vlan10 up
    (router) $ ip link set dev vlan20 up
    ```

### Configurazione Switch `s1`

```bash
# Creazione delle due VLAN
(switch) VDE$ vlan/create 10
(switch) VDE$ vlan/create 20

# Configurazione porte per gli host (access-link)
(switch) VDE$ port/setvlan 1 10
(switch) VDE$ port/setvlan 2 20

# Configurazione porte per il router (trunk)
(switch) VDE$ vlan/addport 20 3
(switch) VDE$ vlan/addport 10 3
```

Per rendere le configurazioni dei dispositivi persistenti in **Marionnet**, puoi salvare le impostazioni direttamente nei file di configurazione dei rispettivi switch.

- **Switch → Startup configuration → Edit**

## Osservazioni:

1. Ci sono differenze a sniffare il traffico sull'interfaccia di rete fisica e su quella virtuale configurata per la **VLAN** sull'host `h1`?

    ```bash
    (h1) $ ping 192.168.1.254 
    ```

    Sì, ci sono differenze nel traffico catturato a seconda che si snifferi sull'interfaccia fisica **eth0** o su quella virtuale configurata per la **VLAN**, `eth0.10`:

    ```bash
    (router) $ tcpdump -eni eth0.10
    """
    MAC > MAC, ethertype IPv4 (0x0800), length 98: 192.168.1.1 > 192.168.1.254: ICMP echo request, id 64247, seq 16, length 64
    
    MAC > MAC, ethertype IPv4 (0x0800), length 98: 192.168.1.254 > 192.168.1.1: ICMP echo reply, id 64246, seq 16, length 64
    """
    ```

    - **Interfaccia `eth0.10` (VLAN virtuale)**: Mostra solo i pacchetti ICMP appartenenti alla VLAN 10, senza tag VLAN visibili.

    ```bash
    (router) $ tcpdump -eni eth0
    """
    MAC > MAC, ethertype 802.1Q (0x8100), length 102: vlan 30, p 0, ethertype IPv4 (0x0800), 192.168.1.1 > 192.168.1.254: ICMP echo request, id 64247, seq 21, length 64
    
    MAC > MAC, ethertype 802.1Q (0x8100), length 100: vlan 30, p 0, ethertype IPv4 (0x0800), 192.168.1.254 > 192.168.1.1: ICMP echo reply, id 64246, seq 21, length 64
    """
    ```

    - **Interfaccia `eth0` (fisica)**: Mostra tutti i pacchetti con i tag VLAN 802.1Q, che includono l’identificativo della VLAN (vlan 30 nell'esempio) e le informazioni di priorità.

    > In generale, l'uso di tcpdump su eth0 permette di osservare tutte le VLAN in transito sull’interfaccia fisica, mentre tcpdump su eth0.10 consente di isolare e vedere solo il traffico per la VLAN specifica.

2. Provare ad analizzare il traffico usando anche il filtro `vlan [id]` (di  tcpdump) su host configurati con **collegamenti trunk**. Cosa cambia?

    Inviamo ARP Requests da entrambi gli host appartenenti alle vlan separate.

    ```
    (h1) $ ping 192.168.1.254
    (h2) $ ping 192.168.2.254
    ```

    **Senza il filtro `vlan [id]`**

    Quando si esegue **tcpdump** senza specificare un filtro su **eth0**, si cattura tutto il traffico in transito, comprese tutte le VLAN configurate sul trunk.

    ```bash
    (router) $ tcpdump -eni eth0
    """
    MAC > MAC, ethertype 802.1Q (0x8100), length 102: vlan 10, p 0, ethertype IPv4 (0x0800), 192.168.1.1 > 192.168.1.254: ICMP echo request, id 64247, seq 21, length 64
    MAC > MAC, ethertype 802.1Q (0x8100), length 100: vlan 10, p 0, ethertype IPv4 (0x0800), 192.168.1.254 > 192.168.1.1: ICMP echo reply, id 64246, seq 21, length 64

    MAC > MAC, ethertype 802.1Q (0x8100), length 102: vlan 20, p 0, ethertype IPv4 (0x0800), 192.168.2.1 > 192.168.2.254: ICMP echo request, id 64247, seq 22, length 64
    MAC > MAC, ethertype 802.1Q (0x8100), length 100: vlan 20, p 0, ethertype IPv4 (0x0800), 192.168.2.254 > 192.168.2.1: ICMP echo reply, id 64246, seq 22, length 64
    """
    ```

    **Con il filtro `vlan [id]`**

    Utilizzando il filtro vlan [id] su tcpdump, è possibile isolare il traffico di una singola VLAN su eth0. Questo filtro aiuta a visualizzare solo i pacchetti appartenenti a quella VLAN specifica, escludendo il traffico di altre VLAN. 

    ```bash
    (router) $ tcpdump -eni eth0 vlan 10
    """
    MAC > MAC, ethertype 802.1Q (0x8100), length 102: vlan 10, p 0, ethertype IPv4 (0x0800), 192.168.1.1 > 192.168.1.254: ICMP echo request, id 64247, seq 21, length 64
    MAC > MAC, ethertype 802.1Q (0x8100), length 100: vlan 10, p 0, ethertype IPv4 (0x0800), 192.168.1.254 > 192.168.1.1: ICMP echo reply, id 64246, seq 21, length 64
    """
    ```

    > Utilizzare il filtro vlan [id] su tcpdump è un modo efficace per isolare il traffico di una VLAN specifica su un'interfaccia configurata in modalità trunk.


3. Provare a utilizzare il comando **ping** fra due host in **VLAN separate**. Che risultato si ottiene e perchè? Che tipo di traffico stiamo generando?

    - **Traffico ICMP**: ping utilizza pacchetti ICMP di tipo Echo Request (richiesta di echo) inviati dall'host di partenza e Echo Reply (risposta di echo) dall'host di destinazione.

    - **Traffico Routing Inter-VLAN**: Quando un dispositivo in una VLAN tenta di comunicare con un altro in una VLAN diversa, il pacchetto ICMP viene inoltrato al router. Il router effettua un’operazione di routing, incapsulando i pacchetti per consegnarli nella VLAN corretta. Pertanto, stiamo generando traffico tra VLAN che viene instradato tramite il router, non direttamente nello switch.

    > Il router riceve il pacchetto ICMP da h1 dalla relativa VLAN, lo instrada verso la VLAN di h2 e infine consegna la risposta a h1. Quindi, il **ping avrà successo** dato che il router è attivo e configurato per instradare il traffico tra le VLAN.

