# Esercitazione semplice firewalls - IP Pubblici - Quindi NO Natting

## Progettazione

- Progettazione Fisica

    ```
    RETE: 155.185.255.0/24

      Alice                          WWW
      +---+                         +---+ 
      |___|                         |___| 
     /_____\                       /_____\
        | eth0: 155.185.255.1         | eth0: 155.185.255.10
        |                             |
        |          +-------+          |
        +----------|  ===  |----------+
                   +-------+
                       |
                       | eth0: 155.185.255.254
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
  address 155.185.255.1/24
  gateway 155.185.255.254
"""
(Alice) $ ifup eth0
```

### Configurazione Host `WWW`

```bash
(WWW) $ vim /etc/network/interfaces
"""
auto eth0
iface eth0 inet static
  address 155.185.255.10/24
  gateway 155.185.255.254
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
  post-up route add -net 155.185.255.0/24 gw 155.185.0.1    # <--- *
  # * regola impostata perchè in questa esercitazione non ci serviamo di NAT!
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
  address 155.185.255.254/24

iface eth1 inet static
  address 155.185.0.1/32
  post-up route add -host 3.3.3.3 dev eth1
"""
(Router) $ ifup -a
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
    # (WWW <--- others)  Accettiamo i pacchetti appartenenti a connesioni in apertura o già stabilite (IN ENTRATA).
    (WWW) $ iptables -A INPUT  -i eth0 -p tcp --dport 80 -d 155.185.255.10 -m state --state NEW,ESTABLISHED -j ACCEPT
    # (WWW ---> others)  Accettiamo i pacchetti appartenenti a connesioni in uscita già stabilite (IN USCITA).
    (WWW) $ iptables -A OUTPUT -o eth0 -p tcp --sport 80 -s 155.185.255.10 -m state --state ESTABLISHED -j ACCEPT
    ```

    #### Dettagli

    - Non è che per forza quando aggiungiamo una regola alla catena di `INPUT` dobbiamo specificare la `--dport`, vedi come nel caso di `Alice` invece abbiamo specificato la porta `--sport`; dipende dai casi; bisogna pensarci e capire quale utilizzare.

    - In questo modo impediamo al server WWW di aprire connessioni in autonomia. Nel caso in cui il server venga compromesso non potrà aprire connessioni a chi vuole lui.

    ### Configurazione policy per l'Host `Alice`

    ```bash
    # (Alice <--- WWW)  Accettiamo i pacchetti appartenenti a connessioni già stabilite (IN ENTRATA).
    (Alice) $ iptables -A INPUT  -i eth0 --sport 80 -s 155.185.255.10 -d 155.185.255.1 -m state --state ESTABLISHED -j ACCEPT
    # (Alice ---> WWW)  Accettiamo i pacchetti in uscita a connessioni in apertura o già stabilite (IN USCITA)
    (Alice) $ iptables -A OUTPUT -o eth0 --dport 80 -d 155.185.255.10 -s 155.185.255.1 -m state --state NEW,ESTABLISHED -j ACCEPT
    ```

    #### Dettagli

    - Notare come in questo caso, nella prima regola, ci stiamo riferendo ai pacchetti in entrata e dobbiamo controllare che la porta sorgente sia uguale a quella su cui il server sta ascoltando... E' sbagliato in questo caso controllare la porta di destinazione, perchè sicuramente sarà la nostra porta alta.

    - Queste regole non funzionerebbero nel caso in cui gli host ottengono gli indirizzi ip in modo dinamico tramite un server DHCP; questo perchè ho specificato in modo "hard-coded" l'indirizzo di destinazione nella prima regola e sorgente nella seconda in modo statico.

    ### Configurazione policy per il router `Router`

    ```bash
    # (eth0 <--- eth1)
    (Router) $ iptables -A FORWARD -o eth0 -i eth1 -p tcp --dport 80 -d 155.185.255.10 -m state --state NEW,ESTABLISHED -j ACCEPT
    # (eth0 ---> eth1)
    (Router) $ iptables -A FORWARD -i eth0 -o eth1 -p tcp --sport 80 -s 155.185.255.10 -m state --state ESTABLISHED -j ACCEPT
    ```

    #### Dettagli

    - Ricordarsi di impostare la POLICY di FORWARD a DROP per il router.

    - Anche in questo caso è importante capire quando e se usare `--dport` e `--sport`.

    - Ricorda che abbiamo impostato soltanto le regole di `FORWARD` per il router, non quelle di `INPUT` ed `OUTPUT`; questo significa che il router non sarà in grado di aprire una connessione verso il server `WWW`! Ma External sarà invece in grado di comunicare con il server `WWW` attraverso `Router` per via delle regole di `FORWARD` impostate sul router.

    ### Testing

    Apriamo un servizio server tramite netcat sull'host `WWW`.

    ```bash
    (WWW) $ nc -tlp 80
    ```

    Uno alla volta provo a connettermi al servizio server tramite gli host `Alice` ed `External`.

    ```bash
    (Alice/External) $ nc -t 155.185.255.10 80
    ```

    Dovremmo essere in grado di scambiare dei messaggi. Se così non fosse qualcosa è andato storto nella configurazione.

