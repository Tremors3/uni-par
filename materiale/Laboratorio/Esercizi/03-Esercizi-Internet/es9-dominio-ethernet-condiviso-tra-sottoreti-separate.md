# Modifica di una rete per unificare il Dominio Ethernet tra due reti separate

## Progettazione Reti ancora Separate a livello H2N

### Obiettivo

> Creare una rete che andremo poi a configurare secondo specifiche moidifiche.

### Creazione della rete su Marionnet

1. Avviare Marionnet.
   
2. Creare 2 host, 1 host-router ed 2 switch:
   - `m1`
   - `m2`
   - `s1`
   - `s2`
   - `router`

3. Collegare i dispositivi utilizzando cavi "dritti" nel seguente modo:

    ```
    LAN1: 192.168.1.0/24
    LAN2: 192.168.2.0/24

           LAN1                LAN2
    m1 ---- s1 ---- router ---- s2 ---- m2
                  eth0  eth1
    ```

### Configurazione Host `m1`

- Configurazione:

    ```bash
    (m1) $ vim /etc/network/interfaces
    """...

    auto eth0

    iface eth0 inet static
    address 192.168.1.1
    netmask 255.255.255.0
    ## Networks
    post-up route add -net 192.168.2.0 netmask 255.255.255.0 gw 192.168.1.254

    """
    (m1) $ ifup eth0
    ```

### Configurazione Host `m2`

- Configurazione:

    ```bash
    (m2) $ vim /etc/network/interfaces
    """...

    auto eth0

    iface eth0 inet static
        address 192.168.2.1
        netmask 255.255.255.0
        ## Networks
        post-up route add -net 192.168.1.0 netmask 255.255.255.0 gw 192.168.2.254
        
    """
    (m2) $ ifup eth0
    ```

### Configurazione Router `router`

- Configurazione:

    ```bash
    (router) $ vim /etc/network/interfaces
    """...

    auto eth0 eth1

    iface eth0 inet static
        address 192.168.1.254
        netmask 255.255.255.0

    iface eth1 inet static
        address 192.168.2.254
        netmask 255.255.255.0

    """
    (router) $ ifup -a
    (router) $ vim /etc/sysctl.conf
    """
    net.ipv4.ip_forward=1
    """
    (router) $ sysctl -p /etc/sysctl.conf
    ```

Con questa configurazione, m1 e m2 sono in grado di comunicare attraverso il router.

## Modifica della Rete per unificare il dominio Ethernet

### Obiettivo

> Vogliamo che questa nuova configurazione di rete funzioni esattamente come la precedente, ma utilizzando un solo router e senza uno switch `s2`. Per ottenere questo risultato, modificheremo la configurazione del router in modo che possa comunicare con entrambe le sottoreti, LAN1 e LAN2, tramite un'unica interfaccia, `eth0`.

### Modificare le reti su Marionet

1. **Spegnere tutte le macchine**.

2. **Rimuovere lo switch** `s2` e connettere il dispositivo `m2` allo switch `s1` in modo che entrambi gli host, `m1` e `m2`, siano ora connessi allo stesso switch.

3. **Rimuovere l’interfaccia** `eth1` dal router, mantenendo solo `eth0`.

4. **Abilitare il temrinale VDE** dello switch `s1`.

    ```
    LAN1: 192.168.1.0/24
    LAN2: 192.168.2.0/24

          router
            | eth0
            |
         switch1    LAN1
          /   \       &
         /     \    LAN2
       m1       m2
    ```

5. **Avviare**.

### Riconfigurazione del router

- Per far comunicare entrambe le sottoreti LAN1 e LAN2 attraverso la stessa interfaccia **eth0**, configuriamo un `alias` per l’interfaccia `eth0` del router. Questo permette al router di gestire due indirizzi IP distinti (uno per ogni LAN) sulla stessa interfaccia fisica.

    ```bash
    (router) $ vim /etc/network/interfaces
    """...

    auto eth0 eth0:1

    iface eth0 inet static
        address 192.168.1.254
        netmask 255.255.255.0

    iface eth0:1 inet static
        address 192.168.2.254
        netmask 255.255.255.0

    """
    ```

### Verifica della Comunicazione tra Host

- Dopo aver configurato il router, possiamo verificare la comunicazione tra `m1` e `m2`. Ad esempio, eseguendo un **ping** da `m1` verso `m2` (sulla rete **192.168.2.0/24**):

    ```bash
    (m1) $ ping 192.168.2.1
    ```

    Quando `m1` tenta di contattare `m2`, il router invia un messaggio **ICMP Redirect**, suggerendo a `m1` un percorso diretto verso `m2`, dato che entrambi sono connessi allo stesso switch. Ciò migliora l’efficienza, evitando un passaggio inutile attraverso il router. Dopo il **redirect ICMP**, `m1` inizierà a comunicare direttamente con `m2`.

### Notare il TTL dell’ICMP Redirect

- Un particolare interessante è il valore del **TTL** nei pacchetti **ICMP**. Quando il router invia **l’ICMP Redirect**, il **TTL** è `63`, mentre i pacchetti di risposta di `m2` hanno un **TTL** di `64`. Questo indica che `m1` ha accettato il suggerimento del router per comunicare direttamente con `m2`.

### Query della Route Cache

- Possiamo verificare come `m1` raggiunge `m2` con il comando seguente:

    ```bash
    (m1) $ ip route get 192.168.2.1
    ```

    Questo comando mostra che `m1` può raggiungere **192.168.2.1** direttamente attraverso **eth0**. La regola di routing per il percorso diretto è **temporanea**, rimane in cache per un breve periodo e **scade automaticamente** (nel test in laboratorio la durata era di circa 11 secondi).

### Verifica con arping

- Infine, per confermare che i due host possono comunicare direttamente senza passare dal router, possiamo usare il comando **arping**, che invia pacchetti **ARP** per testare la connettività:

    ```bash
    (m1) $ arping -i eth0 192.168.2.1
    ```

    Il comando arping **ignora le tabelle di routing**, verificando direttamente l'accessibilità tramite **ARP**. Questo approccio conferma che `m1` e `m2` possono comunicare senza l'intervento del router.

> **Nota sulla Sicurezza**: Questo tipo di configurazione, in cui due reti logiche possono comunicare direttamente senza passare per il router, può essere problematica per la sicurezza, in quanto evita il controllo del traffico. In scenari più complessi, l’uso delle VLAN è preferibile per mantenere separati i domini di broadcast e isolare il traffico tra reti.