## Verificare la connettività tra due host

Per verificare la connettività fra due host esistono diverse possibilità che sfruttano diversi protocolli ai vari livelli dello stack TCP/IP.

Il più conosciuto è **ping**, che utilizza il protocollo di supporto **ICMP**, quindi di default si basa sul **livello 3**.

Un altro tool disponibile su Linux è **arping**, che verifica la presenza di un **indirizzo IP** a **livello 2 (H2N)** per mezzo di **richieste ARP**.

```bash
$ arping -i eth0 192.168.1.254
```

Output:

```
ARPING 192.168.1.254
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=0 time=1.001 sec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=1 time=1.001 sec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=2 time=1.001 sec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=3 time=877.952 msec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=4 time=949.535 msec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=5 time=1.001 sec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=6 time=1.001 sec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=7 time=1.001 sec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=8 time=1.001 sec
60 bytes from 00:01:90:ea:af:a1 (192.168.1.2): index=9 time=1.001 sec
```

### Altro
Invia una successione di pacchetti ICMP ECHO_REQUEST e attende la relativa risposta ECHO_REPLY (ci torneremo analizzando il livello 3 dello stack TCP/IP)

 - Misura il tempo che intercorre tra l’invio e la ricezione di ogni pacchetto e riporta semplici statistiche

 - Il comando ping fa parte della dotazione standard di tutte le macchine sia Unix che Windows anche se con sintassi leggermente diverse.

- L’indirizzo localhost viene risolto in un indirizzo IP normale che dall’output è 127.0.0.1

