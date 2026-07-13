
## Assegnazione di indirizzi IP a due host

1. Avviare Marionet e creare due Host, il primo di nome `m1`, il secondo di nome `m2`.

2. Collegare i due host attraverso un Cavo Incrociato c1

3. Avviare le due macchine e controllare che i rispettivi nomi siano effettivamente `m1` e `m2`.

4. Assegnare un indirizzo ip ad entrambe le macchine tramite il comando "ifconfig":

    Macchina `m1`:
    ```bash
    $ ifconfig eth0 192.168.0.1/24
    ```
    Macchine `m2`:
    ```bash
    $ ifconfig eth0 192.168.0.2/24
    ```

## Listening dei pacchetti in arrivo

1. Eseguire sulla macchina `m2` ed `m1` i seguenti comandi, che consentono di leggere le informazioni dei pacchetti in arrivo al livello 2 di una determinata interfaccia (`eth0`):

    Macchina `m2`
    ```bash
    $ tcpdump -eni eth0
    ```

    Macchina `m1` (eseguendo il comando in background)
    ```bash
    $ (tcpdump -eni eth0) &
    ```

    Nel caso della macchina `m1` mandiamo il comando in background. Dato che dobbiamo eseguire in parallelo sia il comando tcpdump sia il comando ping al passo successivo.

2. Vogliamo osservare le richieste (ARP Request) e risposte (ARP Reply) del protocollo di livello due (Ethernet) ARP. Per farlo possiamo utilizzare un protocollo di livello tre (Internet) come Ping in questo modo: la macchina `m1` per poter inviare un pacchetto Ping dovrà conoscere il MAC address della macchina destinataria `m2`; per questo motivo `m1` eseguirà implicitamente il protocollo ARP inviando una richiesta in broadcast. Attraverso il comando `tcpdump` riusciremo ad intercettare la ARP Request nell'output della macchina `m2` e la ARP Reply nell'output della macchina `m1.`  

    Eseguiamo Ping dalla macchina `m1`
    ```bash
    $ ping 192.168.0.2
    ```

## Studio di Richiesta e Risposta ARP

1. Interrompiano dopo pochi secondi il comando `tcpdump`. Otteniamo le informazioni di diversi pacchetti che arrivano ad entrambe le macchine; individuiamo e stdiamo le richieste e risposte ARP.

    **PACCHETTI RILEVATI DAL PRIMO HOST**

    Richiesta ARP macchina `m1` (mittente):

    ```bash
    11:27:33.965680 02:04:06:a2:52:ea > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), lenght 42: Request who-has 192.168.0.2 tell 192.168.0.1, lenght 28
    ```

    Risposta ARP macchina `m1` (mittente):

    ```bash
    11:27:33.966068 02:04:06:a5:35:05 > 02:04:06:a2:52:ea, ethertype ARP (0x0806), lenght 42: Reply 192.168.0.2 is-at 02:04:06:a5:35:05, lenght 28
    ```

    **PACCHETTI RILEVATI DAL SECONDO HOST**

    Richiesta ARP macchina `m2` (destinatario):

    ```bash
    11:27:33.971604 02:04:06:a2:52:ea > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), lenght 42: Request who-has 192.168.0.2 tell 192.168.0.1, lenght 28
    ```

    Risposta ARP macchina `m2` (destinatario):

    ```bash
    11:27:33.971626 02:04:06:a5:35:05 > 02:04:06:a2:52:ea, ethertype ARP (0x0806), lenght 42: Reply 192.168.0.2 is-at 02:04:06:a5:35:05, lenght 28
    ```

    Le coppie di pacchetti visualizzati dalla prima macchina (mittente) e dalla seconda macchina (destinatario) sono equivalenti. Basta guardarne una delle due. L'unica cosa che cambia sono i tempi di arrivo.

    Questo accade perchè il comando `tcpdump` stampa sia le informazioni dei pacchetti in uscita sia le informazioni dei pacchetti in entrata.

    Inoltre, **"ARP packets are usually replied to (on a LAN) so fast that the OS task scheduler can't keep up to get exact enough timing"** *- man page di arping*.

