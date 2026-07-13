# Esercitazione semplice firewalls - IP Privati - Quindi SI Natting

## Progettazione

- Progettazione Fisica

    ```
    LAN: 192.168.0.0/24

      Alice                          WWW
      +---+                         +---+ 
      |___|                         |___| 
     /_____\                       /_____\
        | eth0: 192.168.0.1           | eth0: 192.168.0.2
        |                             |
        |          +-------+          |
        +----------|  ===  |----------+
                   +-------+
                       |
                       | eth0: 192.168.0.254
                   +-------+
                   |...  ° | Router
                   +-------+
                       | eth1: 155.185.0.1/32
                       |
                 ⠀⠀⠀⣀⡀⠀⢀⠀⠀⠀
                 ⠀⣀⠚⠀⠁⠈⠀⠹⣄⠀
                 ⠸⣀⡀⠀⠀⠀⠀⢀⡸⠃ Fake Internet
                 ⠀⠀⠳⠴⠒⠶⠞⠁⠀⠀
                       |
                       | eth0: 3.3.3.3/32
                     +---+ 
                     |___| 
                    /_____\
                    External
    ```

- Progettazione Logica

    ```
    ```

## Configurazione di Routing dei dispositivi

### Configurazione Host `Alice`

```bash
(Alice) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.0.1/24
  gateway 192.168.0.254
"""
(Alice) $ ifup eth0
```

### Configurazione Host `WWW`

```bash
(WWW) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 192.168.0.2/24
  gateway 192.168.0.254
"""
(WWW) $ ifup eth0
```

### Configurazione Host `External`

```bash
(External) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 3.3.3.3/32
  post-up route add -host 155.185.0.1 dev eth0
"""
(External) $ ifup eth0
```

### Configurazione Router `Router`

```bash
(Router) $ vim /etc/sysctl.conf
"""
net.ipv4.ip_forward=1
"""
(Router) $ sysctl -p
```

```bash
(Router) $ vim /etc/network/interfaces
"""
auto eth0 eth1

iface eth0 inet static
  address 192.168.0.254/24

iface eth1 inet static
  address 155.185.0.1/32
  post-up route add -host 3.3.3.3 dev eth1
"""
(Router) $ ifup -a
```

## Configurazione delle regole di Natting

### Configurazione SNAT su `Router`:

```bash
(Router) $ iptables -t nat -A POSTROUTING -o eth1 -s 192.168.0.0/24 -j MASQUERADE
```

### Configurazione DNAT su `Router`:

```bash
# Per parte 2
# | External | --request--> | 155.185.0.1:80 Router | --nat--> | 192.168.0.2:80 WWW |
(Router) $ iptables -t nat -A PREROUTING -p tcp --dport 80 -d 155.185.0.1 -j DNAT --to-destination 192.168.0.2
```

```bash
# Per parte 4
# | External | --request--> | 155.185.0.1:2222 Router | --nat--> | 192.168.0.2:22 WWW |
(Router) $ iptables -t nat -A PREROUTING -p tcp --dport 2222 -d 155.185.0.1 -j DNAT --to-destination 192.168.0.2:22
```

## Configurazione delle Regole di Firewalling

1. `Configurare policy DROP per gli host e il router della rete aziendale.`

    ### Configurazione policy di DROP per l'Host `Alice`

    ```bash
    (Alice) $ iptables -P INPUT DROP
    (Alice) $ iptables -P OUTPUT DROP
    ```
    
    ### Configurazione policy di DROP per l'Host `WWW`

    ```bash
    (WWW) $ iptables -P INPUT DROP
    (WWW) $ iptables -P OUTPUT DROP
    ```
    
    ### Configurazione policy di DROP per il Router `Router`

    ```bash
    (Router) $ iptables -P INPUT DROP
    (Router) $ iptables -P OUTPUT DROP
    (Router) $ iptables -P FORWARD DROP
    ```

    ### Testing della configurazione

    ```bash
    (Alice/WWW/Router) $ iptables -L
    ```

2. `Permettere il traffico TCP porta 80 in input verso l’host WWW.`

    ### Configurazione policy per l'Host `WWW`

    ```bash
    # (WWW <-- Others)
    (WWW) $ iptables -A INPUT -i eth0 -p tcp --dport 80 -d 192.168.0.2 -m state --state NEW,ESTABLISHED -j ACCEPT
    # (WWW --> Others)
    (WWW) $ iptables -A OUTPUT -o eth0 -p tcp --sport 80 -s 192.168.0.2 -m state --state ESTABLISHED -j ACCEPT
    ```

    ### Configurazione policy per l'Host `Alice`

    ```bash
    # (ALice <-- WWW)
    (Alice) $ iptables -A INPUT -i eth0 -p tcp --sport 80 -d 192.168.0.1 -s 192.168.0.2 -m state --state ESTABLISHED -j ACCEPT
    # (ALice --> WWW)
    (Alice) $ iptables -A OUTPUT -o eth0 -p tcp --dport 80 -s 192.168.0.1 -d 192.168.0.2 -m state --state NEW,ESTABLISHED -j ACCEPT
    ```

    ### Configurazione policy per il router `Router`

    ```bash
    # (WWW <-- Router <-- External) Consenti traffico in FORWARD da External verso WWW (porta 80)
    (Router) $ iptables -A FORWARD -i eth1 -o eth0 -p tcp --dport 80 -d 192.168.0.2 -m state --state NEW,ESTABLISHED -j ACCEPT
    # (WWW --> Router --> External) Consenti traffico di risposta in FORWARD da WWW verso External (porta 80)
    (Router) $ iptables -A FORWARD -i eth0 -o eth1 -p tcp --sport 80 -s 192.168.0.2 -m state --state ESTABLISHED -j ACCEPT
    ```

    ### Testing

    Avvio di un server TCP su WWW:

    ```bash
    (WWW) $ nc -tl 80
    ```

    Connessione al server da External:

    ```bash
    (External) $ nc -t 185.155.0.1 80
    ```

    Una connessione TCP stabilita senza errori indica che:

    - Il DNAT sul router funziona correttamente.
    - Le regole di FORWARD sul router consentono il passaggio del traffico.
    - Il firewall dell'host WWW consente il traffico sulla porta 80.

3. `Permettere il traffico TCP porta 80 in uscita dall’host Alice.`
   
    Permettiamo ad `Alice` di uscire connessioni **TCP porta 80**:

    ```bash
    # (Alice --> Others)
    (Alice) $ iptables -R OUTPUT 2 -o eth0 -p tcp --dport 80 -s 192.168.0.1 -m state --state NEW,ESTABLISHED -j ACCEPT
    ```

4. `Permettere il traffico TCP porta 22 in input destinato verso Router, e l’accessibilità della stessa porta su Alice tramite la porta pubblica 2222.`

    Semmai fare la DNA che traduce da 2222 a 22 dall'esterno verso Alice.
    E poi rendere accessibile il router tramite ssh solamente dall'interno della rete aziendale.
    Utilizzando le regole di firewalling adeguate.

5. `Consentire la raggiungibilità di WWW tramite test di connettività con ping, solo da host della rete aziendale`