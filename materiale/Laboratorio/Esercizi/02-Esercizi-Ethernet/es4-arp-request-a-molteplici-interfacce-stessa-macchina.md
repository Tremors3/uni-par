DOMANDA

**"COSA SUCCEDE SE LA RICHIESTA ARP ARRIVA A DUE INTERFACCE?"**


1. Avviare Marionet e creare due Host, il primo di nome `m1`, il secondo di nome `m2` ed due Switch `s1` e `s2`. La prima macchina `m1` dovrà disporre di due schede di rete NIC.

2. Collegare le due maccine con i due switch utilizzando cavi dritti. le interfaccecome dovranno essere collegate come mostrato in figura:

    ```
    +----+                +----+                +----+
    | m1 |<(eth0)-------->| s1 |<--------(eth0)>| m2 |
    +----+                +----+                +----+
      ^                      ^
    (eth1)                   |
      |                      v
      |                   +----+
      +------------------>| s1 |
                          +----+
    ```

3. Accendere le macchine e gli switch tramite Marionet.

4. Assegnare i seguenti indirizzi alle interfacce delle due macchine:

    Setup interfacce macchina `m1`:
    ```bash
    $ ifconfig eth0 192.168.1.1/24
    $ ifconfig eth1 192.168.2.1/24
    ```

    Setup interfaccia macchina `m2`:
    ```bash
    $ ifconfig eth0 192.168.1.2/24
    ```
    
5. Situazione dopo l'assegnazione:

    ```
    +----+                            +----+                           +----+
    | m1 |<(eth0 192.168.1.1)-------->| s1 |<-------(eth0 192.168.1.2)>| m2 |
    +----+                            +----+                           +----+
      ^                                 ^ 
      (eth1 192.168.2.1)                |
      |                                 v
      |                               +----+
      +------------------------------>| s1 |
                                      +----+
    ```

6. Osserviamo che la richiesta ottiene risposta:

    Eseguiamo il seguente comando sulla macchina `m2`.
    
    ```bash
    $ arping -i eth0 -c 3 -U 192.168.2.1
    ```

    **OUTPUT DI ARPING**

    ```bash
    ARPING 192.168.2.1
    42 bytes from 02:04:06:64:66:db (192.168.2.1): index=0 time=1.020 sec
    42 bytes from 02:04:06:59:72:27 (192.168.2.1): index=1 time=1.023 sec
    42 bytes from 02:04:06:64:66:db (192.168.2.1): index=2 time=1.016 sec
    42 bytes from 02:04:06:59:72:27 (192.168.2.1): index=3 time=1.017 sec
    42 bytes from 02:04:06:64:66:db (192.168.2.1): index=4 time=1.019 sec
    42 bytes from 02:04:06:59:72:27 (192.168.2.1): index=5 time=1.019 sec
    
    --- 192.168.2.1 statistics ---
    3 packets transmitted, 6 packets received,   0% unanswered (3 extra)
    rtt min/avg/max/std-dev = 1016.136/1018.958/1022.690/2.218 ms
    ```

RISPOSTA

Il comportamento predefinito dei sistemi Linux nel gestire il protocollo ARP è abbastanza permissivo:

- risponde per tutte le interfacce configurate, a prescindere da quale interfaccia ha ricevuto la richiesta ARP:

    - nel primo caso, `m1` risponde alla richiesta ARP per l'ip assegnato su `eth1`, anche se la richiesta arriva su `eth0`. Di fatto, questo può rendere più semplice la configurazione di certe reti.

    - nel secondo caso, entrambe le interfacce `eth0` ed `eth1` di `m1` rispondono alla richiesta ARP, creando un potenziale conflitto nell'host che ha ricevuto la risposta.

In generale, quando un host ha più di un'interfaccia collegata allo stesso dominio di broadcast Ethernet, è spesso preferibile impostare regole più restrittive riguardo la gestione del protocollo ARP.

```bash
$ sysctl -w net.ipv4.conf.all.arp_announce=1
$ sysctl -w net.ipv4.conf.all.arp_ignore=1
```
Provare a ri-eseguire i test di rete con la nuova configurazione.