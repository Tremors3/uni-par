
DOMANDA

**E' possibile ottenere una risposta ARP da un Host A ad un Host B appartenenti alla stessa LAN ma specificando che l'indirizzo da risolvere appartiene si all'host B della rete, ma ad un interfaccia di B appartenente ad un'altra rete LAN?"**

1. Avviare Marionet e creare due Host, il primo di nome `m1`, il secondo di nome `m2` ed uno Switch `s1`. La prima macchina `m1` dovrà disporre di due schede di rete NIC.

2. Collegare le due maccine con lo switch utilizzando cavi dritti. le interfaccecome dovranno essere collegate come mostrato in figura:

    ```
    +----+                +----+                +----+
    | m1 |<(eth0)-------->| s1 |<--------(eth0)>| m2 |
    +----+                +----+                +----+
       ^(eth1)
    ```

3. Accendere le macchine e lo switch tramite Marionet.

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
       ^(eth1 192.168.2.1)
    ```

6. Osserviamo che la richiesta ottiene risposta:

    Eseguiamo i seguenti comandi sulla macchina `m2`.
    
    ```bash
    $ (tcpdump -eni eth0) &
    $ arping -i eth0 -c 3 -U 192.168.2.1
    ```

    **OUtPUT DI TCPDUMP**

    Richiesta ARP rilevata dalla macchina `m2`

    ```bash
    12:45:33.874520 02:04:06:08:a7:db > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), lenght 58: Request who-has 192.168.2.1 (ff:ff:ff:ff:ff:ff) tell 192.168.1.2, lenght 44
    ```

    Risposta ARP relevata dalla macchina `m2`

    ```bash
    12:45:33.875636 02:04:06:da:24:62 > 02:04:06:08:a7:db, ethertype ARP (0x0806), lenght 42: Reply 192.168.2.1 is-at 02:04:06:da:24:62, lenght 28
    ```

    **OUTPUT DI ARPING**

    ```bash
    42 bytes fom 02:04:06:da:24:62 (192.168.2.1) index=0 time=281.600 usec
    42 bytes fom 02:04:06:da:24:62 (192.168.2.1) index=1 time=693.248 usec
    42 bytes fom 02:04:06:da:24:62 (192.168.2.1) index=2 time=2.352 msec

    --- 192.168.2.1 statistics ---
    3 packets transmitted, 3 packets received,  0% unanswered (0 extra)
    rtt min/avg/max/std-dev = 0.282/1.109/2.352/0.895 ms
    ```

RISPOSTA

**Quindi si, si può fare. L'host `m1` risponde alle richieste ARP per l'indirizzo assegnato ad `eth1` (di `m1`), anche se la richiesta è arrivata all'interfaccia `eth0` (di `m1`).**