# Test connessioni di rete senza configurazione degli indirizzi

## Test delle connessioni di rete senza configurazione (no IP address) dei nodi:

Non abbiamo assegnato alcun indirizzo IP, quindi non possiamo utilizzare protocolli che si affidano al livello di rete dello stack TCP/IP (es. NO ping).

Possiamo utilizzare protocolli del livello H2N, in particolare il protocollo ARP di Ethernet, grazie al tool arping.

Possiamo intercettare (o “sniffare”) il traffico che passa da un'interfaccia di rete tramite il tool tcpdump.

1. attivare le interfacce di entrambi i nodi senza alcun indirizzo IP:

    ```bash
    (h1) $ ifconfig eth0 up
    ```
    ```bash
    (h2) $ ifconfig eth0 up
    ```

2. generare traffico da un nodo (h1):

    ```bash
    (h1) $ arping -0Bi eth0
    ``` 

3. ascoltare il traffico dall'altro nodo (h2):
    
    ```bash
    (h2) $ tcpdump -eni eth0
    ```

## Testi delle connessioni di rete configurando un solo nodo:

1. attivare l'interfaccia eth0 della macchina h2 configurando un indirizzo IP:

    ```bash
    (h2) $ ifconfig eth0 up
    (h2) $ ifconfig eth0 192.168.1.1/24
    ```

2. verificare la corretta configurazione dell'indirizzo dall'altro 
nodo (h1) utilizzando arping:

    ```bash
    (h1) $ ifconfig eth0 up
    (h1) $ arping -0Bi eth0
    ```

**Note:**
 - utilizzare tcpdump con l'opzione -e per visuallizare anche gli indirizzi MAC.
 - utilizzare tmux per effettuare il multiplexing di più terminali
