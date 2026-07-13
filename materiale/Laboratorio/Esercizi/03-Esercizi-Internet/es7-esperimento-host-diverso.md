# Esperimento di comunicazione tra due host con indirizzi ip completamente differenti

```
LAN: 192.168.1.0/24

    A            switch             B
  +---+         +-------+         +---+ 
  |___| ------- |  ===  | ------- |___| 
 /_____\        +-------+        /_____\
 ip: 192.168.1.1/24 |            ip: 10.7.5.3/32
                    |
                   ...
```

### Configurazione degli host:

Per configurare Host `A`, assegniamo semplicemente un indirizzo IP con:

```bash
(A) $ ifconfig eth0 192.168.1.1/24
```

Su Host `B`, impostiamo il suo indirizzo IP, che però non fa parte della stessa rete di A. Inoltre, aggiungiamo una regola di routing che permette a B di inviare pacchetti verso la rete LAN:

```bash
(B) $ ifconfig eth0 10.7.5.3/32
(B) $ route add -net 192.168.1.0/24 dev eth0
```

Questa configurazione consente a B di comunicare solo con host della rete LAN a cui è connesso.

### Test di comunicazione:

Quando Host `B` prova a inviare un **ping** a `A`, si verifica il seguente scenario:

1. Host B controlla la sua tabella di routing e trova la regola per inviare pacchetti alla rete di A.
2. B cerca il MAC address di A, ma non lo ha nella sua tabella ARP. Quindi invia una richiesta ARP sulla rete LAN.
3. Host A riceve la richiesta ARP e risponde con il proprio MAC address, che B salva.
4. B invia il pacchetto ICMP (ping) ad A, che lo riceve correttamente.
5. A, però, non può rispondere al ping perché non ha una regola di routing per la rete di B.

Di conseguenza, Host B non riceve mai una risposta ICMP da A, e il ping fallisce. Notare come lo scambio di informazioni a livello Ethernet avviene; mentre a livello IP invece no.

### Soluzione

Per risolvere il problema, dobbiamo aggiungere una regola di routing su A per indirizzare i pacchetti verso B:

```bash
(A) $ route add -host 10.7.5.3/32 dev eth0
```

In questo modo, A potrà rispondere correttamente ai pacchetti provenienti da B, permettendo la comunicazione bidirezionale.

### Considerazioni Finali

Questo esperimento dimostra che, nonostante gli indirizzi IP siano essenziali per identificare i dispositivi nelle reti, le tabelle di routing determinano effettivamente come avviene la comunicazione. Anche host in reti apparentemente incompatibili possono comunicare tra loro, a patto di configurare correttamente le regole di routing.