2. **Richiesta ARP (ARP Request)**:

    ```bash
    11:27:33.965680 02:04:06:a2:52:ea > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.0.2 tell 192.168.0.1, length 28
    ```

    **Campi:**

    - **11:27:33.965680: Timestamp**
        
        Indica l'ora esatta in cui il pacchetto è stato catturato. Questo è utile per il monitoraggio del traffico di rete e per capire l'ordine in cui i pacchetti vengono scambiati.

    - **02:04:06:a2:52: Indirizzo MAC sorgente**
        
        È l'indirizzo MAC dell'host che sta inviando la richiesta ARP. In questo caso, è l'host m1 (192.168.0.1) che invia la richiesta.

    - **ff:ff:ff:ff:ff: Indirizzo MAC di destinazione (Broadcast)**
        
        Questo è l'indirizzo broadcast a livello Ethernet. L'ARP Request è inviata in broadcast, cioè viene inviata a tutti gli host della rete locale. In pratica, tutti gli host collegati ricevono questa richiesta, ma solo quello con l'IP richiesto risponderà.

    - **ethertype ARP (0x0806): Tipo di protocollo Ethernet**

        Specifica che il pacchetto contiene un messaggio ARP (Ethernet Type 0x0806 corrisponde all'ARP).

    - **length 42: Lunghezza del pacchetto Ethernet**

        La lunghezza totale del pacchetto ARP è di 42 byte. Questo include il frame Ethernet e l'header ARP.

    - **Request who-has 192.168.0.2 tell 192.168.0.1: Messaggio ARP**
        
        Qui si specifica che l'host con l'indirizzo IP 192.168.0.1 sta cercando l'indirizzo MAC corrispondente all'indirizzo IP 192.168.0.2. In altre parole, m1 chiede a chi appartiene l'IP 192.168.0.2.

    - **length 28: Lunghezza del payload ARP**

        La parte del messaggio ARP all'interno del pacchetto è lunga 28 byte, che è la dimensione standard di un pacchetto ARP (include campi come l'IP sorgente, il MAC sorgente, l'IP destinazione e il MAC destinazione).
    
3. **Risposta ARP (ARP Reply)**:

    ```bash
    11:27:33.966068 02:04:06:a5:35:05 > 02:04:06:a2:52:ea, ethertype ARP (0x0806), length 42: Reply 192.168.0.2 is-at 02:04:06:a5:35:05, length 28
    ```

    **Campi:**

    - **11:27:33.966068: Timestamp**

        Il tempo in cui il pacchetto di risposta ARP è stato catturato. È molto vicino al timestamp della richiesta, evidenziando la rapidità della risposta.

    - **02:04:06:a5:35:05: Indirizzo MAC sorgente**

        Questo è l'indirizzo MAC dell'host che risponde, in questo caso m2, con l'indirizzo IP 192.168.0.2.

    - **02:04:06:a2:52: Indirizzo MAC di destinazione**

        È l'indirizzo MAC dell'host che ha inviato la richiesta ARP, in questo caso m1. La risposta ARP viene inviata in unicast direttamente a m1, il richiedente.

    - **ethertype ARP (0x0806): Tipo di protocollo Ethernet**

        Anche qui, indica che il pacchetto contiene un messaggio ARP (0x0806).

    - **length 42: Lunghezza del pacchetto Ethernet**

        La lunghezza totale del pacchetto è la stessa della richiesta, ovvero 42 byte.

    - **Reply 192.168.0.2 is-at 02:04:06:a5:35:05: Messaggio ARP**

        L'host con l'indirizzo IP 192.168.0.2 (m2) risponde dicendo che il suo indirizzo MAC è 02:04:06:a5:35:05. In altre parole, m2 fornisce il proprio indirizzo MAC a m1 in risposta alla richiesta.

    - **length 28: Lunghezza del payload ARP**

        Anche in questo caso, la dimensione del payload ARP è di 28 byte.