3. `Permettere il traffico TCP porta 80 in uscita dall’host Alice`

    Esistono **due possibili soluzioni**:

    ### 1. Modifica della regola di uscita esistente su `Alice`:

    ```bash
    (Alice) $ iptables -R OUTPUT 1 -o eth0 -p tcp --dport 80 -s 155.185.255.1 -m state --state NEW,ESTABLISHED -j ACCEPT
    ```

    #### Dettagli

    - Con questa modifica, la regola di uscita esistente su `Alice` viene trasformata da una versione **più restrittiva** (specifica per la destinazione `-d 155.185.255.10`) a una **più generica**.
    
    - Questo approccio consente al traffico TCP sulla porta 80 di uscire verso qualsiasi destinazione, soddisfacendo i punti 2 e 3 della consegna.

    ### 2. Aggiunta di una nuova regola di uscita su `Alice`:

    ```bash
    (Alice) $ iptables -A OUTPUT -o eth0 -p tcp --dport 80 -s 155.185.255.1 -m state --state NEW,ESTABLISHED -j ACCEPT
    ```

    #### Dettagli

    - In questo caso, la regola esistente rimane invariata (specifica per `WWW`), e si aggiunge una nuova regola che permette il traffico TCP porta 80 in uscita senza restrizioni sulla destinazione.
    
    - Questo approccio garantisce flessibilità, poiché conserva il controllo dettagliato della configurazione originale (punto 2) e soddisfa comunque la consegna (punto 3).

    ### Quale scegliere?

    - La **soluzione 1** è più semplice e riduce il numero di regole, ma rende il traffico in uscita meno restrittivo.
    
    - La **soluzione 2** è preferibile in un contesto reale, poiché offre modularità e mantiene il controllo su configurazioni specifiche, a scapito di un aumento del numero di regole.

    ### Testing

    Per verificare la configurazione, mettiamoci in ascolto sull'interfaccia `eth0` di `Alice`:

    ```bash
    (Alice) $ tcpdump -tvi eth0
    ```

    Sempre da `Alice`, avviamo una connessione TCP verso il `Router` sulla porta 80 (aiutarsi con **tmux**):
    
    ```bash
    (Alice) $ nc -t 155.185.255.254 80
    ```

    Se sull'interfaccia `eth0` di `Alice` notiamo il corretto instradamento di pacchetti, significa che la regola configurata è corretta.

4. `Permettere il traffico TCP porta 22 in input destinato verso Alice e Router.`

    ### Configurazione policy per il router `Router`

    ```bash
    # (Router  <--- Internet)
    (Router) $ iptables -A INPUT -p tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT
    # (Company ---> Router)
    (Router) $ iptables -A OUTPUT -p tcp --sport 22 -m state --state ESTABLISHED -j ACCEPT
    ```

    ### Configurazione policy per l'host `Alice`

    ```bash
    # (Alice <--- Company)
    (Alice) $ iptables -A INPUT -p tcp --dport 22 -d 155.185.255.1 -i eth0 -m state --state NEW,ESTABLISHED -j ACCEPT
    # (Company ---> Alice)
    (Alice) $ iptables -A OUTPUT -p tcp --sport 22 -s 155.185.255.1 -i eth0 -m state --state ESTABLISHED -j ACCEPT
    ```
    
5. `Consentire la raggiungibilità di WWW tramite test di connettività con ping, solo da host della rete aziendale.`

    ### Configurazione policy per l'host `WWW`

    ```bash
    # (WWW <--- Company) 
    (WWW) $ iptables -A INPUT -p icmp --icmp-type echo-request -i eth0 -d 155.185.255.10 -s 155.185.255.0/24 -m state --state NEW,ESTABLISHED -j ACCEPT
    # (WWW ---> Company)
    (WWW) $ iptables -A OUTPUT -p icmp --icmp-type echo-reply -o eth0 -s 155.185.255.10 -d 155.185.255.0/24 -m state --state ESTABLISHED -j ACCEPT
    ```

    ### Configurazione policy per l'host `Alice`

    ```bash
    # (Alice <--- WWW)
    (Alice) $ iptables -A INPUT -p icmp --icmp-type echo-reply -i eth0 -d 155.185.255.1 -s 155.185.255.0/24 -m state --state ESTABLISHED -j ACCEPT
    # (Alice ---> WWW)
    (Alice) $ iptables -A OUTPUT -p icmp --icmp-type echo-request -o eth0 -s 155.185.255.1 -d 155.185.255.0/24 -m state --state NEW,ESTABLISHED -j ACCEPT
    ```

    #### Testing

    Pingiamo WWW da Alice e vediamo se tutto funziona correttamente:

    ```bash
    (Alice) $ ping 155.185.255.10
    ```